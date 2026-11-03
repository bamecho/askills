# Choosing Boundaries and Abstractions

Use this guide when deciding whether to split, merge, introduce an abstraction, or move a dependency. Start with responsibilities and current constraints, then choose a structure. Follow existing repository conventions unless the requirements justify a change.

## Find a boundary worth having

A responsibility is a decision or transformation the code is accountable for, such as interpreting a file format or deciding whether an order may change. A module can own several operations that serve that responsibility.

Test a proposed grouping in both directions:

- **Keep together:** Would separating these operations make callers coordinate the same invariant or duplicate the same rule? Keep one authoritative operation for that decision, even if it calls smaller functions internally.
- **Separate:** Would a concrete change in format, external API, or caller policy force unrelated logic to change? Place that variation behind an interface that describes what the consumer actually needs.
- **Keep local:** Does extraction merely name a step with no independent responsibility or useful boundary? A private function may be enough. A flow's arrows are not a directory tree.

For example, reading a file, parsing records, and deciding whether to accept them are three activities. Parsing may deserve a pure function because format errors and format changes are independent of storage. This does not justify a parser service, event bus, and repository by itself. Reuse the current persistence path if it already provides the required guarantees.

Match a candidate responsibility against existing code by its accepted inputs, effects, and guarantees, not its name. Reuse is appropriate when the meaning matches. If one helper only appears reusable because both callers pass strings, keep their distinct policies explicit.

## Select a structure for the pressure you found

| Design pressure | Candidate structure | Evidence needed |
|---|---|---|
| Related state changes must obey the same rules | One authoritative operation; an aggregate if related objects need a common entry point | The invariant and which changes must be accepted together |
| Data passes through independent transformations | Functions or a pipeline | Stage inputs, outputs, and failure behavior |
| External representation or policy differs from internal needs | Adapter at that boundary | The translation or external dependency being contained |
| Persistence details obscure application behavior | Existing store or repository interface | Operations and guarantees callers need |
| Several consumers need facts about completed changes | Typed notifications or events | Consumer needs and delivery semantics |
| State reconstruction from history is a requirement | Event log with explicit replay semantics | Why a simpler current-state store or audit log is insufficient |

A single implementation can justify an adapter when it isolates a current external contract or translates representations. A hypothetical second implementation alone is not a reason.

Data plus pure functions and objects with methods are both valid. Choose the form that makes invariants and responsibility clear in this repository. Data-only types are not inherently a design flaw.

## Judge the interface from a caller

Compare what the caller must know before and after the boundary. A useful interface hides the coordination its responsibility requires, while exposing outcomes the caller needs to handle.

Illustrative input: accepting an order must validate the items and record the accepted total together.

```text
Exposed coordination:
caller → validate(items) → computeTotal(items) → writeItems(items) → writeTotal(total)

Proposed boundary:
caller → acceptOrder(items) → accepted order | validation failure | storage failure
```

The second interface earns its place by owning consistency and failure semantics. Renaming the first chain to `execute(action, payload)` would hide names without hiding complexity. Conversely, independent transformations that callers legitimately compose need not be forced behind one all-purpose method.

Use a caller sketch to check required inputs, result interpretation, and failures. If different callers need different policy, separate that policy from the common mechanism rather than adding unrelated flags to one operation.

## Place dependencies and effects

Choose where decisions, external effects, and representation conversions live. Apply the repository's allowed dependency rules. Layer names alone do not establish a boundary: state what imports or calls are permitted and what details remain private.

For an external integration, compare a direct dependency with a local contract. A local contract is useful when it contains an actual external representation or lifecycle that callers should not manage. Locate construction and injection so the proposed objects can actually be connected.

Draw imports separately from runtime calls if their directions differ. A caller can import a port, meaning the interface it requires, while an adapter implements that port. Calling the adapter at runtime does not require importing its concrete implementation.

## Diagnose a questionable boundary

- Remove forwarding layers that provide no responsibility, policy, translation, or compatibility value.
- Keep a thin boundary when it serves an actual external or compatibility contract.
- For a dependency cycle, identify what A needs from B and what B needs from A. The cause may be shared data definitions, misplaced orchestration, or a callback contract. Move the responsibility or contract that explains the cycle; an event bus or generic shared module is not an automatic remedy.
- For a large module, identify independently changing responsibilities before splitting it. A small module can still have unrelated responsibilities, and a large cohesive implementation need not expose more boundaries.
- For duplicated logic, compare semantics and failure rules before merging. Similar code with different guarantees may be intentionally separate.

## Resolve a consequential choice

Compare viable alternatives using the same caller and failure scenario. What must each caller coordinate? Where is the rule enforced? Which existing contracts change? What dependency or operational cost is introduced?

Record the selected boundary, the constraint that favors it, and the cost accepted. For example, keeping an adapter preserves existing callers at the cost of maintaining a translation; merging it removes that cost but requires changing those callers. Do not use fewer files or a familiar pattern name as the deciding argument.
