# Design blueprint template

Write for one-pass human reading at design-blueprint altitude. State each fact once, drop empty sections, and omit concrete implementation details (caller sketches, HTTP status codes, SQL clauses, async wrappers, and DI wiring). Use the same 6-section flow for both in-conversation blueprints and `docs/design/NN-slug.md` files.

````markdown
# [Change name]

Status: Ready for implementation | Provisional (if provisional: name the open decision, affected parts, and what settles it)
Summary: [One sentence stating the chosen structure and its core reason.]

## 1. Overview and boundaries

```text
[C4: System Name]
Actors:
  - Actor: [who initiates the request]

Inside system:
  - Entry [Container]: [what Entry validates and builds]
  - Owner [Domain Owner]: [what state and rules Owner controls]
  - Store & Outbox [Store]: [what state and events commit atomically]
  - Downstream [Container]: [what async or secondary effect Downstream runs]

External systems:
  - ExternalSystem [External]: [external capability called across the boundary]

Flows:
  Actor -> Entry: PrimaryCommand
  Entry -> Owner: validated command
  Owner -> Store & Outbox: atomic state + EventName
  Store & Outbox -> Downstream: EventName
  Downstream -> ExternalSystem: external effect

[Lifecycle]
StateA --(trigger)--> StateB
       --(trigger)--> StateC --(event)--> EventName

[Workflow: PrimaryCommand]
1. Entry: [validate input boundary -> Command]
2. Owner: [check rule and decide transition]
   - reject -> [RejectionUnion]
   - accept -> [commit StateC + emit EventName]
3. Downstream: [consume EventName -> settle effect]
```

Out of scope: [what this change does not cover]

[Include the next block ONLY when integrating with existing code; otherwise omit it completely.]
Existing code and data compatibility:
- Touched code: [`path:line` and current enforcement or bypass paths]
- Legacy data and callers: [how existing stored rows or unaffected callers stay compatible; search limits]

## 2. Rules and guarantees

| Rule | Owner | Mechanism | Bypass guard |
|---|---|---|---|
| R1 [business rule] | [Boundary] | [Type / Boundary check / Conditional transition / Outbox] | [why no other path can bypass it] |
| R2 [business rule] | [Boundary] | [mechanism] | [why no other path can bypass it] |

## 3. Tricky scenarios

[Include ONLY for competing updates, repeated requests, or post-commit side-effect failures where ordering matters. Omit this entire section if none apply.]

```text
[Scenario: Competing actions or failure recovery (R#)]
Path A (ActionA):
  1. Owner: [step]
  2. Owner: [guarded transition]
     - matched -> [outcome]

Path B (ActionB, concurrent):
  1. Owner: [stale read or retry]
  2. Owner: [guarded transition]
     ! blocked -> [rejection or recovery outcome]
```

## 4. Data shapes and contracts

```text
// Value Objects & Core State
EntityId = [constrained primitive rule]

Entity = {
  id:    EntityId
  field: ValueType          // note if derived
  state: EntityState
}

EntityState =
  | StateA
  | StateB { fieldRequiredInB: Type }
  | StateC { fieldRequiredInC: Type }

// Commands, Events & Rejections
PrimaryCommand = { ... }
SuccessEvent   = { ... }
Rejection      = RejectionA | RejectionB

// Boundary Contracts
Owner.operation : PrimaryCommand -> SuccessEvent | Rejection
  emits DownstreamEvent (same transaction)
```

## 5. Key architectural trade-offs

**[Chosen design over alternative]** `[low-reversibility | high-reversibility]`
- Trade-off: [why chosen under current constraint; accepted cost].
- Flip when: [concrete business change that makes the alternative better].
- Premise: [optional; include only when an open business decision creates non-blocking branches: if option A -> branch A; if option B -> branch B].

## 6. Verification checklist

| Rule | Check | Expected outcome |
|---|---|---|
| R1 | [concrete test, type check, or migration check] | [observable result] |
| R2 | [concrete check] | [observable result] |
````
