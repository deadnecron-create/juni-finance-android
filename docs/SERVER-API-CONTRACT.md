# Juni Finance — Server API Contract

**Status:** Draft v0.1  
**Scope:** Technology-neutral HTTP API contract for the first server implementation. This document does not select a server framework, authentication provider, deployment topology, or define executable database migrations.

## 1. API principles

1. Android and web use the same versioned API.
2. The server is authoritative for identity, authorization, validation, financial state, and change ordering.
3. All identifiers exposed by the API are UUIDs unless explicitly stated otherwise.
4. Monetary values are serialized as decimal strings, never JSON floating-point numbers.
5. Timestamps are RFC 3339 UTC instants. Calendar dates are ISO 8601 dates and are interpreted with an explicit IANA timezone.
6. Mutating financial requests are idempotent and attributable to the authenticated actor.
7. API responses never expose internal database identifiers, container addresses, credentials, or secrets.

Base path: `/api/v1`.

## 2. Authentication boundary

Authentication is delegated to a separately selected identity/credential mechanism. The API consumes a validated authenticated principal and does not trust actor identifiers supplied in request bodies.

The server derives:
- `user_id` from the authenticated principal;
- active workspace membership and role from server-side records;
- wallet permissions from server-side policy;
- audit actor fields from the authenticated principal or an explicitly identified system process.

The credential provider, login identifier, token format, refresh flow, device registration, and account recovery are unresolved decisions. Do not implement a home-grown password or token scheme until those choices are approved.

## 3. Common request conventions

### Headers

- `Authorization`: credential issued by the selected authentication mechanism.
- `Content-Type: application/json` for JSON requests.
- `Idempotency-Key: <UUID>` on every financial mutation and any other retryable create operation.
- `If-Match: <entity-version>` or an explicit `base_version` for version-checked updates.

The idempotency key is scoped to the authenticated actor and operation namespace. The server stores the request fingerprint and final response. Reuse of a key with a different request body returns a conflict; replay of the same request returns the original result.

### Response envelope

Successful single-resource response:

```json
{
  "data": {},
  "meta": {
    "request_id": "uuid"
  }
}
```

Collection response:

```json
{
  "data": [],
  "page": {
    "next_cursor": "opaque-or-null"
  },
  "meta": {
    "request_id": "uuid"
  }
}
```

Error response:

```json
{
  "error": {
    "code": "validation_error",
    "message": "A human-readable explanation",
    "details": []
  },
  "meta": {
    "request_id": "uuid"
  }
}
```

Error messages must not disclose inaccessible wallet or workspace existence. Validation details must not leak data belonging to another principal.

## 4. Initial endpoint surface

### Session and current principal

- `GET /me` — authenticated user profile and effective account status.
- `GET /me/workspaces` — workspaces available to the principal, with membership role.
- Session creation, refresh, logout, recovery, and device management endpoints depend on the selected identity provider and are intentionally not specified here.

### Workspace and reference data

- `GET /workspaces/{workspace_id}`
- `GET /workspaces/{workspace_id}/members` — admin-only member management view.
- `GET /workspaces/{workspace_id}/currencies`
- `POST /workspaces/{workspace_id}/currencies` — create a custom currency.
- `GET /workspaces/{workspace_id}/categories`
- `POST /workspaces/{workspace_id}/categories`
- `PATCH /workspaces/{workspace_id}/categories/{category_id}` — version-checked update/archive.

### Wallets

- `GET /workspaces/{workspace_id}/wallets` — only wallets visible to the principal.
- `POST /workspaces/{workspace_id}/wallets` — create wallet and opening ledger entry atomically.
- `GET /workspaces/{workspace_id}/wallets/{wallet_id}`
- `PATCH /workspaces/{workspace_id}/wallets/{wallet_id}` — metadata only; never accepts an arbitrary current balance.
- `POST /workspaces/{workspace_id}/wallets/{wallet_id}/opening-balance-correction` — permitted only before subsequent financial activity; audited and atomic.
- `POST /workspaces/{workspace_id}/wallets/{wallet_id}/deletion-request`
- `POST /workspaces/{workspace_id}/wallets/{wallet_id}/restore`

Wallet deletion finalization is a server-side scheduled process, not a client-side delete call. The job rechecks the 24-hour window and financial activity within a transaction before archiving.

