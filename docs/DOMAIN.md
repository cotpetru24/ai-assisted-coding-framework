# Domain

Business terminology, rules and invariants for this project. The rules below define required behaviour. Do not change them without explicit authorisation; propose changes instead. Application structure is described in `docs/ARCHITECTURE.md`.

## Terminology
Terms with a specific meaning in this project.

<!-- EXAMPLE ONLY, not a project rule or fact.
| Term | Meaning |
|---|---|
| Order | A confirmed purchase by one customer, containing one or more items. |
| Basket | Items a customer has selected but not yet bought. A basket is not an order. |
-->

| Term | Meaning |
|---|---|
| TODO(setup) | |

## Rules and invariants
Behaviour that must always hold. Number rules sequentially (DR-01, DR-02, ...) and do not reuse identifiers. `Enforced` states what guarantees the rule, for example code, database, manual process or not yet enforced.

<!-- EXAMPLE ONLY, not a project rule or fact.
| ID | Rule | Enforced |
|---|---|---|
| DR-01 | An order cannot be cancelled after it has been dispatched. | Code |
| DR-02 | An order always belongs to exactly one existing customer. | Code and database |
| DR-03 | Refunds over 500 GBP are approved by a manager before payment. | Manual process |
-->

| ID | Rule | Enforced |
|---|---|---|
| TODO(setup) | | |

A change that moves, reimplements or weakens the enforcement of any rule is a change to a critical business rule and is classified as significant in `docs/WORKFLOW.md`.
