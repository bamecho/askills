---
name: shape
description: "Turns established requirements and a chosen solution into code design before implementation. Use when responsibilities, data structures, interfaces, execution flows, or module boundaries need design. Skip routine edits with an established structure."
---

# Shape: Design Code Before Implementation

Translate established behavior and constraints into a coherent code design. Output one design document in `docs/design/`, in the user's language. The reader should understand where each behavior lives, how the parts work together, and which decisions make that structure appropriate.

## Scope

Take the requirements and chosen product solution as inputs. Choose the code structure that implements them. Do not reopen product justification or invent missing product behavior.

Use for unresolved responsibilities, data structures, contracts, execution flows, or boundaries. An important design decision can exist inside one module. For a routine edit whose structure is already settled, explain briefly that no separate design is needed. If the user explicitly requests documentation, describe the settled design without inventing alternatives.

A design includes structural decisions, key types, contract semantics, and important execution rules. Function bodies, task lists, implementation scheduling, and rollout procedures belong to later work. Describe required compatibility and coexistence behavior when it constrains the architecture.

## Method

### 1. Establish the design inputs

Read the agreed requirements, solution, constraints, and relevant existing design documents. Identify the behaviors this change must implement and those it must preserve. Reference their source or quote the established conversation decision. Assign short labels only when they help cross-reference the design.

Separate known facts, proposed technical choices, and unresolved input. If missing product behavior would change the architecture, ask a focused question and keep dependent decisions provisional. Continue independent design work. Make ordinary technical choices yourself and explain consequential tradeoffs.

### 2. Trace the relevant code

Follow the affected entry points through callers, validation, operations, state, and external effects. Identify reusable paths, ownership, public contracts, allowed dependencies, and compatibility constraints. Read enough code to verify the important edges; do not treat every reachable module as affected.

Cite existing facts with `path:line` or `path:symbol`. Distinguish current behavior from the intended design. If they conflict, record the discrepancy rather than changing the agreed requirement to match the code.

For new code, inspect repository conventions and integration points where available. Mark new modules, paths, and caller sketches as **proposed**. Never invent existing call sites or line numbers. Use the number of caller examples needed to establish the contract, without a fixed quota.

### 3. Map behavior to structure

For each distinct behavior, connect:

`established behavior → entry point → responsible module → data/contract → execution path → observable outcome`

Reuse a path when multiple behaviors share it; record their differences. Place each responsibility in an existing or proposed module and name its code location. Define important data shapes, identities, relationships, and legal states before choosing operations. Keep types that do not affect boundaries or correctness for implementation.

Specify allowed dependency direction and distinguish imports from runtime calls or events in diagrams. For mutable state, identify the authority that accepts changes, the persistence mechanism, and any derived views. Read [state-ownership-guide.md](references/state-ownership-guide.md) when ownership, concurrency, or recovery affects the design.

Compare alternatives only for consequential unresolved choices. Use different constraints, such as preserving the existing boundary versus consolidating authority. Choose based on the agreed behavior, current code, hidden complexity, and cost. For independent complex alternatives, agents may explore separately if available; a single agent can make the same comparison. Do not require two full designs for every task.

Read [design-patterns.md](references/design-patterns.md) when choosing a boundary or abstraction. A pattern must solve a current design problem and fit the repository.

### 4. Define contracts and walk the flows

For each important boundary, specify the caller, input/output types, preconditions, effects, and success/error meaning. State what completion means. Add ordering, duplicate handling, stale-result rejection, cancellation, transaction, or recovery rules when applicable. Put each rule with the contract or flow it governs.

Walk representative scenarios through the proposed structure. Include the normal path and failures or competing actions that could change the design. At each step identify the responsible module, operation, data, and outcome. Locate enforcement of each invariant, meaning a rule that must remain true.

Use the walkthrough to find missing responsibilities, incompatible interfaces, and unowned effects. Resolve them before presenting the design as ready. Apply [design-decisions-checklist.md](references/design-decisions-checklist.md) as the final review; it defines the completion criteria.

### 5. Write the design document

Use [design-doc-template.md](references/design-doc-template.md). Keep a small design short and expand only the applicable concerns. Explain unfamiliar terms at first use. Present the behavior-to-code mapping before detailed contracts so the reader can follow the design without already knowing the architecture.

Use one consistent set of names across mappings, diagrams, types, and flows. Record decisions and their reasons once, linking to them elsewhere. Read [worked-example.md](references/worked-example.md) when an end-to-end example would help; its task semantics and architecture are illustrative, not defaults.

Write to `docs/design/NN-[slug].md`, using the next unused number, or update the current design document when revising the same change. Label it **Ready for implementation** only when the checklist passes. Otherwise label it **Provisional** and identify the exact unresolved decision and what it affects.

Stop after delivering the design. Do not implement it or create tickets. A ready design still leaves local algorithms and private helpers to the implementer.

## Revising a design

Correct wrong facts from code evidence. Reconsider choices when constraints change. Update every affected mapping, type, contract, and flow together. A presentation change alone does not require another architecture exploration.
