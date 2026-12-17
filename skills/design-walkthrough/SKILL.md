---
name: design-walkthrough
description: "Traces one business case through existing code, a design proposal, or an AI coding diff using Mermaid C4 boundary maps, sequence flow diagrams, and DMMF data contrasts to judge types, contracts, and module boundaries. Use to understand business architecture, review AI-generated code, or build architectural decision judgment."
---

# Design walkthrough

Trace one business case from trigger to outcome to judge one core design decision the reader can verify.

Work in the conversation and in the user's language. Give a complete, non-blocking walkthrough by default. Use **guided mode** only when the user asks to work through it together, be quizzed, or hold the answer. Write a design document only when asked. Treat implementation as a separate request.

## Investigate

Complete this investigation before writing the answer. Report only what supports the judgment.

1. **Map the context and pick one case.** Identify the lifecycle states and the boundaries the case crosses. State who acts, what starts the case, and what business fact shows success. Name the rule that decides the outcome.
2. **Choose the entry point and label evidence.** For a proposal, start in business terms and trace into the existing code it joins. For existing code or an AI coding diff, start at a real entry point. Read callers, writers, and effects past the edited lines. Separate stated requirements, behavior observed in code, and open business decisions.
3. **Trace ownership and boundaries.** Find who decides the outcome and who controls the data or external effect. Check whether business decisions stay separate from I/O, such as database writes or API calls. Where the case crosses a boundary, check whether the downstream boundary relies on an explicit business fact or couples to an upstream internal model.
4. **Check guarantees, bypass paths, and AI diff compromises.** Inspect what enforces the rule: types, boundary checks, conditional transitions, or async recovery. Check paths that can bypass it: competing writes, repeated calls, side effects before state commit, or failures after state change. On an AI coding diff, also check for rules leaked into outer entry layers (controllers or UI) and optional fields or boolean flags that allow illegal states.
5. **Compare against the simplest plausible alternative.** Pick one nearby case that differs in one business fact. Use a real case when available; label a hypothetical case as such. Trace both cases through the proposed design and the simplest alternative. Identify what changes together, what business change would flip the decision, and whether each part is low-reversibility (hard to change after shipping, such as persisted state, write order, or public contracts) or high-reversibility (local internal refactor).
6. **Pick one observable check.** Choose one test scenario, type check, or diff inspection that exposes a broken rule, along with its expected outcome.

Stop once the evidence supports one clear, verifiable design judgment. Keep any secondary flaw as a one-line side note instead of turning the walkthrough into a multi-bug checklist.

## Blueprint visual grammar

Share the exact same Mermaid visual grammar as `shape` so blueprints and walkthroughs read as one design system. Stay at design-blueprint altitude: trace abstract decisions, state writes, and side effects instead of line-by-line code dumps, SQL clauses, or HTTP glue.

Use Mermaid for all diagrams and follow this four-step procedure:

1. **Select only the case-scoped views this walkthrough needs.**
   - **C4 boundary map (`flowchart LR`)**: scope to 4 to 7 nodes around the case (actors, system `subgraph`, owners, stores, external systems, and current flows).
   - **Lifecycle (`stateDiagram-v2`)**: include only when the case depends on state transitions (4 to 7 states).
   - **Current flow and competing path (`sequenceDiagram`)**: trace the current code, proposal, or AI diff; interleave competing calls in the same timeline when a race exists.
   - **Recommended flow (`sequenceDiagram`)**: reuse the exact same boundary participant labels from step 2 so the structural change aligns column-for-column.

2. **Map abstractions and evidence anchors.**
   - Use domain names in C4 and Lifecycle diagrams; never mix file paths into them.
   - When tracing real code or an AI diff, attach `(file:line)` anchors to `sequenceDiagram` participant labels (such as `participant Entry as Entry (orders-controller.ts:24)`).
   - Keep failure notes (`! bypass:` or `! race:`) on `Note over` lines directly beside the offending call.

3. **Build in fixed reading order with Notion light semantics and clear labels.**
   - **C4 (`flowchart LR`)**: flow left-to-right from actors through the system `subgraph` to external systems, with cylinder `[(...)]` stores.
   - **Lifecycle (`stateDiagram-v2`)**: flow from `[*]` through active states to terminal outcomes.
   - **Walkthrough flows (`sequenceDiagram`)**: order participants left-to-right from caller to store or external system. Highlight bypass or race segments with Notion light red `rect rgb(253, 235, 236)` and `Note over`. Highlight guarded atomic transitions with Notion light blue `rect rgb(231, 243, 248)` and async recovery or settlement with Notion light green `rect rgb(237, 243, 236)`.
   - **Notion light semantic palette** (same as `shape`):
     - `owner` / active state: `fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D`
     - `store`: `fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00`
     - `ext`: `fill:#F1F1EF,stroke:#9B9A97,color:#37352F`
     - `risk` / stop state: `fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A`
     - `safe` / done state: `fill:#EDF3EC,stroke:#448361,color:#1D3B2A`
   - **Bilingual labels and captions**: when writing in a non-English language while keeping English domain or code identifiers, add short inline translations (`Orders (订单域)`) or place a concise one-line caption directly below the diagram explaining the English terms.

