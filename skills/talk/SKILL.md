---
name: talk
description: "Turns rough ideas into explicit, checkable functional requirements through a draft-first requirements brief. Use when aligning on what to build, scope boundaries, business rules, and concrete acceptance scenarios before design or implementation."
---

# Talk

Align with the user on explicit functional requirements before design or implementation begins. Produce a concrete requirements brief that the user can verify in one pass. A downstream design skill such as `shape` should be able to use it directly.

## Scope and boundaries

- **Focus on observable behavior and business rules.** Define what the system must do, for whom, and under what rules. Include user-observable experience floors, such as offline use or undoable deletes. Write from the perspective of the user or external caller, not in terms of tables, endpoints, or modules.
- **Stay out of architecture and engineering trade-offs.** Do not compare technical approaches or recommend architectures. Do not design engineering trade-offs for storage, caching, scaling, concurrency, fault tolerance, or infrastructure cost. Leave those choices to downstream design skills such as `shape`.
- **Record external limits without designing them.** If the user or existing system sets a hard limit, such as compliance, compatibility, or a deadline, record it as an external constraint. Do not open an engineering trade-off discussion around it.
- **Draft first, revise by exception.** Do not interview the user round by round like `grilling`. Put a concrete requirements draft on the table in the first turn. Let the user correct specific items instead of answering a queue of questions.

## Gather facts first

For existing systems, read relevant docs and code before drafting. Cite verified current behavior with `path:line`. Keep what the system does today separate from what the user wants to change. Never ask the user for facts that the repository already answers.

## Output structure

Write in the user's language. Deliver the brief in the conversation by default. Write a requirements file only when the user asks for one. Omit empty sections rather than writing placeholders.

1. **Goal and scope.** State who needs what outcome and why in one sentence. Follow with explicit **In scope** and **Out of scope** lists. Naming what stays out of scope stops later work from silently adding features.
2. **Main flow.** Show the end-to-end happy path in 3 to 5 plain steps from start to finish. When the starting idea is abstract, this skeleton lets the user verify the overall direction before checking details.
3. **Key terms.** Omit when no term is ambiguous. Write one-sentence definitions for business words that could carry two meanings, such as whether a 7-day refund window starts at payment or delivery.
4. **Core scenarios and examples.** List concrete normal paths plus key boundary and rejection paths. State each scenario as a specific situation and its externally observable outcome so any mismatch stands out immediately. Avoid abstract summaries like "handle invalid input".
5. **External constraints.** Omit when none exist. Record hard limits stated by the user or enforced by existing systems. Record facts only.
6. **Assumed defaults and open calls.**
   - **Assumed defaults.** List sensible business defaults you chose to keep the draft complete. State each plainly so the user can flip it in one sentence. Never hide a guess inside settled requirements.
   - **Open calls.** List at most 1 to 3 items and omit when none block. Include only business forks where a wrong guess changes product direction. Show the concrete options and what each changes.

### Example scenario block

- **Normal refund.** A customer requests a full refund 3 days after delivery. The system accepts the request and marks the order as refund pending.
- **Window expired.** A customer requests a refund 8 days after delivery. The system rejects the request and states that the 7-day window has closed.
- **Duplicate request.** A refund is submitted for an order already pending refund or refunded. The system rejects it and creates no second refund.
- **Unshipped order.** A customer requests a refund after payment and before shipment. The system cancels the order and starts a full refund.

## Revise and lock the baseline

- On follow-up corrections, state only what changed and update affected scenarios or assumptions. Do not repeat settled sections.
- When the user changes a premise, remove dependent requirements that no longer fit instead of patching exceptions onto them.
- Once the user confirms the requirements, output a clean **Agreed Requirements** baseline. Strip out process chatter and resolved open calls so the brief feeds cleanly into `shape` or implementation.
