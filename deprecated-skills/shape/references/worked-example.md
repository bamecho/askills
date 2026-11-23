---
template: doc
theme: blueprint
title: "Worked Example: Cancelling a Running Task"
subtitle: Illustrative design for new stateful code
status: Ready for implementation
scope: New single-process application
---

**Note**: This is an illustrative design. All paths, types, and caller sketches are proposed. It does not claim to describe the current repository. The behavior below is supplied by an imagined upstream decision, not chosen by shape.

Lead: A TaskRegistry owns task state and arbitrates cancellation versus completion, enforcing first-terminal-wins semantics through synchronous state transitions.

## A Established inputs

```kv
B1: A user can cancel a running task | Success means recorded as cancelled; stopping worker is best effort
B2: Results after cancellation rejected | Results arriving after accepted cancellation must not become the task's result
B3: Repeated cancellation is idempotent | Returns already-cancelled without another state change
B4: First terminal transition wins | If completion wins first, cancellation returns already-completed
* Scope: Already running tasks, cancellation, and successful worker results only
* Out of scope: Worker failure behavior, restart recovery, external publication, durable side effects
* Deployment: Single process, in-memory state, terminal records retained until process exit
```

## B Deriving the responsibilities

B1 and B4 require a decision about whether a task may enter a terminal state, meaning a state it cannot leave. B2 requires the result callback to obey that same decision. Giving the UI control of cancellation and the runner independent control of result acceptance would scatter one rule across two writers.

```callout warn "Design reasoning"
**Problem**: Who decides if a result is still valid after cancellation?

**Analysis**: If UI owns cancellation state and Worker owns result acceptance independently, they must coordinate the "first terminal wins" rule across two authorities. This creates distributed consensus complexity.

**Solution**: Put terminal-state acceptance in one registry operation path. Keep computation in the runner because executing work and deciding whether its result is still valid are different responsibilities.

**Consequence**: The UI requests cancellation and reads accepted state; hiding a result only in the UI would not enforce B2.
```

The data follows these rules: each task needs an identity and a state; only completed tasks carry a result. Each task executes once, and its ID is not reused while the process lives, so task identity is sufficient. A separate attempt ID would serve no requirement in this slice. Retry under the same task identity would require revisiting that decision.

## C Selected structure

A `TaskRegistry` owns task state and arbitrates cancellation versus completion. A runner executes work and offers results to the registry. The UI calls the registry through its public contract.

| Behavior | Entry | Responsibility and proposed location | Contract / data | Outcome |
|---|---|---|---|---|
| B1 | Cancel button | `src/tasks/registry.ts` accepts the transition | `cancel(TaskId)`, `TaskState` | Cancelled state is visible on return |
| B2 | Worker result callback | Same registry accepts or rejects the result | `offerResult(TaskId, Result)` | A late result is discarded |
| B3 | Repeated button action | Same registry classifies current state | `CancelOutcome` | No additional mutation |
| B4 | Completion and cancellation callbacks | Same registry orders terminal transitions | `offerResult` and `cancel` | First terminal transition remains authoritative |

## D Modules and dependencies

```flow LR
{Cancel button} -> [TaskRegistry]: cancel()
{Worker runner} -> [TaskRegistry]: offerResult()
{Worker runner} -> (AbortSignal): reads signal
{UI} -> [TaskRegistry]: snapshot()
[TaskRegistry] -> [runner.ts]: provides AbortSignal
[contract.ts] -> [TaskRegistry]: implements interface
```

**Module responsibilities:**

```kv cols=1
src/tasks/contract.ts: Public types (TaskId, TaskState, CancelOutcome, TaskRegistry interface)
src/tasks/registry.ts: Owns state and cancellation controllers, implements TaskRegistry
src/tasks/runner.ts: Executes work, receives registry contract by injection
src/ui/task-controls.ts: Uses injected contract, no direct registry import
* Integration: Application setup constructs and connects runner and registry
* Dependency rule: Neither runner nor registry imports the other concrete implementation
```

**Task registration** is an integration point: it creates a unique task in `running` state and receives an abort signal. Duplicate task IDs are rejected. Registration is synchronous and complete before execution starts. IDs are not reused during this process lifetime. Records and controllers are released when the process ends, consistent with the supplied retention constraint.

## E Key data and contracts

**Type definitions:**

```kv cols=1
TaskId: string | Unique identifier for a task
Result: Readonly<{text: string}> | Payload from successful completion
TaskState: Discriminated union | See type hierarchy below
CancelOutcome: 'cancelled' | 'already-cancelled' | 'already-completed' | 'not-found'
ResultOutcome: 'accepted' | 'ignored-terminal' | 'not-found'
* Authority: TaskRegistry owns all TaskState transitions
* Immutability: Result is readonly, TaskState returned as frozen copy
```

**TaskState type hierarchy:**

```tree
TaskState (discriminated union)
  status: 'running'
    | No result field
  status: 'cancelled'
    | No result field, terminal state
  status: 'completed'
    result: Result
    | Terminal state with result
```

**TaskRegistry interface:**