4. **Check rendering guardrails and readability.**
   - Quote labels that contain spaces, punctuation, parentheses, arrows, or CJK text.
   - Avoid semicolons (`;`) inside `sequenceDiagram` messages and `Note` lines because Mermaid parses `;` as a line break.
   - Avoid experimental `C4Context` macro syntax; use standard `flowchart LR` with `subgraph`.
   - Omit HTML tags (such as `<br/>`) inside diagram labels.
   - Keep every diagram compact enough to scan in one pass.

Keep data shape contrasts in clean DMMF `text` notation (`Record = { field: Type }`, `Union = | A | B { field: Type }`), preserving real field and type names from the codebase when reviewing existing code or diffs.

## Present the walkthrough

Let diagrams carry flow and structure; let prose explain only ownership, trade-offs, flip conditions, and business premises. Use the project's business terms and explain design terms through the decisions they support.

Follow these five stops in order:

### 1. Coordinate map and core decision

Open with a case-scoped Mermaid C4 map (`flowchart LR`) and Lifecycle (`stateDiagram-v2`, when stateful) around the case. Then state in one sentence the single design decision this walkthrough examines. Avoid dumping the whole repository or jumping straight into line-level details.

Example:

```mermaid
flowchart LR
  Customer(["Customer"])
  Warehouse(["Warehouse"])
  Payment["Payment"]:::ext

  subgraph Platform["Order Platform"]
    Entry["Entry"]
    Shipping["Shipping"]
    Orders["Orders (Domain Owner)"]:::owner
    OrderStore[("OrderStore")]:::store
  end

  Customer -->|"CancelOrder"| Entry
  Warehouse -->|"ShipOrder"| Shipping
  Entry -->|"overwrite Order state (current)"| OrderStore
  Entry -->|"trigger refund (current)"| Payment
  Shipping -->|"overwrite Order state (current)"| OrderStore

  classDef owner fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef store fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00
  classDef ext fill:#F1F1EF,stroke:#9B9A97,color:#37352F
```

```mermaid
stateDiagram-v2
  [*] --> Paid
  Paid --> Shipped : ship
  Paid --> Cancelled : cancel / emit RefundRequested
  Shipped --> [*]
  Cancelled --> [*]

  classDef active fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D
  classDef done fill:#EDF3EC,stroke:#448361,color:#1D3B2A
  classDef stop fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A
  class Paid active
  class Shipped done
  class Cancelled stop
```

Core decision: whether `Entry` can check order status and trigger refund before persisting `Cancelled`, or whether `Orders` must guard the transition atomically and decouple refund execution.

### 2. Current flow, bypass points, and reusable lens

Trace the current code, proposal, or AI diff in a Mermaid `sequenceDiagram`. When another path competes with it, interleave that competing path on the same timeline so the race order is visible. Put `file:line` anchors on participant labels when reading real code, highlight offending steps in Notion light red `rect rgb(253, 235, 236)`, and put `! bypass:` or `! race:` annotations on `Note over` lines. End with one short **Reusable check.** line.

Example:

```mermaid
sequenceDiagram
  participant Entry as Entry (orders-controller.ts:24)
  participant Shipping as Shipping (shipping-service.ts:44)
  participant OrderStore as OrderStore
  participant Payment as Payment

  Note over Entry,OrderStore: Start state: Paid
  Entry->>OrderStore: 1. load Order (Paid)
  rect rgb(253, 235, 236)
    Note over Entry: ! bypass: rule leaked to outer entry layer, repeat cancel passes too
    Entry->>Payment: 2. trigger refund before state commit
    Note over Entry,Payment: ! bypass: external side effect runs before state commit
  end
  Note over Shipping,OrderStore: Competing path: ShipOrder (concurrent)
  Shipping->>OrderStore: 3. load Order (Paid, stale snapshot)
  Shipping->>OrderStore: 4. overwrite state to Shipped
  rect rgb(253, 235, 236)
    Entry->>OrderStore: 5. overwrite state to Cancelled (unconditional)
    Note over Entry,OrderStore: ! race: overwrites Shipped -> order ends up Shipped and Refunded
  end
```

