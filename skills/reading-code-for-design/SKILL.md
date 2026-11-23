---
name: reading-code-for-design
description: "Traces a business case from the trigger to the result and judges whether the types, contracts, and module boundaries fit. Use to understand a workflow in existing code or assess a proposed design, implementation plan, or AI coding diff."
---

# Reading code for design

Follow one business case from what starts it to what happens as a result. Use the case to explain one design decision the reader can verify.

Work in the conversation and in the user's language. Write a design document if the user asks for one. Treat implementation as a separate request.

## Investigate

Do this work before writing the answer. Report only what the answer needs.

1. Pick one case. State who acts, what starts the case, and what should happen. For a request to change something, say what business fact would show that it succeeded. Name the rule that decides the outcome. If a business term changes the outcome, find what fact or event makes it true.
2. Choose where to start. With a requirement or proposal, start in business terms and follow any existing code it must integrate with. Name proposed steps where the code is still open. With existing code or a diff, start at a real entry point or event. Reconstruct the case from callers, tests, and effects. Say which rules the requirement states and which you infer from current behavior. If a missing business decision could change the design, say what depends on it and make that part of the judgment conditional.
3. Trace the case through the decision to the result, write, or external effect. Find who makes the decision and who controls the data or effect that makes it real. Where the case crosses a boundary, identify the fact or contract that the next module relies on. Read past edited lines for callers or writers that may affect the rule.
4. Read the interface for what an operation needs and what it promises on success or rejection. Show where input is checked and what the next step can rely on after that check. Read the types for the data or state they permit. For state changes, trace what changes together and what follow-up work starts. For a query or calculation, trace the source and the rule that produces the result. Include the detail that explains the design choice.
5. When a type, shared operation, or module boundary is in question, choose a nearby case that differs in one business fact. Use a real case when available and label a hypothetical case as such. Trace both cases through the proposed design and the simplest plausible alternative. Show which data or actions differ, which rules the cases share, and which parts of the design would change together. Name the business difference that justifies the design choice.
6. Check where the guarantee holds and which paths can bypass it. For a type, show what a typed caller can construct or call. For a runtime check, trace which callers reach it. For competing updates, check what happens if the state changes before the write. When a consumer acts on a success event, trace when the fact becomes true and when it is reported. For follow-up work, check what a failure after the state change would leave behind when that affects the result. Focus on the failure that could change the judgment.
7. Trace the same case through the proposed design or both sides of the diff. Pick one observable check that could reveal a broken rule. Say whether each finding comes from reading code, running a check, or tracing a proposal.

Stop when the evidence supports one design judgment the reader can verify.

## Walk the reader through the code

When the walkthrough visits several places, open with a one-line reading route. Use short labels separated by `→` that say what to look for. Link each existing stop to its source line or symbol. Name the proposed module or operation when there is no source yet. Add a second short route when another path changes the judgment.

Introduce one concrete case in business terms and name the decision it raises. Start at the first stop and connect each important business fact to the current or proposed behavior that establishes it.

Keep related sentences in the same paragraph and let the viewer wrap the text. At each stop, explain what the case establishes and what the next step can rely on. Put the source link next to the explanation when code exists. Explain terms through the decisions they help the reader make.

Once the reader has the evidence, explain who should guarantee the rule and which parts of the design make that possible. If you compared two nearby cases, explain what business difference made the choice worthwhile. Show what changes for the same case. Give one place to inspect in the diff or one scenario to run, with the result to expect. Mention an assumption or search limit where it affects the judgment.

Use the project's business terms. Explain a design term when it helps the reader follow the case. Use prose by default. Let the case determine the length and headings. Include a diagram or quote code when the user asks for it.

## Examples

### Following a request to a business result

A customer submits an order. Order Intake checks whether each product is sellable during validation. The business treats the order as accepted once the save succeeds. Fulfillment starts work after learning that the order was accepted. The file names and line numbers are illustrative.

> **Reading route** Read the request (`orders-api.ts:18`) → Follow the product check (`place-order.ts:37`) → Find the acceptance step (`place-order.ts:64`) → Follow fulfillment (`fulfillment.ts:21`)
>
> The submitted form asks Order Intake to accept the order. Product Catalog supplies the sellable status and Order Intake makes the decision. The check returns a `ValidatedOrder` when the products pass. The save step can now rely on that check. After the order is saved, Order Intake publishes `OrderPlaced`. Fulfillment uses the order ID and lines from that event to start its work.
>
> Now make one product unavailable. The same check returns `ProductUnavailable`, which the interface reports to the caller. The order never reaches the save or publish step. This is why the interface needs a rejection result and Fulfillment depends on acceptance. To check the design, submit that form and expect a rejection, no new order, and no `OrderPlaced` event for it.

### Choosing how to represent a state

An order system must show a tracking number once an order is shipped. The plan adds an optional `trackingNumber` field to `Order`. The file names and line numbers are illustrative.

> **Reading route** Read the order shape (`order.ts:12`) → Follow shipment confirmation (`shipping.ts:40`) → Find the tracking view (`tracking.ts:18`)
>
> Follow the same order before and after shipment confirmation. Before confirmation, `AwaitingShipment` and an absent tracking number are valid together. After confirmation, `Shipped` promises that tracking is available. A type with a status field and an optional number also permits `Shipped` with a missing number. Callers that need the number must rely on a separate guarantee or handle its absence.
>
> When callers repeatedly need that promise, give `Order` separate `AwaitingShipmentOrder` and `ShippedOrder` cases. Let `confirmShipment()` accept an awaiting order and a validated tracking number, then return a `ShippedOrder`. A tracking view that accepts that case can use the number directly. When states only affect the displayed label, a status field is enough. To check the proposed type, try constructing a `ShippedOrder` without the number. Expect a type error.

### Enforcing a transition under competing updates

An order system records shipping and cancellation as changes to order status. The business allows either action only while the order awaits shipment. The plan adds a status check to `cancelOrder()` before it saves. The file names and line numbers are illustrative.

> **Reading route** Read the order states (`order.ts:12`) → Follow cancellation (`orders.ts:61`) → Follow shipment (`orders.ts:95`) → Check the status write (`order-store.ts:34`)
>
> Start with an `Order` whose `status` is `AwaitingShipment`. The type `OrderStatus` permits that value, as well as `Shipped` and `Cancelled`. The two operations try to change the status of the same order to `Shipped` or `Cancelled`.
>
> Both operations can read `AwaitingShipment` before either one saves. If `shipOrder()` writes `Shipped` first, `cancelOrder()` can still write `Cancelled` based on its earlier read. The plan checks the status before calling a write that accepts any status.
>
> Have the order module make each change in a single write that succeeds only while the stored status is `AwaitingShipment`. The first write succeeds and the other operation returns a conflict. To check the design, run both operations against the same order. Expect exactly one success and a stored status that matches it.
