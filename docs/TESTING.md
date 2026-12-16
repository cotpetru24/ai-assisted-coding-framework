# Testing Standards

## Purpose
This document defines the testing standards and technical verification requirements that AI coding agents must follow when implementing and modifying software within this repository.

Its purpose is to ensure that automated and manual tests provide reliable evidence of application behaviour, business rule compliance, security, backward compatibility and regression protection.

These standards apply regardless of the AI coding agent used and must be followed in conjunction with AGENTS.md or CLAUDE.md, whichever is applicable, and the verification procedures defined in docs/WORKFLOW.md.

## Testing principles
- Tests must verify expected application behaviour and approved business requirements.
- Testing must be proportionate to the complexity, impact and risk of the changes.
- Prioritise critical business rules, business invariants, shared components and high-risk functionality.
- Test normal, boundary and failure scenarios where applicable.
- Tests must be repeatable and provide reliable results.
- Tests must contain meaningful assertions that verify expected outcomes.
- Prefer testing observable behaviour over internal implementation details.
- Select the appropriate testing approach according to the functionality and risks being addressed.
- Every test must have a clear verification purpose and provide meaningful evidence of expected behaviour.
- Do not create redundant or superficial tests solely to increase test counts, satisfy coverage targets or demonstrate that testing has been performed.

## Testing framework
- Use the approved testing frameworks and tools defined in the applicable technology-specific configuration.
- Follow established testing conventions within the repository.
- Reuse existing test infrastructure, fixtures and utilities where appropriate.
- Obtain explicit approval before introducing or replacing testing frameworks, libraries or significant testing infrastructure.

### Technology-specific configuration
Use the testing configuration applicable to the technologies used within the repository.

- The naming, location and tooling conventions in this section are defaults. Where the repository has an established convention, follow it.
- Identify the technologies and existing testing infrastructure before selecting testing tools.
- Apply multiple technology configurations where the application uses multiple technology stacks.
- Preserve existing approved testing frameworks and conventions.
- Do not replace existing testing frameworks solely to conform to the configurations below.
- Introduce only testing dependencies required for the approved task.
- Obtain approval before introducing new testing frameworks or dependencies.
- Select only the testing tools applicable to the application's architecture, functionality and verification requirements.
- Verify compatibility with the repository's language, framework and runtime versions before introducing testing tools.
- Adapt test file extensions to the programming language used within the repository.
- Where Playwright is used alongside another test runner, configure the other runner to exclude the end-to-end test location so that each test is executed only by its intended runner.

#### .NET / C#
- Automated testing framework: xUnit
- Mocking library: NSubstitute
- ASP.NET Core integration testing: Microsoft.AspNetCore.Mvc.Testing (WebApplicationFactory)
- Database integration testing: Testcontainers for .NET, where applicable and approved.
- WPF and WinForms UI testing: FlaUI.UIA3
- Blazor component testing: bUnit
- Web UI and end-to-end testing: Microsoft.Playwright

Test project organisation:
- Unit test project naming convention: `<ProjectName>.UnitTests`
- Integration test project naming convention: `<ProjectName>.IntegrationTests`
- UI test project naming convention: `<ProjectName>.UITests`
- Test project location: `tests/` within the repository root.

Code coverage:
- Code coverage tool: Coverlet
- Code coverage reporting tool: ReportGenerator

#### React / TypeScript / JavaScript
- Automated testing framework: Vitest
- Mocking framework: Vitest built-in mocking utilities
- Component testing: React Testing Library
- User interaction testing: Testing Library User Event
- DOM testing environment: jsdom
- API mocking: Mock Service Worker (MSW)
- Web UI and end-to-end testing: Playwright

Test file organisation:
- Unit and component test naming convention: `<FileName>.test.ts` or `<FileName>.test.tsx`
- Integration test naming convention: `<FeatureName>.integration.test.ts`
- End-to-end test naming convention: `<FeatureName>.spec.ts`
- Unit and component test location: alongside the corresponding source files.
- Integration test location: `tests/integration/`
- End-to-end test location: `tests/e2e/`

