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

Start from the behavior being changed: display, input/default, validation, command, stored representation, or recovery. Follow its entry points through callers, validation, operations, state, and external effects. Read relevant contracts and their callers first, then implementations where an ownership, effect, or guarantee needs verification. Expand the reading when a concrete dependency remains unresolved.

When the design depends on existing mutable state, lifecycle, or event-order rules, and the code that writes or accepts that state is unknown or spread across several files or callbacks, delegate the trace to a subagent before tracing those paths in depth. Resolve the sibling skill [discovering-state-machines](../discovering-state-machines/SKILL.md) relative to this `SKILL.md` and tell the subagent to read it at that absolute path. Send the behavior, the established and preserved rules, known entry points, and the design questions. If one or two known locations answer the state questions, read them yourself instead.

Use the findings returned in the subagent's message as code evidence for steps 3 and 4. Read a cited location yourself when a decision depends on its exact contract; do not repeat the investigation. When a gap could change the design, ask the same subagent if the host can continue it; otherwise start a new one with the question and the earlier findings. If a trace fails, use any findings already returned to narrow the question before delegating again. If delegation is unavailable or the skill file is missing, trace only the paths those state questions need and tell the user the exploration ran in the main context.

For each affected path, distinguish code to change, contracts to preserve, and neighboring behavior that must remain isolated. Shared UI, names, or data shapes do not prove shared meaning: trace each distinct caller to its own accepted result or write destination. A reachable module belongs in the impact analysis only when you can explain what this change could alter there.

Cite existing facts with `path:line` or `path:symbol`. Distinguish current behavior from the intended design. If they conflict, record the discrepancy rather than changing the agreed requirement to match the code.

For new code, inspect repository conventions and integration points where available. Mark new modules, paths, and caller sketches as **proposed**. Never invent existing call sites or line numbers. Use the number of caller examples needed to establish the contract, without a fixed quota.

Before replacing a public contract, inspect its callers and re-exports, plus dynamic or external use where relevant. Record search limits; no static references found does not prove no consumers exist.

### 3. Derive the structure

Work from behavior toward candidate responsibilities, then revise the grouping as data and flows expose conflicts:

1. **Identify the work.** For each behavior, name what must be read, decided, transformed, or changed and what the caller observes. These are responsibilities, not yet classes, services, or files.
2. **Identify the facts.** Define the important identities, relationships, legal states, and sources of truth before fixing operations. Separate authoritative values from drafts and computed views. When adding or changing these distinctions, read [data-design-guide.md](references/data-design-guide.md).
3. **Group responsibilities.** Keep decisions together when they protect the same invariant, meaning a rule that must remain true. Separate independent policy, representation changes, and external effects when doing so contains a concrete dependency or reason to change. A sequence of steps does not require a module per step.
4. **Place the groups.** Match them to existing capabilities before proposing new modules. Name the code location, responsibility, dependencies, and reason for each changed boundary. Read [design-patterns.md](references/design-patterns.md) when deciding whether to split, merge, introduce an abstraction, or move a dependency.

For example: if cancellation must prevent later result acceptance, both operations decide the same terminal state. Put that decision under one authority; running the computation can remain a separate responsibility. The invariant explains the grouping. Merely naming a `TaskManager` does not.

For mutable state, use [state-ownership-guide.md](references/state-ownership-guide.md) to select the authority and resolve applicable lifecycle, concurrency, and recovery decisions. For independent transformations, functions with explicit inputs and outputs may be sufficient; do not add an owner just to fit the stateful example.

Specify allowed dependency direction and distinguish imports from runtime calls or events. Compare alternatives for consequential unresolved choices, such as preserving a boundary versus consolidating authority. Explain what each choice makes callers or modules responsible for, then choose against current constraints. Do not require two full designs for a settled choice.

Check coverage with `established behavior → entry point → responsible module → data/contract → execution path → observable outcome`. This records the derived design; it does not replace the reasoning that produced it. Multiple behaviors may share a path, and one behavior may cross several modules.

For a new stateful boundary, read [worked-example.md](references/worked-example.md) for a complete derivation and design. For a change shared by callers with different state or effects, read [worked-example-existing.md](references/worked-example-existing.md) for impact tracing and a stateless shared transformation. Read the matching example, not both by default. Their names, paths, and semantics are illustrative, not prescribed architecture.

### 4. Define contracts and walk the flows

For each important boundary, specify the caller, input/output types, preconditions, effects, and success/error meaning. State what completion means. For a new or changed public interface, sketch how a representative caller obtains the inputs, invokes the operation, and handles its result. If callers must reproduce the boundary's acceptance rules, coordinate its private steps, or interpret storage details, reconsider the boundary. Keep genuinely caller-specific policy with the caller; an early UI check does not replace authoritative validation.

Add ordering, duplicate handling, stale-result rejection, cancellation, transaction, or recovery rules when applicable. Put each rule with the contract or flow it governs. Introduce a mechanism only for a concrete failure or constraint: for example, a retry identity needs repeated attempts to distinguish.

Walk representative scenarios through the proposed structure. Start with normal completion, then vary conditions that exercise a different decision: invalid input, a consequential boundary failure, a competing action, or a caller that must remain unaffected. Use the agreed behavior to exclude impossible combinations rather than enumerate every combination. At each step identify the responsible module, operation, data, outcome, and enforcement of the relevant invariant.

Use the walkthrough to find missing responsibilities, incompatible interfaces, and unowned effects. Resolve them before presenting the design as ready. Apply [design-decisions-checklist.md](references/design-decisions-checklist.md) as the final review; it defines the completion criteria.

### 5. Write the design document

Use [design-doc-template.md](references/design-doc-template.md). Keep a small design short and expand only the applicable concerns. Explain unfamiliar terms at first use. Present the behavior-to-code mapping before detailed contracts so the reader can follow the design without already knowing the architecture.

Use one consistent set of names across mappings, diagrams, types, and flows. Explain consequential decisions as constraint → choice → consequence, including the cost accepted. Record each explanation once and link to it elsewhere. Preserve reasoning and concrete semantics when shortening prose; remove repeated statements and inapplicable sections.

**Design documents can be rendered as interactive HTML pages**. The template uses structured markdown components (`kv`, `flow`, `sequence`, `tree`, `callout`). Use Node.js 20+ to run the bundled `scripts/am.mjs`.

Resolve the script relative to the actual `SKILL.md` loaded for this skill: its containing directory also contains `scripts/am.mjs`. Confirm that file exists. Replace both illustrative absolute paths below with the resolved script path and the design document's actual path before execution; keep each path quoted. This works from any working directory and does not depend on a host-specific environment variable.

```bash
node "/absolute/path/to/shape/scripts/am.mjs" render "/absolute/path/to/project/docs/design/01-task-cancellation.md" --no-open
```

The CLI prints the generated HTML path; `--no-open` prevents it from launching a browser. Check the exit status and reported errors before sharing that path. The page supports interactive diagrams, syntax highlighting, and dark/light mode. See the template and [worked-example.md](references/worked-example.md) for component usage.

Write to `docs/design/NN-[slug].md`, using the next unused number, or update the current design document when revising the same change. Label it **Ready for implementation** only when the checklist passes. Otherwise label it **Provisional** and identify the exact unresolved decision and what it affects.

Stop after delivering the design. Do not implement it or create tickets. A ready design still leaves local algorithms and private helpers to the implementer.

## Revising a design

Correct wrong facts from code evidence. Reconsider choices when constraints change. Update every affected mapping, type, contract, and flow together. A presentation change alone does not require another architecture exploration.
