# Worked Example: Shared Choices, Separate Writes

This is an illustrative change to an imagined existing application, not a description of the current repository. Paths and existing contracts below are fixture assumptions; the proposed helper and call sketches are marked. A real design would verify the corresponding code and cite its symbols.

## Established inputs and existing paths

The application has a settings screen for a default model and task controls for a running task's model. Both use `ModelSelect`. A catalog supplies unique model IDs, labels, and whether each model is selectable.

The requested behavior is already decided:

- Both screens offer selectable catalog entries in catalog order.
- A selected but unavailable model remains visible as a disabled choice. If absent from the catalog, append it using its ID as the label. An unselected unavailable model is omitted.
- Displaying or refreshing choices never changes the saved selection. No automatic fallback is allowed.
- Settings changes affect only the default for future tasks. Task controls change only the selected task.

Assumed existing paths:

| Entry | Selected value | Existing write path | Must not change |
|---|---|---|---|
| `src/settings/model-field.ts` | Settings snapshot's `defaultModelId` | `Settings.setDefaultModel(id)` | Running tasks |
| `src/tasks/model-field.ts` | Task snapshot's `modelId` | `Tasks.changeModel(taskId, id)` | Settings and other tasks |

Both setters already reject unavailable IDs at command acceptance, return the accepted snapshot on success, and leave prior state unchanged on failure. Screens retain their existing error presentation. Catalog refresh is already available to both callers. These are inputs to this example, not new guarantees inferred from UI filtering.

## Derive the change boundary

The new shared work is deriving visible choices from the catalog and each caller's selection. Its result depends only on those inputs, so it needs no new store or synchronization path.

The two selected values share an ID type but have different meaning and lifetimes. Moving writes into `ModelSelect` would make a shared display component choose between two authorities. Keep commands with their current callers and share only the choice transformation.

Propose `src/ui/model-choices.ts` beside the existing shared select component. It can import the existing catalog contract, but not settings or task implementations. This is one pure function, not a new service or managed state owner.

Runtime data and calls:

```text
catalog + settings snapshot → buildModelChoices → ModelSelect in settings
  explicit selection → existing settings callback → Settings.setDefaultModel

catalog + task snapshot → buildModelChoices → ModelSelect in task controls
  explicit selection → existing task callback → Tasks.changeModel
```

Changes belong to the helper and its two caller integrations. `ModelSelect` already accepts choices with disabled entries and does not fire selection callbacks during prop updates. Its contract and the command implementations are preserved. Other catalog consumers are not affected by this local derivation change.

## Data and contract

Existing catalog entries distinguish identity (`id`) from presentation (`label`) and selection eligibility (`selectable`). The output is a derived view, never a persisted fact. `selectedId` is optional because a caller may have no selection.

```typescript
// Illustrative existing contract.
type Model = Readonly<{ id: string; label: string; selectable: boolean }>;
// Proposed view and function contract.
type ModelChoice = Readonly<{ id: string; label: string; disabled: boolean }>;
declare function buildModelChoices(
  catalog: readonly Model[],
  selectedId: string | undefined,
): readonly ModelChoice[];
```

Precondition: callers supply a valid catalog snapshot with unique IDs. Catalog loading and validation remain with the existing provider; a loading failure is not passed as a successful empty catalog.

The synchronous helper returns every selectable entry, plus the selected entry if unavailable. Entries present in the catalog retain their relative catalog order. A missing selected ID produces one disabled entry appended at the end. With no selection, only selectable entries appear. Labels are copied as given. The helper creates new output records, leaves its inputs unchanged, performs no IO, and invokes no selection callback. There is no expected failure for valid inputs.

Proposed caller sketch:

```text
settings render:
  choices = buildModelChoices(catalogSnapshot, settingsSnapshot.defaultModelId)
  pass choices, selected ID, and existing settings callback to ModelSelect

user selects an enabled ID:
  existing callback invokes Settings.setDefaultModel(id)
  success → display returned settings snapshot
  failure → keep prior selection and show existing error
```

Task controls use the same helper with their task snapshot and preserve the callback that supplies `taskId`. Disabled choices cannot trigger a selection from the component; command validation still handles changes in availability between rendering and submission.

## Walkthrough and preservation checks

Suppose the catalog changes model A from selectable to unavailable. Settings currently select A, while a task selects selectable model B. Both callers recompute their views: settings show A disabled, task controls omit A, and neither sends a command. This difference is expected because the inputs represent different selections.

If a model becomes unavailable after rendering but before submission, the existing setter rejects it. The prior selection remains. Adding eligibility checks to the helper does not replace command validation or require a new command protocol.

| Rule | Enforcement point | Observable check for later implementation |
|---|---|---|
| Current unavailable selection remains visible | Pure helper's selected-ID rule | A appears disabled only for the caller selecting A |
| Unknown selected ID is retained | Helper's missing-ID branch | One disabled entry with the ID label is appended |
| Refresh does not save or choose a fallback | Helper has no effects; component retains prop-update semantics | Refresh catalog and observe zero setter calls |
| Settings and task edits remain isolated | Existing callbacks and command owners | Settings selection invokes only its setter; task selection includes its task ID |
| Stale UI eligibility cannot authorize a write | Existing command validation | Submission after retirement fails and retains prior state |

These are proposed checks, not executed tests. Loading, rendering unrelated consumers, and stored schema remain under existing contracts.

## Choice and readiness

One shared function keeps choice rules consistent at the cost of a shared UI dependency. Duplicating the transformation would preserve local code but allow these rules to diverge. A new global selection store would incorrectly combine distinct facts and add synchronization work. Keep the shared function and the existing write boundaries.

The design is ready under the stated fixture contracts. In a real repository, if refresh currently triggers a callback or a setter does not enforce availability, that discrepancy must be resolved in the design before making the same readiness claim. Local iteration strategy remains an implementation choice.
