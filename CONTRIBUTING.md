# Contributing

This document is for human contributors. Development procedures, approval gates, verification requirements and the Definition of Done are defined in `docs/WORKFLOW.md` and are not repeated here.

## Getting started
1. Build and run the application using `README.md`.
2. Read `docs/WORKFLOW.md` and `SECURITY.md`.
3. Read `docs/ARCHITECTURE.md`, `docs/CODING_STANDARDS.md`, `docs/TESTING.md`, `docs/DOMAIN.md` and `docs/OPERATIONS.md` for the areas you change.
4. Repository-specific values (branches, naming, policies, approvers) are in `docs/REPOSITORY_CONFIG.md`.

## Working with AI coding agents
Claude Code reads `CLAUDE.md`, which imports `AGENTS.md`. OpenAI Codex reads `AGENTS.md`. Both follow the same documents.

You remain accountable for every change an agent makes on your behalf.

- Give approvals explicitly, and only for decisions where you are a listed approver in `docs/REPOSITORY_CONFIG.md`. Silence or general encouragement is not approval.
- Review plans and implementation reports critically. Read the complete diff before authorising publication.
- Keep each session to one task and one branch. Tell the agent about any existing uncommitted changes.
- Do not give agents production credentials, production data or access to shared resources. Do not paste secrets or customer data into prompts.
- Keep the agent tool's own permission settings conservative. Do not use modes that bypass approval prompts where shared resources are reachable.
- Do not instruct an agent to skip the process ("skip the plan", "just push it"). If the process does not fit the task, propose a change to the document that owns it.

## Contributing without an agent
The same workflow, standards and Definition of Done apply.

## Maintaining the documentation
- Framework documents (`AGENTS.md`, `CLAUDE.md`, `docs/WORKFLOW.md`, `docs/TESTING.md`, `docs/CODING_STANDARDS.md`, `SECURITY.md`, `CONTRIBUTING.md`, `SETUP.md`, the pull request template and `docs/templates/`) are reusable across repositories. Do not add repository-specific content to them.
- Repository-specific files are filled in for each repository: `docs/REPOSITORY_CONFIG.md` (values, policies and conventions), `README.md`, `docs/ARCHITECTURE.md`, `docs/DOMAIN.md`, `docs/OPERATIONS.md`, `CHANGELOG.md`, `LICENSE` and `.gitignore`. The framework's own licence is kept in `docs/FRAMEWORK_LICENSE` after setup. Items still to be provided are marked `TODO(setup)` or `Not configured`.
- Review changes to framework documents like code.
- Repositories created from the template do not receive later framework changes automatically. When adopting a newer framework version, update the framework documents and the framework version in `docs/REPOSITORY_CONFIG.md` together.
- Keep each concern in one document and refer to it from elsewhere.
- When an agent misbehaves, record what happened and propose a fix in the document that owns the concern, instead of correcting it only in the prompt.

## Reporting security issues
Follow `SECURITY.md` and use the contact in `docs/REPOSITORY_CONFIG.md`. Do not report through public issues.