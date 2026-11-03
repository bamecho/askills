# Design Doc Template

Use this template for `docs/design/NN-[slug].md`. Replace all placeholders. Keep it concise and cite real code.

---

# [Feature/Change Name]

**Status**: Draft | Under Review | Approved | Implemented  
**Author**: [Name]  
**Date**: [YYYY-MM-DD]  
**Related**: [Links to specs, issues, or related designs]

## Decision

**What**: [1-2 sentences: what structure are we building?]

**Why**: [2-3 sentences: why this structure over alternatives?]

**Key insight**: [1 sentence: the core principle driving this design]

## Context

**Current system**: [2-4 sentences describing relevant existing code, or "New implementation" for greenfield]

**Problem**: [What necessitates this design? What breaks without clear structure?]

**Constraints**: [Technical, timeline, compatibility, or team constraints that shape the design]

## Caller Usage

Show how this looks from 2-3 real call sites where code will use this.

```typescript
// Example from auth/login.ts:42
const result = await userService.authenticate(credentials)
if (result.success) {
  session.establish(result.token)
}
```

**Caller perspective**: [What does the interface feel like to use? What does it hide?]

## State Ownership

| State / Data | Owner | Mutability | Justification |
|--------------|-------|------------|---------------|
| [e.g., user session] | [SessionManager] | [Mutable/Immutable] | [Why this owner? Why mutable?] |
| [e.g., auth token] | [SessionManager] | [Immutable] | [Single source of truth] |

**Ownership rules**:
- [State X] owned exclusively by [Module Y]
- Other modules read through [interface/event]
- No shared mutable state between [A] and [B]

## Data Flow

```
Input → Validation → Owner → State Transition → Output/Event
  ↓         ↓           ↓            ↓              ↓
[entry]  [guard]   [service]    [mutation]     [contract]
```

**Detailed path**:
1. **Input**: [Where data enters, what format]
2. **Validation**: [What checks, where they happen]
3. **Owner admission**: [Who accepts, what protocol]
4. **State transition**: [How state changes, where persisted]
5. **Output/Event**: [What's returned, who's notified]

**Persistence**: [What persists, where, who reads it]

## Module Map

```
┌─────────────────────────────────────┐
│  Public Interface (contract.ts)     │
│  - authenticate(creds)              │
│  - getSession()                     │
└──────────────┬──────────────────────┘
               │
       ┌───────▼────────┐
       │  UserService   │  ← State Owner
       │  - sessions    │
       │  - validate()  │
       └───────┬────────┘
               │
    ┌──────────┴──────────┐
    ▼                     ▼
┌────────┐          ┌──────────┐
│ AuthDB │          │ TokenGen │
└────────┘          └──────────┘
```

**Module responsibilities**:
- **[Module A]**: [What it does, what state it owns]
- **[Module B]**: [What it does, what it depends on]

## Key Contracts

### Public Interface

```typescript
interface UserService {
  // Primary operations
  authenticate(creds: Credentials): Promise<AuthResult>
  getSession(userId: UserId): Session | null
  
  // Events emitted
  on(event: 'session-established', handler: (session: Session) => void)
}
```

### Internal Contracts

```typescript
// If there are important internal boundaries
interface SessionStore {
  save(session: Session): Promise<void>
  load(userId: UserId): Promise<Session | null>
}
```

**Contract principles**:
- [Why these signatures?]
- [What complexity does the interface hide?]
- [What flexibility does it preserve?]

## Design Decisions

### Decision 1: [Topic, e.g., "Single SessionManager vs per-request sessions"]

**Choice**: [What we chose]

**Reasoning**: [Why this choice]

**Tradeoff**: [What we gain vs what we give up]

**Alternatives considered**: [What we rejected and why]

### Decision 2: [Next decision]

[Same structure...]

## Why This Structure

**From design exploration**:
- **Design A constraint**: [minimize interface] → [Key insight from Design A]
- **Design B constraint**: [optimize for main caller] → [Key insight from Design B]
- **Synthesis**: [What we took from each, why this combination works]

**What we rejected**:
- [Pattern/approach we explicitly decided against and why]

**Base for extension**:
- [How this can extend without breaking]
- [What future needs this accommodates]

## Invariants

Things that must remain true:

1. [e.g., "Only SessionManager mutates session state"]
2. [e.g., "Auth tokens are immutable once issued"]
3. [e.g., "Session lookup is O(1)"]

**How enforced**: [Type system, runtime checks, tests, review]

## Preserved Contracts

**For compatibility**:
- `auth/legacy.ts:getUserById` - kept for backward compatibility (→ `auth/contract.ts:42`)
- [Other preserved interfaces]

**Or**: None - this is new implementation

## Tradeoffs

| Accept | For | Impact |
|--------|-----|--------|
| [e.g., Memory overhead] | [e.g., O(1) lookup] | [e.g., ~10KB per active session] |
| [Another tradeoff] | [What we gain] | [How significant] |

**Or**: None identified

## Risks and Mitigations

| Risk | Likelihood | Impact | Mitigation |
|------|------------|--------|------------|
| [e.g., Token leak] | [Low/Med/High] | [Critical] | [Store in httpOnly cookie, short TTL] |

## Blockers

**Unknowns that remain**:
- [Question or uncertainty that needs resolution]
- [Another blocker]

**Or**: None

## Testing Strategy

**How to verify**:
- [Unit tests for state ownership]
- [Integration tests for data flow]
- [What edge cases to cover]

## Implementation Notes

**Order of implementation**:
1. [What to build first]
2. [What depends on it]
3. [What comes last]

**Migration path** (if applicable):
- [How to transition from old to new]

---

## Metadata

**References**:
- Spec: [link]
- Issue: [link]
- Related designs: [link]

**Reviewers**: [Names]

**Approval**: [Date approved, by whom]
