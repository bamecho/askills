# Myelin Skills

A comprehensive skill library for AI-assisted software development, focusing on clear thinking, structured design, and systematic verification.

## 🎯 Philosophy

This skill library emphasizes:
- **Evidence over assumptions** - Ground decisions in real code, docs, and data
- **Clear communication** - Use ASD-STE100 style (simple words, ≤20 words per sentence)
- **Systematic thinking** - From problem understanding to structure design to verification
- **Progressive disclosure** - Surface decisions when they matter, not before

## 📚 Skill Categories

### Problem Understanding

Start here when requirements are unclear or assumptions are hidden.

- **talk** - Align explicit functional requirements through a draft-first brief with concrete scenarios, scope boundaries, and visible assumptions.
- **interpret** - Align on the user's real goal and problem using concrete assumptions to confirm or override, then deepen the task with specialist methods and proof and rewrite the prompt before acting.
- **grilling** - Stress-test plans through relentless questioning. Maps decisions as a tree and works the frontier in rounds.
- **ambition** - Raise a task's bar by orders of magnitude and rewrite the prompt with a concrete target, rigorous method, and proof.

### Structure Design

Design interfaces and ownership before writing code.

- **shape** - Design code before AI implementation. Draws Mermaid C4, lifecycle, workflow, and scenario diagrams with business rules and DMMF contracts in one blueprint.
- **design-walkthrough** - Follow a business case from its trigger to its result in a new design or existing code. See how the types, contracts, and module boundaries support the business rule.
- **discovering-state-machines** - Trace the lifecycle rules behind a behavior in existing code and return cited findings. Runs as shape's exploration subagent or on its own.

### Verification & Quality

Systematic verification from unit tests to end-to-end proof.

- **proving-changes** - Prove that fixes and features work end-to-end. Reproduces failures, exercises real paths, collects independent evidence.
- **create-verification-skill** - Generate custom verification skills for specific scenarios.
- **maintain-verification-skill** - Update and improve existing verification skills.
- **tdd** - Test-driven development workflow.

### Product Polish & Refactoring

Raise product speed, polish, and codebase simplicity with measured proof.

- **go-better** - Polish the product for one round with parallel subagents to fix the worst friction, merge cleanly, and log results.
- **go-faster** - Make user-facing paths 10 to 100x faster at p99, proven with before-and-after benchmarks and regression checks.
- **prune-complexity** - Cut accidental complexity 3 to 10x with strict types, exhaustive unions, and behavior-preserving refactors.
- **prune-dead** - Delete dead code, unused dependencies, flags, and assets using whole-program reachability checks.
- **prune-tests** - Trim the test suite to the smallest fast set that kills every mutant caught today.

### Documentation & Communication

Write clear explanations and documentation.

- **explaining-code** - Explain code, systems, and changes with diagrams, pseudocode, call trees, and diffs.
- **writing-prompts** - Write system prompts, tool descriptions, and skill instructions that models can follow.
- **unslop** - Cut AI tells, filler, and abstract wording from prose using 28 direct rules.
- **answer-me-with-html** - Turn complex answers into visual HTML explainers with diagrams and interactive elements.

### Skill Development

Build and manage skills themselves.

- **building-skills** - Create well-structured skills: naming, frontmatter, progressive disclosure, MCP integration.

### Research & Investigation

Delegate research to background agents.

- **research** - Investigate questions against primary sources, capture findings as Markdown.

### Code Standards

Maintain consistent code quality.

- **no-comments** - Keep comments brief and skip comments that repeat the code.

## 🚀 Usage

Skills are invoked with `/<skill-name>` in your AI assistant:

```
/talk Align the refund rules and edge cases for customer orders
```

```
/shape Design the authentication module structure
```

```
/design-walkthrough Walk me through what happens when a customer submits an order. Show what changes if a product is unavailable.
```

```
/proving-changes Prove the retry fix works end-to-end
```

```
/answer-me-with-html Explain how the event loop works
```

## 🔄 Typical Workflows

### Planning a Feature
1. `/talk` - Align explicit requirements and scenarios
2. `/shape` - Design the structure
3. `/proving-changes` - Verify end-to-end

### Debugging
1. `/interpret` - Separate the symptom from the underlying problem
2. `/explaining-code` - Document the current behavior
3. `/proving-changes` - Prove the fix works

### Documentation
1. `/explaining-code` - Generate technical explanation
2. `/unslop` - Clean up the prose

## 📖 Language Style

All skills follow **ASD-STE100** principles:
- Simple words, ≤20 words per sentence
- One meaning per sentence
- No abstract terms (say "cache the result" not "approach")
- No vague phrases (say "cut query time from 800ms to 50ms" not "optimize performance")
- Use consistent terms throughout
- Be concrete about what actually happens

## 🙏 Acknowledgments

Built upon ideas from:
- [mattpocock/skills](https://github.com/mattpocock/skills)
- [cursor/pstack](https://github.com/cursor/pstack)

Additional skills adapted from Claude Code's built-in skill library.
