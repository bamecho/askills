---
name: shape
description: "Turns agreed requirements into a human-readable code blueprint before AI implementation: Mermaid C4, lifecycle, workflow, and scenario diagrams, rules matrix, DMMF data shapes and contracts, trade-offs, and a verification checklist. Use before AI coding when a change adds or alters state, rules, data shapes, interfaces, or module boundaries. Skip routine edits whose structure is settled."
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

Keep every diagram at design-blueprint altitude. Show actors, boundaries, states, abstract steps, and failure order. Omit concrete code details such as `Caller sketch`, HTTP status mapping, SQL clauses, framework wrappers, and DI wiring.

Use Mermaid for all diagrams. Follow this four-step procedure to build them instead of dumping one crowded graph:

1. **Select only the views this design needs.**
   - **C4 boundaries (`flowchart LR`)**: draw actors, the system `subgraph`, owners, stores, external systems, and boundary flows. Keep 4 to 7 nodes for localized changes and 4 to 9 nodes for multi-service or async changes.
   - **Lifecycle (`stateDiagram-v2`)**: include only when the change adds or alters entity states. Keep 4 to 7 states.
   - **Primary workflow (`flowchart TD`)**: include when the main behavior has branching rejections, multi-boundary steps, or async handoffs. Omit it when a localized linear flow is already clear from the C4 edges. Use `sequenceDiagram` instead if cross-boundary call order is the main concern.
   - **Tricky scenarios (`sequenceDiagram`)**: include only in Section 3 for competing updates, repeated requests, or post-commit failure recovery where interleaving order matters.

2. **Map design concepts to blueprint roles.**
   - Name nodes and edges with domain terms, commands, and events.
   - Keep file paths out of C4 and Lifecycle diagrams; cite existing code only in the existing-code block.
   - In workflows, reference named rejection unions and define their variants once in Section 4.

3. **Build each diagram in fixed reading order with Notion light semantics and clear labels.**
   - **C4 (`flowchart LR`)**: flow left-to-right from actors through the system `subgraph` to external systems, using cylinder `[(...)]` shapes for stores.
   - **Lifecycle (`stateDiagram-v2`)**: flow from `[*]` through active states to terminal outcomes, labeling triggers and emitted events on transitions.
   - **Workflow (`flowchart TD`)**: flow top-to-bottom in numbered steps (`1. Boundary: abstract step`) with labeled branch edges (`reject` / `accept`). Prefer plain boxes with labeled branches over oversized diamond nodes when a check has more than a few words.
   - **Scenarios (`sequenceDiagram`)**: list participants left-to-right from caller to store or external system. Highlight races or failures with Notion light red `rect rgb(253, 235, 236)` and `Note over` callouts (`! risk:` or `! race:`). Highlight guarded atomic or safe recovery blocks with Notion light blue `rect rgb(231, 243, 248)` or green `rect rgb(237, 243, 236)`.
   - **Notion light semantic palette**: apply restrained `classDef` roles only where role contrast aids scanning:
     - `owner` / active state: `fill:#E7F3F8,stroke:#529CCA,color:#1F3A4D`
     - `store`: `fill:#FBF3DB,stroke:#DFAB01,color:#4A3A00`
     - `ext`: `fill:#F1F1EF,stroke:#9B9A97,color:#37352F`
     - `risk` / stop state: `fill:#FDEBEC,stroke:#E03E3E,color:#5C1A1A`
     - `safe` / done state: `fill:#EDF3EC,stroke:#448361,color:#1D3B2A`
   - **Bilingual labels and captions**: when writing in a non-English language while keeping English domain or code identifiers, add a concise translation inline when short (`Orders (订单域)`) or place a one-line caption directly below the diagram explaining the English terms.

4. **Check rendering guardrails and readability.**
   - Quote labels that contain spaces, punctuation, parentheses, arrows, or CJK text.
   - Avoid semicolons (`;`) inside `sequenceDiagram` messages and `Note` lines because Mermaid parses `;` as a line break.
   - Avoid experimental `C4Context` macro syntax; use standard `flowchart LR` with `subgraph`.
   - Omit HTML tags (such as `<br/>`) inside diagram labels.
   - Verify each diagram stays within its node budget and reads cleanly in one pass.

Keep Section 4 data shapes and contracts in clean, language-agnostic DMMF `text` notation (`Record = { field: Type }`, `Union = | A | B { field: Type }`, `Boundary.op : Input -> Outcome | Rejection`, with any `emits Event` indented two spaces on the next line). Reuse existing domain type names when integrating with existing code, and define every domain type referenced in a contract.

## Write the blueprint

Write for one-pass human reading. Say each fact once, drop empty sections (never write `Existing code: None`), and match each section to its visual component (see [design-doc-template.md](references/design-doc-template.md) and [worked-example.md](references/worked-example.md)):

1. **Overview and boundaries**: status (`Ready for implementation` or `Provisional`), one-sentence summary, Mermaid views needed for this change (C4 `flowchart LR`, optional Lifecycle `stateDiagram-v2`, and optional Primary Workflow `flowchart TD`), out of scope, and existing code and data compatibility with `path:line` anchors when touching existing code.
2. **Rules and guarantees**: Markdown table with columns `Rule | Owner | Mechanism | Bypass guard`, one row per rule (`R1..Rn`).
3. **Tricky scenarios** (omit if none): Mermaid `sequenceDiagram` blocks only for competing updates, repeated requests, or post-commit failure recovery where ordering matters.
4. **Data shapes and contracts**: one self-contained DMMF `text` model block grouped into value objects and core state, commands/events/rejections, and abstract boundary contracts. Keep field annotations short inline notes (such as `// derived`); never stuff prose paragraphs into code comments or add caller code.
5. **Key architectural trade-offs**: decision cards for genuinely open choices only, each with a bold decision title, `[low-reversibility]` or `[high-reversibility]` tag, `Trade-off:` line, `Flip when:` line, and an optional `Premise:` line for non-blocking open business branches.
6. **Verification checklist**: Markdown table with columns `Rule | Check | Expected outcome`, one concrete automated test, type check, or migration check per rule (`R1..Rn`).

Mark the blueprint **Ready for implementation** only when every behavior maps to a boundary and contract, every rule has an owner, mechanism, and check, tricky scenarios walk through with no gaps, and no open decision changes ownership, contracts, stored data, or compatibility. Otherwise mark it **Provisional** and name the open decision, affected parts, and what settles it.

After AI implements the blueprint, the user can run `design-walkthrough` on the resulting diff using the same Mermaid visual grammar to verify that code matches these rules and boundaries. If the user wants an HTML page, render the blueprint with `answer-me-with-html`.

## Revising a design

Correct facts from code evidence. When a constraint changes, update every affected diagram, rule, data shape, contract, trade-off, and check together. A wording change does not need another code trace.
