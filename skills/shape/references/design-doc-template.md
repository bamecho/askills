# Design blueprint template

Write for one-pass human reading at design-blueprint altitude. State each fact once, drop empty sections, and omit concrete implementation details (caller sketches, HTTP status codes, SQL clauses, async wrappers, and DI wiring). Use the same 6-section flow for both in-conversation blueprints and `docs/design/NN-slug.md` files.

````markdown
# [Change name]

Status: Ready for implementation | Provisional (if provisional: name the open decision, affected parts, and what settles it)
Summary: [One sentence stating the chosen structure and its core reason.]

## 1. Overview and boundaries

```mermaid
flowchart LR
  Actor(["Actor"])
  External["ExternalSystem"]:::ext

  subgraph System["System Name"]
    Entry["Entry API"]
    Owner["Owner (Domain Owner)"]:::owner
    Store[("Store & Outbox")]:::store
    Downstream["Downstream Worker"]
  end

  Actor -->|"PrimaryCommand"| Entry
  Entry -->|"validated command"| Owner
  Owner -->|"atomic state + EventName"| Store
  Store -->|"EventName"| Downstream
  Downstream -->|"external effect"| External

  classDef owner fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef store fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00
  classDef ext fill:#F1F1EF,stroke:#9B9A97,color:#37352F
```

*[Optional caption when writing in a non-English language: briefly translate English domain or code identifiers used above.]*

[Include Lifecycle ONLY when the change adds or alters entity states.]

```mermaid
stateDiagram-v2
  [*] --> StateA
  StateA --> StateB : trigger
  StateA --> StateC : trigger / emit EventName
  StateB --> [*]
  StateC --> [*]

  classDef active fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef done fill:#EDF3EC,stroke:#448361,color:#1D3B2A
  classDef stop fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A
  class StateA active
  class StateB done
  class StateC stop
```

[Include Primary Workflow when branching rejections, multi-boundary steps, or async handoffs matter; omit for simple linear flows.]

```mermaid
flowchart TD
  S1["1. Entry: validate input -> PrimaryCommand"]
  S2["2. Owner: check rule and decide transition"]:::owner
  R["Reject -> Rejection"]:::risk
  S3["3. Owner: commit StateC + emit EventName"]:::store
  S4["4. Downstream: consume EventName -> settle effect"]:::safe

  S1 --> S2
  S2 -->|"reject"| R
  S2 -->|"accept"| S3
  S3 --> S4

  classDef owner fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef store fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00
  classDef risk fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A
  classDef safe fill:#EDF3EC,stroke:#448361,color:#1D3B2A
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

```mermaid
sequenceDiagram
  participant CallerA as Caller A (ActionA)
  participant CallerB as Caller B (ActionB)
  participant Owner as Owner
  participant Store as Store

  CallerA->>Owner: 1. ActionA
  CallerB->>Owner: 1. ActionB (concurrent)
  rect rgb(231, 243, 248)
    Owner->>Store: 2. guarded transition for ActionA
    Store-->>Owner: matched -> commit outcome
  end
  rect rgb(253, 235, 236)
    Owner->>Store: 2. guarded transition for ActionB
    Store-->>Owner: 0 matched
    Note over Owner,Store: ! race: ActionB reloads winning state and rejects
  end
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