Code coverage:
- Code coverage tool: `@vitest/coverage-v8`
- Code coverage reporting tool: Vitest HTML coverage reporter

#### Angular / TypeScript
- Automated testing framework: Vitest
- Mocking framework: Vitest built-in mocking utilities
- Component and service testing: Angular TestBed
- HTTP integration and mocking: HttpTestingController
- Web UI and end-to-end testing: Playwright
- Existing Jasmine and Karma configurations may be retained where already established and approved.

Test file organisation:
- Unit and component test naming convention: `<FileName>.spec.ts`
- Integration test naming convention: `<FeatureName>.integration.spec.ts`
- End-to-end test naming convention: `<FeatureName>.e2e.spec.ts`
- Unit and component test location: alongside the corresponding source files.
- Integration test location: `tests/integration/`
- End-to-end test location: `tests/e2e/`

Code coverage:
- Code coverage tool: Angular CLI coverage integration using the configured test runner.
- Code coverage reporting: HTML coverage reporter.

#### Node.js / TypeScript / JavaScript
- Automated testing framework: Vitest
- Mocking framework: Vitest built-in mocking utilities
- HTTP API integration testing: Supertest, where compatible with the application framework.
- Database integration testing: Testcontainers for Node.js, where applicable and approved.
- External HTTP service mocking: Mock Service Worker (MSW)
- Existing framework-specific testing utilities may be used where applicable.

Test file organisation:
- Unit test naming convention: `<FileName>.test.ts` or `<FileName>.test.js`
- Integration test naming convention: `<FeatureName>.integration.test.ts`
- End-to-end test naming convention: `<FeatureName>.e2e.test.ts`
- Unit test location: `tests/unit/`
- Integration test location: `tests/integration/`
- End-to-end test location: `tests/e2e/`

Code coverage:
- Code coverage tool: `@vitest/coverage-v8`
- Code coverage reporting tool: Vitest HTML coverage reporter

### Shared code coverage configuration
The following coverage requirements apply regardless of the technology stack:

- Code coverage report format: HTML
- Code coverage report location: `artifacts/coverage/`
- Coverage targets and any mandatory threshold: defined in the Testing section of `docs/REPOSITORY_CONFIG.md`.
- Existing code coverage: Maintain or improve the established baseline.
- Do not create meaningless tests or exclude code from coverage calculations solely to achieve coverage targets.
- Exclude generated coverage reports and temporary test artefacts from source control unless explicitly required by the repository.
- Compare coverage results using consistent measurement configurations and exclusions.

For repositories containing multiple applications or technology stacks, generate separate coverage reports for each application within the configured coverage report directory.

Preserve existing approved coverage thresholds where configured.

### Missing test infrastructure
- If required test projects, directories or configurations do not exist, propose creating them using the applicable technology-specific configuration.
- Creating test projects, directories or testing configurations, or changing solution, build or CI/CD configuration, requires explicit approval: through the implementation plan for significant changes, otherwise by direct confirmation.
- Once approved, for .NET applications include new test projects in the existing solution.
- Once approved, for JavaScript and TypeScript applications configure the required test scripts and testing dependencies.
- Configure the required project references and approved testing dependencies.
- Verify that the new tests are discovered and executed successfully.

Do not create unused test projects, directories or testing configurations.

## Unit tests

### Test design
- Test individual units of functionality in isolation.
- Follow the Arrange-Act-Assert (AAA) pattern.
- Each test should verify a specific behaviour or expected outcome.
- Use parameterised tests when verifying the same behaviour with different input values.
- Prefer testing through public interfaces rather than private implementation details.
- Avoid introducing production code changes solely to expose private functionality for testing.

### Assertions
- Assert specific expected outcomes.
- Verify returned values, state changes, exceptions and relevant interactions with dependencies.
- Avoid assertions that do not meaningfully verify the expected behaviour.
- Avoid unnecessary or unrelated assertions within a test.

