
# Development Workflow

## Purpose
This document defines the development workflow that AI coding agents must follow throughout the software development lifecycle, from task preparation and planning to implementation, verification, review, merge and release.

It establishes development procedures, human approval gates, verification requirements, completion criteria and task documentation requirements.

The workflow applies regardless of the AI coding agent used and must be followed in conjunction with AGENTS.md or CLAUDE.md, whichever is applicable, and the relevant supporting engineering documentation.

Repository-specific values (branches, naming conventions, merge and release policies, approvers) are defined in `docs/REPOSITORY_CONFIG.md`. Approvals must come from the approvers listed there for the relevant decision.

## Task classification
Classify changes according to their complexity, impact and risk.

### Small changes
Examples include:
- Minor bug fixes.
- Localised validation changes.
- Small UI corrections.
- Documentation corrections.
- Low-risk internal refactoring.

No `REQUIREMENTS.md` or implementation plan is required for small changes. Before implementing, present a brief approach (what will change, where, and how it will be verified) and obtain confirmation from the plan approvers defined in `docs/REPOSITORY_CONFIG.md`. The task request and the confirmed approach serve as the approved requirements. Record the verification evidence in the pull request.

### Significant changes
Examples include:
- New features.
- Architectural changes.
- Changes to shared components affecting multiple consumers.
- Changes to public APIs or contracts.
- Database schema changes or data migrations.
- Changes to critical business rules or workflows.
- Authentication or authorisation changes.
- Introduction of significant dependencies or external services.
- Changes affecting customer data protection.
- Changes with substantial regression, compatibility or operational risks.

Significant changes require approved requirements in `REQUIREMENTS.md`, an implementation plan and explicit approval before implementation.

### Classification rules
- Assess complexity, impact and risk rather than the number of files affected.
- Reassess the classification if the scope or risk changes during implementation.
- If classification is uncertain, request clarification before proceeding.

## Phase 1 - Preparation

### Task preparation
- Review the task, requirements and acceptance criteria.
- For significant changes, confirm that the task scope and requirements have been approved by the requirements approvers defined in `docs/REPOSITORY_CONFIG.md` before implementation.
- Identify any missing information required for planning.

### Branching strategy
- Use the default development base branch defined in docs/REPOSITORY_CONFIG.md.
- Fetch the latest changes from the remote repository.
- Update the local base branch using a fast-forward-only pull.
- If the base branch cannot be safely updated, stop and report the issue.
- Do not implement task changes directly on the approved base branch.
- Create a separate local branch for each development task from the updated base branch.
- Do not combine unrelated tasks in the same branch.
- Reuse an existing task branch only when continuing work on the same task.
- Use an isolated Git worktree where necessary and authorised.

### Branch naming
- Follow the branch naming convention defined in docs/REPOSITORY_CONFIG.md.
- Include the issue tracker task identifier in the branch name where applicable.
- Use a short, descriptive name identifying the purpose of the task.
- Preserve compatibility with existing issue tracker automation.
- Include the task identifier in the pull request title where applicable.

## Phase 2 - Analysis and planning

### Implementation plan
For significant changes, prepare an implementation plan using `docs/templates/IMPLEMENTATION_PLAN.md`.

Assess each planning consideration against the requirements, existing implementation and proposed changes.
Mark non-applicable considerations as N/A and briefly explain why.
If applicability cannot be determined, request clarification.

The plan must address the following, where applicable:

- Objective and requirements.
- Acceptance criteria.
- Existing implementation.
- Proposed implementation approach.
- Scope and exclusions.
- Affected projects and components.
- Architectural implications.
- Dependencies.
- Business rules and invariants. <!-- conditions that must always be maintained e.g. an order must belong to a real/valid customer-->
- Testing strategy.
- Security and regression risks.
- Backward compatibility.
- Database and migration impact.
- Operational and deployment impact, including availability, performance, resource usage, monitoring and maintenance.
- Rollback considerations.
- Assumptions, unresolved questions and decisions requiring approval.

### Task documentation location
Maintain implementation plans in the repository.

