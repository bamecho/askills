---
name: shape
description: "Turns agreed requirements into a human-readable code blueprint before AI implementation: C4 architecture maps, lifecycle and workflow steps, rules matrix, tricky concurrency or failure scenarios, DMMF data shapes and contracts, trade-offs, and a verification checklist. Use before AI coding when a change adds or alters state, rules, data shapes, interfaces, or module boundaries. Skip routine edits whose structure is settled."
---

# Shape: Design code before implementation

Turn agreed requirements into a high-fidelity, abstract blueprint that a human understands in one pass and an AI implementer can build without inventing structure. Answer one question for every business rule: who owns it, and what guarantees it.

Work in the user's language. Stop after the blueprint; do not implement it or create tickets.

## Output and interaction modes

Choose the output location by change size:

- **In-conversation blueprint (default for small-to-medium changes)**: write the blueprint directly in the conversation for localized changes touching one module or one to two rules, unless the user asks for a file.
- **Design document (`docs/design/NN-slug.md`)**: write or update `docs/design/NN-slug.md` using the next unused number for multi-module changes, persisted schema or public contract changes, shared review, or when asked for a document.

Choose the interaction mode:

- **Default (non-blocking)**: finish the full blueprint in one turn.
- **Co-design mode (opt-in)**: only when the user asks to decide structure together or pause at trade-offs, stop after steps 1 to 4 below and wait for choices before writing the final blueprint.

## Scope

Take agreed requirements and the chosen product solution as inputs. Do not reopen them. If a missing product decision changes the structure, show each branch, mark dependent parts **Provisional**, and finish the rest.

If the structure is already settled, say so in a few sentences and skip the blueprint. If the user still asks for one, describe the settled structure without inventing alternatives.

## Think through the design

Complete these checks before writing. Keep scratch work out of the blueprint; report only what the reader and implementer need.

1. **Identify behaviors, rules, and hard scenarios.** List each behavior's trigger, inputs, success outcome, business rejections, and external side effects. Label each business rule (`R1`, `R2`, ...) as a **transition rule** (limits allowed state changes) or an **invariant** (must hold at all times). Identify hard scenarios that can break rules: competing updates, repeated requests, or a side effect failing after a state change. Name concepts with business terms; if one word means two things to two groups, model two things.
2. **Trace existing code and stored data (skip for new systems).** Start at the real entry point and trace validation, decisions, writes, and external effects. Find where each rule is enforced today and which writers can bypass it. Before changing a public contract, find its callers and record search limits. Check whether existing persisted rows can violate the new rule or type, and decide how migration or boundary loading handles them. If lifecycle writers span multiple files, delegate exploration to a subagent reading `discovering-state-machines/SKILL.md` (resolved relative to this file) and use its cited findings. Cite existing code as `path:line` or `path:symbol`, and mark new boundaries **proposed**.
3. **Model valid states and boundaries.** Make illegal state combinations unrepresentable: let each state carry only the fields legal in that state, separate untrusted input from validated values, and separate source facts from derived values. Split a lifecycle stage into its own top-level type only when callers repeatedly rely on that stage's guarantee; otherwise a discriminated state union is enough. Wrap a primitive only when a rule applies to it or two values are easy to confuse, such as two ids.
4. **Assign every rule an owner, a mechanism, and boundaries.** Match the guarantee layer to the failure mode:
   - **Type**: stops code in the same program from building an illegal value; boundary parsing still guards input and storage loads.
   - **Boundary check in the owning module**: guards callers through the owner; does not stop direct storage writes.
   - **Storage constraint, transaction, or conditional transition**: stops competing updates from racing; does not roll back external side effects.
   - **Outbox, idempotency key, retry, or compensation**: recovers external side effects that fail after state commit.
   Group data protected by one rule under one owner and one write boundary. Other boundaries hold ids or explicit event facts, never copies of the owner's internal model. Separate a boundary only when it changes for a different reason, not once per step.
5. **Define abstract contracts and verify scenarios mentally.** Express each boundary operation as an abstract input-to-output contract (`Command -> Outcome | Rejection`) so business rejections are explicit while infrastructure failures stay outside the domain contract. Check that callers never have to repeat owner checks or orchestrate private steps; if they do, pull that logic behind the boundary. Walk every hard scenario through the steps and data shapes; fix any missing state, field, owner, or rule before writing.

## Blueprint visual grammar

