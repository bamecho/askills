---
template: doc
theme: blueprint
title: "Worked Example: Shared Choices, Separate Writes"
subtitle: Illustrative design for changes to existing shared code
status: Ready for implementation
scope: Existing application with multiple callers
---

**Note**: This is an illustrative change to an imagined existing application, not a description of the current repository. Paths and existing contracts below are fixture assumptions; the proposed helper and call sketches are marked. A real design would verify the corresponding code and cite its symbols.

## A Established inputs and existing paths

The application has a settings screen for a default model and task controls for a running task's model. Both use `ModelSelect`. A catalog supplies unique model IDs, labels, and whether each model is selectable.

The requested behavior is already decided:

- Both screens offer selectable catalog entries in catalog order.
- A selected but unavailable model remains visible as a disabled choice. If absent from the catalog, append it using its ID as the label. An unselected unavailable model is omitted.
- Displaying or refreshing choices never changes the saved selection. No automatic fallback is allowed.
- Settings changes affect only the default for future tasks. Task controls change only the selected task.

Assumed existing paths:

```kv cols=1
src/settings/model-field.ts: Settings snapshot's defaultModelId | Writes via Settings.setDefaultModel(id) | Must not change running tasks
src/tasks/model-field.ts: Task snapshot's modelId | Writes via Tasks.changeModel(taskId, id) | Must not change settings or other tasks
* Contract preservation: Both setters reject unavailable IDs, return accepted snapshot on success, leave prior state unchanged on failure
* Error handling: Screens retain existing error presentation
* Catalog: Refresh already available to both callers
```

These are inputs to this example, not new guarantees inferred from UI filtering.

## B Derive the change boundary

The new shared work is deriving visible choices from the catalog and each caller's selection. Its result depends only on those inputs, so it needs no new store or synchronization path.

```callout info "Decision: Pure transformation vs shared state"
**Constraint**: Two selected values share an ID type but have different meaning and lifetimes (settings default vs task-specific).

**Choice**: Share only the choice transformation. Keep commands with their current callers.

**Consequence**: No new service or managed state owner. One pure function in `src/ui/model-choices.ts`.

**Alternative rejected**: Moving writes into `ModelSelect` would make a shared display component choose between two authorities.
```

Propose `src/ui/model-choices.ts` beside the existing shared select component. It can import the existing catalog contract, but not settings or task implementations.

## C Structure and data flow

```flow LR
group Settings path
  [Catalog] -> [buildModelChoices]: catalog entries
  [Settings snapshot] -> [buildModelChoices]: defaultModelId
  [buildModelChoices] -> [ModelSelect]: choices
  {User selects} -> [Settings callback]: id
  [Settings callback] -> [Settings.setDefaultModel]: command

group Task path
  [Catalog] -> [buildModelChoices]: catalog entries
  [Task snapshot] -> [buildModelChoices]: modelId
  [buildModelChoices] -> [ModelSelect]: choices
  {User selects} -> [Task callback]: id
  [Task callback] -> [Tasks.changeModel]: command
```

Changes belong to:
- `+ src/ui/model-choices.ts` (new pure function)
- `~ src/settings/model-field.ts` (integrate helper)
- `~ src/tasks/model-field.ts` (integrate helper)

**Preserved contracts**:
- `ModelSelect` already accepts choices with disabled entries, does not fire callbacks during prop updates
- `Settings.setDefaultModel` and `Tasks.changeModel` validation and isolation
- Other catalog consumers unaffected

## D Key data and types

```kv cols=1
Model: {id: string, label: string, selectable: boolean} | Existing catalog entry type
ModelChoice: {id: string, label: string, disabled: boolean} | Derived view for UI
buildModelChoices: (catalog, selectedId?) => ModelChoice[] | Pure transformation function
* Authority: Catalog owns model definitions, Settings/Tasks own selections
* Lifecycle: Choices derived on each render, never persisted
* Transformation: Synchronous, no IO, creates new output records
```

Type definitions:

```typescript
// Illustrative existing contract
type Model = Readonly<{ id: string; label: string; selectable: boolean }>;

// Proposed view and function contract
type ModelChoice = Readonly<{ id: string; label: string; disabled: boolean }>;

declare function buildModelChoices(
  catalog: readonly Model[],
  selectedId: string | undefined,
): readonly ModelChoice[];
```

**Contract semantics**:

```kv cols=1
Precondition: Valid catalog snapshot with unique IDs
Input handling: Catalog loading/validation remains with existing provider
Output: Every selectable entry + selected entry if unavailable
Ordering: Catalog order preserved, missing selected ID appended at end
No selection: Only selectable entries appear
Side effects: None (no IO, no callbacks, inputs unchanged)
Failure modes: None for valid inputs
* Validation: Command-level, not helper-level
* Disabled choices: Cannot trigger selection from component
```