Task identifiers (`<feature-id>`, `<bug-id>`, `<task-id>`) are issued by the issue tracker, or follow the task identifier scheme in `docs/REPOSITORY_CONFIG.md` when no tracker is used.

For feature documentation, use:

`docs/features/<feature-id>-<description>/PLAN.md`

For bug documentation, use:

`docs/bugs/<bug-id>-<description>/PLAN.md`

For other work, such as refactoring, upgrades and infrastructure changes, use:

`docs/changes/<task-id>-<description>/PLAN.md`

Do not maintain duplicate implementation plans across multiple systems.

For significant changes, maintain task requirements and acceptance criteria in `REQUIREMENTS.md` within the corresponding task directory, using `docs/templates/REQUIREMENTS.md`.

Reference the approved requirements from `PLAN.md` rather than duplicating them.

### Plan approval
- Present the proposed plan for review.
- Investigate material uncertainties and request clarification where they cannot be resolved using existing code or approved documentation.
<!-- Material uncertainties are important unknowns that could affect implementation, architecture, business behaviour, security or data integrity. -->
- Present all assumptions for explicit confirmation or correction before requesting plan approval.
- If requirements, decisions or assumptions change after a plan has been presented, revise the plan, increment the plan version and present it again. Approval applies only to the plan version it names.
- Approval must be an explicit statement by a listed approver that approves the plan by version, given after the plan was presented. An answer to a clarifying question, approval of a single decision within the plan, or silence is not plan approval. Record the approver's words verbatim in `PLAN.md` with where they were given. Do not record an approval or authorisation that was not given.
- Changes to rules in `docs/DOMAIN.md`, live calls to external services and use of real secret values are separate decisions. List each that the plan needs in the Authorisations table as Requested, and do not perform them until each is authorised by the applicable approver defined in `docs/REPOSITORY_CONFIG.md`.
- Obtain further approval before implementing material deviations from the approved plan. <!-- Material deviations are significant departures from the approved plan that affect scope, architecture, behaviour, dependencies, security or risk. -->
- Update the implementation plan following approved deviations and record the subsequent approval details in `PLAN.md`.
- Mark an authorisation as Requested only when the plan needs it. Request approval with one question that names the plan version and every requested authorisation, for example "Approve plan v1, including adding package X and live calls to service Y?". Approval covers only the authorisations named in the question. If the reply is ambiguous or approves only part, ask again. Do not infer scope.
- Obtain explicit approval from the plan approvers defined in docs/REPOSITORY_CONFIG.md before implementing significant changes.
- Record the approval status, approver, approval date, approved plan version and any approval conditions in `PLAN.md`.

If required approval cannot be obtained, save the plan in the approved location, report its status and stop.

## Phase 3 - Implementation
- Implement the approved requirements.
- Before modifying existing functionality, establish the test baseline as defined in the Regression tests section of `docs/TESTING.md`.
- For tasks requiring an implementation plan, follow the approved plan.
- For significant changes, maintain implementation progress in `PLAN.md`, identifying completed and outstanding implementation steps.

### Discovered issues and blockers
- Report unrelated defects, security concerns and technical debt separately.
- Report blockers and unresolved decisions.
- If a material deviation from the approved plan is required, follow the approval procedure defined in Phase 2.

## Phase 4 - Verification

### Verification process
- Follow the verification procedures defined in `docs/TESTING.md`.
- Restore dependencies where required.
- Build the affected solutions.
- Execute relevant automated tests and applicable quality and security checks.
- Verify acceptance criteria and assess backward compatibility.
- Run affected applications where applicable and feasible, and demonstrate changed functionality.
- Review the complete Git diff.

### Verification evidence
Record the following:
- Verification commands executed.
- Verification environment.
- Build results.
- Test baseline results and pre-existing failures.
- Number of automated tests discovered, executed, passed, failed and skipped.
- Code coverage results against the configured targets and baseline.
- Acceptance criteria verification results.
- Manual and runtime verification results.
- Failed, skipped or blocked verification checks, including the reason for each failure, skip or blocker.
- Known limitations and unresolved risks.

For significant changes, record verification results in `PLAN.md`.

