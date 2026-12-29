# Juni Finance — Data Model

**Status:** Draft v0.1  
**Scope:** Domain model and PostgreSQL design direction. This document is a specification, not an executable migration.

## 1. Core principles

1. PostgreSQL is the central source of truth.
2. Android and web clients use the same financial domain and API. Each client may keep durable local working state for offline use; web local state is a cache/outbox, not an independent financial database.
3. Every financial operation has an attributable user and stable UUID.
4. A wallet's balance is stored for efficient reads, but may only be changed by ledger operations or a controlled opening-balance correction before activity exists.
5. Financial history is retained. Archive and soft-delete states replace destructive deletion for entities referenced by financial records.
6. Amounts are stored as exact decimal/numeric values, never floating point.
7. All timestamps are stored in UTC; business dates and recurrence calculations use an explicit workspace/user timezone.

## 2. Tenancy and users

### `users`
- `id UUID PK`
- `login` / normalized unique login identifier
- `display_name`
- `status` (active, disabled, pending)
- `created_at`, `updated_at`

Authentication credentials and secrets are managed separately from profile data.

### `workspaces`
- `id UUID PK`
- `name`
- `timezone` (IANA timezone identifier)
- `status`
- `created_at`, `updated_at`

A user may belong to multiple workspaces. A workspace is the shared accounting boundary.

### `workspace_members`
- `workspace_id FK`
- `user_id FK`
- `role` — reader, editor, admin
- `status` — invited, active, revoked
- `joined_at`, `revoked_at`
- Unique constraint on workspace/user membership.

The system-level `superuser` privilege is not a workspace role and must be granted separately. Superuser actions are audited and should be restricted to diagnostics and explicitly privileged administration.

Revoking a member removes access but does not delete the user, transactions, or historical actor references. Historical records retain the original `created_by` / `updated_by` user ID.

## 3. Currencies

### `currencies`
- `id UUID PK`
- `code` (optional ISO 4217 code; unique when present)
- `name` (required display name)
- `symbol` (optional)
- `minor_unit` (number of decimal places, e.g. 2)
- `is_system`
- `is_active`
- `created_by FK users` (nullable for seeded records)
- `created_at`

RUB is seeded and active initially. Additional currencies are user-configurable. The UI can request a name and other optional display metadata; code is recommended when known but the model must not require every custom currency to be an ISO currency.

A currency referenced by a wallet or transaction cannot be physically deleted. It can be deactivated. A wallet has one currency; operations in that wallet use that currency. Currency conversion and exchange-rate accounting are out of initial scope.

## 4. Wallets and balances

### `wallets`
- `id UUID PK`
- `workspace_id FK`
- `name`
- `currency_id FK currencies`
- `visibility` — shared or private
- `owner_user_id FK users` — required for private wallets; null for shared wallets
- `opening_balance` NUMERIC(20, 4) (scale validated against currency precision)
- `current_balance` NUMERIC(20, 4)
- `status` — active, pending_deletion, archived
- `deletion_requested_at`, `deletion_requested_by`
- `created_at`, `created_by`, `updated_at`

### Opening balance

Wallet creation creates an immutable opening-balance ledger entry. The opening amount is not a mutable field after financial activity begins. The wallet's cached `current_balance` is initialized from this entry.

A wallet with no financial activity after its opening entry may have its opening balance corrected through a dedicated audited operation. The operation updates the opening ledger entry and the cached balance atomically. Direct edits to `current_balance` are forbidden.

Once any subsequent financial operation exists, opening-balance correction is permanently disabled. Corrections after that point must be represented by ordinary adjustment transactions, preserving the ledger.

### Balance updates

Every posted financial operation updates the affected wallet balance in the same database transaction as the ledger write. The server must lock or otherwise serialize concurrent balance-affecting updates for a wallet. The balance is periodically verifiable against the ledger; reconciliation must detect drift rather than silently rewriting history.

### Wallet access

Shared wallets are available to active workspace members according to their workspace role. Private wallets are available only to their owner and explicitly authorized wallet members, plus appropriately privileged administrators according to a documented policy. Access checks are server-side on every request.

A future `wallet_members` table can grant explicit access to private wallets. It should be introduced before enabling delegated private-wallet sharing.

### Soft deletion

A delete request changes the wallet to `pending_deletion` and records the request time and actor. The wallet is blocked from new financial operations during the 24-hour grace period but can be restored by an authorized user.

After 24 hours, a finalization job may archive the wallet only if no financial operation was created or posted during the deletion window and no concurrent restore occurred. If activity is detected, deletion is cancelled and the wallet returns to active status (or requires explicit review). Wallets with historical financial activity are never physically deleted. Their records remain available for audit and historical reporting.

## 5. Categories

