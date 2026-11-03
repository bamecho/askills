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

Group behaviors that share a path; preserve meaningful differences. A row may cross several modules. Do not add product behavior to fill the table.

For existing code, identify which paths change, which contracts remain compatible, and which neighboring callers must stay isolated. Explain the effect of the shared edit on each distinct caller; avoid listing every reachable file.

## Structure and data

Draw the relevant modules and label the arrows as imports, calls, or events. Identify which parts are reused, changed, or new. Explain responsibilities and dependency rules that the drawing cannot show. Identify where parts are constructed and connected when this is a consequential integration choice.

Explain the decisive grouping in plain language: which behavior or invariant puts these operations together, and which independent responsibility or dependency justifies a boundary. Link to the decisions below if they already contain that explanation.

Define the key types, identities, relationships, and legal states. Reference existing types where sufficient. Include fields that affect decisions, correctness, or boundaries. Explain conversions between representations, including who validates them and how invalid input is reported.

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

For a new or changed public interface, include a concise caller sketch showing inputs, invocation, and outcome handling. Several callers with the same usage can share a sketch; show differences that change policy or effects. Label sketches as proposed; cite an existing caller only when it actually exists.

## Execution walkthrough

Trace a representative behavior through the named modules and operations. Add failure or competing-action paths where they affect the structure. Use a sequence or state diagram when order matters. Every step must agree with the contracts and ownership above.

| Invariant or established constraint | Enforcement point | Observable check for later implementation |
|---|---|---|
| What must remain true | Module / operation / mechanism | Scenario and expected result |

## Consequential decisions

For each real tradeoff, explain the constraint, the choice it favors, the consequence and cost accepted, and the viable alternative rejected. Omit alternatives when there was no consequential choice. Avoid repeating the summary or describing speculative extension points.

Record compatibility behavior that must survive the change. A detailed rollout plan belongs to implementation planning.

## Readiness

State whether the completion review passed. List unresolved decisions with their consequences and missing information. Separate architecture blockers from private implementation choices that can safely remain open.

Do not include implementation order, tickets, function bodies, approval metadata that has not been supplied, or unrun test results.