### Verification failures
- Investigate and address verification failures within the approved scope.
- Repeat affected verification checks after corrective changes.
- Report unresolved verification failures and blockers, including their identified causes, attempted corrective actions and potential impact.
- If the cause cannot be determined, explicitly report it as unknown.
- Do not proceed to Phase 5 until verification is complete or outstanding verification issues are documented for human review.

## Phase 5 - Implementation review

### Implementation report
Present a structured implementation report covering:
- Summary of implemented functionality.
- Files and components added, modified or removed.
- Significant technical decisions and their justification.
- Changes to existing tests, with their justification and approval status.
- Implementation status against the approved requirements and plan.
- Deviations from the approved plan, including the reasons for each deviation, their impact and approval status.
- Verification results and evidence recorded during Phase 4.
- Known limitations and unresolved risks.
- Outstanding work and decisions requiring approval.
- Readiness assessment against the applicable Definition of Done criteria.

### Human review
- Present the implementation report for human review.
- Address requested corrections within the approved scope.
- Repeat applicable verification checks following corrective changes.
- Present the updated implementation report for further review.
- For significant changes, record the review outcome and outstanding actions in `PLAN.md`.

### Publication approval
- Obtain explicit authorisation before proceeding to Phase 6.
- Approval of the implementation does not automatically authorise committing, pushing or creating a pull request.
- Confirm that the implementation has been accepted through human review.
- Verify that the applicable implementation review criteria defined in the Definition of Done have been satisfied before proceeding to Phase 6.

If required authorisation cannot be obtained, report the current status and stop.

## Phase 6 - Pull request

Proceed only after receiving the required authorisation defined in Phase 5.

### Commit
- Verify that the changes being committed match the reviewed and approved implementation.
- Include only changes associated with the approved task.
- Use a clear and descriptive commit message.
- Include the issue tracker task identifier in the commit message where applicable.
- Follow the commit naming convention defined in docs/REPOSITORY_CONFIG.md.

### Push
- Verify that the current branch is the correct task branch.
- Push the approved task branch to the remote repository.

### Pull request creation
- Create a pull request from the task branch to the default pull request target defined in docs/REPOSITORY_CONFIG.md.
- Follow the pull request naming convention defined in docs/REPOSITORY_CONFIG.md.
- Include the issue tracker task identifier in the pull request title where applicable.
- Complete `.github/PULL_REQUEST_TEMPLATE.md` using the implementation report and verification evidence from Phases 4 and 5.
- Ensure that the pull request description accurately reflects the implemented changes.
- Report the pull request URL, source branch, target branch and creation status.

For significant changes, include the pull request reference in the publication summary. Record it in `PLAN.md` during the next authorised documentation update, if applicable.

If any publication activity fails or is blocked, STOP, report the reason and current publication status, propose a solution where possible and request further instructions or approval before proceeding.

Do not retry failed publication activities or attempt alternative publication procedures without explicit authorisation.

## Phase 7 - Review and merge

### Pull request review
- Verify that all required CI checks have completed successfully.
- Verify that the required independent reviews have been completed.
- Review outstanding comments and requested corrections.
- Address review findings within the approved scope.
- Repeat applicable verification checks following corrective changes.
- Present subsequent changes and verification results for human review.
- Verify that all blocking review comments have been resolved.
- Verify that the applicable Definition of Done and repository protection requirements have been satisfied.
- AI agents must not approve their own pull requests or bypass repository protection rules.
- Obtain explicit authorisation covering any additional commits or pushes following review corrections, in accordance with Phases 5 and 6.

### Merge conflict handling
If merge conflicts are detected:
- Identify the affected files and conflicting changes.
- Explain the nature and potential impact of each conflict.
- Propose a resolution where possible.
- Do not automatically resolve merge conflicts.
- Do not remove, replace or overwrite existing repository changes to resolve conflicts without explicit approval.
- STOP and request approval of the proposed resolution or further instructions before proceeding.
- Repeat applicable verification checks following an approved conflict resolution.

### Merge procedure
Follow the merge execution policy defined in docs/REPOSITORY_CONFIG.md.

