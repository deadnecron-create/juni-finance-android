# Juni Finance — Domain Architecture

**Status:** Architecture baseline — agreed decisions, 2026-12-30  
**Scope:** Product/domain architecture for Workspace, Wallet, ownership, sharing, authorization and lifecycle. Design specification, not an executable schema or API contract.

## 1. Architectural principles

- PostgreSQL is the authoritative source of truth.
- Android and web are offline-first clients with durable local state and an outbox. Local data is a working copy, not an independent authority.
- Every user has an individual account. Financial actions are attributed to the authenticated actor.
- Workspace membership, Workspace roles, Security Groups, wallet ownership and wallet sharing are separate concepts.
- All entity identities and relationships use UUIDs. Human-readable names are mutable attributes.
- Server-side authorization is authoritative for every API request, sync upload, export and report.
- Financial data must not be silently lost or made accessible after revocation.

## 2. Workspace and membership

A user may belong to multiple Workspaces. Self-registration creates a personal Workspace. Joining an existing Workspace through an invitation does not automatically create another personal Workspace.

A Workspace is a collaboration and analytics context. It is not automatically the owner of every wallet visible in it.

### Workspace ownership

Workspace ownership is an object-ownership attribute, not a Workspace role:
- workspace.owner_user_id identifies the Owner of the Workspace object.
- Owner is not an additional Workspace role and does not grant a different everyday permission set by itself.
- Only the Workspace Owner may delete the Workspace.
- Admin manages the Workspace but cannot delete it solely because they are Admin.
- Ownership transfer is a dedicated audited lifecycle operation.

### Workspace roles

Every active member has exactly one mutually exclusive role:
- reader: view financial data available to that member.
- editor: Reader capabilities plus create and edit financial operations in wallets where the applicable wallet grant permits it.
- admin: Editor capabilities plus manage Workspace members, Security Groups and settings.

Admin does not gain access to private wallet contents merely by being Admin. Workspace role and Workspace ownership are stored separately.

An active Workspace must have at least one Admin. If the only Admin tries to leave or relinquish Admin:
1. Offer to appoint another Admin.
2. If declined, offer Workspace deletion.
3. If deletion is declined, the current Admin remains Admin and the operation is cancelled.

## 3. Security Groups: PSG and SSG

Security Groups are split into two distinct, non-mixing domains.

### PSG — Personal Security Groups
PSG represents personal wallet permissions controlled by the Wallet Owner and the direct User Sharing path. PSG membership is independent of Workspace membership and Workspace role. The four stored personal permissions are balance, operations, analytics and create; “full management” is their derived AND, not a fifth stored permission.

### SSG — Shared Security Groups
SSG represents Workspace role groups and Workspace-scoped shared capabilities. Access to a PSWT through a Workspace requires active membership, the member's SSG/Workspace role capabilities, and the permissions delegated to that target Workspace. SWT is governed within its owning Workspace through SSG/role capabilities.

PSG and SSG are separate, non-mixing domains. When a user has valid access paths through both, evaluate each independently and combine the results by union (OR). Neither group family absorbs or rewrites the other; an SSG role from one Workspace never applies to another Workspace grant.

Group UUID is immutable, generated names are mutable attributes, and all references use UUID. Groups are application-managed. Exact physical table layout and membership cardinality remain implementation details.

## 4. Wallet ownership and classes

A wallet is an independent financial resource. The owning Workspace context and the individual Wallet Owner are distinct ownership dimensions and do not apply identically to every wallet class:
- PWT/PSWT are personally owned and have one individual Wallet Owner plus a personal/owning Workspace context.
- SWT is owned by a Workspace, not by an individual Wallet Owner.

Workspace Admin is not automatically Wallet Owner. Wallet Owner controls delegation of personal wallets.

When ownership of a personal wallet (PWT/PSWT) is transferred, its individual owner and owning Workspace context move together: owner_user_id and owner_workspace_id are updated in the same atomic audited transfer. The previous ownership context is retained in the transfer event, not as the wallet's current owner context. This personal-wallet transfer rule does not imply an individual owner for SWT.

### Wallet classes
- **PWT (Personal Wallet):** personally owned and not delegated to a Workspace.
- **PSWT (Personal Shared Wallet):** personally owned and delegated to one or more Workspaces. Sharing never changes ownership.
- **SWT (Shared Wallet):** owned by a Workspace, not by an individual user.

Direct User Sharing is an independent access path and does not, by itself, turn a PWT into a PSWT.

## 5. Wallet Sharing

There are two independent sharing target types. Each is a separate grant with its own UUID, permission set, lifecycle and audit trail.

### User Sharing

The wallet owner grants access directly to a specific user UUID.
- Completely independent of the recipient's Workspace membership and Workspace role.
- Effective permissions are determined only by the direct user grant.
- Leaving or being removed from any Workspace does not revoke this grant.
- Revoking it affects only this grant.

### Workspace Sharing

The wallet owner grants access to a Workspace UUID.
- The grant remains active for the Workspace until the owner revokes it or the Workspace is deleted.
- A user receives access through this grant only while actively belonging to the target Workspace.
- Workspace role and wallet permission grant both constrain the user's access through this path.
- Leaving the target Workspace immediately removes access through this path, without revoking the Workspace-level grant for remaining members.

### Multiple grants

User Sharing and Workspace Sharing are independent access paths. If a user has multiple valid grants to the same wallet, effective permissions are the union (OR) of the permissions granted by each independently valid path. A restrictive permission in one grant does not reduce a permission granted by another grant.

