# Choosing Boundaries and Abstractions

Use these questions for a concrete structural choice. Follow existing repository conventions unless the current requirements justify a change.

| Design pressure | Candidate structure | Evidence needed |
|---|---|---|
| Related state changes must obey the same rules | One authoritative operation or aggregate | The invariant and its consistency boundary |
| Data passes through independent transformations | Functions or a pipeline | Stage inputs, outputs, and failure behavior |
| External representation or policy differs from internal needs | Adapter at that boundary | The translation or external dependency being contained |
| Persistence details obscure application behavior | Existing store or repository interface | Operations and guarantees callers need |
| Several consumers need facts about completed changes | Typed notifications or events | Consumer needs and delivery semantics |
| State reconstruction from history is a requirement | Event log with explicit replay semantics | Why a simpler current-state store or audit log is insufficient |

A single implementation can justify an adapter when it isolates a current external contract or translates representations. A hypothetical second implementation alone is not a reason.

Data plus pure functions and objects with methods are both valid. Choose the form that makes invariants and responsibility clear in this repository. Data-only types are not inherently a design flaw.

## Review a proposed boundary

- Explain the responsibility or change it contains and the complexity it hides.
- Identify what crosses it and which direction dependencies may travel.
- Check whether an existing interface already expresses the same behavior.
- Remove forwarding layers that provide no responsibility, policy, translation, or compatibility value.
- Keep a thin boundary when it serves an actual external or compatibility contract.
- Resolve dependency cycles by examining misplaced responsibility; do not automatically introduce an event bus or generic shared module.
- Split a module when unrelated responsibilities change independently, rather than using file size alone.

Draw imports separately from runtime calls if their directions differ. For example, a caller can use a port while an adapter implements that port; a runtime call to the adapter does not require the caller to import its concrete implementation.

Compare alternatives on the current task: behavior coverage, caller effort, correctness, dependency cost, and compatibility. The smallest public surface is useful when it hides complexity, but not when callers must reconstruct an implicit protocol to use it.
