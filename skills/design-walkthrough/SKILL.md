---
name: design-walkthrough
description: "Traces one business case through existing code, a design proposal, or an AI coding diff using C4 boundary maps, flow diagrams, and DMMF data contrasts to judge types, contracts, and module boundaries. Use to understand business architecture, review AI-generated code, or build architectural decision judgment."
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

Share the exact same visual grammar as `shape` so blueprints and walkthroughs read as one design system. Stay at design-blueprint altitude: trace abstract decision, state-write, and effect steps rather than line-by-line code dumps, SQL clauses, or HTTP glue.

Use `text` diagrams by default with these fixed primitives so walkthroughs render identically in terminals, editors, diffs, and Markdown viewers. Never draw ASCII boxes or directory trees, never use `|-` or `` `- `` tree glyphs, and never align annotations with right-margin spaces because they break in CJK text:

- **`[C4: <System>]`**: a case-scoped layered C4 map showing `Actors`, `Inside system` (tag each item as `[Container]`, `[Domain Owner]`, `[Component]`, or `[Store]`), `External systems` (omit when none), and `Flows` (`Source -> Target: what crosses the boundary`), kept to 4 to 7 nodes around the case (domain names, not file paths).
- **`[Lifecycle]`**: pure state transitions using `StateA --(trigger)--> StateB` and `--(event)-->` (4 to 7 nodes; never mix file paths or module lists here).
- **`[Current Flow: <Name>]`**, **`[Competing Path: <Name>]`**, **`[Recommended Flow: <Name>]`**: numbered abstract steps using `1. Boundary: step` (attach `(file:line)` only when tracing real code or an AI diff), indented `- condition -> outcome` for branches, and indented `! bypass:` or `! race:` for failures.

Use clean DMMF type notation for data shape contrasts (`Record = { field: Type }`, `Union = | A | B { field: Type }`), keeping real field and type names from the codebase when reviewing existing code or diffs.

Use Mermaid only when asked or when writing a standalone visual document: map `[C4: <System>]` to `flowchart LR` with `subgraph` boundaries and cylinder `[(...)]` stores (avoid experimental `C4Context` macro syntax), `stateDiagram-v2` for lifecycles, and `sequenceDiagram` for call order and races; quote labels with spaces, punctuation, or CJK text, and omit HTML tags.

## Present the walkthrough

Let diagrams carry flow and structure; let prose explain only ownership, trade-offs, flip conditions, and business premises. Use the project's business terms and explain design terms through the decisions they support.

Follow these five stops in order:

### 1. Coordinate map and core decision

Open with a case-scoped `[C4: <System>]` and `[Lifecycle]` `text` map around the case. Then state in one sentence the single design decision this walkthrough examines. Avoid dumping the whole repository or jumping straight into line-level details.

Example:

```text
[C4: Order Platform]
Actors:
  - Customer: submits order cancellation
  - Warehouse: submits shipment confirmation

Inside system:
  - Entry [Container]: handles cancel API requests
  - Shipping [Container]: handles shipment updates
  - Orders [Domain Owner]: owns order state and transitions
  - OrderStore [Store]: persists Order state

External systems:
  - Payment [External]: executes customer refunds

Flows:
  Customer -> Entry: CancelOrder
  Warehouse -> Shipping: ShipOrder
  Entry -> OrderStore: overwrite Order state (current)
  Entry -> Payment: trigger refund (current)
  Shipping -> OrderStore: overwrite Order state (current)

[Lifecycle]
Paid --(ship)---> Shipped
     --(cancel)-> Cancelled --(event)--> RefundRequested
```

Core decision: whether `Entry` can check order status and trigger refund before persisting `Cancelled`, or whether `Orders` must guard the transition atomically and decouple refund execution.

### 2. Current flow, bypass points, and reusable lens

Trace the current code, proposal, or AI diff in a `[Current Flow: <Name>]` block. When another path competes with it, add a `[Competing Path: <Name>]` block right below. Put `file:line` anchors on the boundary label when reading real code, and put failure annotations on indented `! bypass:` or `! race:` lines. End with one short **Reusable check.** line.

Example:

```text
[Current Flow: CancelOrder] (start: Paid)
1. Entry (orders-controller.ts:24): load Order (Paid)
2. Entry: check status !== Shipped
   ! bypass: rule leaked to outer entry layer; repeat cancel passes too
3. Entry -> Payment: trigger refund
   ! bypass: external side effect runs before state commit
4. Entry -> OrderStore: overwrite state to Cancelled
   ! bypass: unconditional write ignores concurrent changes

[Competing Path: ShipOrder] (start: Paid)
1. Shipping (shipping-service.ts:44): load Order (Paid, stale snapshot)
2. Shipping -> OrderStore: overwrite state to Shipped
   ! race: step 4 above overwrites Shipped -> order ends up Shipped and Refunded
```

**Reusable check.** Check whether state rules leaked into an outer entry layer and whether any external side effect runs before state commits.

### 3. Guided mode pause (only when requested)

In default mode, skip this step and continue without pausing so you do not break the reader's flow. In guided mode, stop after step 2, ask one focused decision question, and reveal steps 4 and 5 after the user answers.

Example (guided mode only):

> To stop both concurrent overwrites and duplicate refunds, which boundary should own the status transition, and in what order should state commit and refund run?

### 4. Recommended flow, data contrast, and decision scale

Draw `[Recommended Flow: <Name>]` using the exact same boundary labels as step 2 so the structural change is immediate. When a data shape is part of the decision, add a short before/after DMMF type contrast instead of describing fields in prose.

Example:

```text
[Recommended Flow: CancelOrder] (start: Paid)
1. Entry: validate request boundary -> CancelOrder
2. Orders: verify ownership and conditional transition Paid -> Cancelled
   - state changed -> reject AlreadyShipped | AlreadyCancelled
   - matched -> commit Cancelled + RefundRequested (same transaction)
3. Refunds: consume RefundRequested -> trigger refund idempotently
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
