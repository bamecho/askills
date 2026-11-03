# Design Document Template

Use the structure below, adapting it to the change. Replace the prompts with concrete content. Combine short sections and omit inapplicable subsections. Preserve the behavior mapping, structural decisions, contracts, walkthrough, and readiness judgment in an appropriate form.

# [Change name]

**Status:** Ready for implementation | Provisional
**Inputs:** Links to established requirements/solution, or specific conversation decisions.

## Design summary

Describe the selected structure and the main reason for it in a short paragraph. State the scope and relevant constraints. Reference existing code for current facts. Mark proposed code locations explicitly.

## Behavior to code

| Established behavior | Entry / caller | Responsible module and location | Contract / data | Outcome |
|---|---|---|---|---|
| A behavior from the inputs | Existing or proposed | Path and responsibility | Defined below or linked | Observable result |

Group behaviors that share a path; preserve meaningful differences. Do not add product behavior to fill the table.

## Structure and data

Draw the relevant modules and label the arrows as imports, calls, or events. Identify which parts are reused, changed, or new. Explain responsibilities and dependency rules that the drawing cannot show.

Define the key types, identities, relationships, and legal states. Reference existing types where sufficient. Include only fields that affect the design.

For stateful designs:

| State / fact | Authority accepting changes | Persistence / derived views | Access and lifecycle |
|---|---|---|---|
| Named state | Module and operation | Relationship to authority | Read/write and creation/cleanup rules |

## Contracts

For each important interface, show its signature or message shape and explain:

- Who calls it and under what conditions.
- What the inputs and outputs mean.
- What success guarantees and which effects have completed.
- What can fail and what state remains after failure.
- Applicable concurrency, ordering, duplicate, stale-result, and retry rules.

Include a concise caller sketch if it clarifies use. Label sketches as proposed; cite an existing caller only when it actually exists.

## Execution walkthrough

Trace a representative behavior through the named modules and operations. Add failure or competing-action paths where they affect the structure. Use a sequence or state diagram when order matters. Every step must agree with the contracts and ownership above.

| Invariant or established constraint | Enforcement point | Observable check for later implementation |
|---|---|---|
| What must remain true | Module / operation / mechanism | Scenario and expected result |

## Consequential decisions

For each real tradeoff, explain the choice, its reason grounded in current constraints, and the viable alternative rejected. Omit alternatives when there was no consequential choice. Avoid repeating the summary or describing speculative extension points.

Record compatibility behavior that must survive the change. A detailed rollout plan belongs to implementation planning.

## Readiness

State whether the completion review passed. List unresolved decisions with their consequences and missing information. Separate architecture blockers from private implementation choices that can safely remain open.

Do not include implementation order, tickets, function bodies, approval metadata that has not been supplied, or unrun test results.
