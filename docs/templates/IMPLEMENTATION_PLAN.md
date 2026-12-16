# Implementation Plan: <task-id> <description>

Template for significant changes (`docs/WORKFLOW.md`, Phase 2). Save as `PLAN.md` in the task documentation folder defined in `docs/WORKFLOW.md`. Complete every section 1 to 16 with content or `N/A` and a one-line reason. If applicability is unclear, ask. Reference requirements, do not copy them. Delete this paragraph when creating a plan.

| Field | Value |
|---|---|
| Task | |
| Requirements | `REQUIREMENTS.md` (commit or version) |
| Classification | Significant: <reason> |
| Branch | |
| Plan version | 1 |
| Status | Draft / Awaiting approval / Approved / Implementing / In review / Published |

## 1. Objective and requirements
Link to the approved requirements and summarise the objective in a few sentences.

## 2. Acceptance criteria
Reference the criteria IDs in `REQUIREMENTS.md`. List any criteria identified during analysis as proposed, pending approval.

## 3. Existing implementation
What was investigated (files, components, current behaviour). Cite paths.

## 4. Proposed implementation approach

## 5. Scope and exclusions

## 6. Affected projects and components

## 7. Architectural implications
State whether an ADR is required.

## 8. Dependencies
Packages, services, other components and downstream consumers.

## 9. Business rules and invariants
Rules from `docs/DOMAIN.md` that are affected and how each is preserved.

## 10. Testing strategy
Baseline to capture, tests to add or change, regression scope, and any test infrastructure that needs approval.

## 11. Security and regression risks

## 12. Backward compatibility

## 13. Database and migration impact

## 14. Operational and deployment impact
Availability, performance, resource usage, monitoring and maintenance.

## 15. Rollback considerations

## 16. Assumptions, unresolved questions and decisions requiring approval

---

## Approval record
Record only approval given explicitly by an approver listed in `docs/REPOSITORY_CONFIG.md`, and where it was given. Add a row for each approval, including approvals of deviations.

Dates use the format defined in `docs/REPOSITORY_CONFIG.md`.

| Plan version | Status | Approver | Date | Given in | Conditions |
|---|---|---|---|---|---|
| | | | | | |

## Authorisations
Every item starts as Not needed. Change it to Requested only when this plan needs it, and state exactly what is needed and why. Change it to Authorised or Declined only when the approver says so, and quote their words. Unlisted items are not authorised.

| Item | Needed for | Status | Approver's words and where given |
|---|---|---|---|
| New projects or test infrastructure | | Not needed | |
| New packages | | Not needed | |
| Changes to rules in `docs/DOMAIN.md` | | Not needed | |
| Live calls to external services | | Not needed | |
| Use of real secret values | | Not needed | |

## Deviations
| # | Deviation | Reason | Impact | Approval reference |
|---|---|---|---|---|
| | | | | |

## Implementation progress
- [ ] Test baseline captured
- [ ] <step>

## Verification evidence
Fields as defined in Phase 4 of `docs/WORKFLOW.md`.

- Commands executed:
- Environment:
- Build results:
- Baseline results and pre-existing failures:
- Tests discovered, executed, passed, failed, skipped:
- Coverage against configured targets and baseline:
- Local security check results:
- CI/CD and release security scans: Pending / N/A (reason)
- Acceptance criteria results:
- Manual and runtime verification:
- Failed, skipped or blocked checks, with reasons:
- Known limitations and unresolved risks:

## Review outcome
Outcome of human review, corrections requested and outstanding actions.

## Publication
Pull request reference and status.