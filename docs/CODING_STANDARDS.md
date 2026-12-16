# Coding Standards

## Purpose
This document defines the coding standards and engineering practices that AI coding agents must follow when implementing and modifying software within this repository.

Its purpose is to ensure that application code remains readable, maintainable, reliable, consistent and compatible with the established architecture.

These standards apply regardless of the AI coding agent or technology stack used and must be followed in conjunction with `AGENTS.md` or `CLAUDE.md`, whichever is applicable, and the relevant supporting engineering documentation.

## General coding principles
- Prefer simple, readable and maintainable solutions.
- Follow established repository conventions, project structure and architectural patterns.
- Where existing code deviates from this document, follow the convention of the surrounding code in the area you modify. Do not reformat or restructure existing code to conform to this document unless it is within the approved scope. Report significant deviations separately.
- Use descriptive names that communicate purpose and behaviour.
- Keep classes, components, functions and methods focused on cohesive responsibilities.
- Avoid unnecessary abstractions, complexity, duplication and speculative functionality (KISS, YAGNI). Prefer extending an existing pattern to introducing a new one.
- Prefer explicit behaviour over implicit side effects.
- Avoid magic numbers and unexplained hardcoded values.
- Use comments to explain non-obvious decisions rather than obvious implementation details.
- Follow existing formatting, linting and static analysis configurations.
- Do not suppress compiler warnings or analyser findings without a justification recorded at the suppression and reported in the implementation report. Do not disable or downgrade analyser rules, or change analyser configuration, without explicit approval.

## Technology-specific conventions
Apply only the conventions relevant to the technologies used within the repository. Preserve existing approved conventions where established.

### .NET / C#
- Use PascalCase for types and public members.
- Use camelCase for local variables and parameters.
- Follow the repository's private-field naming convention.
- Use explicit types for public contracts and respect nullable reference types.
- Prefer strongly typed models over dynamic objects.
- Use LINQ where it improves readability without introducing unnecessary performance overhead.
- Follow existing `.editorconfig` and analyser configurations.

#### ASP.NET Core Web API
- Keep endpoints and controllers thin: validate input, delegate to application services and map the result.
- Do not expose persistence entities in API contracts. Use dedicated request and response models.
- Return consistent, safe error responses following the established API conventions.
- Accept and propagate `CancellationToken` in asynchronous endpoints.

#### Blazor
- Keep components focused on presentation and interaction. Place application logic in injected services.
- Treat component and session state as per-user. Do not store user-specific data in static fields or singleton services.
- Respect the application's render mode and the service lifetime implications of that mode.
- Do not block on asynchronous calls in components. Use the component lifecycle methods and ignore or cancel results after disposal.
- Dispose subscriptions and event handlers.

#### WPF and WinForms
- Keep the UI thread responsive: perform I/O and long-running work asynchronously and marshal updates back to the UI thread.
- Keep business logic out of code-behind and event handlers. Follow the established presentation pattern.
- Dispose UI-owned resources and unsubscribe event handlers.

### React / TypeScript / JavaScript
- Use PascalCase for components and camelCase for functions and variables.
- Prefer TypeScript for new applications unless otherwise approved.
- Avoid unnecessary use of `any`.
- Prefer functional components and hooks for new React components.
- Follow React's rules of hooks.
- Avoid unnecessary state, effects and component re-rendering.
- Separate presentation, application logic and API communication where appropriate.
- Follow existing ESLint and Prettier configurations.

### Angular / TypeScript
- Follow established Angular naming and file organisation conventions.
- Use strongly typed models, services and component contracts.
- Keep components focused on presentation and user interaction.
- Place reusable application logic in appropriate services.
- Manage observable subscriptions and component lifecycles correctly.
- Avoid unnecessary manual subscriptions and change detection operations.
- Preserve established Angular architectural patterns and linting configurations.

### Node.js / TypeScript / JavaScript
- Prefer TypeScript for new applications unless otherwise approved.
- Use camelCase for functions and variables and PascalCase for types and classes.
- Separate request handling, business logic and data access.
- Avoid blocking the event loop with synchronous or computationally intensive operations.
- Follow established module, configuration and error-handling conventions.
- Follow existing linting and formatting configurations.

## Architecture and design
- Follow the architectural constraints defined in `docs/ARCHITECTURE.md` and applicable architectural decision records.
- Maintain separation of concerns and established component boundaries.
- Introduce abstractions and design patterns only where they address an established need.
- Use dependency injection at composition boundaries where applicable.
- Select dependency lifetimes deliberately and avoid inappropriate lifetime dependencies.
- Avoid service location, circular dependencies and unnecessary global mutable state.
- Reuse existing functionality before introducing alternative implementations.

## Asynchronous programming and resource management
- Use asynchronous APIs for I/O-bound operations where supported.
- Avoid blocking asynchronous operations.
- Propagate cancellation and configure appropriate timeouts at application boundaries.
- In C#, use `async void` only for event handlers that require it.
- Handle rejected promises and asynchronous exceptions appropriately.
- Dispose owned resources and release connections, subscriptions and event handlers correctly.
- Protect shared mutable state against concurrency issues.

## Error handling and logging
- Handle exceptions where recovery, translation or meaningful contextual information is possible.
- Do not silently swallow exceptions or conceal failures.
- Preserve exception details and diagnostic context.
- Return appropriate and safe error messages to callers and users.
- Use the repository's established logging approach with appropriate severity levels. Where structured logging is established, use it with correlation information.
- Avoid unnecessary or duplicated logging.
- Follow `SECURITY.md` when handling sensitive information and diagnostic output.

## Data access
- Bound queries, transactions and result sets where applicable.
- Avoid unnecessary database round trips, N+1 queries and excessive data retrieval.
- Preserve data integrity and consistency across failures, retries and concurrent operations.
- Use transactions where atomicity is required.
- Ensure retried operations do not introduce unintended duplicate changes.
- Follow `SECURITY.md` for secure data access, including query construction, and `docs/OPERATIONS.md` for database migration delivery.

## API contracts and compatibility
- Treat public APIs, database schemas, serialised formats and shared interfaces as contracts.
- Identify affected downstream consumers and independently deployed application versions.
- Preserve approved behaviour and backward compatibility unless an approved transition explicitly permits breaking changes.
- Follow established API versioning, validation and response conventions.
- Do not introduce undocumented breaking changes.

## Dependency management
- Prefer existing approved dependencies and standard library functionality where suitable.
- Avoid unnecessary or overlapping dependencies.
- Verify compatibility with the repository's language, framework and runtime versions.
- Follow existing package versioning and dependency management conventions.
- Follow `AGENTS.md` and `SECURITY.md` for dependency approval and supply-chain security.

## Refactoring and technical debt
- Keep refactoring within the approved implementation scope.
- Preserve existing approved behaviour unless explicitly authorised otherwise.
- Protect refactored functionality with relevant verification defined in `docs/TESTING.md`.
- Avoid unrelated formatting changes, renaming and restructuring.
- Report unrelated technical debt separately rather than extending the implementation scope.