# State Ownership and Time

Read when mutable state, asynchronous work, or recovery affects the design.

## Name the authority

The authority decides whether a proposed state change is legal. Identify the module and operation that make that decision, not just the object or database that stores the value.

Distinguish:

| Role | Question |
|---|---|
| Authority | Who accepts commands and enforces legal transitions? |
| Storage | Who writes durable data under that authority's rules? |
| Derived view | Who computes a cache, projection, or UI snapshot, and from what source? |
| Local draft | Who owns uncommitted input, and when is it submitted? |

A service and its repository can implement one authoritative command path. They do not become competing authorities merely because both participate in a write. Conversely, calling runtime and persisted copies “different state” does not resolve synchronization: specify commit ordering, failure behavior, and restoration after restart when applicable.

## Define the lifecycle and access

Name how state is created, read, changed, and released. Return immutable values, copies, or snapshots when callers must not mutate the authority's data. A getter returning an internal mutable reference does not enforce read-only access. A shallow readonly type does not protect nested mutable objects.

Choose query returns, direct calls, commands, or events to fit the interaction. A state change does not automatically need an event bus. If events are needed, state who publishes them and whether they mean acceptance, completion, or a durable commit.

## Resolve time at the operation that enforces it

Single ownership is a logical responsibility; it does not by itself prevent concurrent handlers, processes, or workers from racing.

For applicable concerns, record:

| Concern | Required design decision |
|---|---|
| Concurrent commands | Ordering or conflict rule, and the operation that enforces it |
| Duplicate delivery | Request identity, retention scope, and repeated-call result |
| Stale work | Version or attempt identity and the acceptance check |
| Cancellation | When cancellation takes effect, what it stops, and what it cannot undo |
| Partial failure | Which effects may already have happened and who resolves the remaining state |
| Persistence | Commit boundary and behavior if storage fails |
| Recovery | Authoritative recovery source, replay/resume boundary, and reconciliation |
| Derived state | Refresh rule, allowed staleness, and how it is rebuilt |

Select a mechanism justified by the deployment and consistency needs: serialized in-process transitions, conditional writes, a transaction, or another existing mechanism. Do not prescribe distributed coordination for a local operation, or assume a local owner resolves distributed concurrency.

Specify transport behavior from the actual clients and requirements. Desktop, mobile, and web do not imply particular delivery guarantees.

## Show one connected path

`caller → authoritative command → legal transition → result`

Add persistence, effects, or projections where required. Label their ordering relative to acceptance and completion. Walk a failure at each consequential boundary and confirm that the same rules still hold.
