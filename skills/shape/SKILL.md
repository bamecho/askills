---
name: shape
description: "Turns agreed requirements into a code design before implementation: the workflow, the business rules, who guarantees each rule, the types, and the contracts. Use before AI coding when a change adds or alters state, rules, data shapes, interfaces, or module boundaries. Skip routine edits whose structure is settled."
---

# Shape: Design code before implementation

Turn agreed behavior into a design that an implementer can follow without inventing structure. The design answers one question for every business rule: who guarantees it, and with what. Types, contracts, and module boundaries follow from those answers.

Write one design document in `docs/design/NN-slug.md`, in the user's language. Use the next unused number, or update the existing document for the same change. Stop after the document. Do not implement it or create tickets.

## Scope

Take the requirements and the chosen product solution as inputs. Do not reopen them. If a missing product decision would change the design, ask one focused question, mark the dependent parts provisional, and continue with the rest.

If the structure is already settled, say so in a few sentences and skip the document. If the user still asks for one, describe the settled design without inventing alternatives.

## Method

### 1. Write the workflow and the rules

For each behavior, write a workflow in business terms:

```text
Workflow: Cancel order
  triggered by:  customer requests cancellation
  input:         order id, customer id
  success:       OrderCancelled, refund requested
  rejections:    order already shipped; order not found
  side effects:  refund through the payment provider; email to customer
```

Then list the rules the workflow must keep. Name each rule with a short label, such as `R1`, so later sections can refer to it. Rules come in two kinds:

- A **transition rule** limits which changes are allowed. Example: an order cannot be cancelled after it ships.
- An **invariant** must hold at every moment, whatever operation ran last. Example: an order total equals the sum of its lines.

Write three to five concrete scenarios, including at least one "what if": two actions at the same time, a repeated request, or a side effect that fails after the state changed. These scenarios drive step 6.

Name things with the business's words. When a noun appears, ask whether it is a fact, a stage of a lifecycle, or a request. If one word means two things to two groups of users, model two things.

### 2. Trace the code the change touches

Skip this step for a new system with no code to integrate.

Start from the entry point that the behavior uses. Follow it through validation, the decision, the write, and any external effect. For each rule, find where the current code enforces it, and look for writers that reach the same data without passing that point. Before you change a public contract, find its callers. Record search limits, because finding no references does not prove there are no consumers.

If the change depends on lifecycle rules whose writers are unknown or spread across files, delegate the trace. Tell a subagent to read the sibling skill `discovering-state-machines/SKILL.md`, resolved relative to this file, and send it the behavior, the rules, known entry points, and your questions. Use its cited findings as evidence. If you cannot delegate, trace only what the rules need, and tell the user.

Cite existing code as `path:line` or `path:symbol`. Mark new modules and paths as **proposed**. Never invent existing code. If the code disagrees with an agreed requirement, record the conflict instead of changing the requirement.

### 3. Model the facts and states

Write the data with AND and OR before you write code types:

```text
Order = OrderId AND CustomerId AND list of OrderLine AND Total
OrderState = AwaitingShipment OR Shipped (with TrackingNumber) OR Cancelled (with CancelledAt)
```

- Make each OR case carry only the data that is legal in that case, so a `Shipped` order without a tracking number cannot be built.
- Separate untrusted input from validated values. Name the boundary where input becomes a validated value and the error it returns.
- Separate source facts from derived values. A total that is computed from lines does not need to be a second writable field. If it is stored, say what keeps it equal to the lines.
- Split a lifecycle stage into its own type only when callers repeatedly need what that stage promises. If a state only changes a label, a status field is enough.
- Wrap a primitive in its own type only when a rule applies to it or two values are easy to confuse, such as two ids.

For a lifecycle, also write each transition: the state it accepts, the input it needs, and the state it produces. Name the rejection for every other state.

```text
ship:   AwaitingShipment AND TrackingNumber -> Shipped
cancel: AwaitingShipment -> Cancelled
ship or cancel in any other state -> AlreadyShipped or AlreadyCancelled
```