### Dependencies and mocking
- Isolate external dependencies using appropriate mocks, stubs or fakes.
- Do not access real databases, external APIs, network services or external infrastructure from unit tests.
- Mock dependencies only where necessary to isolate the functionality under test.
- Do not mock the functionality being tested.
- Verify dependency interactions only when those interactions form part of the expected behaviour.

### Test maintainability
- Keep test implementations simple, readable and maintainable.
- Avoid unnecessary abstractions and complex test infrastructure.
- Reuse test fixtures and helper methods where appropriate.
- Avoid duplicating production business logic within tests to calculate expected results.
- Keep test setup focused on the behaviour being verified.

## Test naming conventions
- Use clear and descriptive test names.
- Test names must identify the functionality being tested, the scenario and the expected outcome.
- Avoid ambiguous names that do not describe the behaviour being verified.
- Follow existing approved test naming conventions where established.

Where no existing approved test naming convention is established, use the following convention across all supported technologies:

`Functionality_Scenario_ExpectedResult`

Examples:
- GenerateDocument_ValidTemplate_ReturnsDocument
- GenerateDocument_InvalidTemplate_ThrowsException
- CalculateDiscount_PremiumCustomer_AppliesDiscount
- SubmitButton_RequestInProgress_IsDisabled
- GetOrder_UnauthenticatedUser_Returns401

Group related tests using descriptive test suites where supported.

## Test determinism and isolation

### Deterministic tests
- Tests must produce consistent results when executed under the same conditions.
- Avoid uncontrolled dependencies on system time, random values, environment-specific settings and external services.
- Use controlled clocks, fixed input values, seeded random number generators and deterministic test dependencies where applicable.
- Avoid hardcoded delays when testing asynchronous functionality.
- Use appropriate synchronisation mechanisms, condition-based waiting and bounded timeouts.
- Do not introduce automatic retries solely to conceal unreliable or intermittently failing tests.

### Test isolation
- Each test must be executable independently of other tests.
- Do not rely on a specific test execution order.
- Do not allow tests to modify shared mutable state that could affect other tests.
- Initialise the required test state before execution.
- Restore modified state and clean up temporary resources after execution, including when tests fail.
- Ensure parallel test execution does not introduce interference between tests.
- Where parallel execution is unsafe, explicitly configure and justify sequential execution.

### Unreliable tests
- Investigate intermittent or inconsistent test failures.
- Identify and report the underlying cause, or explicitly report it as unknown.
- Correct unreliable tests within the approved implementation scope.
- Do not disable, skip or exclude unreliable tests without explicit approval.
- Report unresolved test reliability issues in accordance with Phase 4 of `docs/WORKFLOW.md`.

## Integration tests

### Test design
- Verify interactions between application components and their dependencies.
- Use the applicable integration testing tools defined in the technology-specific configuration.
- Use actual application components and infrastructure where practical and approved.
- Avoid mocking the integration boundary being tested.
- Verify normal, boundary and failure scenarios relevant to the integration.

### Integration scenarios
Cover the following, where applicable:

- API endpoints, request handling and response contracts.
- Database queries, persistence and data retrieval.
- Database constraints and data integrity.
- Transactions, commit and rollback behaviour.
- Database migrations.
- Dependency injection and service configuration.
- Communication between application components and services.
- Authentication and authorisation.
- Error handling, timeouts and dependency failures.
- Message queues and background processing.
- Data serialisation and deserialisation.

### Test environment
- Use isolated, approved testing environments.
- Initialise required infrastructure and dependencies before executing tests.
- Verify that required dependencies are available and correctly configured.
- Use dedicated test databases or temporary database instances where applicable.
- Use the same database engine as the application where database-specific behaviour is being verified.
- Do not connect to production systems or databases.
- Do not modify shared development resources without explicit authorisation.
- Prevent unintended external side effects, including customer communications and changes to external systems.

### Database integration
- Initialise the required database schema and test data.
- Verify that database operations produce the expected persisted results.
- Ensure database changes made by tests do not affect other tests or environments.
- Use transaction rollback, isolated databases or controlled database reset procedures where appropriate.
- Clean up temporary databases and test resources following execution.