**Reusable check.** Check whether state rules leaked into an outer entry layer and whether any external side effect runs before state commits.

### 3. Guided mode pause (only when requested)

In default mode, skip this step and continue without pausing so you do not break the reader's flow. In guided mode, stop after step 2, ask one focused decision question, and reveal steps 4 and 5 after the user answers.

Example (guided mode only):

> To stop both concurrent overwrites and duplicate refunds, which boundary should own the status transition, and in what order should state commit and refund run?

### 4. Recommended flow, data contrast, and decision scale

Draw the recommended flow as a Mermaid `sequenceDiagram` using the exact same boundary names as step 2 so the structural change is immediate. When a data shape is part of the decision, add a short before/after DMMF `text` contrast instead of describing fields in prose.

Example:

```mermaid
sequenceDiagram
  participant Entry as Entry
  participant Orders as Orders (Domain Owner)
  participant OrderStore as OrderStore & Outbox
  participant Refunds as Refunds
  participant Payment as Payment

  Entry->>Orders: 1. validate request -> CancelOrder
  rect rgb(231, 243, 248)
    Orders->>OrderStore: 2. verify ownership + conditional Paid -> Cancelled
    alt state changed
      OrderStore-->>Orders: 0 matched
      Orders-->>Entry: reject AlreadyShipped | AlreadyCancelled
    else matched
      OrderStore-->>Orders: commit Cancelled + RefundRequested (same transaction)
    end
  end
  rect rgb(237, 243, 236)
    OrderStore->>Refunds: 3. consume RefundRequested
    Refunds->>Payment: trigger refund idempotently
  end
```

```text
// Before: flat optional fields allow illegal state (Shipped with refundState)
Order = {
  status:       Paid | Shipped | Cancelled
  cancelledAt?: Timestamp
  refundState?: Pending | Settled
}

// After: discriminated state union limits refund fields to Cancelled only
OrderState =
  | Paid
  | Shipped
  | Cancelled { cancelledAt: Timestamp, refundState: Pending | Settled }
```

Follow with one structured decision card covering four points (one to two sentences each):

- **Choice over simpler alternative**: why the chosen design fits the nearby case better, or why the simpler design is enough for now.
- **Reversibility**: separate low-reversibility parts (fix now) from high-reversibility parts (safe to defer).
- **Flip when**: the concrete business change that would reverse this judgment.
- **Premise** (optional, non-blocking): when an open business decision affects implementation, state each branch and its resulting design so the user can decide without another round.

Example:

**Move status transition into `Orders` and decouple refund via outbox** `[low-reversibility: write order]` `[high-reversibility: type split]`
- Choice over simpler alternative: an in-controller check handles single-threaded happy paths, yet fails under concurrent shipment or post-refund save failure; owning transitions in `Orders` closes both races at one boundary.
- Reversibility: conditional transition and commit-before-refund order are low-reversibility (fix before shipping); splitting `Order` into separate top-level state types is high-reversibility (defer for now).
- Flip when: split `Order` into top-level state types once multiple callers repeat `Cancelled` plus `refundState` checks; call refund synchronously only if the business requires blocking cancellation on provider uptime.
- Premise: if refund timeout after cancellation allows async retry, enqueue `RefundRequested` atomically with `Cancelled`; if the business requires synchronous failure, call refund synchronously and route post-commit failures to compensation.

### 5. Verification and invariant

Close with a 1-row invariant table matching `shape`, followed by an observable check and an optional one-line side note:

- **Invariant table**: `Invariant | Owner | Mechanism | Bypass guard`.
- **Observable check**: one concrete test, type check, or diff inspection with expected outcome, evidence source (`code read`, `check run`, or `proposal trace`), and any search limit.
- **Side note** (optional, 1 line): any deferred secondary risk spotted during tracing.

Example:

| Invariant | Owner | Mechanism | Bypass guard |
|---|---|---|---|
| Paid orders cannot be both shipped and cancelled/refunded | Orders | Conditional transition + transactional outbox | Only `Orders` writes order state; refund runs only from committed `RefundRequested` |

**Observable check.** Run `CancelOrder` and `ShipOrder` concurrently on one `Paid` order and expect one success, one rejection matching the winning state, and zero refunds if shipment wins. Evidence: `code read` (`orders-controller.ts:24`, `shipping-service.ts:44`); dynamic or background job callers outside `src/` were not searched.

**Side note.** `Entry` also lacks caller-ownership validation on `CancelOrder`, which should move behind `Orders` in the same change.