## E Caller integration

**Settings path** (proposed):

```callout info "Settings render flow"
\```typescript
// On render
const choices = buildModelChoices(
  catalogSnapshot,
  settingsSnapshot.defaultModelId
);
// Pass to ModelSelect with existing callback

// User selects an enabled ID
const result = await Settings.setDefaultModel(id);
if (result.ok) {
  displaySnapshot(result.value);
} else {
  showError(result.error); // Existing error handling
}
\```
```

**Task controls path** (proposed):

```callout info "Task controls render flow"
\```typescript
// On render
const choices = buildModelChoices(
  catalogSnapshot,
  taskSnapshot.modelId
);
// Pass to ModelSelect with task-specific callback

// User selects an enabled ID
const result = await Tasks.changeModel(taskId, id);
if (result.ok) {
  displaySnapshot(result.value);
} else {
  showError(result.error); // Existing error handling
}
\```
```

Same helper, different snapshots and callbacks. Task callback supplies `taskId`.

## F Execution walkthrough

**Scenario 1**: Catalog changes model A from selectable to unavailable

```sequence
Catalog -> Settings: refresh (A now unavailable)
Settings -> buildModelChoices: catalog + selectedId=A
buildModelChoices --> Settings: [A disabled, others...]
Settings -> ModelSelect: render choices
note Settings: A shown disabled, no command sent

Catalog -> TaskControls: refresh (A now unavailable)
TaskControls -> buildModelChoices: catalog + selectedId=B
buildModelChoices --> TaskControls: [B enabled, others...] (A omitted)
TaskControls -> ModelSelect: render choices
note TaskControls: A not shown (not selected), no command sent
```

**Scenario 2**: Selected model missing from catalog

```sequence
User -> Settings: render
Settings -> buildModelChoices: catalog + selectedId=MISSING
buildModelChoices -> buildModelChoices: not in catalog
buildModelChoices --> Settings: [...catalog choices, {id: MISSING, label: MISSING, disabled: true}]
Settings -> ModelSelect: render with MISSING appended
note Settings: Missing ID shown disabled at end
```

**Scenario 3**: Model becomes unavailable between render and submit

```sequence
User -> ModelSelect: select model X (was enabled)
ModelSelect -> Settings: callback(X)
Settings -> Settings.setDefaultModel: X
note Settings.setDefaultModel: Catalog now shows X unavailable
Settings.setDefaultModel --> Settings: {ok: false, error: "Model unavailable"}
Settings -> UI: show error, retain prior selection
note Settings: UI eligibility check didn't prevent this
```

## G Invariants and enforcement

```kv cols=1
Current unavailable selection remains visible: Helper includes selectedId even when not selectable | Check: Model A disabled only for caller selecting A
Unknown selected ID retained: Helper's missing-ID branch appends one disabled entry | Check: Missing ID appears with ID as label
Refresh does not save or choose fallback: Helper has no effects, component retains prop semantics | Check: Catalog refresh produces zero setter calls
Settings and task edits remain isolated: Existing callbacks and command owners | Check: Settings selection invokes only Settings.setDefaultModel with no taskId
Stale UI eligibility cannot authorize write: Existing command validation | Check: Submission after model retirement fails, retains prior state
* Observable checks: Proposed for implementation, not executed tests
* Out of scope: Loading failures, unrelated consumers, stored schema (existing contracts)
```

## H Consequential decision

```callout warn "Decision: Share transformation vs duplicate logic"
**Constraint**: Two callers need identical choice rules but write to different authorities.

**Choice**: One shared pure function `buildModelChoices` in `src/ui/model-choices.ts`.

**Consequence**: Choice rules stay consistent. Adds one shared UI dependency.

**Cost**: Both callers depend on `model-choices.ts` module.

**Alternative rejected**: Duplicating transformation would preserve local code but allow rules to diverge. A new global selection store would incorrectly combine distinct facts and add synchronization complexity.
```

## I Readiness

The design is ready under the stated fixture contracts:
- Pure transformation with no new state owner
- Existing command boundaries preserved
- Catalog and selection authorities unchanged
- Both callers isolated from each other

**Implementation notes**:
- Local iteration strategy remains a choice
- Loading, rendering unrelated consumers, and stored schema remain under existing contracts

**Real repository caveat**: If refresh currently triggers a callback, or a setter does not enforce availability, that discrepancy must be resolved in the design before making the same readiness claim.

---

## Rendering

Resolve the bundled script as described in [SKILL.md](../SKILL.md#5-write-the-design-document). Replace `/absolute/path/to/shape` in both paths with this skill's actual directory before execution:

```bash
node "/absolute/path/to/shape/scripts/am.mjs" render "/absolute/path/to/shape/references/worked-example-existing.md" --no-open
```
