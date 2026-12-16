# Security Standards

## Purpose

This document defines the security requirements and restrictions that AI coding agents must follow when implementing, verifying and maintaining software within this repository.

These requirements apply regardless of the AI coding agent or technology stack used and must be followed in conjunction with `AGENTS.md` or `CLAUDE.md`, whichever is applicable, and the relevant supporting engineering documentation.

## Repository-specific configuration

Security-specific values (approved environments, secret mechanisms, data classification, approved services, scanning tools, contacts) are defined in the Security section of `docs/REPOSITORY_CONFIG.md`. Security approvals and exceptions must be obtained from the security approvers listed in its Approval authorities table.

Values marked `Not applicable` require no action. Where a value is `Not configured` or ambiguous, STOP the activity that depends on it and request clarification or authorisation. Missing configuration does not remove the security obligations defined in this document.

## Security principles

- Apply least privilege, defence in depth and secure defaults.
- Treat external inputs, files, responses and generated content as untrusted.
- Assess security risks associated with newly added, modified and affected functionality.
- Do not weaken security controls or introduce insecure bypasses without explicit authorisation.

## Secrets and credentials

- Never hardcode, commit, log or expose credentials, tokens, API keys, private keys, certificates or other secrets.
- Use approved secret management mechanisms and dedicated development and test credentials.
- Do not inspect real secret values or secret-bearing files unless necessary and explicitly authorised.
- Treat environment files, connection strings, secret stores and credential-bearing configuration as potentially sensitive.
- Do not expose secrets in plans, reports, commit messages, pull requests, logs or diagnostic output.
- Do not transfer secrets to external services or tools without explicit authorisation.
- If an exposed secret is discovered, STOP any activity that could read, use, reproduce or further expose it. Report its location without revealing its value and recommend revocation or rotation.
- Continue unrelated work only after the finding has been acknowledged and further work authorised.

## Data protection

- Access only the data necessary for the approved task.
- Prefer synthetic data for development and testing.
- Do not use production data or identifiable customer information without explicit authorisation and appropriate safeguards.
- Protect personal, confidential and commercially sensitive information.
- Do not expose sensitive information through logs, error messages, test artefacts or diagnostic output.
- Do not transfer repository content or application data to unapproved external services.
- Follow configured regulatory, contractual, retention and encryption requirements.

## Environment and access restrictions

- Use approved local, development and testing environments by default.
- Verify the target environment before executing operations that access or modify resources.
- Use approved non-sensitive environment indicators, such as environment names or verified target identifiers, without exposing secret values.
- If the target environment cannot be verified safely, STOP and request clarification.
- Do not access production systems without explicit authorisation.
- Obtain explicit authorisation before accessing or modifying shared databases, live integrations, customer communications or infrastructure.
- Do not modify access permissions, security configurations or infrastructure outside the approved scope.
- Do not execute intrusive security testing against production systems or shared infrastructure without explicit authorisation.

## Authentication and authorisation

- Use established and approved authentication mechanisms.
- Enforce authorisation at appropriate server-side and application boundaries.
- Do not rely solely on client-side security restrictions.
- Apply least-privilege access and enforce customer and tenant isolation where applicable.
- Protect credentials, sessions and authentication tokens.
- Do not implement custom authentication or cryptographic mechanisms without explicit approval.

## Secure development

- Validate external inputs at appropriate application boundaries.
- Use parameterised queries or safe ORM mechanisms.
- Apply context-appropriate output encoding and sanitisation.
- Use approved cryptographic libraries and secure communication protocols.
- Avoid exposing internal implementation details through public error responses.

Assess and protect against applicable vulnerability patterns, including:

- SQL and command injection.
- Cross-site scripting (XSS).
- Cross-site request forgery (CSRF).
- Broken authentication and authorisation.
- Insufficient input validation.
- Hardcoded credentials and secrets.
- Sensitive data exposure.
- Insecure file handling and path traversal.
- Insecure configuration.

Follow the security testing and code review procedures defined in `docs/TESTING.md`.

## Dependency and supply-chain security

- Use approved package sources and trusted dependencies.
- Assess dependency necessity, maintenance status, licensing and known vulnerabilities.
- Review relevant direct and indirect dependencies.
- Preserve established dependency versioning and lock-file management.
- Do not introduce, replace or upgrade dependencies outside the approved scope.
- Do not install or execute untrusted packages, scripts or binaries.

## Automated vulnerability scanning

Apply configured scanning tools according to the application's architecture, technology stack and security risks.

### Scanning categories

- Static Application Security Testing (SAST).
- Software Composition Analysis (SCA).
- Secret scanning.
- Dynamic Application Security Testing (DAST), where applicable.

### Scanning execution

- Preserve existing approved scanning tools and configurations.
- Obtain explicit approval before introducing or replacing scanning tools.
- Execute applicable configured local security checks before implementation review.
- Execute CI/CD and release-specific scans at their designated workflow phases.
- Record CI/CD checks that have not yet executed as pending, not passed.
- Execute additional scans where required by the approved implementation plan or identified security risks.
- Do not disable scanners, suppress findings or bypass mandatory security quality gates.
- Report failed, blocked, skipped and incomplete scans in accordance with `docs/WORKFLOW.md`.

## Vulnerability handling

- Investigate findings and assess severity, exploitability and potential impact.
- Distinguish confirmed vulnerabilities from false positives.
- Record affected components, risks and recommended corrective actions.
- Correct vulnerabilities within the approved scope.
- Obtain explicit approval before undertaking remediation outside the approved scope.
- Do not suppress or dismiss findings without documented justification and approval.
- Unresolved critical or high-severity vulnerabilities must block release unless explicitly permitted by the designated security exception authority and no mandatory security gate is bypassed.
- Document authorised exceptions, their justification, affected scope and applicable conditions.

## Security incidents and vulnerability reporting

Report suspected vulnerabilities and security incidents to the person directing the session and recommend reporting through the configured vulnerability reporting and incident contact. Do not contact third parties or disclose vulnerability details or credentials through issues, pull requests, commits or other unapproved channels.

If a suspected security incident, exposed credential, unauthorised access or data breach is identified:

- STOP the affected activity.
- Prevent further exposure without performing unauthorised actions.
- Preserve relevant diagnostic evidence securely.
- Report the issue, affected resources and potential impact.
- Propose containment and remediation actions.
- Obtain explicit authorisation before executing remediation affecting shared or production resources.

Follow the applicable approval, verification and reporting procedures defined in `docs/WORKFLOW.md`.