```kv cols=1
register(id: TaskId): AbortSignal | Creates task in running state, returns cancellation signal
cancel(id: TaskId): CancelOutcome | Records cancellation if running, idempotent
offerResult(id: TaskId, result: Result): ResultOutcome | Accepts result only if still running
snapshot(id: TaskId): TaskState? | Returns frozen copy or undefined
* Preconditions: Valid non-empty TaskId, unique at registration
* Success guarantee: State transition completed synchronously before return
* Failure modes: register throws DuplicateTask; others return outcome enum
* Idempotency: cancel and offerResult idempotent after terminal state
* Concurrency: Synchronous on event loop, no yielding during transitions
```

**Contract semantics:**

```kv
register rejection: Throws DuplicateTask for duplicate ID | Caller receives no signal, no record created
cancel outcomes: not-found (absent) | already-cancelled/already-completed (terminal) | cancelled (newly transitioned)
offerResult checks: Existence → running state → acceptance | Checks run in order, first failure determines outcome
State notification: cancel records state BEFORE notifying signal | Ensures terminal state visible before any callback
Immutability guarantee: snapshot returns frozen copy | offerResult copies accepted input | Callers cannot mutate stored state
* Terminal state rule: First terminal transition wins, enforced by synchronous check-and-update
* No promises about worker: Cancellation does not guarantee computation has stopped
```

Each check and transition runs synchronously on the same event loop without yielding. The registry establishes the terminal state before any notification can reenter it. This ordering enforces the first-terminal-transition rule for this deployment. Multiple processes or durable storage would require a different concurrency decision.

**Caller usage:**

```callout info "UI cancellation flow (proposed)"
\```typescript
// User clicks cancel button
const outcome = await registry.cancel(taskId);

switch (outcome) {
  case 'cancelled':
    updateUI('Task cancelled');
    break;
  case 'already-completed':
    updateUI('Task already finished');
    break;
  case 'already-cancelled':
    // No-op, already in desired state
    break;
  case 'not-found':
    showError('Task not found');
    break;
}
\```
```

```callout info "Worker result flow (proposed)"
\```typescript
// Worker finishes computation
const outcome = registry.offerResult(taskId, result);

if (outcome === 'accepted') {
  // Result is now task's final state
  logger.info('Result accepted', { taskId });
} else if (outcome === 'ignored-terminal') {
  // Task was already cancelled or completed
  logger.info('Result discarded, task terminal', { taskId });
} else if (outcome === 'not-found') {
  logger.error('Task not found', { taskId });
}
\```
```

Proposed caller sketch for task controls:

```text
controls receives taskId → registry.cancel(taskId)
  cancelled / already-cancelled → read snapshot and display cancelled
  already-completed → read snapshot and display completed result
  not-found → display task unavailable
```

The caller does not check running state and then mutate it separately. The registry returns the outcome of the accepted decision. The unavailable message above is illustrative presentation, not a new state transition.

## F Execution walkthrough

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

**Invariants and enforcement:**

```kv cols=1
Cancellation blocks late results: offerResult checks running state | Cancel then offer result → state remains cancelled
Repeated cancellation is idempotent: cancel classifies terminal state | Second cancel returns 'already-cancelled'
First terminal transition wins: Synchronous check and update | Offer result then cancel → cancellation returns 'already-completed'
Callers cannot mutate stored state: Snapshot copy/freeze and result copying | Caller mutation cannot change later snapshot
* Observable checks: Proposed scenarios for later implementation
* Enforcement: TaskRegistry synchronous operations, no yielding between check and update
```

## G Choice and readiness

```callout warn "Design decision: Registry boundary"
**Constraint**: B1-B4 require one authority to order cancellation vs completion.

**Choice**: TaskRegistry owns all state, UI and Worker send commands through typed interface.

**Consequence**: Registry enforces terminal-state rules in one place. UI and runner do not duplicate rules.

**Cost**: Registry becomes bottleneck. Runner must submit results rather than writing directly.

**Alternative rejected**: Keeping all computation inside registry would couple task execution to state acceptance without helping enforce B1-B4. Direct typed calls suffice for single-process deployment with no independent event subscribers.
```

```callout ok "Ready for implementation"
The design is ready for the stated slice:
- Behavior mappings complete (B1-B4 → registry operations)
- Contracts specify preconditions, effects, failures
- Competing callbacks walkthrough complete
- Enforcement points identified

**Remaining implementation choices**:
- Private map layout for registry storage
- Helper extraction for validation logic

**Scope limitations**: Changing durability, deployment, retention semantics, or cancellation guarantees requires revisiting affected decisions.
```

---

## Rendering this document

Resolve the bundled script as described in [SKILL.md](../SKILL.md#5-write-the-design-document). Replace `/absolute/path/to/shape` in both paths with this skill's actual directory before execution:

```bash
node "/absolute/path/to/shape/scripts/am.mjs" render "/absolute/path/to/shape/references/worked-example.md" --no-open
```

The rendered page will include interactive diagrams, collapsible sections, and cross-references.