### Transactions and transfers

- `GET /workspaces/{workspace_id}/transactions` — filter by wallet, date range, kind, category, and cursor.
- `POST /workspaces/{workspace_id}/transactions` — create income, expense, or adjustment entry.
- `GET /workspaces/{workspace_id}/transactions/{transaction_id}`
- `PATCH /workspaces/{workspace_id}/transactions/{transaction_id}` — requires base version; creates an audit record.
- `POST /workspaces/{workspace_id}/transactions/{transaction_id}/void` — subject to finalized void/reversal policy.
- `POST /workspaces/{workspace_id}/transfers` — atomically create the linked outgoing and incoming ledger entries.

The API never accepts client-supplied `created_by`, `updated_by`, authoritative balance, server sequence, or audit actor fields. Transfer endpoints must reject mismatched currencies in the initial release.

### Recurring plans

- `GET /workspaces/{workspace_id}/recurring-plans`
- `POST /workspaces/{workspace_id}/recurring-plans`
- `PATCH /workspaces/{workspace_id}/recurring-plans/{plan_id}` — includes an explicit effective date for future changes.
- `POST /workspaces/{workspace_id}/planned-occurrences/{occurrence_id}/complete` — creates/links the actual transaction atomically.
- `POST /workspaces/{workspace_id}/planned-occurrences/{occurrence_id}/skip`

A completed occurrence is not edited through the planner. Corrections target its actual transaction.

### Synchronization

- `POST /workspaces/{workspace_id}/sync/push` — submit a bounded batch of outbox operations.
- `GET /workspaces/{workspace_id}/sync/pull?cursor={opaque_cursor}` — fetch authorized changes after the supplied cursor.
- `POST /workspaces/{workspace_id}/sync/snapshot` — request an authorized snapshot when the cursor has expired or cannot be resumed.

The cursor is opaque to clients. The server must not assume clients can see a contiguous global sequence when private-wallet filtering applies. The cursor must encode or reference an authorization-safe feed position. A cursor is not an authorization credential; access is rechecked on every request.

Push responses report each operation as accepted, replayed, conflicted, or rejected with a stable machine-readable code. A batch must have documented atomicity semantics; the initial recommendation is per-operation atomicity with independent outcomes, while each individual transfer or ledger mutation remains fully atomic.

## 5. Financial mutation invariants

- Validate workspace membership, role, wallet visibility, currency, category compatibility, and wallet lifecycle on every mutation.
- Derive the actor from the authenticated principal.
- Use a database transaction for ledger writes, cached balance updates, audit records, and idempotency result persistence.
- Serialize balance-affecting changes per wallet using row locking or an equivalent concurrency mechanism.
- Reject stale entity versions rather than silently applying last-write-wins.
- Never physically delete posted financial history.
- A retry with the same idempotency key and same request fingerprint must not create another ledger entry.
- Do not acknowledge a mutation as committed until the durable transaction has committed.

## 6. Status and operational endpoints

- `GET /health/live` — process liveness only; no sensitive details.
- `GET /health/ready` — readiness including required database connectivity, without returning connection strings or infrastructure topology.

Operational diagnostics, metrics, and logs must not expose financial payloads, authentication tokens, or private wallet data. Administrative diagnostics are separate from user-facing API endpoints.

## 7. Authorization matrix requirements

The endpoint list is not a substitute for an authorization matrix. Before implementation, define capabilities for:
- reader, editor, and admin;
- owner and explicitly delegated private-wallet members;
- system superuser;
- background jobs and other system actors.

The server must apply the same access policy to ordinary reads, exports, reports, and synchronization. A workspace admin does not automatically gain access to private-wallet contents. Any exceptional privileged access requires a reason and an audit event.

## 8. Decisions required before production implementation

1. Identity provider and authentication/session lifecycle.
2. Exact reader/editor/admin capability matrix, including transaction void/reversal.
3. Private-wallet delegation permissions and lifecycle.
4. Transaction correction and reversal semantics.
5. Sync batch limits, cursor retention, snapshot format, and per-operation result schema.
6. API rate limits, request size limits, pagination limits, and abuse controls.
7. Server language/framework, packaging, deployment, secrets management, backups, and restore objectives.

These decisions must be recorded before production deployment. This contract is a design baseline, not a claim that a server or API currently exists.