When the policy is Human only:
- Report the pull request readiness and outstanding issues.
- Leave the pull request open for human review and merge.
- Do not execute the merge.
- STOP and wait for confirmation that the pull request has been merged before proceeding to Phase 8.

When the policy is AI-assisted:
- Verify that the reviewed and approved changes remain unchanged.
- Verify that all required checks, reviews and repository protection rules configured in the remote repository have been satisfied.
- Obtain explicit merge authorisation.
- Merge using the merge strategy defined in docs/REPOSITORY_CONFIG.md.
- Verify and report the merge result.

If the merge fails or is blocked, STOP, report the reason and request further instructions. Do not retry the merge, attempt alternative merge strategies or modify existing changes without explicit authorisation.

## Phase 8 - Release

If the release execution policy in `docs/REPOSITORY_CONFIG.md` is Not applicable, skip this phase. The task is complete when the merge has been confirmed, and the release criteria in the Definition of Done are N/A.

### Release preparation
- Verify that the approved changes have been successfully merged.
- Follow the release procedures defined in `docs/OPERATIONS.md`.
- Verify that the applicable Definition of Done and release readiness requirements have been satisfied.
- Assess deployment, configuration and database migration impact.
- Verify backup, recovery and rollback readiness where applicable.
- Verify compatibility with existing deployed applications and dependent systems.
- Identify outstanding issues, dependencies and operational risks.
- Verify the intended deployment environment and application version.

### Release execution
Follow the release execution policy defined in docs/REPOSITORY_CONFIG.md.

When the policy is Human only:
- Present the release readiness assessment.
- Report deployment requirements, outstanding issues and identified risks.
- Provide the applicable deployment and rollback procedures for human review.
- Leave the deployment to an authorised human.
- Do not execute the deployment.
- STOP and wait for confirmation of the deployment outcome before proceeding with release verification or reporting.

When the policy is AI-assisted:
- Verify that all required release checks and approvals have been satisfied.
- Present the proposed deployment procedure, target environment and application version.
- Obtain explicit deployment authorisation covering the target environment, application version and any required database migrations, configuration changes or infrastructure operations.
- Execute the deployment using the approved procedures defined in `docs/OPERATIONS.md`.
- Verify application behaviour following deployment.
- Verify applicable health checks and operational functionality.
- Report deployment and post-deployment verification results.

### Release issues and failures
If release preparation, deployment or post-deployment verification fails or is blocked:
- STOP and report the current release status and the reason for the failure or blocker.
- Identify the affected applications, components and environments.
- Investigate and report the identified causes, or explicitly report them as unknown.
- Assess the impact on existing functionality, customer data and dependent systems.
- Propose corrective actions or rollback procedures where possible.
- Request approval of the proposed solution or further instructions before proceeding.
- Do not retry the deployment, execute alternative deployment procedures, modify production configuration or perform a rollback without explicit authorisation.

### Release reporting
Report the following, where applicable:
- Application version.
- Target deployment environment.
- Deployment status.
- Database migration results.
- Post-deployment verification results.
- Failed, skipped or blocked checks and their reasons.
- Identified issues and operational risks.
- Corrective actions taken and their approval status.
- Outstanding work and decisions requiring approval.

Approval to merge does not constitute approval to deploy.

## Task continuity

When resuming an existing task:

- Review the existing task documentation and implementation plan, if one exists.
- Identify the current workflow phase, implementation progress and approval status.
- Verify that the existing implementation corresponds to the recorded progress.
- Identify outstanding work, unresolved issues and pending approvals.
- Continue from the appropriate workflow phase without bypassing required approval or verification procedures.
- If the recorded task status conflicts with the existing implementation or cannot be reliably established, STOP, report the issue and request clarification.

Do not rely exclusively on previous conversation history for requirements, decisions, approvals or implementation progress.

## Definition of Done

### Ready for implementation review

A change is ready for implementation review when:

