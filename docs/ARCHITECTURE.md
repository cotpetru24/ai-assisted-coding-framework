# Architecture

Describes the current system, not planned work. Update it in the same change as any architectural change. Architectural decisions are recorded as ADRs in `docs/decisions/` using `docs/templates/ADR.md`.

For a new repository with no code yet, record only what has been decided and state `None yet` elsewhere.

## Overview
TODO(setup): The type of system, its main parts and how they work together, in a few sentences.

<!-- EXAMPLE ONLY, not a project rule or fact.
A web shop with a browser front end, one API and one database. The front end calls the API, and only the API accesses the database.
-->

## Technology
TODO(setup): Languages, frameworks, runtimes and significant libraries, with versions, and any platform restrictions.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Front end: React 19, TypeScript.
- API: ASP.NET Core on .NET 10.
- Database: PostgreSQL 17.
-->

## Structure
TODO(setup): Main directories and projects and what each contains.

<!-- EXAMPLE ONLY, not a project rule or fact.
- `src/Shop.Api/`: HTTP endpoints and business logic.
- `src/shop-web/`: React front end.
- `tests/`: automated tests.
-->

## Components
TODO(setup): Each main component and its responsibility.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Order service: creates, cancels and tracks orders. Enforces the order rules in `docs/DOMAIN.md`.
-->

## External integrations
TODO(setup): External services, APIs, databases and devices, and what data is exchanged with each.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Payment provider: receives the order total and a payment token. Returns the payment status. Card numbers never reach our system.
-->

## Shared components and public contracts
TODO(setup): Components used by several consumers, and public APIs, schemas or file formats that others depend on.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Orders API (`/api/v1/orders`): used by the web front end and the warehouse system. Breaking changes need a new version.
-->

## Boundaries
Architectural constraints. Do not remove or weaken them without explicit authorisation.

TODO(setup): Rules such as which components may depend on which and where particular logic belongs.

<!-- EXAMPLE ONLY, not a project rule or fact.
- The front end never accesses the database directly.
- Business rules are enforced in the API, not only in the front end.
-->

## Known constraints
TODO(setup): Known technical limitations and technical debt that affect future changes.

<!-- EXAMPLE ONLY, not a project rule or fact.
- Stock levels are updated every 15 minutes, so the displayed stock can be out of date.
-->
