# Repository Configuration

Repository-specific values used by `AGENTS.md`, `docs/WORKFLOW.md`, `docs/TESTING.md` and `SECURITY.md`. Other repository-specific files are listed in `CONTRIBUTING.md`.

`Not applicable` means no action is needed. `Not configured` means a required value is missing: stop any activity that depends on it and request it. `TODO(setup)`, used in the other repository-specific files, has the same meaning as `Not configured`, including after setup is completed. Missing configuration does not remove the obligations defined in the framework documents.

Values other than `Not configured` are framework defaults until they are confirmed during setup.

## Setup
- Setup status: Not completed
- Framework version: 1.0.0

Allowed values for the setup status: `Not completed`, `Completed`. Set it to `Completed` only after a human has reviewed and confirmed the repository-specific files. See the Repository setup section of `AGENTS.md`.

The framework version identifies the version of the framework documents in this repository. Do not change it during setup.

## Source control and release
- Default development base branch: Not configured
- Default pull request target: Not configured
- Production release branch: Not configured
- Issue tracker: Not configured
- Task identifier scheme (when no issue tracker is used): Sequential three-digit number per task (001, 002, ...), shared by all task types and used in the task documentation folder names defined in `docs/WORKFLOW.md`.
- Branch naming convention: `feature/<description>`, `bugfix/<description>` or `chore/<description>` (refactoring, upgrades, infrastructure, documentation and other changes)
- Commit naming convention: Clear and descriptive commit message. Include the issue tracker task identifier where applicable.
- Pull request naming convention: Clear and descriptive task title. Include the issue tracker task identifier where applicable.
- Merge strategy: Merge commit
- Merge execution policy: Human only (allowed values: `Human only`, `AI-assisted`)
- Release execution policy: Human only (allowed values: `Human only`, `AI-assisted`, `Not applicable` when the repository has no release process)
- Changelog: Maintained in CHANGELOG.md
- Date format: ISO 8601 (YYYY-MM-DD) in all documents and records.

## Approval authorities
- Repository owner: Not configured

| Decision | Approvers |
|---|---|
| Requirements and acceptance criteria | Repository owner |
| Changes to business rules (`docs/DOMAIN.md`) | Repository owner |
| Implementation plans and plan deviations | Repository owner |
| Publication (commit, push, pull request) | Repository owner |
| Merge | Repository owner |
| Release and deployment | Repository owner |
| Definition of Done exceptions | Repository owner |
| Security approvals and exceptions, including live calls to external services and use of real secret values | Repository owner |

## Testing
- Target line coverage: 80%
- Target branch coverage: 70%
- Mandatory code coverage threshold: Not applicable (the targets above are not enforced as a gate)

## Repository conventions
Project-specific rules for agents and contributors that do not belong in another document. They must not weaken the framework documents. Use `Not applicable` if there are none.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Run `npm run generate` after changing the API schema, and commit the generated files.
- Do not edit files in `src/generated/` by hand.
-->

- Not configured

## Security
<!-- EXAMPLE ONLY, not a project rule or fact.
- Approved environments: Local developer machines and the shared test environment
- Environment verification method (non-secret): Check that `APP_ENV` is `local` or `test`
- Approved secret management mechanisms: Environment variables locally, cloud secret manager elsewhere
- Secret-bearing files and locations (names only, never values): `.env`, `PAYMENT_API_KEY` environment variable
- Data classification and sensitive data: Customer names, addresses and order history are personal data. Do not read, print or commit them
- Regulatory and contractual requirements: UK GDPR
- Approved external services, AI providers and tools: Payment provider test mode, Claude Code, OpenAI Codex
- Approved package sources: nuget.org, npmjs.com
- Local security checks (commands): `npm audit`, `dotnet list package --vulnerable --include-transitive`
- CI/CD security scans: Secret scanning and dependency scanning on every pull request
- Release-specific security checks: Not applicable (covered by the CI/CD scans)
- Vulnerability reporting and incident contact: Repository owner, by private message
-->

- Approved environments: Not configured
- Environment verification method (non-secret): Not configured
- Approved secret management mechanisms: Not configured
- Secret-bearing files and locations (names only, never values): Not configured
- Data classification and sensitive data: Not configured
- Regulatory and contractual requirements: Not configured
- Approved external services, AI providers and tools: Not configured
- Approved package sources: Not configured
- Local security checks (commands): Not configured
- CI/CD security scans: Not configured
- Release-specific security checks: Not configured
- Vulnerability reporting and incident contact: Not configured