Keep the output at design-blueprint altitude. Clarify actors, boundaries, states, abstract steps, and data shapes. Omit concrete implementation details such as `Caller sketch` code, HTTP status mapping, SQL clauses, framework or async wrappers, and DI factory wiring.

Use `text` diagrams by default so blueprints render identically in terminals, editors, diffs, and Markdown viewers. Never draw ASCII boxes or directory trees, never use `|-` or `` `- `` tree glyphs, and never align annotations with right-margin spaces because they break in CJK text:

- **`[C4: <System>]`**: a layered C4 architecture map showing `Actors`, `Inside system` (tag each item as `[Container]`, `[Domain Owner]`, `[Component]`, or `[Store]`), `External systems` (omit when none), and `Flows` (`Source -> Target: what crosses the boundary`). Use 4 to 7 nodes for localized changes and 4 to 9 nodes for multi-service or async changes. Never mix file paths here; cite code paths only in the existing-code block.
- **`[Lifecycle]`**: pure state transitions using `StateA --(trigger)--> StateB` and `--(event)-->`, 4 to 7 nodes, never mixing file paths or module lists.
- **`[Workflow: <Name>]`**: numbered abstract steps using `1. Boundary: abstract step`, with indented `- condition -> outcome` for branches. Reference named rejection unions here and define their variants once in Section 4.
- **`[Scenario: <Name> (R#)]`**: competing paths (`Path A` / `Path B`) or failure recovery using the same numbered steps, `- condition -> outcome` for branches, and `! risk -> consequence` for failures or races.

Use clean, language-agnostic DMMF type notation in `text` blocks for data shapes and contracts (`Record = { field: Type }`, `Union = | A | B { field: Type }`, `Boundary.op : Input -> Outcome | Rejection`, with any `emits Event` indented two spaces on the next line). Reuse existing domain type names when integrating with existing code, and define every domain type referenced in a contract.

Use Mermaid only when asked or when writing a standalone visual document: map `[C4: <System>]` to `flowchart LR` with `subgraph` boundaries and cylinder `[(...)]` stores (avoid experimental `C4Context` macro syntax), `stateDiagram-v2` for lifecycles, and `sequenceDiagram` for races; quote labels with spaces, punctuation, or CJK text, and omit HTML tags.

## Write the blueprint

Write for one-pass human reading. Say each fact once, drop empty sections (never write `Existing code: None`), and match each section to its visual component (see [design-doc-template.md](references/design-doc-template.md) and [worked-example.md](references/worked-example.md)):

1. **Overview and boundaries**: status (`Ready for implementation` or `Provisional`), one-sentence summary, unified `text` blueprint containing `[C4: <System>]`, `[Lifecycle]`, and primary `[Workflow: <Name>]`, out of scope, and existing code and data compatibility with `path:line` anchors when touching existing code.
2. **Rules and guarantees**: Markdown table with columns `Rule | Owner | Mechanism | Bypass guard`, one row per rule (`R1..Rn`).
3. **Tricky scenarios** (omit if none): `[Scenario: <Name> (R#)]` diagrams only for competing updates, repeated requests, or post-commit failure recovery where ordering matters.
4. **Data shapes and contracts**: one self-contained DMMF model block grouped into value objects and core state, commands/events/rejections, and abstract boundary contracts. Keep field annotations short inline notes (such as `// derived`); never stuff prose paragraphs into code comments or add caller code.
5. **Key architectural trade-offs**: decision cards for genuinely open choices only, each with a bold decision title, `[low-reversibility]` or `[high-reversibility]` tag, `Trade-off:` line, `Flip when:` line, and an optional `Premise:` line for non-blocking open business branches.
6. **Verification checklist**: Markdown table with columns `Rule | Check | Expected outcome`, one concrete automated test, type check, or migration check per rule (`R1..Rn`).

Mark the blueprint **Ready for implementation** only when every behavior maps to a boundary and contract, every rule has an owner, mechanism, and check, tricky scenarios walk through with no gaps, and no open decision changes ownership, contracts, stored data, or compatibility. Otherwise mark it **Provisional** and name the open decision, affected parts, and what settles it.

After AI implements the blueprint, the user can run `design-walkthrough` on the resulting diff using the same visual grammar to verify that code matches these rules and boundaries. If the user wants an HTML page, render the blueprint with `answer-me-with-html`.

## Revising a design

Correct facts from code evidence. When a constraint changes, update every affected diagram, rule, data shape, contract, trade-off, and check together. A wording change does not need another code trace.
