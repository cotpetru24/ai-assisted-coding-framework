# <task-id> <description>: Requirements

Template for significant changes (`docs/WORKFLOW.md`, Task classification). Save as `REQUIREMENTS.md` in the task documentation folder defined in `docs/WORKFLOW.md`. Agents may draft requirements, but only a requirements approver listed in `docs/REPOSITORY_CONFIG.md` approves them. Delete this paragraph and all `EXAMPLE ONLY` comments when creating requirements.

| Field | Value |
|---|---|
| Status | Draft / Approved |
| Approver | |
| Approval date | |
| Given in | |

## Objective
What the change achieves and why it is needed.

<!-- EXAMPLE ONLY, not a project rule or fact.
Let customers cancel their own orders, so that they do not need to contact support.
-->

## Functional requirements
- FR-01

<!-- EXAMPLE ONLY, not a project rule or fact.
- FR-01 The customer can cancel an order from the order details page.
- FR-02 The customer receives a confirmation email after cancelling.
-->

## Non-functional requirements
Security, performance, accessibility, compatibility and similar requirements.

- NFR-01

<!-- EXAMPLE ONLY, not a project rule or fact.
- NFR-01 Performance: the order list loads within 2 seconds for a customer with 500 orders.
- NFR-02 Security: a customer can cancel only their own orders.
-->

## Scope
- In:
- Out:

<!-- EXAMPLE ONLY, not a project rule or fact.
- In: cancelling a whole order on the website.
- Out: cancelling individual items, and cancelling in the mobile app.
-->

## Decisions
Decisions already made that constrain the implementation.

<!-- EXAMPLE ONLY, not a project rule or fact.
1. Refunds use the existing payment provider.
-->

## Open questions

<!-- EXAMPLE ONLY, not a project rule or fact.
- Should customers have to give a reason for cancelling?
-->

## Acceptance criteria
Each criterion must be verifiable.

- AC-01

<!-- EXAMPLE ONLY, not a project rule or fact.
- AC-01 (FR-01) Given an order that has not been dispatched, when the customer cancels it, then its status changes to Cancelled.
- AC-02 (FR-01) Given a dispatched order, when the customer opens it, then the cancel button is disabled and the reason is shown.
- AC-03 (NFR-02) Given an order belonging to another customer, when the customer tries to cancel it, then the request is refused and the order is unchanged.

Too vague to verify: "Cancelling works properly".
-->
