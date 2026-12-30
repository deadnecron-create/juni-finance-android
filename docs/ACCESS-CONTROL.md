# Juni Finance — Access Control

**Status:** Draft v0.2 — aligned with Domain Architecture 2026-12-30

## 1. Security boundaries
Server authorization is authoritative for API, sync, reports and exports. Actor identity comes from the authenticated session. Client-supplied owner, actor, Workspace and permission IDs are not trusted.

Independent concepts: Workspace membership, Workspace role, Workspace object ownership, Wallet ownership, system Security Groups, User Sharing and Workspace Sharing.

## 2. Workspace roles and ownership
- reader: read data available through valid wallet access paths.
- editor: Reader plus create/edit financial operations where wallet access permits.
- admin: Editor plus manage members, system groups and Workspace settings.

Exactly one mutually exclusive role per active member. Admin is not Workspace Owner and gains no automatic access to private wallets. Only Workspace Owner may delete the Workspace.

An active Workspace must have at least one Admin. If the only Admin tries to leave or relinquish the role, offer appointment of another Admin, then Workspace deletion. If deletion is declined, cancel the change and retain the current Admin.

## 3. System Security Groups: PSG and SSG
Security Groups are split into two non-mixing domains:
- **PSG (Personal Security Groups):** personal wallet permissions controlled by the Wallet Owner and the direct User Sharing path; independent of Workspace membership/role. Four stored permissions are balance, operations, analytics and create; “full management” is their computed AND.
- **SSG (Shared Security Groups):** Workspace role groups and Workspace-scoped shared capabilities. Workspace access to a PSWT requires active membership, SSG/Workspace role capability and permissions delegated to that Workspace. SWT is governed within its owning Workspace through SSG/role capabilities.

PSG and SSG do not mix or mutate one another. When both paths apply, evaluate them independently and combine valid permissions by union (OR). Never apply a role from one Workspace to another Workspace grant. Group UUID is immutable; generated name is mutable; all references use UUID. Groups are application-managed.

## 4. Wallet access paths

### User Sharing
A grant to a specific user UUID. Independent of all Workspace memberships and roles. Direct grant permissions alone determine access through this path. Leaving a Workspace does not affect it. Revocation affects only this grant.

### Workspace Sharing
A grant to a Workspace UUID. A user must be an active member. Workspace role capabilities and the permissions delegated to the Workspace both apply to this path. Leaving the Workspace ends the user's access through this path but leaves the Workspace grant active for other members. Workspace Admin cannot create or expand a grant on another user's private wallet.

## 5. Multiple grants
Each path is evaluated independently. If a user has multiple valid paths to one wallet, effective permissions are the union (OR) of permissions granted by each valid path.

Example: User Sharing grants balance; Workspace Sharing grants operations and create to an Editor. Effective permissions are balance, operations and create. A narrow direct grant does not reduce the independent Workspace grant.

For each path, apply its own rules before combining:
- User path: direct user grant.
- Workspace path: active membership AND role capability AND Workspace wallet grant.

Never apply a role from an unrelated Workspace to another grant.

## 6. Personal permission checkbox cascade
Four base permissions are stored: balance, operations, analytics, create. “Full management” is derived as AND of all four.

| UI action | Result |
|---|---|
| Enable balance | Enable balance only |
| Disable balance | Disable balance, operations, create and full management; analytics unchanged |
| Enable operations | Enable balance and operations |
| Disable operations | Disable operations, create and full management; balance and analytics unchanged |
| Enable analytics | Enable analytics only |
| Disable analytics | Disable analytics and full management |
| Enable create | Enable balance, operations and create |
| Disable create | Disable create and full management |
| Enable full management | Enable all four |
| Disable full management | Disable all four |

Do not replace this with generic independent toggles or inferred implications.

## 7. Revocation and offline clients
- Grant revocation is effective immediately on the server.
- New API requests and sync uploads without authorization are rejected.
- Pending outbox operations are re-authorized at upload and rejected if access was revoked.
- At next sync, clients remove revoked wallet data from accessible local storage and UI.
- User Sharing remains valid when recipient leaves a Workspace; Workspace Sharing does not.
- Revoking one grant does not revoke another independent grant.

## 8. Ownership transfer and deletion
Wallet ownership transfer is a dedicated audited lifecycle operation. Revoke all existing grants, clear old group memberships, preserve group UUIDs and regenerate names for the new owner. Forced transfer during account deletion does not require recipient acceptance; notify the recipient.

Account deletion:
- personal wallets not required to survive for a Workspace are deleted, including wallets shared directly with users; direct grants end;
- personal wallets shared to Workspaces survive and transfer to a new owner; old grants are revoked;
- Workspace Owner deletion invokes Workspace ownership transfer: selected member becomes Owner and Admin; fallback is Admin, then Editor; Readers are not automatic fallback; if only Readers remain, offer selection and otherwise delete the Workspace;
- retain a technical actor UUID/tombstone for historical transactions and audit, without active login or personal profile.

Workspace deletion is Owner-only and applies wallet classes: PWT is not deleted by deletion of a non-owning Workspace; PSWT survives and only grants targeting the deleted Workspace are revoked; SWT is deleted with its owning Workspace, including its wallet-bound history, because it cannot be transferred to another Workspace.

## 9. Superuser

Superuser is a separate system-level privilege, not a Workspace role or Wallet Owner status. It exists for diagnostics, support and controlled administrative verification.

Superuser access must:
- be granted separately from Workspace membership;
- use strong authentication and preferably a separate privileged session;
- be time-bounded or explicitly activated where practical;
- require a reason for sensitive data access;
- be fully audited, including target Workspace/entity and action;
- not silently impersonate an ordinary user;
- never bypass audit recording.

Technical ability to inspect data does not make that access routine or unrestricted by policy.

## 10. Audit
Append-only events cover grants, ownership transfer, Workspace membership/role changes, Security Group creation/rename/membership, account and Workspace deletion, transaction changes, sensitive exports and privileged access. Never record passwords, tokens or secrets. Preserve technical actor UUIDs for historical references.

## 11. Open implementation details
Exact SQL/RLS predicates; permission catalogue beyond four base permissions; account-deletion state machine and retry behavior; deterministic Admin/Editor fallback tie-breakers; tombstone retention; API and sync revocation response contracts.
