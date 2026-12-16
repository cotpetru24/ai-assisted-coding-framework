## Creating an ADR
Write an ADR for a significant architectural decision: a change to architectural boundaries, a new framework or major dependency, a new integration or data store, a change to the authentication or data-handling approach, or any decision that is costly to reverse. Do not write ADRs for routine implementation choices.

- Save as `docs/decisions/ADR-<NNN>-<description>.md`, numbered sequentially.
- Agents create ADRs with status `Proposed`. Only an approver sets `Accepted`.
- Do not edit an accepted ADR. Supersede it with a new ADR and update the status of the old one.

Delete this section when creating an ADR from the template.

---

# ADR-<NNN>: <Decision title>

## Status
Proposed

Allowed values: Proposed, Accepted, Rejected, Superseded by ADR-<NNN>.

## Date
Use the date format defined in `docs/REPOSITORY_CONFIG.md`.

## Context
What problem requires an architectural decision, and what constraints apply?

## Options considered
For each option, the main advantages and disadvantages.

## Decision
The selected option.

## Rationale
Why this option was selected over the others.

## Consequences

### Positive

### Negative and risks

## Affected components and follow-up actions

## Approval
Approver (as listed for implementation plans in `docs/REPOSITORY_CONFIG.md`), date and where approval was given.

## Related references
Requirements, implementation plans, issues and related ADRs.