When a stage has its own type, write its transition as a pure function that accepts only that stage, such as `ship(order: AwaitingShipmentOrder, tn: TrackingNumber): ShippedOrder`. The public operation in step 5 loads the data, checks it into a state type, rejects the other states, calls the transition, and saves the result. Step 4 decides how that save stays correct when another update races it.

Write the types in the project's language and follow its conventions.

### 4. Give every rule a guarantee

For each rule, choose its owner and its mechanism. Each mechanism stops different failures:

- A **type** stops code in the same program from building an illegal value or making an illegal call. Data loaded from storage or input does not carry that guarantee, so it needs a check when it enters.
- A **check in the owning module** covers every caller that goes through the owner. It does not stop code that writes the data directly.
- A **storage constraint, transaction, or conditional write** stops two updates from racing each other. It does not cover effects outside that store, such as an email or a payment.
- A **retry, outbox, or compensation** handles a side effect that fails after the state changed. It needs an owner who notices the failure.

Then derive the boundaries:

- Data that one rule keeps consistent belongs to one owner, and one write or transaction changes it. In domain-driven design this is an aggregate.
- Other modules hold ids, not copies, and change the data only by calling the owner.
- Separate a responsibility only when it changes for a different reason, such as an external format or a payment provider. A sequence of steps does not need a module per step.
- Reuse an existing module when its inputs, effects, and guarantees match. A matching name is not enough.

Record the result as one short paragraph per rule. Say who owns the rule, which mechanism keeps it, the exact place that enforces it, and why no other path can skip that place. If you cannot name the enforcing place, the design does not yet keep that rule.

When two placements are both plausible, compare them with one scenario. Say what each one makes callers responsible for and what it costs, then choose.

### 5. Write the contracts as signatures

For each operation that a caller uses, write its signature before its body:

```typescript
type CancelOrder = (cmd: CancelOrderCommand) =>
  Promise<Result<OrderCancelled, AlreadyShipped | OrderNotFound | Conflict>>;
```

- The input is a command. The success value is what happened. The error type lists the business rejections that the caller must handle.
- Let unexpected failures, such as a lost database connection, stay exceptions unless the business reacts to them.
- Pass external dependencies, such as a payment client, in the signature or the constructor, so the reader sees them.
- Show one caller that gets the inputs, calls the operation, and handles each result. If the caller must repeat the owner's checks or call private steps in order, move that work behind the boundary.

### 6. Walk the scenarios

Walk each scenario from step 1 through the design. At each step, name the module, the operation, the data before and after, and the rule that holds. Cover:

- the normal path;
- an invalid input or a rejected transition;
- two actions on the same data at the same time;
- a side effect that fails after the state changed;
- an existing caller that must stay unaffected, if code exists.

A walkthrough that needs a module, field, or decision that the design does not have is a gap. Fix the design and walk the scenario again.

### 7. Write the document

Use [design-doc-template.md](references/design-doc-template.md). Read [worked-example.md](references/worked-example.md) for a complete design at the expected level of detail. Its names and paths are illustrative.

Write in prose, and follow one case through the design so the reader sees why each part exists. Do not use tables. Use code blocks for workflows, data, types, and signatures. Keep a small design short. Use one name per concept in every section. Explain each consequential choice once as constraint → choice → cost.

Mark the document **Ready for implementation** only when all of these are true:

- every behavior maps to an entry point, an owner, a contract, and an outcome;
- every rule has an owner, a mechanism, and an enforcement point, and its bypass paths are checked;
- every scenario walks through without a missing part;
- no open question could change ownership, a contract, stored data, or compatibility.

Otherwise mark it **Provisional**, and name the open decision, the parts it affects, and what would settle it.

If the user wants an HTML page, render the document with the `answer-me-with-html` skill.

## Revising a design

Correct facts from code evidence. When a constraint changes, update every affected rule, type, contract, and scenario together. A wording change does not need another code trace.
