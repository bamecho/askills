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

- **talk** - Turn rough ideas into evidence-grounded decisions through dialogue. Surfaces hidden assumptions before they become code.
- **clarify** - Explain an unclear agent answer in plain language while preserving its meaning and uncertainty.
- **find-core-problem** - Analyze implicit needs and contradictions to find the core problem.
- **interpret** - Understand a rough request and restate the user's intended outcome without inventing requirements.
- **grilling** - Stress-test plans through relentless questioning. Maps decisions as a tree and works the frontier in rounds.

### Structure Design

Design interfaces and ownership before writing code.

- **shape** - Design code before AI implementation. Writes the workflow and business rules, gives each rule an owner and a guarantee, then derives types, contracts, and boundaries in one design doc.
- **reading-code-for-design** - Follow a business case from its trigger to its result in a new design or existing code. See how the types, contracts, and module boundaries support the business rule.
- **discovering-state-machines** - Trace the lifecycle rules behind a behavior in existing code and return cited findings. Runs as shape's exploration subagent or on its own.
- **wayfinder** - Plan large work as a shared map of decision tickets in `docs/wayfinder/`. Resolve one at a time until the path is clear.

### Verification & Quality

Systematic verification from unit tests to end-to-end proof.

- **proving-changes** - Prove that fixes and features work end-to-end. Reproduces failures, exercises real paths, collects independent evidence.
- **create-verification-skill** - Generate custom verification skills for specific scenarios.
- **maintain-verification-skill** - Update and improve existing verification skills.
- **tdd** - Test-driven development workflow.
- **method** - Apply specific methodologies: First Principles, Adversarial Review, Ablation Experiment, Occam's Razor, List Uncertainties, Independent Thinking, Critical Thinking, High Cohesion/Low Coupling.

### Documentation & Communication

Write clear explanations and documentation.

- **explaining-code** - Explain code, systems, and changes with diagrams, pseudocode, call trees, and diffs.
- **writing-prompts** - Write system prompts, tool descriptions, and skill instructions that models can follow.
- **plain-writing** - Write clear prose: simple words, complete sentences, no jargon, 25 specific rules.
- **answer-me-with-html** - Turn complex answers into visual HTML explainers with diagrams and interactive elements.

### Skill Development

Build and manage skills themselves.

- **building-skills** - Create well-structured skills: naming, frontmatter, progressive disclosure, MCP integration.

### Research & Investigation

Delegate research to background agents.

- **research** - Investigate questions against primary sources, capture findings as Markdown.

### Code Standards

Maintain consistent code quality.

- **typescript-best-practices** - TypeScript conventions and patterns.
- **no-comments** - Keep comments brief and skip comments that repeat the code.
- **unslop** - Remove unnecessary verbosity from code and prose.

## 🚀 Usage

Skills are invoked with `/<skill-name>` in your AI assistant:

```
/talk Should we use microservices or monolith?
```

```
/shape Design the authentication module structure
```

```
/reading-code-for-design Walk me through what happens when a customer submits an order. Show what changes if a product is unavailable.
```

```
/proving-changes Prove the retry fix works end-to-end
```

```
/answer-me-with-html Explain how the event loop works
```

## 🔄 Typical Workflows

### Planning a Feature
1. `/talk` - Understand the goal and surface assumptions
2. `/shape` - Design the structure
3. `/proving-changes` - Verify end-to-end

### Debugging
1. `/find-core-problem` - Identify the real issue
2. `/explaining-code` - Document the current behavior
3. `/proving-changes` - Prove the fix works

### Documentation
1. `/explaining-code` - Generate technical explanation
2. `/plain-writing` - Clean up the prose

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
- [tw93/waza](https://github.com/tw93/waza)

Additional skills adapted from Claude Code's built-in skill library.