For each path, evaluate its own constraints first:
- User path: direct user grant only.
- Workspace path: active membership + Workspace role capabilities + the wallet permissions delegated to that Workspace.

The server must not combine a Workspace role from one Workspace with a grant from another Workspace.

## 6. Personal wallet permission checkbox semantics

Four base permissions are stored: balance, operations, analytics, create. “Full management” is computed as AND of all four.

Exact UI cascade rules:
- Enable balance: enable balance only.
- Disable balance: disable balance, operations, create and full management; leave analytics unchanged.
- Enable operations: enable balance and operations.
- Disable operations: disable operations, create and full management; leave balance and analytics unchanged.
- Enable analytics: enable analytics only.
- Disable analytics: disable analytics and full management.
- Enable create: enable balance, operations and create.
- Disable create: disable create and full management.
- Enable full management: enable all four base permissions.
- Disable full management: disable all four base permissions.
- Full management is checked only when all four base permissions are checked.

Do not replace these rules with independent toggles or generic implication logic.

## 7. Workspace and wallet lifecycle

### Leaving a Workspace

- Personal User Sharing grants remain active.
- Access through Workspace Sharing ends for the departing user.
- Workspace-level grants remain active for other members.
- The user's personal Workspace and personal wallets are unaffected.

### Deleting a Workspace

Only the Workspace Owner may delete it, after explicit confirmation. Apply wallet-class rules:
- PWT: not deleted by deletion of a Workspace that does not own it.
- PSWT: not deleted; revoke only grants targeting the deleted Workspace. The wallet and its wallet-bound transaction history remain with its personal owner.
- SWT: deleted with its owning Workspace, including its wallet-bound transaction history, because an SWT cannot be transferred to another Workspace as part of Workspace deletion.

Members' other Workspaces and memberships remain unaffected. Historical actor UUIDs remain in retained audit records as needed.

### Transferring wallet ownership

Personal-wallet ownership transfer is a dedicated audited operation:
- require current Wallet Owner authorization;
- record the new individual owner and the new personal/owning Workspace context atomically;
- revoke all existing sharing grants;
- clear old personal group memberships;
- preserve Security Group UUIDs and rename generated groups for the new owner;
- new owner configures fresh sharing grants.

This transfer workflow applies to PWT/PSWT. SWT remains owned by its Workspace and is not transferred through the personal Wallet Owner workflow.

No recipient acceptance step is required for the forced personal-wallet transfer used during account deletion; the recipient is notified but cannot leave the wallet ownerless by refusing.

### Deleting a user account

Personal wallets that do not need to survive for a Workspace are deleted with the account, regardless of whether they have financial history. Direct User Sharing grants on those wallets end.

A personal wallet shared to one or more Workspaces must survive account deletion and be transferred to a new owner. The deleting user may select a candidate. If no selection is made, fallback is the creator of the earliest Workspace that received the wallet grant. If that candidate is unavailable (account deleted or no longer a member of that Workspace), skip to the next eligible candidate by original grant time. If no eligible candidate exists, block account deletion until a valid owner is selected.

The transfer is forced, does not require recipient acceptance, revokes all old grants, and renames the wallet's generated group names while preserving group UUIDs.

When the deleted user owned a Workspace:
- if other members remain, offer a new Owner selection; the selected member automatically becomes Admin;
- if no selection is made, select an existing Admin in deterministic order; if none, select an Editor in deterministic order;
- Readers are not part of automatic fallback;
- if only Readers remain, warn that they will lose Workspace access and offer to assign ownership to one of them;
- if the Owner again declines, delete the Workspace;
- the former Owner's membership ends with account deletion; all other member roles remain unchanged.

The account deletion process must also apply the wallet rules above. Retain a non-login technical actor UUID/tombstone for historical transaction authorship and audit references; remove personal profile and authentication data. This is not an active user account.

### Last Admin

An active Workspace must not be left without an Admin. If its only Admin refuses to appoint another Admin, offer deletion; if deletion is also declined, the current Admin remains and the requested role change/exit is cancelled.

## 8. Offline and revocation behavior

- Server authorization is checked at upload time; a client-supplied Workspace ID or cached permission is never authoritative.
- Revocation blocks new requests and sync uploads immediately on the server.
- Pending outbox operations that no longer have authorization are rejected.
- On the next sync, clients remove revoked wallet data from accessible local storage and UI.
- User Sharing remains available even if the recipient leaves a Workspace; Workspace Sharing does not.
- Multiple grants are evaluated independently and combined by OR after each path's own checks.

## 9. Audit and atomicity

Audit append-only events for:
- ownership transfers and Workspace ownership changes;
- grants created, changed and revoked;
- role/group membership changes;
- account and Workspace deletion;
- transaction create/edit/void/correction;
- privileged access and sensitive exports.

Lifecycle operations that affect multiple entities must be transactional or use a recoverable state machine with idempotent steps. Never leave a retained personal wallet without an individual owner or an SWT without an owning Workspace. Never silently accept a pending operation after access revocation.

## 10. Decisions still requiring detailed design

The following are not silently assumed by this baseline and must be resolved before production migrations:
- exact SQL representation of wallet ownership across personal and Workspace-owned wallets;
- deterministic ordering/tie-breakers for multiple Admin/Editor fallback candidates;
- exact candidate eligibility when the first Workspace grant was created by an account that later becomes unavailable;
- exact handling of Workspace-owned wallet history when the Workspace is deleted, versus account-deletion wallet transfer;
- account deletion/anonymization retention and legal policy;
- transfer of Workspace ownership as a standalone user-initiated operation;
- final API request/response schemas, sync cursor semantics and revocation propagation details.
