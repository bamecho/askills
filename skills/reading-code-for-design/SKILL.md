---
name: reading-code-for-design
description: "Walks through a business case to judge which module can guarantee a rule and how the design makes that guarantee. Use to assess a new system design, an implementation plan, or an AI coding diff."
---

# Reading code for design

Start with one business rule that must hold. Find who can guarantee it, then show how the interface, types, and behavior support that decision. Leave the reader with a design judgment they can verify.

Work in the conversation and in the user's language. Write a design document if the user asks for one. Treat implementation as a separate request.

## Investigate

Do this work before writing the answer. Report only what the answer needs.

1. State who acts, the starting data or state, and what the business expects to happen. Name the rule that must hold. Surface an unresolved business choice if the design depends on it.
2. Trace the operation from its entry point through the decision to the result, write, or external effect. In an existing system, use the real entry point or the nearby code a new feature will integrate with. In a new system, follow the proposed operations and modules. Sketch the relevant responsibilities if the design is still open.
3. Identify who can enforce the rule. Find which module controls the decision, the data, or the effect that matters to the case. Check which callers rely on the rule and who else can change the result. In an existing system, read past the edited lines to find those paths.
4. Show how the design expresses the rule. Use the interface to identify what a caller can request and what result it can rely on. Use the type to identify which values and data shapes the code permits. For a shared type or operation, name what it means to all its callers. For a state change, name the current state value and the type that represents it. Trace what triggers the change, which next state is allowed, and what the caller gets on rejection. For a query or calculation, trace the data source and the rule that produces the result.
5. Check whether the module can keep its promise. Trace another caller, an invalid transition, a failure, or a competing update if it could break the rule. For competing updates, see what happens if the state changes between the decision and the write or effect. When there is a real choice, explain which paths each design covers and what dependencies it adds. Prefer the simplest design that can enforce the rule.
6. Trace the same case through the proposed design or both sides of the diff. Pick one observable check that could reveal a broken rule. Say whether each finding comes from reading code, running a check, or tracing a proposal.

Stop when the evidence supports one design judgment the reader can verify.

## Walk the reader through the code

When the walkthrough visits several places, open with a one-line reading route. Use short labels separated by `→` that say what to look for. Link each existing stop to its source line or symbol. Name the proposed module or operation when there is no source yet. Add a second short route when another path changes the judgment.

Introduce one concrete case and the decision it raises. Start at the first stop and explain the current or proposed behavior in reading order.

Keep related sentences in the same paragraph and let the viewer wrap the text. At each stop, show what happens to the case and why it leads to the next stop. Put the source link next to the explanation when code exists. Explain terms through the decisions they help the reader make.

Once the reader has the evidence, explain who should guarantee the rule and what lets them keep that promise. Show what changes for the same case. Give one place to inspect in the diff or one scenario to run, with the result to expect. Mention an assumption or search limit where it affects the judgment.

Use prose by default. Let the case determine the length and headings. Include a diagram or quote code when the user asks for it.

## Example

An order system records shipping and cancellation as changes to order status. The business allows either action only while the order awaits shipment. The plan adds a status check to `cancelOrder()` before it saves. The file names and line numbers are illustrative.

> **Reading route** Read the order states (`order.ts:12`) → Follow cancellation (`orders.ts:61`) → Follow shipment (`orders.ts:95`) → Check the status write (`order-store.ts:34`)
>
> Start with an `Order` whose `status` is `AwaitingShipment`. The type `OrderStatus` permits that value, as well as `Shipped` and `Cancelled`. The two operations try to change the status of the same order to `Shipped` or `Cancelled`.
>
> Both operations can read `AwaitingShipment` before either one saves. If `shipOrder()` writes `Shipped` first, `cancelOrder()` can still write `Cancelled` based on its earlier read. The plan checks the status before calling a write that accepts any status.
>
> Have the order module make each change in a single write that succeeds only while the stored status is `AwaitingShipment`. The first write succeeds and the other operation returns a conflict. To check the design, run both operations against the same order. Expect exactly one success and a stored status that matches it.
