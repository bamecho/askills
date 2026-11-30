---
name: shape
description: "Turns agreed requirements into a concise, human-readable code blueprint before AI implementation: lifecycle and boundary diagrams, rules with owners and guarantees, tricky concurrency or failure flows, types, contracts, key trade-offs, and a verification checklist. Use before AI coding when a change adds or alters state, rules, data shapes, interfaces, or module boundaries. Skip routine edits whose structure is settled."
---

# Shape: Design code before implementation

Turn agreed requirements into a concise blueprint that a human understands in one pass and an AI implementer can build without inventing structure. Answer one question for every business rule: who guarantees it, and with what.

Work in the user's language. Stop after the design; do not implement it or create tickets.

## Output and interaction modes

Choose the output format by change size:

- **In-conversation blueprint (default for small-to-medium changes)**: for a localized change touching one module or one to two rules, write the blueprint directly in the conversation unless the user asks for a file.
- **Design document (`docs/design/NN-slug.md`)**: for multi-module changes, persisted schema or public contract changes, shared review, or when asked for a document, write or update `docs/design/NN-slug.md` using the next unused number.

Choose the interaction mode:

- **Default (non-blocking)**: finish the full blueprint in one turn.
- **Co-design mode (opt-in)**: only when the user asks to decide the structure together or pause at trade-offs, stop after designing rules, boundaries, and open trade-offs (steps 1 to 4 below) and wait for the user's choices before writing the final blueprint.

## Scope

Take agreed requirements and the chosen product solution as inputs. Do not reopen them. If a missing product decision would change the design, show how each branch changes the structure, mark the dependent parts **Provisional**, and finish the rest.

If the structure is already settled, say so in a few sentences and skip the blueprint. If the user still asks for one, describe the settled structure without inventing alternatives.

## Think through the design

Complete these checks before writing the output. Do not dump your scratch work into the final document; report only what the reader and implementer need.

1. **Identify behaviors, rules, and hard scenarios.** List what triggers each behavior, its inputs, success outcome, business rejections, and external side effects. Label each business rule (`R1`, `R2`, ...) as either a **transition rule** (limits allowed state changes) or an **invariant** (must hold at all times). Identify the hard scenarios that can break those rules: competing updates, repeated requests, or a side effect failing after a state change. Name concepts with the business's words; if one word means two things to two groups, model two things.
2. **Trace existing code and stored data (skip for new systems).** Start at the real entry point and trace validation, decisions, writes, and external effects. Find where each rule is enforced today and which writers can bypass it. Before changing a public contract, find its callers and record search limits. Check whether existing persisted rows can already violate the new rule or type, and decide how migration or boundary loading handles them. If lifecycle writers are spread across files, delegate exploration to a subagent reading the sibling skill `discovering-state-machines/SKILL.md` (resolved relative to this file) and use its cited findings. Cite existing code as `path:line` or `path:symbol`, and mark new modules **proposed**.
3. **Model valid states and boundaries.** Make illegal state combinations hard to construct: keep each state carrying only the data legal in that state, separate untrusted input from validated values, and separate source facts from derived values. Split a lifecycle stage into its own top-level type only when callers repeatedly rely on that stage's guarantee; otherwise a discriminated state field is enough. Wrap a primitive only when a rule applies to it or two values are easy to confuse, such as two ids.
4. **Assign every rule an owner, a mechanism, and boundaries.** Choose the right guarantee layer for each failure mode:
   - **Type**: stops code in the same program from building an illegal value; data from input or storage still needs boundary parsing.
   - **Check in the owning module**: covers callers through the owner; does not stop direct storage writes.
   - **Storage constraint, transaction, or conditional write**: stops competing updates from racing; does not roll back external side effects.
   - **Retry, outbox, or compensation**: recovers side effects that fail after the state changed; needs an owner that retries or flags failures.
   Group data protected by one rule under one owner and one write boundary. Other modules hold ids or explicit event facts, not copies of the owner's internal model. Separate a module only when it changes for a different reason, not once per step.
5. **Design idiomatic contracts and verify scenarios mentally.** Write each caller-facing signature in the target codebase's error-handling convention (such as an existing `Result` type, Go `(value, error)`, or Python union/domain exceptions) so business rejections are explicit while unexpected infrastructure failures stay exceptions. Pass external dependencies explicitly. Check one caller sketch: if the caller must repeat owner checks or call private steps in order, pull that logic behind the boundary. Walk every hard scenario through the design; if any step needs a missing field, owner, or rule, fix the design before writing.

## Write the blueprint for one-pass reading

Write for a human reader first, not as a verbose agent handoff dump. Follow three compression rules:

- **Say each fact once.** Combine each rule's business meaning, owner, and enforcement mechanism in one place instead of splitting them across separate sections.
- **Cut filler and obvious paths.** Drop empty sections (never write `Existing code: None`). Omit AND/OR pseudocode when the target language's types already show the variants clearly. Do not narrate straightforward happy or rejection paths that the diagram and contracts already make obvious.
- **Use compact `text` diagrams by default.** Let diagrams show states, module roles, and concurrency or failure order; let prose explain only what diagrams and code cannot show. Use Mermaid only when asked or writing a visual document (`flowchart LR` or `stateDiagram-v2` for lifecycles and boundaries; `sequenceDiagram` for call order and races; 4-7 nodes; quote labels with spaces, parentheses, brackets, or operators; no HTML tags; no colons in `participant` aliases).

Order the output in six linear sections so the reader understands the system before judging trade-offs (see [design-doc-template.md](references/design-doc-template.md) and [worked-example.md](references/worked-example.md)):

1. **Overview and boundaries**: status (`Ready for implementation` or `Provisional`), a one-sentence summary, a 4-to-7 stop `text` map of states and module roles, out-of-scope items, and—only when existing code exists—2 to 4 bullets on touched code, bypass paths, and legacy data compatibility.
2. **Rules and guarantees**: one concise bullet per rule (`R1`, `R2`, ...) stating the business rule, its owning module, the enforcement mechanism, and why no path can bypass it.
3. **Tricky flows**: compact `text` diagrams only for competing updates, repeated requests, or post-commit side-effect failures where call order matters.
4. **Data shapes and contracts**: target-language types (with short inline comments on boundary parsing and derived values), operation signatures, injected dependencies, and one short caller sketch.
5. **Key architectural trade-offs**: only genuinely open choices, read after the reader understands the system. State choice, cost, reversibility (low or high), flip condition, and any non-blocking open business premise branches.
6. **Verification checklist**: one concrete automated test, type check, or migration check per rule (`R1..Rn`) that proves the implementation works.

Mark the blueprint **Ready for implementation** only when every behavior maps to an owner and contract, every rule has an enforcement point and verification check, tricky scenarios walk through with no gaps, and no open decision changes ownership, contracts, stored data, or compatibility. Otherwise mark it **Provisional** and name the open decision, affected parts, and what settles it.

After AI implements the blueprint, the user can run `design-walkthrough` on the resulting diff to verify that code matches these rules and boundaries. If the user wants an HTML page, render the blueprint with `answer-me-with-html`.

## Revising a design

Correct facts from code evidence. When a constraint changes, update every affected diagram, rule, type, contract, trade-off, and verification check together. A wording change does not need another code trace.
