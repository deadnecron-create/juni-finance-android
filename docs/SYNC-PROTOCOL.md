# Juni Finance — Offline-First Synchronization

**Status:** Draft v0.1

## 1. Goals

- Android and web clients share one financial data model and one server API.
- Clients remain usable during temporary network outages.
- User actions are durably stored locally before the UI reports them as saved.
- Retries never create duplicate financial operations.
- Multiple devices can make changes without silently overwriting one another.
- The server remains authoritative for authorization, validation, ordering, and final financial state.

## 2. Client local state

Each client maintains a local database containing:
- the authorized workspace and wallet data needed by the current user;
- cached transactions, categories, currencies, plans, and occurrences;
- a durable outbox of local mutations not yet acknowledged by the server;
- the last fully applied server change sequence per workspace;
- conflict/error metadata needed to explain unresolved changes.

The browser may use IndexedDB for durable local state. This is a performance and offline-availability layer, not a separate source of truth. Sensitive cached financial data must be protected against exposure on shared devices; logout/account switching must clear or cryptographically isolate user-specific local data. Browser storage encryption limitations must be documented rather than overstated.

## 3. Outbox operations

Each mutation has:
- client-generated operation UUID / idempotency key;
- workspace and target entity identifiers;
- operation type and payload;
- base entity version where applicable;
- originating device ID;
- authenticated actor supplied by the session, never trusted from the payload;
- local creation time for diagnostics only.

The client persists the operation before attempting network delivery. It retries with the same idempotency key until the server acknowledges or returns a terminal validation/authorization error.

The server stores processed idempotency keys and their result. Replaying the same key returns the original result and does not apply the operation twice.

## 4. Server change feed

Every committed change that must be replicated receives a monotonically increasing workspace-scoped sequence number. A client requests changes after its last applied sequence and applies a page atomically before advancing its cursor.

The change feed must include creates, updates, and tombstones/archival events. It must be permission-filtered: private-wallet changes are not disclosed to clients without access. Sequence gaps must be handled explicitly; clients cannot assume every global sequence is visible to every member if filtering creates gaps. A workspace feed may therefore use opaque cursors or per-audience sequencing if required by the final authorization design.

## 5. Conflict handling

- Creates: use stable UUIDs and idempotency keys.
- Updates: send the base entity version. If the server version has advanced, return a conflict with current server state; do not silently last-write-wins financial records.
- Deletes/archives: use explicit state transitions and tombstones.
- Financial transactions: preserve actor attribution and audit changes. Concurrent edits to the same transaction require conflict resolution.
- Wallet balances: clients never submit an arbitrary replacement current balance. Balance changes are server-validated ledger operations.
- Recurring plans: edits apply from an explicit effective date and must not mutate completed occurrences.

The UI should show pending, synced, and conflict states clearly. A local operation that failed validation must remain visible to the user with an actionable explanation, not disappear silently.

## 6. Multi-device behavior

Each device has its own cursor and outbox. A phone that has been offline for an extended period requests all retained changes after its cursor. If the server no longer retains the required change-feed window, it instructs the client to perform an authorized snapshot resync.

The protocol must support simultaneous Android devices and web sessions belonging to different users in the same workspace.

## 7. Security

- Every sync request is authenticated.
- Every operation is authorized against current membership and wallet access at processing time.
- Revoked users/devices cannot upload pending operations after access is revoked.
- Client timestamps are informational; server timestamps determine authoritative ordering.
- Tokens and secrets are not stored in plaintext outbox payloads.
- Sync payloads and audit logs must not contain credentials.

## 8. Initial implementation sequence

1. Define API request/response envelopes and idempotency behavior.
2. Implement local durable outbox and server idempotency storage.
3. Implement version-checked transaction mutations.
4. Implement workspace change feed and cursor persistence.
5. Add tombstones, snapshot resync, and conflict UI.
6. Test retries, duplicate delivery, long offline periods, concurrent edits, access revocation, and app/browser restarts.
