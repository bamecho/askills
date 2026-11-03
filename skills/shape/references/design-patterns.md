# Design Patterns and Anti-Patterns

Visual design patterns and anti-patterns to guide structure decisions.

## Core Design Patterns

### Pattern 1: Single Owner with Commands

**When**: Need clear authority over mutable state

```
┌──────────────┐
│   Callers    │
└──────┬───────┘
       │ commands
       ▼
┌──────────────┐
│    Owner     │ ← Single source of truth
│  - state     │ ← Private mutable state
│  + command() │ ← Public mutations
│  + query()   │ ← Read-only access
└──────┬───────┘
       │ emits
       ▼
    Events
```

**Key principles**:
- State is private
- Mutations through public commands
- Queries return read-only views
- Events notify interested parties

**Example**: SessionManager owns sessions, callers send login/logout commands

---

### Pattern 2: Data Flow Pipeline

**When**: Transforming data through stages

```
Input → Validate → Transform → Enrich → Output
  ↓        ↓          ↓         ↓        ↓
[raw]  [checked]  [mapped]  [added]  [final]
```

**Key principles**:
- Each stage has one responsibility
- Data flows one direction
- Each stage can fail independently
- Immutable transformations preferred

**Example**: HTTP request → validate → parse → authorize → execute → format response

---

### Pattern 3: Aggregate Root

**When**: Related state must change together atomically

```
┌─────────────────────────────┐
│  Order (aggregate root)     │ ← Public interface
│  + addItem(product, qty)    │
│  + removeItem(itemId)       │
│  + checkout()               │
├─────────────────────────────┤
│  - items: OrderItem[]       │ ← Private children
│  - total: Money             │ ← Derived from items
│  - status: OrderStatus      │ ← Aggregate state
└─────────────────────────────┘
         │
         │ protects invariants
         ▼
   "total matches sum of items"
   "can't modify after checkout"
```

**Key principles**:
- One root owns the cluster
- External access only through root
- Root maintains invariants
- Children not accessible directly

**Example**: Order owns OrderItems, ensures consistency

---

### Pattern 4: Adapter at Boundary

**When**: Need to translate between incompatible interfaces

```
┌──────────────┐
│  Core Logic  │ ← Domain concepts
└──────┬───────┘
       │ uses domain types
       ▼
┌──────────────┐
│   Adapter    │ ← Translation layer
│ - toExternal │
│ - fromExt    │
└──────┬───────┘
       │ uses external types
       ▼
┌──────────────┐
│  External    │ ← Third-party, DB, API
└──────────────┘
```

**Key principles**:
- Core logic stays pure
- Adapter does translation only
- Both sides evolve independently
- No domain leakage to external

**Example**: DomainUser ↔ UserAdapter ↔ DBUserRecord

---

### Pattern 5: Repository

**When**: Separating business logic from persistence

```
┌──────────────┐
│   Service    │ ← Business logic
└──────┬───────┘
       │ uses domain types
       ▼
┌──────────────┐
│  Repository  │ ← Persistence abstraction
│ + save()     │
│ + findById() │
│ + query()    │
└──────┬───────┘
       │ uses storage
       ▼
┌──────────────┐
│   Storage    │ ← DB, filesystem, cache
└──────────────┘
```

**Key principles**:
- Service thinks in domain objects
- Repository translates to storage
- Storage details hidden
- Can swap storage implementation

**Example**: UserService → UserRepository → PostgreSQL

---

### Pattern 6: Event Sourcing

**When**: Need audit trail or time travel

```
Commands → Owner → Events → Event Store
   ↓                ↓            ↓
[intent]        [facts]     [history]
                    │
                    └──→ Projections
                            ↓
                     [Current State]
```

**Key principles**:
- Events are immutable facts
- State is derived from events
- Can replay events to rebuild state
- Multiple projections from same events

**Example**: BankAccount emits [Deposited, Withdrawn] events, balance is sum

---

### Pattern 7: Layers with One-Way Dependencies