### `categories`
- `id UUID PK`
- `workspace_id FK` (nullable for global system categories)
- `parent_category_id FK categories` (nullable)
- `name`
- `transaction_kind` — income or expense
- `is_system`
- `is_active`
- `created_by FK users`
- `created_at`, `updated_at`

Seeded system categories are available to workspaces. Users can create workspace categories and optional subcategories. Categories referenced by transactions are archived rather than deleted. Category type cannot be changed if doing so would invalidate existing transactions.

## 6. Financial transactions

### `transactions`
- `id UUID PK`
- `workspace_id FK`
- `wallet_id FK`
- `category_id FK` (nullable for opening/adjustment/transfer entries where appropriate)
- `kind` — income, expense, opening_balance, adjustment, transfer_in, transfer_out
- `amount` NUMERIC(20, 4), positive magnitude
- `description` (free-text details, e.g. “Пятерочка”)
- `occurred_at` (business occurrence time/date)
- `status` — posted, voided
- `created_by FK users`
- `updated_by FK users`
- `created_at`, `updated_at`
- `version BIGINT` for optimistic concurrency
- `idempotency_key UUID` (unique within the relevant user/workspace scope)

Income and expense amounts are positive magnitudes; `kind` determines the balance direction. The server validates wallet currency and category compatibility.

A transaction is created with the authenticated actor. Clients cannot supply or override `created_by`. Editing an existing transaction updates `updated_by`, increments `version`, and creates an audit record. A correction made weeks later edits only the actual transaction; it does not rewrite the recurring-plan rule or unrelated occurrences.

### Transfers

A transfer is a linked pair of ledger entries: `transfer_out` in the source wallet and `transfer_in` in the destination wallet. Both entries are created atomically and share a `transfer_group_id UUID`. For same-currency transfers the amounts must match. Cross-currency transfers are out of initial scope; no implicit exchange rate is inferred.

Transfers do not count as income or expense in workspace reporting.

### Deletion and correction

Financial records should normally be voided or corrected rather than physically deleted. The audit trail records the prior and new values and actor. Whether a posted transaction can be voided depends on permissions and whether dependent records exist; the API must enforce this consistently.

## 7. Recurring plans and planned occurrences

### `recurring_plans`
- `id UUID PK`
- `workspace_id FK`
- `wallet_id FK`
- `category_id FK` (nullable)
- `kind` — income or expense
- `description`
- `amount` NUMERIC(20, 4) (nullable for variable-amount plans)
- `currency_id FK` (must match wallet currency)
- `recurrence_rule` (structured recurrence definition; implementation format to be specified)
- `start_date`, `end_date` (nullable)
- `timezone`
- `status` — active, paused, archived
- `created_by FK users`, `created_at`, `updated_at`

### `planned_occurrences`
- `id UUID PK`
- `recurring_plan_id FK`
- `due_at`
- `expected_amount` NUMERIC(20, 4) (nullable)
- `status` — planned, completed, skipped, cancelled, overdue
- `transaction_id FK transactions` (nullable, unique when present)
- `created_at`, `updated_at`

Occurrence records are generated on a bounded horizon rather than materializing an unlimited future. The planner can extend the horizon as the calendar advances.

Editing a recurring plan affects future, not-yet-completed occurrences from an explicitly selected effective date. Completed/paid occurrences cannot be edited through the planner. A correction to a completed payment is made by editing/correcting its linked transaction in history; the recurring rule and other occurrences remain unchanged.

A variable-amount plan may create a due occurrence without a known amount. The amount is entered when the payment is completed.

## 8. Audit

### `audit_log`
- `id UUID PK`
- `workspace_id FK` (nullable for system events)
- `actor_user_id FK users` (nullable only for explicitly identified system processes)
- `actor_type` — user, superuser, system
- `action`
- `entity_type`, `entity_id`
- `before` / `after` JSONB snapshots or a safely minimized change representation
- `created_at`
- request/correlation identifier

Audit data is append-only for application roles. Sensitive credentials, tokens, and secrets must never be recorded.

## 9. Indexing and integrity

Initial indexes should cover:
- transactions by workspace and occurred_at;
- transactions by wallet and occurred_at;
- transactions by created_by and occurred_at;
- planned occurrences by due_at and status;
- active workspace memberships by user;
- change/audit streams by workspace and sequence/time.

Use foreign keys, check constraints, unique constraints, and transactional writes. Database constraints should enforce invariants where practical; application validation alone is insufficient for balance and ownership integrity.

## 10. Decisions still requiring implementation-level detail

- Exact authentication identity fields and credential provider.
- Private-wallet delegation policy and the `wallet_members` table.
- Recurrence rule representation and timezone edge cases.
- Transaction void/reversal semantics and audit retention.
- Exact precision limits per currency.
- Whether workspace reports need a base/reporting currency and, if so, how rates are sourced and versioned.

These details must be settled before production migrations. This draft deliberately does not claim to be a final SQL schema.
