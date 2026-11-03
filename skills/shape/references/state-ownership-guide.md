# State Ownership Guide

State ownership is central to maintainable design. This guide helps identify owners, avoid split ownership, and structure state flow.

## What is State Ownership?

**State owner**: The single module/component that has the authority to mutate a piece of state.

- **One owner per state**: Only one module accepts writes
- **Others read or command**: Other modules read through interface or send commands to the owner
- **No shared mutation**: Multiple modules never coordinate writes to shared mutable state

## Why It Matters

Clear ownership prevents:
- **Split brain**: Two modules thinking they're authoritative, leading to inconsistency
- **Coordination complexity**: Distributed locking, consensus protocols, complex synchronization
- **Race conditions**: Concurrent writes with unclear precedence
- **Debugging nightmares**: "Who changed this value?"

## Identifying State Owners

Ask these questions:

### 1. What is the state?

Be specific:
- ✓ "User session (userId, token, expiresAt)"
- ✗ "Authentication stuff"

### 2. Who can mutate it?

Trace write operations:
```typescript
// Who calls this?
session.update(newToken)
sessionStore.save(session)
```

### 3. Who should be authoritative?

Pick based on:
- **Business logic location**: Where are the rules?
- **Consistency boundary**: What must stay consistent together?
- **Lifecycle owner**: Who creates and destroys this state?

### 4. How do others access it?

- **Read-only access**: Through getter/query
- **Write requests**: By sending command/event to owner
- **Notifications**: Owner emits events about state changes

## Ownership Patterns

### Pattern 1: Service Owns State

```
┌─────────────────┐
│  UserService    │ ← Owner
│  - _sessions    │ ← Private state
│  + login()      │ ← Mutations
│  + logout()     │
│  + getSession() │ ← Read-only
└─────────────────┘
        │
        │ emits
        ▼
   SessionChanged event
```

**When**: Business logic and state belong together

**Example**: UserService owns sessions, auth logic, validation

### Pattern 2: Repository Owns Persistence

```
┌──────────────┐
│ UserService  │ ← Business logic
└──────┬───────┘
       │ commands
       ▼
┌──────────────┐
│ UserRepo     │ ← Owner of persistent state
│ - db         │
│ + save()     │
│ + load()     │
└──────────────┘
```

**When**: Separating business logic from persistence

**Example**: Repository owns DB state, Service owns runtime state

### Pattern 3: Aggregate Root Owns Cluster

```
┌─────────────────────────┐
│  Order (aggregate root) │ ← Owner of entire cluster
│  - id                   │
│  - items: OrderItem[]   │ ← Owned children
│  - total               │
│  + addItem()           │ ← Mutations through root
│  + removeItem()        │
└─────────────────────────┘
```

**When**: Related state must change atomically

**Example**: Order owns items, ensures consistency (total matches items)

### Pattern 4: Component Owns Local UI State

```
┌──────────────────┐
│ SearchBox        │ ← Owner of draft input
│ - draftQuery     │ ← Local state
│ + onChange()     │
│ + onSubmit()     │ ─┐
└──────────────────┘  │
                      │ sends
                      ▼
              ┌──────────────┐
              │ SearchService│ ← Owner of search results
              └──────────────┘
```

**When**: Temporary UI state vs authoritative application state

**Example**: Component owns draft, Service owns committed results

## State Flow Patterns

### Read Flow

```
Caller → Owner.query() → Read-only view
```

**Rules**:
- Owner provides read-only access (getter, query method, immutable projection)
- Caller never mutates returned data
- Owner decides what to expose

### Write Flow

```
Caller → Owner.command() → Validation → State mutation → Event emission
```

**Rules**:
- Caller sends command/request to owner
- Owner validates and decides whether to accept
- Owner mutates its own state
- Owner notifies interested parties via events

### Derived State

```
Primary Owner → Event → Derived Owner → Projection
```

**Rules**:
- Primary owner is source of truth
- Derived state rebuilds from events/queries
- If derived state is lost, it can be reconstructed

## Anti-Patterns to Avoid

### ✗ Split Ownership

```typescript
// BAD: Both modules mutate the same state
class SessionManager {
  sessions = new Map()
  login(user) { this.sessions.set(user.id, session) }
}

class AuthService {
  constructor(private sessionMgr: SessionManager) {}
  refresh(userId) {
    // Direct mutation of SessionManager's state!
    this.sessionMgr.sessions.get(userId).token = newToken
  }
}
```