- Approved requirements have been implemented.
- All acceptance criteria have been verified.
- The approved implementation plan has been followed, where one exists.
- Material deviations from the approved plan have been authorised.
- The affected solutions build successfully.
- Relevant automated tests have been created or updated and pass successfully.
- Applicable quality and security checks have passed.
- Architecture and coding standards have been followed.
- Security implications, regression risks and backward compatibility have been assessed and addressed.
- Changed functionality has been demonstrated where applicable and feasible.
- Relevant documentation has been updated.
- CHANGELOG.md has been updated, where maintained (see `docs/REPOSITORY_CONFIG.md`).
- Significant architectural decisions have been recorded.
- The complete Git diff has been reviewed.
- No unrelated changes are included.
- Verification evidence has been recorded as defined in Phase 4.
- Known limitations, unresolved risks and outstanding issues have been reported.
- The implementation report defined in Phase 5 has been prepared.

### Ready for merge

A change is ready for merge when:

- The applicable implementation review criteria have been satisfied.
- The implementation has been accepted through human review.
- The pull request has been created in accordance with Phase 6.
- All required CI checks have passed.
- Required independent reviews have been completed.
- Blocking review comments have been resolved.
- Merge conflicts have been resolved with the required approval.
- The final changes have been reviewed and verified.
- Repository protection requirements have been satisfied.
- No outstanding issues prevent a safe merge.

### Ready for release

A change is ready for release when:

- The applicable merge readiness criteria have been satisfied.
- The approved changes have been successfully merged.
- The intended application version and deployment environment have been verified.
- Applicable release preparation checks defined in Phase 8 have been completed successfully.
- Deployment, configuration and database migration requirements have been addressed.
- Operational readiness has been verified.
- Backup, recovery and rollback readiness have been verified where applicable.
- No outstanding issues prevent a safe release.

### Successfully released

A release is considered successful when:

- Deployment has been completed using the approved release procedures.
- Applicable database migrations have completed successfully.
- Post-deployment verification and health checks have passed.
- Expected application behaviour has been verified.
- No unresolved release-blocking issues remain.
- Release results have been reported in accordance with Phase 8.

### Exceptions and incomplete verification

- Assess each completion criterion to determine its applicability and whether it has been satisfied.
- Mark non-applicable criteria as N/A and briefly explain why.
- Report failed, skipped or blocked criteria, including their reasons and potential impact.
- Obtain explicit approval for any permitted exception from the Definition of Done exception authority defined in docs/REPOSITORY_CONFIG.md.
- Record the reason, justification, impact and approval of each exception in the verification evidence and, for significant changes, in `PLAN.md`.
- Do not use exceptions to bypass mandatory security requirements, repository protection rules or organisational controls.
- Do not report unverified or failed criteria as successfully completed.
- Do not declare a readiness state achieved while mandatory criteria remain unsatisfied.
- Assess mandatory quality and security checks according to the current workflow phase. Checks designated for subsequent phases must be recorded as pending and must pass before the applicable subsequent readiness criteria can be satisfied.

### Completion status and authorisation

Report the current completion status and identify any outstanding criteria, blockers or approvals.

Readiness for implementation review, merge or release does not constitute authorisation to perform subsequent activities.

Follow the approval procedures and execution policies defined in the applicable workflow phases.

## Documentation maintenance

- Review affected documentation during implementation.
- Update descriptive documentation as part of the change that affects it.
- Verify that updated documentation accurately reflects the implementation during Phase 4.
- Include documentation changes in the implementation report defined in Phase 5.
- Maintain task-specific documentation in the corresponding task directory throughout the applicable workflow phases.
- For significant changes, maintain requirements and acceptance criteria in `REQUIREMENTS.md`, and implementation plans, approvals, progress, deviations, verification evidence and review outcomes in `PLAN.md`.
- If documentation changes require modification of engineering policies, constraints, business rules or quality gates, STOP, propose the required changes and request explicit approval before modifying them.
- Where the changelog is maintained (see `docs/REPOSITORY_CONFIG.md`), add an entry under the `Unreleased` heading of `CHANGELOG.md` for each user-visible change: new or changed behaviour, fixes, removals and changes to configuration or contracts. Write one line per change and reference the task identifier. Do not add entries for documentation-only, test-only or internal refactoring changes. Do not edit entries under released version headings.