### Integration failures
- Distinguish application failures from test infrastructure, configuration and dependency failures.
- If required integration infrastructure is unavailable, report the affected tests as blocked.
- Do not replace actual integration tests with mocked unit tests solely to obtain successful verification results.
- Follow the verification failure and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## Regression tests

### Regression impact assessment
- Identify existing functionality that could be affected by the proposed changes.
- Assess direct and indirect dependencies of modified components.
- Identify affected business rules, workflows, public contracts and dependent systems.
- Determine the required regression testing scope according to the complexity, impact and risk of the changes.

### Baseline verification
- Execute relevant existing tests before modifying functionality where applicable and feasible.
- Establish the expected behaviour of affected functionality before implementation.
- Where relevant automated tests do not exist, consider creating tests that capture the existing approved behaviour before modifying it.
- Do not assume that existing behaviour is correct solely because it is currently implemented.
- Record existing failures and limitations to distinguish them from regressions introduced by the implementation.

### Defect regression testing
- Create a regression test when correcting a defect, where technically feasible.
- Where possible, verify that the regression test reproduces the reported defect before applying the fix.
- Verify that the regression test passes after the defect has been corrected.
- Cover related boundary conditions and failure scenarios where applicable.
- If an automated regression test cannot be created, explain the reason and propose an alternative verification approach.

### Regression verification
- Execute relevant existing and newly created tests following implementation.
- Verify that existing approved behaviour remains unchanged unless the approved requirements specify otherwise.
- Execute broader regression testing when changes affect shared components, critical business rules, public contracts or multiple dependent systems.
- Investigate unexpected changes in application behaviour.
- Do not modify existing test expectations solely to accommodate unintended changes in behaviour.
- Obtain explicit approval before accepting changes to existing behaviour that are outside the approved requirements.
- Follow the verification and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## User interface tests

Apply this section only to applications or components that provide a user interface.

### Test design
- Use the applicable UI testing tools defined in the technology-specific configuration.
- Test observable user interface behaviour rather than internal implementation details.
- Prioritise critical user workflows and functionality affected by the implementation.
- Use component tests and end-to-end tests according to the complexity, impact and risk of the changes.
- Use stable element identifiers, accessible roles or automation identifiers where appropriate.
- Avoid relying on screen coordinates or fragile element selectors.

### User interface verification
Verify the following, where applicable:

- Display and presentation of application data.
- User input and interaction.
- Input validation and validation messages.
- Navigation between pages, views and windows.
- Loading and processing states.
- Enabled and disabled control states.
- Error handling and error messages.
- Empty states and missing data.
- Prevention of duplicate submissions.
- Confirmation and cancellation behaviour.
- Authentication and authorisation-related UI behaviour.
- Keyboard navigation and accessibility.
- Responsive layouts and supported screen sizes.
- Behaviour following successful or unsuccessful operations.

### End-to-end testing
- Verify complete critical user workflows across the relevant application components.
- Use approved and isolated testing environments.
- Verify expected outcomes rather than successful completion of individual UI actions alone.
- Prevent unintended external side effects.

### Manual UI verification
- Perform manual UI verification where automated testing is impractical or insufficient.
- Verify changed functionality using the running application where feasible.
- Record the scenarios verified and their results.
- Where UI verification cannot be performed, report the reason and propose an alternative verification approach.

Follow the verification and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## Security tests
Apply security testing according to the application's functionality, architecture, exposure and identified security risks.

### Test design
- Identify security-sensitive functionality affected by the implementation.
- Verify security requirements defined in `SECURITY.md` and the approved task requirements.
- Test both authorised and unauthorised operations.
- Verify that security controls are enforced at the appropriate application boundaries.
- Do not rely solely on user interface restrictions to verify security controls.

### Security verification
Verify the following, where applicable:

