---
name: discovering-state-machines
description: "Traces the lifecycle rules behind a behavior in existing code and returns cited findings for design decisions. Use when a change depends on mutable state, event order, or transition rules whose code paths are unknown or spread across files or callbacks. Runs as shape's exploration subagent or as a standalone investigation."
---

# Discover state machines

Trace the state behavior that matters for the requested change. Return findings that let the caller decide data, ownership, contracts, and execution rules without repeating your investigation. Keep search attempts, discarded leads, and unrelated code out of the handoff.

## Inputs and scope

Work from the requested behavior, the established requirements, the behavior to preserve, known entry points, and the design questions. Locate missing entry points yourself. Follow a dependency beyond the initial paths when it could change an answer.

Read code without changing files. Return findings directly in your final message. Work in the user's language when run standalone. For new behavior, report the existing integration constraints; proposed states belong to the caller.

When a user asks for every state machine in an application, first list candidate lifecycles with their entry points. Then trace the ones the user selects or the request names.

## Trace the lifecycle

1. Find the reads and conditions that decide whether an action is accepted. Follow the related writes, callers, callbacks, persistence, storage schemas or database constraints, loader defaults, and recovery paths that apply. Flags, nullable fields, timestamps, and call order are leads, not proof of a lifecycle. An explicit state machine library is also a lead: check for writes and callbacks that bypass it.
2. Establish which entity the state belongs to and what it means. Separate stages of one lifecycle from independent facts, derived views, and local drafts. Distinguish an entity from an attempt when repeated attempts matter. Shared names or screens do not prove shared meaning.
3. Reconstruct the transitions that matter for the design: current state, triggering event, acceptance condition, next state, important effects, and the operation that accepts the change. Cite code for each consequential claim. Record a missing condition as missing; do not infer a guard from a state name.
4. Separate the operation that accepts a transition from storage and observers. Several modules can implement one authoritative path, and one module can contain competing writes. Module count alone does not show whether responsibility should move.
5. Trace the scenarios that could change the design, such as competing transitions, stale results, duplicate requests, and partial failure. Show how the check and the write can interleave and which condition, if any, prevents the wrong outcome. Judge invalid combinations against the established requirements, not against the current code. Keep representation constraints separate from ordering and concurrency guarantees.
6. Stop when the design questions are answered or each remaining gap can be named precisely.

## Handoff

Return the findings in your final message:

- **Scope and source**: the behavior traced, the paths followed, the git revision and any relevant uncommitted changes, and search limits.
- **Lifecycle**: open with a compact 4-to-7 line `text` diagram showing states, transitions, and known bypass paths. Underneath, list the fields each state reads or requires, and report combinations that current representation or persisted storage allows but requirements forbid, such as a `Shipped` status with no tracking number.
- **Findings**: for each consequential finding, the current behavior, evidence as `path:line` or `path:symbol`, and its design implication. Label structural suggestions as suggestions.
- **Open questions**: what is unknown, what would settle it, and which design decision it affects.

Use a transition table when multiple transitions need side-by-side comparison; otherwise use compact cited bullets so terminal output stays readable:

| State | Event | Acceptance condition | Result and effects | Accepting operation | Evidence |
|---|---|---|---|---|---|

Keep the message as short as the findings allow, retaining the evidence and unresolved questions that could change the design. A scoped trace does not prove that no other writer exists. Report unsearched areas when they could affect a finding.
