# Design Document Template

Use the structure below, adapting it to the change. Replace the prompts with concrete content. Combine short sections and omit inapplicable subsections. Preserve the behavior mapping, structural decisions, contracts, walkthrough, and readiness judgment in an appropriate form.

**This document can be rendered as an interactive HTML page. See rendering instructions at the end.**

---
template: doc
theme: auto
title: [Change name]
status: Ready for implementation | Provisional
inputs: Links to requirements or decisions
---

Lead: One-sentence summary of the selected structure and main reason.

## A Design summary

Describe the selected structure and the main reason for it in a short paragraph. State the scope and relevant constraints. Reference existing code for current facts. Mark proposed code locations explicitly.

## B Behavior to code

| Established behavior | Entry / caller | Responsible module and location | Contract / data | Outcome |
|---|---|---|---|---|
| A behavior from the inputs | Existing or proposed | Path and responsibility | Defined below or linked | Observable result |

Group behaviors that share a path; preserve meaningful differences. A row may cross several modules. Do not add product behavior to fill the table.

For existing code, identify which paths change, which contracts remain compatible, and which neighboring callers must stay isolated. Explain the effect of the shared edit on each distinct caller; avoid listing every reachable file.

## C Structure and dependencies

```flow LR
[Existing Module] -> [Changed Module]: imports contract
[Changed Module] -> [New Module]: calls
{UI Entry} -> [Changed Module]: invokes
[Changed Module] -> [(Database)]: persists
```

Label arrows as imports, calls, or events. Mark modules as existing, changed (`~`), or new (`+`). Use `flow` component for module relationships and data flow.

Explain responsibilities and dependency rules that the drawing cannot show. Identify where parts are constructed and connected when this is a consequential integration choice.

Explain the decisive grouping in plain language: which behavior or invariant puts these operations together, and which independent responsibility or dependency justifies a boundary.

## D Key data and types

Use `kv` blocks for type definitions and their relationships:

```kv cols=1
TaskId: string | Unique identifier for a task, stable across operations
TaskState: running | cancelled | completed | Discriminated union, see details below
Result: {text: string} | Payload returned from successful completion
* Authority: TaskRegistry owns all state transitions
* Lifecycle: Created at registration, retained until process exit
```

For complex type hierarchies, use `tree`:

```tree
TaskState
  running
    | No result present
  cancelled
    | Terminal state, no result
  completed
    | Carries Result
    result: Result
```

Explain conversions between representations:

```kv
External input: Untrusted string → validation → TaskId
Storage row: DB record → deserialization → TaskState
API response: TaskState → serialization → JSON
* Validation: Reject empty/duplicate IDs at registration
* Compatibility: Missing result field treated as running state for old records
```

For stateful designs, use `kv` to show ownership:

```kv cols=1
Session state: SessionManager | Mutable, persisted to DB, read via snapshot()
Auth tokens: TokenGenerator | Immutable once issued, 1-hour TTL
User profile cache: ProfileCache | Derived from DB, refreshed on demand
* Rule: Only owner mutates state, others read through contract
* Lifecycle: Sessions created at login, cleaned up on logout or expiry
```

## E Contracts

For each important interface, show it as `kv` with metadata:

```kv cols=1
register(id: TaskId): AbortSignal | Creates task in running state, returns signal for cancellation
cancel(id: TaskId): CancelOutcome | Records cancellation if running, idempotent for terminal states
offerResult(id: TaskId, result: Result): ResultOutcome | Accepts result only if still running
snapshot(id: TaskId): TaskState? | Returns frozen copy, undefined if not found
* Caller: UI for cancel/snapshot, Worker for register/offerResult
* Preconditions: Valid TaskId (non-empty string), unique at registration
* Success guarantee: State transition completed before return, signal notified
* Failures: DuplicateTask on register, all others return outcome enum
* Concurrency: Synchronous on event loop, first terminal transition wins
* Idempotency: cancel and offerResult are idempotent after terminal state
```

For caller usage, show with `callout` and code:

