# Juni Finance

Juni Finance is a shared, multi-device financial accounting application with Android and web clients.

## Project status

The repository is being initialized. The first implementation milestone is the domain and data-model specification; application code and database migrations will follow only after the model is reviewed.

## Architecture direction

- A shared financial workspace with individual user accounts and attributable operations.
- Workspace roles: reader, editor, and admin; a separate system-level superuser privilege for diagnostics and privileged administration.
- Shared and private wallets with server-enforced access control.
- Multi-currency support, initially seeded with RUB. Additional currencies can be configured by name, code, symbol, and minor-unit precision.
- Offline-first clients backed by durable local storage and an idempotent synchronization protocol.
- PostgreSQL as the central source of truth; clients retain local working state and pending changes.
- Financial operations are the only normal mechanism for changing wallet balances.
- Recurring plans and planned occurrences are separate from completed financial transactions.
- Audit history preserves the actor and history of important financial and access changes.

## Initial balance and wallet lifecycle

A wallet is created with an opening balance represented in the financial ledger. The current balance is maintained from posted operations and is not directly editable.

The opening balance may be corrected only while the wallet has no subsequent financial activity. A wallet with activity cannot be physically deleted.

Wallet deletion is a reversible 24-hour pending state. During that period the wallet is blocked from new operations and can be restored. After the period, finalization is allowed only if no operation was recorded during the deletion window. Financial history is retained.

## Planned documentation

- `docs/FINANCE-DATA-MODEL.md` — logical and physical data model, constraints, and lifecycle rules.
- `docs/SYNC-PROTOCOL.md` — offline-first synchronization and conflict handling.
- `docs/ACCESS-CONTROL.md` — roles, wallet visibility, and superuser boundaries.

## Development workflow

All implementation work after this bootstrap commit is performed on feature branches and proposed through pull requests to `main`. Do not merge pull requests without explicit maintainer approval.
