# Juni Finance — Access Control

**Status:** Draft v0.1

## 1. Identity and authorization boundaries

Every person has an individual user account. Financial operations are attributed to the authenticated user who performed them. Shared accounting does not mean shared credentials.

A workspace is the primary collaboration boundary. Workspace membership and wallet visibility determine which financial data a user can access.

Authorization is enforced by the server for every API request and synchronization operation. Client-side hiding of controls is only a usability feature.

## 2. Workspace roles

| Role | Read workspace data | Create/edit financial data | Manage members and settings |
|---|---:|---:|---:|
| reader | Yes, subject to wallet visibility | No | No |
| editor | Yes, subject to wallet visibility | Yes | No |
| admin | Yes, subject to wallet visibility | Yes | Yes |

Admin may manage membership, workspace configuration, categories, and wallet lifecycle. Destructive actions remain subject to audit and lifecycle restrictions.

Role permissions should be capability-based in implementation so additional roles or fine-grained permissions can be introduced without rewriting every endpoint.

## 3. Shared and private wallets

- Shared wallets are visible to active workspace members, subject to their workspace role.
- Private wallets are visible only to their owner and explicitly authorized users.
- Private-wallet access is enforced on reads, writes, reports, exports, and sync feeds.
- A workspace admin does not automatically gain access to private financial contents merely by being an admin; any administrative override must be explicit, justified, and audited.
- Wallet ownership and access changes are audited.

A `wallet_members` relation can grant explicit access to a private wallet. The exact delegated permission set must be finalized before private-wallet sharing is enabled.

## 4. Superuser

Superuser is a separate system-level privilege, not a workspace role. It exists for diagnostics, support, and controlled administrative verification.

Superuser access must:
- be granted separately from workspace membership;
- use strong authentication and preferably a separate privileged session;
- be time-bounded or explicitly activated where practical;
- require a reason for sensitive data access;
- be fully audited, including target workspace/entity and action;
- not silently impersonate an ordinary user;
- never bypass audit recording.

A superuser's technical ability to inspect data does not make that access routine or unrestricted by policy.

## 5. Membership revocation

Revoking a workspace member immediately blocks future API access and sync uploads for that membership. Existing historical financial records remain intact and retain the original actor UUID. The user account itself is not deleted by workspace removal.

Pending outbox operations from a revoked membership are rejected by the server. Other workspace members' data and synchronization remain unaffected.

## 6. Audit requirements

Audit at minimum:
- membership invitations, role changes, and revocations;
- wallet creation, visibility changes, deletion requests, restoration, and finalization;
- transaction create/update/void operations;
- category and recurring-plan changes;
- superuser activation and privileged access;
- exports and other sensitive data access where appropriate.

Audit records are append-only to application roles and must not contain passwords, session tokens, or other secrets.
