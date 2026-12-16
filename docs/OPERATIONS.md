# Operations

Use `Not applicable` with a short reason for sections that do not apply.

## Environments
TODO(setup): Each environment (for example local, test, production), its purpose and how to identify it.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Local: developer machines, synthetic data. `APP_ENV` is `local`.
- Test: shared, synthetic data. `APP_ENV` is `test`.
- Production: live customers. `APP_ENV` is `production`.
-->

## Configuration
TODO(setup): Each setting, its purpose, where it is set and whether it is required. Name secrets, never include their values.

<!-- EXAMPLE ONLY, not a project rule or fact.
- `PAYMENT_API_KEY` (secret, required): payment provider key. Set as an environment variable locally and in the secret manager elsewhere.
- `ORDER_PAGE_SIZE` (optional, default 50): orders shown per page. Set in `appsettings.json`.
-->

## Runtime data
TODO(setup): Files and data stores the application writes, where they are, what they contain and how long they are kept. State which must not be committed.

<!-- EXAMPLE ONLY, not a project rule or fact.
- `invoices/`: generated PDF invoices containing customer names and addresses. Kept for 7 years. Must not be committed.
-->

## Deployment and release
TODO(setup): How the application is packaged, versioned, released and deployed. If there is no release process, state that and set the release execution policy in `docs/REPOSITORY_CONFIG.md` to `Not applicable`.

<!-- EXAMPLE ONLY, not a project rule or fact.
Merging to `main` deploys to test automatically. Production releases are tagged `vX.Y.Z` and started manually by the repository owner.
-->

## Database and migrations
TODO(setup): Databases used and how schema changes are created, reviewed and applied.

<!-- EXAMPLE ONLY, not a project rule or fact.
PostgreSQL. Schema changes are EF Core migrations, reviewed in the pull request and applied before the new version starts.
-->

## Monitoring
TODO(setup): Logs, metrics, health checks and alerts, and any sensitive content they can contain.

<!-- EXAMPLE ONLY, not a project rule or fact.
Application logs are kept for 30 days. `/health` is checked every minute. Logs can contain order numbers but must not contain customer details.
-->

## Failure behaviour and recovery
TODO(setup): Known failure modes, what happens and how to recover, including backups.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Payment provider unavailable: checkout shows an error and the basket is kept. No action is needed once the provider recovers.
- Database lost: restore the latest nightly backup. Up to 24 hours of data can be lost.
-->

## Rollback
TODO(setup): How to return to the previous version, including any data compatibility limits.

<!-- EXAMPLE ONLY, not a project rule or fact.
Redeploy the previous tag. Migrations must work with the previous version, so columns are removed one release after they stop being used.
-->

## Cost
TODO(setup): Services that incur charges or have usage limits.

<!-- EXAMPLE ONLY, not a project rule or fact.
The payment provider charges per transaction. Its test mode is free.
-->
