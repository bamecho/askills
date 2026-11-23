# Deriving Data from Behavior

Read when a design introduces or changes identities, representations, relationships, or legal states. Work through the distinctions relevant to the behavior. The output is a small set of meaningful types and rules, not a field inventory for every reachable object.

## Find the facts before naming the types

Take a behavior and ask what information must exist to decide its result. For each important value, establish its meaning, where it comes from, and how long that meaning remains valid.

| Distinction | How it changes the design |
|---|---|
| Identity versus label | An identity must distinguish the same thing across relevant operations. Renaming a label should not change identity unless the contract says so. Include workspace or tenant scope when uniqueness is local. |
| Fact versus intention | A saved setting, an unsaved draft, and a command requesting a change are different stages. Decide when the request becomes accepted state. |
| Source versus derived value | A total computed from items need not become another writable fact. If a stored projection is justified, define its source, refresh rule, and tolerated staleness. |
| Absence versus unknown or failed read | An empty collection, an unloaded collection, and a failed query permit different behavior. Do not silently turn failed reads into empty data. |
| Relationship versus resemblance | Two fields both named `modelId` may refer to a default and a running task's selection. Shared type or UI does not merge their lifecycles or write destinations. |

For example, an item moving between folders may keep its identity while its `folderId` changes. If identity were derived from its display path, every reference might need updating. Choose based on the established move behavior and the repository's identity rules, not a preferred ID format.

## Make legal combinations explicit

List the states and the information each state permits or requires. Prefer a representation that makes invalid combinations difficult to construct. Use the language's existing conventions: a tagged union, separate types, an enum with validation, or database constraints can all express this.

Illustrative input: a completed calculation has a result; a running or cancelled calculation does not.

```typescript
// Loose shape allows completed-without-result and cancelled-with-result.
type LooseTask = { status: 'running' | 'cancelled' | 'completed'; result?: string };

// Proposed shape carries the result only in the legal state.
type Task =
  | { status: 'running' }
  | { status: 'cancelled' }
  | { status: 'completed'; result: string };
```

This representation does not enforce which transition wins concurrently. Keep representation rules separate from the operation that accepts changes. Document allowed transitions and their guards where state changes are designed.

For related values, identify what must remain consistent together. If an order stores both items and a total, decide whether total is computed or updated with the items. Naming two fields without that rule leaves a correctness decision to implementation.

## Translate only where meanings or guarantees differ

Follow the value from input to internal use to output or persistence:

`external representation → validation/translation → internal meaning → output representation`

For each actual conversion, name the responsible boundary and the failure result. For instance, parsing a date string checks representation; deciding whether that date is allowed for this operation checks policy. Both checks need a home, but not necessarily separate modules.

Reuse one type where meanings and guarantees really match. Separate types when the boundary changes them: an untrusted input may omit required fields, a storage row may contain internal metadata, and a public result may deliberately exclude it. Do not create input/domain/storage types solely to populate layers.

When changing persisted or public data, specify how existing consumers and records are interpreted: missing values, defaults, identity, and old/new coexistence where required. The compatibility rule belongs in design; the deployment schedule does not.

## Choose the necessary detail

Include fields that determine identity, decisions, relationships, legal states, ownership, or boundary compatibility. Reuse existing definitions for settled details. A type name alone is insufficient when the implementer would have to invent its meaning.

Add a version, timestamp, request key, cache, or index only when you can name the behavior, conflict, query, or measured constraint it serves. Distinguish a task identity from an attempt identity only if multiple attempts for that task are possible in scope.

Leave private container layouts and local helper types to implementation unless a stated performance or correctness constraint depends on them.