- Authentication and session management.
- Authorisation and permission enforcement.
- Role-based access restrictions.
- Customer and tenant data isolation.
- Prevention of unauthorised data access and modification.
- Input validation and sanitisation.
- Protection against injection vulnerabilities.
- File upload and file access restrictions.
- Sensitive data handling and disclosure prevention.
- Error messages and diagnostic output.
- API access restrictions and rate limiting.
- Token expiration and invalid credential handling.
- Security-related configuration.

### Security test environments
- Use approved and isolated testing environments.
- Use synthetic test data and dedicated test credentials.
- Do not perform intrusive security testing against production systems or shared infrastructure without explicit authorisation.

### Security code review
- Review newly added, modified and affected code for known security vulnerability patterns.
- Assess direct and indirect dependencies where changes could introduce security risks.
- Check for applicable vulnerability patterns defined in the Secure development section of `SECURITY.md`.
- Expand the security review scope where the impact or risk of the changes requires broader analysis.

AI-assisted security code review does not replace automated vulnerability scanning where such scanning is required.

Automated vulnerability scanning is governed by the security policies and procedures defined in `SECURITY.md`.

### Security verification failures
- Investigate identified security vulnerabilities and failed security tests.
- Assess their severity, affected functionality and potential impact.
- Propose corrective actions for identified security issues.
- Do not bypass or weaken security controls to obtain successful test results.
- If a security issue requires changes outside the approved scope, STOP, report the issue, propose corrective actions and request approval before proceeding.
- Follow the vulnerability handling requirements defined in `SECURITY.md`.

Follow the verification and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## Test data

### Test data creation
- Use synthetic test data that represents realistic application scenarios.
- Include valid, invalid, boundary and incomplete data where applicable.
- Ensure test data reflects approved business rules and constraints.
- Use fixed or reproducible values where deterministic behaviour is required.
- Create only the data necessary to verify the intended behaviour.
- Avoid unnecessary dependencies on existing database records or environment-specific data.

### Test data organisation
- Store reusable test data within the corresponding test project or test directory.
- Use descriptive names for test data files and fixtures.
- Maintain a clear association between test data and the scenarios it supports.
- Reuse existing test data builders, factories and fixtures where appropriate.
- Avoid unnecessary duplication of test data.

### Test data protection
- Follow the data protection requirements defined in `SECURITY.md` and the applicable repository instructions.
- Do not use production data or identifiable customer information without explicit authorisation and appropriate safeguards.
- Use dedicated test credentials where authentication is required.

### Test data lifecycle
- Initialise the required test data before execution.
- Ensure that changes to test data do not affect other tests or environments.
- Clean up temporary test data and resources following execution.
- Verify that changes to shared test data do not invalidate existing test scenarios.
- Do not modify test data solely to conceal application defects or obtain successful test results.

## External services

Apply this section where the application interacts with external services or third-party systems.

### Test dependencies
- Use deterministic mocks, stubs or fakes when testing functionality that depends on external services, except when verifying actual external service integration through authorised live integration tests.
- Simulate realistic service responses based on documented API contracts.
- Do not require live external service connectivity for unit tests.
- Keep simulated responses consistent with the supported external service contracts.

### External service verification
Verify the following, where applicable:

- Successful requests and expected responses.
- Invalid or unexpected responses.
- Service unavailability.
- Network failures and connection errors.
- Request timeouts.
- Authentication and authorisation failures.
- Rate limits and usage restrictions.
- Retry and cancellation behaviour.
- Partial or incomplete responses.
- Recovery following service failures.

### Live integration testing
- Use live external services only where necessary to verify actual integration behaviour.
- Obtain explicit authorisation before executing live integration tests.
- Use approved sandbox or test environments and dedicated test credentials.
- Assess potential financial costs and external side effects before execution.
- Prevent unintended transactions, customer communications and modifications to external systems.
- Do not use production services as a substitute for unavailable test environments.

### External service failures
- Distinguish application defects from external service, connectivity and configuration failures.
- If a required external service is unavailable, report the affected integration tests as blocked.
- Do not modify application behaviour or test expectations solely to accommodate unexpected external service failures.