**Problem**: Two owners, unclear authority, race conditions

**Fix**: SessionManager owns sessions exclusively

```typescript
// GOOD: SessionManager is single owner
class SessionManager {
  private sessions = new Map()  // Private!
  login(user) { this.sessions.set(user.id, session) }
  refresh(userId, token) { 
    const session = this.sessions.get(userId)
    session.token = token  // Owner mutates
  }
}

class AuthService {
  constructor(private sessionMgr: SessionManager) {}
  refresh(userId) {
    const newToken = await this.generateToken()
    this.sessionMgr.refresh(userId, newToken)  // Command to owner
  }
}
```

### ✗ Shared Mutable State

```typescript
// BAD: Both modules share and mutate the same object
const sharedCache = { users: new Map() }

class UserLoader {
  load(id) {
    const user = await db.load(id)
    sharedCache.users.set(id, user)  // Direct mutation
  }
}

class UserValidator {
  validate(id) {
    const user = sharedCache.users.get(id)
    user.validated = true  // Direct mutation
  }
}
```

**Problem**: Coordination through shared memory, unclear ownership

**Fix**: One owner, others go through owner

```typescript
// GOOD: UserCache is the owner
class UserCache {
  private users = new Map()
  
  set(id, user) { this.users.set(id, user) }
  get(id) { return this.users.get(id) }
  markValidated(id) {
    const user = this.users.get(id)
    if (user) user.validated = true
  }
}

class UserLoader {
  constructor(private cache: UserCache) {}
  async load(id) {
    const user = await db.load(id)
    this.cache.set(id, user)  // Through owner
  }
}

class UserValidator {
  constructor(private cache: UserCache) {}
  validate(id) {
    this.cache.markValidated(id)  // Through owner
  }
}
```

### ✗ Pass-Through Ownership

```typescript
// BAD: Coordinator doesn't own state, just forwards
class SessionCoordinator {
  constructor(private store: SessionStore) {}
  
  login(user) {
    return this.store.save(session)  // Just forwarding
  }
  
  logout(userId) {
    return this.store.delete(userId)  // Just forwarding
  }
}
```

**Problem**: Extra layer without value

**Fix**: Either add value or remove the layer

```typescript
// GOOD: Owner adds validation and business logic
class SessionManager {
  constructor(private store: SessionStore) {}
  
  login(user) {
    if (!this.validateUser(user)) throw new Error('Invalid')
    const session = this.createSession(user)  // Business logic
    return this.store.save(session)
  }
}

// OR: Remove the layer entirely, use store directly
```

## Documenting Ownership

In your design doc, use this table:

| State / Data | Owner | Mutability | Justification |
|--------------|-------|------------|---------------|
| User sessions | SessionManager | Mutable | Needs mutation for login/logout/refresh |
| Auth tokens | TokenGenerator | Immutable | Generated once, never modified |
| User profile cache | UserCache | Mutable | Updated from DB and validation |

And this diagram:

```
┌──────────────┐
│ SessionMgr   │ ← Owner
│ - sessions   │ ← Owned state
└──────┬───────┘
       │
   Commands only
       │
┌──────▼───────┐
│ AuthService  │ ← Caller, not owner
└──────────────┘
```

## Checklist

Before finalizing design:

- [ ] Every piece of mutable state has exactly one owner
- [ ] Owner is named explicitly in design doc
- [ ] Write operations go through owner only
- [ ] Read operations use owner's interface (no direct access)
- [ ] No two modules coordinate writes to shared state
- [ ] Derived state is clearly marked as "rebuilt from X"
- [ ] State boundaries match consistency boundaries

## When to Split Ownership

Sometimes you need multiple owners - but for **different** state:

```
┌──────────────┐
│ SessionMgr   │ ← Owns runtime sessions
└──────────────┘

┌──────────────┐
│ SessionDB    │ ← Owns persisted sessions
└──────────────┘
```

This is fine because:
- Different state: runtime vs persistent
- Clear boundary: SessionMgr saves to SessionDB
- No coordination: SessionDB is source of truth after restart

This is different from split ownership of the **same** state.