**When**: Organizing large codebase

```
┌─────────────────────────┐
│         UI              │
└───────────┬─────────────┘
            │ depends on
            ▼
┌─────────────────────────┐
│      Application        │
└───────────┬─────────────┘
            │ depends on
            ▼
┌─────────────────────────┐
│        Domain           │ ← No dependencies
└─────────────────────────┘
            ▲
            │ uses
┌───────────┴─────────────┐
│    Infrastructure       │
└─────────────────────────┘
```

**Key principles**:
- Dependencies point inward
- Domain has no external dependencies
- Infrastructure implements domain interfaces
- UI doesn't reach into domain directly

**Example**: React UI → AppService → Domain models ← DBRepository

---

## Anti-Patterns to Avoid

### ✗ God Object

**Problem**: One module doing everything

```
┌─────────────────────────────────┐
│    ApplicationManager           │
│  - users, sessions, products    │
│  + login()                      │
│  + createProduct()              │
│  + processOrder()               │
│  + sendEmail()                  │
│  + generateReport()             │
│  ... 50 more methods            │
└─────────────────────────────────┘
```

**Why bad**: 
- Hard to understand
- Hard to test
- High coupling
- Changes ripple everywhere

**Fix**: Split by responsibility

```
┌──────────────┐  ┌──────────────┐  ┌──────────────┐
│  UserMgr     │  │  ProductMgr  │  │  OrderMgr    │
│  + login()   │  │  + create()  │  │  + process() │
└──────────────┘  └──────────────┘  └──────────────┘
```

---

### ✗ Split Brain

**Problem**: Two owners of the same state

```
┌──────────────┐       ┌──────────────┐
│  CacheA      │       │  CacheB      │
│  - users     │  ❌   │  - users     │
│  + update()  │       │  + update()  │
└──────────────┘       └──────────────┘
         │                    │
         └────── conflict ────┘
```

**Why bad**:
- Inconsistent state
- Coordination overhead
- Race conditions
- "Which is right?"

**Fix**: One owner, others read or command

```
┌──────────────┐
│  UserCache   │ ← Single owner
│  - users     │
│  + update()  │
└──────┬───────┘
       │
   ┌───┴───┐
   ▼       ▼
[Reader] [Commander]
```

---

### ✗ Circular Dependency

**Problem**: Modules depending on each other

```
┌──────────────┐
│   ModuleA    │
└──────┬───────┘
       │ depends on
       ▼
┌──────────────┐
│   ModuleB    │
└──────┬───────┘
       │ depends on
       ▼
┌──────────────┐
│   ModuleA    │ ← Cycle!
└──────────────┘
```

**Why bad**:
- Hard to test in isolation
- Tight coupling
- Initialization problems
- Can't reuse separately

**Fix**: Extract common dependency or use events

```
┌──────────────┐
│   ModuleA    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Shared     │ ← Common dependency
└──────▲───────┘
       │
┌──────┴───────┐
│   ModuleB    │
└──────────────┘
```

---

### ✗ Premature Abstraction

**Problem**: Adding layers "in case we need them"

```
┌──────────────┐
│   Service    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Adapter     │ ← "In case we swap implementations"
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  OneImpl     │ ← Only implementation
└──────────────┘
```

**Why bad**:
- Extra complexity with no benefit
- Harder to understand
- Harder to change (more places)
- YAGNI violation

**Fix**: Add abstraction when you actually need it

```
┌──────────────┐
│   Service    │
└──────┬───────┘
       │ directly uses
       ▼
┌──────────────┐
│  OneImpl     │
└──────────────┘

(Add adapter when 2nd implementation arrives)
```

---

### ✗ Anemic Domain Model

**Problem**: Objects with no behavior, just data

```
┌──────────────┐
│   Order      │
│  + items     │ ← Public fields
│  + total     │ ← Public fields
└──────────────┘
       ▲
       │
┌──────┴───────┐
│ OrderService │ ← All logic here
│ + calculate()│
│ + validate() │
└──────────────┘
```

