# Juni Finance — Data Model

**Status:** Draft v0.2 — aligned with Domain Architecture 2026-12-30. Logical model only; not an executable migration.

## Principles
- PostgreSQL is authoritative; Android/web clients are offline-first working copies with durable outboxes.
- UUIDs identify all entities and relationships. Generated names/logins are never foreign keys.
- Financial operations retain stable technical actor UUIDs, including tombstones after account deletion.
- Money uses exact NUMERIC; timestamps UTC; recurrence calculations use explicit timezone context.
- Workspace membership, roles, ownership and sharing are separate relationships.

## Users and Workspaces

### users
- id UUID PK
- login — normalized, unique, immutable after registration
- display_name, status, created_at, updated_at

Account deletion removes personal profile and authentication data but may retain a non-login technical actor UUID/tombstone for historical attribution.

### workspaces
- id UUID PK
- owner_user_id UUID FK users — Workspace object Owner, not a role
- name, timezone, status, created_at, updated_at

Only Workspace Owner may delete the Workspace. Admin cannot delete it solely by role.

### workspace_members
- workspace_id UUID FK
- user_id UUID FK
- role — reader, editor, admin; exactly one active role per user/Workspace
- status, joined_at, revoked_at
- unique active membership per Workspace/user

An active Workspace must have at least one Admin.

## System Security Groups: PSG and SSG

Security Groups have two distinct, non-mixing domains:

- **PSG (Personal Security Groups):** personal wallet permissions controlled by the Wallet Owner and the direct User Sharing path. Independent of Workspace membership/role. Four stored permissions: balance, operations, analytics, create. “Full management” is their computed AND, not a fifth permission.
- **SSG (Shared Security Groups):** Workspace role groups and Workspace-scoped shared capabilities. Workspace Sharing access to a PSWT requires active membership, SSG/Workspace role capability and permissions delegated to that Workspace. SWT authorization is within its owning Workspace through SSG/role capabilities.

PSG and SSG do not mix or mutate one another. If both paths apply to the same user and wallet, evaluate each independently and union the valid permissions (OR). A role from one Workspace never applies to another Workspace grant.

Group UUID is immutable; generated names are mutable; all references use UUID. Groups are system-managed. Exact physical table layout and membership cardinality remain to be finalized.

## Wallets and ownership

### wallets
- id UUID PK
- owner_workspace_id UUID FK workspaces — current owning Workspace context; updated on personal Wallet Owner transfer to the new owner's personal/owning Workspace
- owner_user_id UUID FK users nullable — individual Wallet Owner for personal wallets (PWT/PSWT); not applicable to SWT
- ownership class/discriminator — exact representation remains a design decision
- name, currency_id UUID FK currencies
- opening_balance NUMERIC(20,4), current_balance NUMERIC(20,4)
- status, deletion metadata, created_at, created_by, updated_at

Personal wallets (PWT/PSWT) have exactly one individual Wallet Owner. SWT is owned by a Workspace and must not be forced to have an individual Wallet Owner. The exact ownership discriminator and cross-column constraints remain unresolved. Keep owning Workspace context, individual Wallet Owner and recipient Workspaces distinct.

Wallet creation writes an opening-balance ledger entry. Before ordinary activity, a dedicated audited correction may update it atomically. After first ordinary transaction, use adjustment transactions only. Ledger and cached balance update atomically under row locking/serialization; reconciliation detects drift without rewriting history.

The existing 24-hour pending-deletion flow applies to ordinary wallet deletion where permitted. Workspace deletion applies class rules: PWT is not deleted by a non-owning Workspace deletion; PSWT survives and only the grant to the deleted Workspace is revoked; SWT is deleted with its owning Workspace, including its wallet-bound transaction history, because it cannot be transferred to another Workspace. Account deletion and Workspace deletion are separate lifecycle workflows and must not be implemented as a generic soft-delete.

## Wallet Sharing

### wallet_shares
- id UUID PK
- wallet_id UUID FK wallets
- target_type — user or workspace
- target_user_id UUID FK users nullable
- target_workspace_id UUID FK workspaces nullable
- created_by UUID FK users, created_at, revoked_at
- permissions represented by normalized rows or a constrained permission set

Exactly one target field is populated and must match target_type. Each grant is independent and audited.

Direct User Sharing is independent of recipient Workspace membership/role; permissions come only from that grant. Workspace Sharing requires active membership and is constrained by both the target Workspace role and the permissions delegated to that Workspace. Leaving a Workspace ends that user's access through the Workspace grant but does not revoke the grant for other members.

Multiple valid grants are evaluated independently; effective permissions are their union (OR). A restrictive grant does not reduce another independent grant.

## Other domain tables

- currencies: UUID, optional ISO code, required name, symbol, minor_unit, system/active flags. RUB seeded; no automatic FX conversion.
- transactions: UUID, wallet_id, category_id nullable, kind, positive NUMERIC amount, description, occurred_at, status, created_by_actor_id, updated_by_actor_id, version, idempotency_key. Actor is server-derived and may be a tombstoned technical UUID.
- transfers: paired transfer_out/transfer_in entries, atomic, shared transfer_group_id; same currency initially.
- categories: system or Workspace-scoped hierarchical entries; referenced categories archived.
- recurring_plans and planned_occurrences: separate rule and bounded-horizon occurrence entities; completed occurrences are not changed through planner edits.
- audit_log: append-only actor UUID/type, action, entity UUID/type, timestamp, correlation ID, minimized before/after data. Never store secrets.

Transaction correction semantics (immutable reversal entries versus versioned edits plus append-only audit) remain an implementation decision; silent history rewrite is prohibited.

## Integrity, concurrency and RLS
- UUID foreign keys and database constraints enforce ownership/grant integrity.
- Idempotency UUIDs for writes; optimistic version checks for mutable entities.
- Serialize concurrent balance updates.
- Set Workspace context transaction-locally with SET LOCAL when using RLS; never leak pooled connection context.
- RLS must understand owning Workspace and both sharing paths; a simple wallet.workspace_id filter is insufficient.
- Server validates grants/membership; client Workspace IDs are not authorization.

## Migration blockers
Resolve exact PWT/PSWT/SWT ownership discriminator and relational constraints, the new owner's personal Workspace identification during personal-wallet transfer, PSG/SSG table layout and membership cardinality, transaction correction model, deterministic Admin/Editor fallback ordering, actor tombstone retention, permission catalogue, auth/session contract, sync cursor retention and exact RLS predicates before production migrations.
