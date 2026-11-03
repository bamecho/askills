# Worked Example: Cancelling a Running Task

This is an illustrative design for a new, single-process application. All paths, types, and caller sketches are proposed. It does not claim to describe the current repository. The behavior below is supplied by an imagined upstream decision, not chosen by shape.

## Established inputs

- B1: A user can cancel a running task. Success means the task is recorded as cancelled; stopping the worker is best effort.
- B2: Results arriving after accepted cancellation must not become the task's result.
- B3: Repeating cancellation returns `already-cancelled` without another state change.
- B4: If completion wins before cancellation, cancellation returns `already-completed`. The first accepted terminal transition wins.
- This slice keeps tasks in memory within one process and retains terminal records until that process ends. It is scoped to already running tasks, cancellation, and successful worker results. Worker failure behavior is outside this example. There is no restart recovery, external publication, or durable side effect to reverse. No additional deployment or recovery requirements are inferred.

## Deriving the responsibilities

B1 and B4 require a decision about whether a task may enter a terminal state, meaning a state it cannot leave. B2 requires the result callback to obey that same decision. Giving the UI control of cancellation and the runner independent control of result acceptance would scatter one rule across two writers.

Therefore, put terminal-state acceptance in one registry operation path. Keep computation in the runner because executing work and deciding whether its result is still valid are different responsibilities. The UI requests cancellation and reads the accepted state; hiding a result only in the UI would not enforce B2.

The data follows these rules: each task needs an identity and a state; only completed tasks carry a result. Each task executes once, and its ID is not reused while the process lives, so task identity is sufficient. A separate attempt ID would serve no requirement in this slice. Retry under the same task identity would require revisiting that decision.

## Selected structure

A `TaskRegistry` owns task state and arbitrates cancellation versus completion. A runner executes work and offers results to the registry. The UI calls the registry through its public contract.

| Behavior | Entry | Responsibility and proposed location | Contract / data | Outcome |
|---|---|---|---|---|
| B1 | Cancel button | `src/tasks/registry.ts` accepts the transition | `cancel(TaskId)`, `TaskState` | Cancelled state is visible on return |
| B2 | Worker result callback | Same registry accepts or rejects the result | `offerResult(TaskId, Result)` | A late result is discarded |
| B3 | Repeated button action | Same registry classifies current state | `CancelOutcome` | No additional mutation |
| B4 | Completion and cancellation callbacks | Same registry orders terminal transitions | `offerResult` and `cancel` | First terminal transition remains authoritative |

## Modules and dependencies

Runtime calls:

```text
Cancel button ──cancel───────→ TaskRegistry
Worker runner ─offerResult───→ TaskRegistry
Worker runner ─reads signal──→ AbortSignal supplied at registration
UI ───────────snapshot───────→ TaskRegistry
```

- `src/tasks/contract.ts` defines public types.
- `src/tasks/registry.ts` owns state and cancellation controllers; it imports the contract.
- `src/tasks/runner.ts` executes work and receives the registry contract by injection.
- `src/ui/task-controls.ts` uses the injected contract, without importing registry internals.
- Application setup constructs and connects the runner and registry. Neither imports the other concrete implementation.

Task registration by the runner is an integration point: it creates a unique task in `running` state and receives an abort signal. Duplicate task IDs are rejected. Registration is synchronous and complete before execution starts. IDs are not reused during this process lifetime. Records and controllers are released when the process ends, consistent with the supplied retention constraint.

## Key data and contracts

TypeScript sketches, with no function bodies:

```typescript
type TaskId = string;
type Result = Readonly<{ text: string }>;
type TaskState =
  | Readonly<{ status: 'running' }>
  | Readonly<{ status: 'cancelled' }>
  | Readonly<{ status: 'completed'; result: Result }>;
type CancelOutcome =
  | 'cancelled' | 'already-cancelled' | 'already-completed' | 'not-found';
interface TaskRegistry {
  register(id: TaskId): AbortSignal;
  cancel(id: TaskId): CancelOutcome;
  offerResult(id: TaskId, result: Result):
    'accepted' | 'ignored-terminal' | 'not-found';
  snapshot(id: TaskId): TaskState | undefined;
}
```

`register` rejects duplicate IDs with `DuplicateTask`. The caller receives no signal and no new record on failure. `snapshot` returns a frozen copy, including the nested result when present. `offerResult` copies accepted input so the caller cannot later mutate stored state through its original object.

`cancel` returns `not-found` for an absent record and the matching terminal outcome for a terminal record. For a running record, it synchronously records `cancelled` before notifying the abort signal. No state transition depends on the worker stopping. Cancellation cannot promise that computation has ceased when it returns.

`offerResult` checks existence, then running state. Acceptance records `completed` and the result together. All rejected outcomes leave the record unchanged.

Each check and transition runs synchronously on the same event loop without yielding. The registry establishes the terminal state before any notification can reenter it. This ordering enforces the first-terminal-transition rule for this deployment. Multiple processes or durable storage would require a different concurrency decision.

Proposed caller sketch for task controls:

```text
controls receives taskId → registry.cancel(taskId)
  cancelled / already-cancelled → read snapshot and display cancelled
  already-completed → read snapshot and display completed result
  not-found → display task unavailable
```

The caller does not check running state and then mutate it separately. The registry returns the outcome of the accepted decision. The unavailable message above is illustrative presentation, not a new state transition.

## Walkthrough and invariants

```text
User clicks Cancel
  → registry.cancel(task)
  → registry records running → cancelled
  → registry notifies the abort signal
  → caller receives cancelled
Worker later finishes
  → registry.offerResult(task, result)
  → registry returns ignored-terminal
  → task remains cancelled, with no accepted result
```

| Invariant | Enforcement | Observable check for later implementation |
|---|---|---|
| Cancellation blocks late result acceptance | `offerResult` checks running state | Cancel then offer a result; state remains cancelled |
| Repeated cancellation has no new effect | `cancel` classifies terminal state | Second cancel returns `already-cancelled` |
| First terminal transition wins | Synchronous registry transitions | Offer result then cancel; cancellation returns `already-completed` |
| Callers cannot mutate stored state | Snapshot copy/freeze and result copying | Caller mutation cannot change a later snapshot |

These are proposed checks, not executed tests.

## Choice and readiness

The registry adds a command boundary and requires the runner to submit results through it; in return, the UI and runner do not duplicate terminal-state rules. Direct typed calls suffice because this slice has one process and no independent event subscribers. Keeping all computation inside the registry would couple task execution to state acceptance without helping enforce B1 through B4.

The design is ready for the stated slice: behavior mappings, contracts, competing callbacks, and enforcement agree. Private map layout and helper extraction remain implementation choices. Changing durability, deployment, retention semantics, or cancellation guarantees requires revisiting the affected decisions.