**Why bad**:
- Logic scattered in services
- Hard to maintain invariants
- Objects are just data bags
- Procedural, not OO

**Fix**: Put behavior with data

```
┌──────────────┐
│   Order      │
│ - items      │ ← Private
│ - total      │ ← Private
├──────────────┤
│ + addItem()  │ ← Behavior
│ + getTotal() │ ← Maintains invariants
└──────────────┘
```

---

### ✗ Leaky Abstraction

**Problem**: Implementation details leak through interface

```
┌──────────────────┐
│  UserService     │
│ + saveToPostgres()│ ← DB leaked!
│ + findBySQLQuery()│ ← SQL leaked!
└──────────────────┘
```

**Why bad**:
- Can't change implementation
- Callers know too much
- Tight coupling
- Hard to test

**Fix**: Hide implementation details

```
┌──────────────────┐
│  UserService     │
│ + save(user)     │ ← Generic
│ + findById(id)   │ ← No DB details
└──────────────────┘
```

---

### ✗ Pass-Through Layer

**Problem**: Layer that just forwards without adding value

```
┌──────────────┐
│  Controller  │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│  Coordinator │ ← Does nothing
└──────┬───────┘
       │ just forwards
       ▼
┌──────────────┐
│  Service     │
└──────────────┘
```

**Why bad**:
- Extra indirection
- No value added
- More code to maintain
- Confusing

**Fix**: Remove it or add value

```
┌──────────────┐
│  Controller  │
└──────┬───────┘
       │ directly calls
       ▼
┌──────────────┐
│  Service     │
└──────────────┘
```

---

## Design Sketches for Common Scenarios

### Stateful Feature

```
Input → Owner → Command Admission → State Transition → Contract/Event
         ↓             ↓                    ↓                ↓
    [AuthMgr]     [validate]           [mutate]         [emit]
                                           ↓
                                     Persistence
                                    (derived from owner)
```

### Remote/Async Feature

```
Desktop: continuous ── direct live stream ──┐
                                            ├─ same owner and sequence
Mobile: replayable ─ snapshot + gap repair ─┘
                           ↓
                    Event Store (source of truth)
```

### Cross-Module Change

```
Module A                 Boundary                 Module B
   │                        │                        │
   ├─ Public Contract ─────►│◄──── Public Contract ─┤
   │                        │                        │
   └─ Private Impl          │          Private Impl ─┘
         ↓                                  ↓
    Adapter (if needed)              Adapter (if needed)
```

### Read-Heavy Feature

```
Writer                  Reader (primary path)
   │                           │
   ├─ Mutate ─────┐            │
   │              ▼            │
   │         Authoritative     │
   │            Owner          │
   │              │            │
   │              ├─ Emit ────►│
   │              │            ▼
   └─ Project ────┤       Read Model
                  ▼       (optimized for queries)
             Persistence
```

## Quick Decision Tree

```
Need to add feature
    │
    ├─ State involved? ──Yes──► Who owns it?
    │                           └─ One owner per state
    │
    ├─ Crosses modules? ──Yes──► Define contract first
    │                            └─ Minimal interface
    │
    ├─ Async behavior? ──Yes───► Event ordering?
    │                            └─ Idempotency key?
    │
    └─ Can it be stateless? ──Yes──► Prefer stateless
                              │
                             No──► Justify statefulness
```

## Checklist for Good Design

- [ ] Each module has one clear responsibility
- [ ] Each state has one owner
- [ ] Interfaces are minimal (hide complexity)
- [ ] Dependencies point in one direction
- [ ] No split ownership or coordination
- [ ] Data structures designed before operations
- [ ] Complexity justified by proven need
- [ ] Design can extend without breaking

## Resources

See also:
- `design-decisions-checklist.md` - Questions to answer
- `state-ownership-guide.md` - Deep dive on ownership
- `design-doc-template.md` - How to document
