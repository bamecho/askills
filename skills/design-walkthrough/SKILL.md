---
name: design-walkthrough
description: "Traces one business case through existing code, a design proposal, or an AI coding diff using compact text flow diagrams to judge types, contracts, and module boundaries. Use to understand business architecture, review AI-generated code, or build architectural decision judgment."
---

# Design walkthrough

Trace one business case from trigger to result to judge one core design decision the reader can verify.

Work in the conversation and in the user's language. Give a complete, non-blocking walkthrough by default. Use **guided mode** only when the user asks to work through it together, be quizzed, or hold the answer. Write a design document only when asked. Treat implementation as a separate request.

## Investigate

Complete this investigation before writing the answer. Report only what supports the judgment.

1. **Map the context and pick one case.** Identify the lifecycle states and the modules the case crosses. State who acts, what starts the case, and what business fact shows success. Name the rule that decides the outcome.
2. **Choose the entry point and label evidence.** For a proposal, start in business terms and trace into the existing code it joins. For existing code or an AI coding diff, start at a real entry point. Read callers, writers, and effects past the edited lines. Separate stated requirements, behavior observed in code, and open business decisions.
3. **Trace ownership and boundaries.** Find who decides the outcome and who controls the data or external effect. Check whether business decisions stay separate from I/O, such as database writes or API calls. Where the case crosses a module boundary, check whether the downstream module relies on an explicit business fact or couples to an upstream internal model.
4. **Check guarantees, bypass paths, and AI diff compromises.** Inspect what enforces the rule: types, runtime checks, conditional writes, or async recovery. Check paths that can bypass it: competing writes, repeated calls, side effects before state is saved, or failures after state changes. On an AI coding diff, also check for rules leaked into outer entry layers (controllers or UI) and optional fields or boolean flags that allow illegal states.
5. **Compare against the simplest plausible alternative.** Pick one nearby case that differs in one business fact. Use a real case when available; label a hypothetical case as such. Trace both cases through the proposed design and the simplest alternative. Identify what changes together, what business change would flip the decision, and whether the choice is low-reversibility (hard to change after shipping, such as persisted state, write order, or public contracts) or high-reversibility (local internal refactor).
6. **Pick one observable check.** Choose one test scenario, type check, or diff inspection that exposes a broken rule, along with its expected outcome.

Stop once the evidence supports one clear, verifiable design judgment. Keep any secondary flaw as a one-line side note instead of turning the walkthrough into a multi-bug checklist.

## Present the walkthrough

Use compact `text` diagrams by default so the reader sees the flow without simulating it mentally. Let prose explain only what the diagram cannot show: ownership, trade-offs, flip conditions, and business premises. Use the project's business terms and explain design terms through the decisions they support.

Use Mermaid only when the user asks for it or requests a standalone document. When writing Mermaid:

- Use `flowchart LR` or `stateDiagram-v2` for lifecycles and boundaries, and `sequenceDiagram` for call order and competing paths.
- Keep each diagram to 4-7 nodes or participants so it stays scannable.
- Quote node labels that contain spaces, parentheses, brackets, or operators, such as `paid["paid (awaiting shipment)"]`. Avoid HTML tags and avoid colons in `participant` aliases.

Follow these five stops in order:

### 1. Global coordinate map and core decision

Open with a 3-to-5 line `text` map showing the business lifecycle and module boundaries around the case. Then state the single design decision this walkthrough examines. Avoid dumping the whole repository or jumping straight into line-level details.

Example:

```text
Lifecycle: created -> paid -> shipped
                           -> cancelled -> refund

Boundaries:
  orders-controller (HTTP) -> order-service (owns status rule) -> paymentClient (refund)
  shipping-service  (ship) -> order-service
```

### 2. Current flow, bypass points, and reusable lens

Draw how the current code or AI diff runs in a compact `text` diagram. Put `file:line` anchors and failure annotations directly on the steps. When another path competes with it, draw both paths in the same block. End this section with one short line naming the reusable check questions the reader can apply next time.

Example:

```text
Current AI diff (initial state: paid)

[Customer cancel] orders-controller.ts:24
  |- 1. read order (paid)
  |- 2. check status !== 'shipped'    <- rule leaked to controller; repeat cancel passes too
  |- 3. paymentClient.refund()        <- side effect before save; failed save refunds without cancelling
  `- 4. orderRepo.save(cancelled)     <- unconditional overwrite

Concurrent path:
[Warehouse ship] shipping-service.ts:44
  |- 1. read order (paid)             <- same stale snapshot
  `- 2. orderRepo.save(shipped)       <- overwritten by step 4 above -> shipped AND refunded
```

> Reusable check: Ask whether rule checks leaked into an outer entry layer and whether external side effects run before state is saved.

### 3. Guided mode pause (only when requested)

In default mode, skip this step and continue without pausing so you do not break the reader's flow. In guided mode, stop after step 2, ask one focused decision question, and reveal steps 4 and 5 after the user answers.

Example (guided mode only):

> To stop both concurrent overwrites and duplicate refunds, which module should own the status check, and in what order should the database save and refund run?

### 4. Recommended change, comparison, and decision scale

Draw the changed flow in a second `text` diagram using the same labels so the difference is immediate. When a type or contract shape is part of the decision, add a 2-to-4 line code contrast instead of describing fields in prose.

Example type contrast:

```ts
// Flat optional fields allow illegal states (status: 'shipped' with refundStatus: 'done')
type Order = { status: 'paid' | 'shipped' | 'cancelled'; cancelledAt?: Date; refundStatus?: 'pending' | 'done' }

// Split states limit refund fields to cancelled orders only
type Order = PaidOrder | ShippedOrder | (CancelledOrder & { cancelledAt: Date; refundStatus: 'pending' | 'done' })
```

Then state four short points:

- **Choice over the simplest alternative**: why the chosen design fits the nearby case better, or why the simpler design is enough for now.
- **Flip condition**: what concrete business change would reverse this judgment.
- **Reversibility**: which part is low-reversibility (fix now) and which part is high-reversibility (safe to defer).
- **Business premise (non-blocking)**: when an open business decision affects implementation, state each branch and its resulting design so the user can decide without another round.

Example:

> - **Flip condition**: Split `Order` into separate state types once multiple callers repeat `if (order.status === 'cancelled' && order.refundStatus)`.
> - **Reversibility**: Write order and conditional updates are low-reversibility (fix before shipping); splitting `Order` is high-reversibility (defer for now).
> - **Business premise**: If refund timeout after cancellation allows async retry, enqueue an outbox job after the save; if the business requires synchronous failure, call refund synchronously and route failures to compensation.

### 5. Verification and invariant takeaway

Close with three brief items:

- **Observable check**: one concrete test, type check, or diff inspection with the expected result. State whether each finding came from reading code, running a check, or tracing a proposal, and note any search limit that affects the judgment.
- **Architectural invariant** (1-2 lines): the business rule, its owning module, and the mechanism that enforces it.
- **Side note** (optional, 1 line): any secondary risk spotted during tracing that is intentionally deferred.