```callout info "Caller sketch (proposed)"
UI cancellation flow:
\```typescript
// User clicks cancel button
const outcome = await registry.cancel(taskId);
if (outcome === 'cancelled') {
  updateUI('Task cancelled');
} else if (outcome === 'already-completed') {
  updateUI('Already finished');
}
\```

Worker result flow:
\```typescript
// Worker finishes computation
const outcome = registry.offerResult(taskId, result);
if (outcome === 'accepted') {
  // Result is now task's final state
} else if (outcome === 'ignored-terminal') {
  // Task was already cancelled, discard result
}
\```
```

## F Execution walkthrough

Show flow with `sequence` or `flow` for time-based scenarios:

```sequence
User -> Registry: cancel(task)
Registry -> Registry: check state = running
Registry -> Registry: set state = cancelled
Registry -> AbortSignal: notify()
Registry --> User: 'cancelled'
note Registry: State transition complete

Worker -> Registry: offerResult(task, result)
Registry -> Registry: check state = cancelled
Registry --> Worker: 'ignored-terminal'
note Registry: Task remains cancelled
```

For invariants, use a table or `kv`:

```kv cols=1
Cancellation blocks late results: offerResult checks terminal state before accepting
Repeated cancellation is idempotent: cancel returns outcome based on current state
First terminal transition wins: Synchronous state check and update
Stale results cannot publish: State check is authoritative
* Observable checks: Cancel then offer result (stays cancelled), offer then cancel (stays completed)
* Enforcement: TaskRegistry synchronous operations, no yielding between check and update
```

## G Consequential decisions

Use `callout` for each major tradeoff:

```callout warn "Decision: Single registry vs distributed state"
**Constraint**: B1-B4 require one authority to order cancellation vs completion.

**Choice**: TaskRegistry owns all state, UI and Worker send commands.

**Consequence**: Registry enforces first-terminal-wins rule. No coordination protocol needed.

**Cost**: Registry becomes bottleneck for all task operations. Acceptable for single-process scope.

**Alternative rejected**: Separate cancellation in UI and result acceptance in Worker would require distributed consensus or risk split-brain where both think they won.
```

```callout ok "Decision: Synchronous state transitions"
**Constraint**: Single-process deployment, event loop concurrency.

**Choice**: All state checks and updates are synchronous, no async/await in transition logic.

**Consequence**: Terminal state recorded atomically before any notification.

**Cost**: Blocks event loop during transitions. Acceptable for in-memory state with no IO.

**Alternative rejected**: Async transitions would allow reentrant calls between check and update, breaking first-terminal-wins guarantee.
```

Record compatibility requirements:

```kv
Preserved APIs: cancel() signature unchanged, existing callers compatible
Preserved behavior: Terminal states immutable, consistent with v1.2 semantics
Migration: No stored state format change, safe to deploy without data migration
* Breaking changes: None
* Deprecated: None
```

## H Readiness

State whether the completion review passed:

```callout ok "Ready for implementation"
All applicable checks passed:
- Every behavior mapped to module and contract
- Data types and ownership defined
- Contracts specify preconditions, effects, failures
- Walkthroughs complete without inventing new components
- Invariants have enforcement points
- No unresolved architectural decisions

Remaining choices are private implementation: map data structure for registry storage, helper extraction for validation logic.
```

Or for provisional designs:

```callout warn "Provisional - unresolved decision"
**Blocking decision**: How to handle concurrent processes accessing the same task DB?

**Affected parts**: TaskRegistry persistence mechanism, concurrency guarantees in cancel/offerResult

**Information needed**: Deployment target (single process vs multi-process), DB transaction isolation level

**Independent portions ready**: Type definitions, contract signatures, single-process logic
```

---

## Rendering this document

To generate an interactive HTML page, resolve the bundled script as described in [SKILL.md](../SKILL.md#5-write-the-design-document). Replace the illustrative paths below with the actual absolute paths before execution:

```bash
node "/absolute/path/to/shape/scripts/am.mjs" render "/absolute/path/to/project/docs/design/01-task-cancellation.md" --no-open
```

The page will include:
- Collapsible panels for each section
- Interactive diagrams (zoom, pan)
- Syntax-highlighted code
- Dark/light mode toggle
- Clickable cross-references

For CLI options, run the same resolved script with `--help` instead of `render` and its arguments.
