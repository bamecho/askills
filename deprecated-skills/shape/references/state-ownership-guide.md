# State Ownership and Time

Read when mutable state, asynchronous work, or recovery affects the design.

## Name the authority

The authority decides whether a proposed state change is legal. Identify the module and operation that make that decision, not just the object or database that stores the value.

To select it:

1. Name the fact precisely and trace all paths that create, change, or delete it, including restoration and synchronization when relevant. For new code, list the proposed writers. When a delegated state exploration already traced these paths, start from its findings.
2. Find who has authoritative evidence for the fact and who has enough information to enforce its rules. An observer's approximation of a remote fact is not another authority.
3. Group changes that must be accepted consistently. Check which existing component owns those rules and the lifecycle; the nearest database or caller is not automatically the right owner.
4. Route other writers through that decision, or explain why they actually own different facts. For each rejected candidate, identify the missing information or duplicated rule that makes it unsuitable.

For example, a worker knows whether execution completed; a user's list service knows whether that result is pinned. A combined screen displays both facts but need not own either. A task-result timestamp and a pin timestamp cannot substitute for each other just because both are times. If completion races with cancellation, the worker's completion report still needs acceptance by the authority for task state.

Distinguish:

| Role | Question |
|---|---|
| Authority | Who accepts commands and enforces legal transitions? |
| Storage | Who writes durable data under that authority's rules? |
| Derived view | Who computes a cache, projection, or UI snapshot, and from what source? |
| Local draft | Who owns uncommitted input, and when is it submitted? |

Pick authority per fact or consistency group, not automatically per screen, row, or object. A read model can combine facts from several authorities while keeping their command paths distinct.

A service and its repository can implement one authoritative command path. They do not become competing authorities merely because both participate in a write. Conversely, calling runtime and persisted copies “different state” does not resolve synchronization: specify commit ordering, failure behavior, and restoration after restart when applicable.

## Define the lifecycle and access

Name how state is created, read, changed, and released. Return immutable values, copies, or snapshots when callers must not mutate the authority's data. A getter returning an internal mutable reference does not enforce read-only access. A shallow readonly type does not protect nested mutable objects.

Choose query returns, direct calls, commands, or events to fit the interaction. A state change does not automatically need an event bus. If events are needed, state who publishes them and whether they mean acceptance, completion, or a durable commit.

## Resolve time at the operation that enforces it

Single ownership is a logical responsibility; it does not by itself prevent concurrent handlers, processes, or workers from racing.

Start with a concrete conflict. Suppose a client reads a pending value, another client changes it, and the first submits an update. Identify which agreed outcome is allowed, then locate the check that rejects or orders the conflicting write. A UI check followed by an unconditional write does not enforce the rule under concurrency.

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

For a local transition, show where the check and update execute without another command interleaving. For a database update, show which condition or transaction covers the rule. For a remote side effect, identify what can happen before a timeout and what evidence permits a safe retry. A transaction in one store does not automatically roll back an external effect.

Specify transport behavior from the actual clients and requirements. Desktop, mobile, and web do not imply particular delivery guarantees.

## Show one connected path

`caller → authoritative command → legal transition → result`

Add persistence, effects, or projections where required. Label their ordering relative to acceptance and completion. Walk a failure at each consequential boundary and confirm that the same rules still hold.