Follow the verification and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## Existing test failures

### Baseline assessment
- Establish the existing test baseline in accordance with the regression testing requirements.
- Identify and record test failures present before implementation.
- Investigate their causes where reasonably feasible.
- Determine whether existing failures affect the functionality being modified.
- If the cause cannot be established, report it as unknown.

### Failure handling
- Distinguish pre-existing test failures from failures introduced by the current implementation.
- Address failures introduced by the implementation within the approved scope.
- Do not modify unrelated functionality to resolve pre-existing test failures without explicit approval.
- Do not assume that a test failure is pre-existing without supporting evidence.
- If an existing failure prevents reliable implementation or verification, STOP, report the issue, propose corrective actions and request further instructions or approval.

### Acceptance of existing failures
- Do not treat pre-existing failures as automatically acceptable.
- Assess their impact on the current implementation and verification results.
- Obtain explicit approval for any permitted exception in accordance with the Definition of Done in `docs/WORKFLOW.md`.

Follow the verification and reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.

## Test maintenance

### Existing test modifications
- Maintain existing tests when approved requirements, application behaviour or public contracts change.
- Assess the impact of test modifications on existing verification and regression coverage.
- Preserve existing test scenarios that remain relevant.
- Justify changes to existing assertions, expected results and test data against approved requirements.
- Obtain explicit approval before changing expected behaviour that is not covered by the approved requirements.

### Test refactoring
- Improve test readability, reliability and maintainability where required.
- Preserve the behaviour and verification intent of existing tests during refactoring.
- Remove unnecessary duplication without reducing meaningful test coverage.
- Verify that refactored tests continue to detect the defects and scenarios they were originally designed to cover.

### Test removal and replacement
- Identify obsolete, redundant or invalid tests.
- Explain why each affected test is no longer appropriate.
- Assess the impact of removing or replacing tests on regression coverage.
- Obtain explicit approval before removing, disabling or permanently excluding existing tests.
- Provide equivalent or improved verification coverage when replacing tests that remain relevant.

### Test maintenance verification
- Execute affected tests following test maintenance.
- Verify that modified tests remain consistent with approved requirements.
- Verify that test maintenance has not introduced unintended reductions in verification coverage.
- Include significant test modifications, their justification and approval status in the implementation report defined in Phase 5 of `docs/WORKFLOW.md`.

## Test execution and verification

### Execution requirements
- Identify the applicable build and test commands from `README.md`, project configuration and existing test infrastructure.
- Verify that the required testing dependencies, configurations and environments are available.
- Execute tests using the approved testing frameworks and configurations.
- Ensure that all relevant test projects and test suites are included in the verification scope.
- Execute broader test suites where required by the regression impact assessment.
- Use non-interactive execution modes for automated verification.
- Apply appropriate test execution timeouts to prevent indefinite execution.

### Test discovery and execution results
- Verify that the expected tests have been discovered and executed.
- A successful command exit code alone does not constitute successful test verification.
- A test run that discovers or executes zero tests must not be considered successful automated test verification.
- Verify that test filters, categories and execution settings have not unintentionally excluded relevant tests.
- Distinguish successful test execution from successful test compilation.
- Investigate unexpected differences in test counts or execution results.

### Code coverage verification
- Collect code coverage using the applicable technology-specific configuration.
- Generate coverage reports in the configured format and location.
- Assess coverage against the configured targets and existing coverage baseline.
- Identify insufficient coverage of newly added, modified and affected functionality.
- Verify that coverage exclusions are appropriate and justified.
- Report coverage limitations and unmet targets.

### Execution failures
- Distinguish application defects from test execution, infrastructure, dependency and configuration failures.
- Investigate test discovery and execution failures before attempting corrective changes.
- If required verification cannot be completed, report the affected checks as blocked.
- Do not bypass verification requirements by using alternative execution configurations without appropriate approval.

Follow the verification, evidence recording and failure reporting procedures defined in Phase 4 of `docs/WORKFLOW.md`.
