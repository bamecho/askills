---
name: create-verification-skill
description: "Creates a project-local skill for verifying an app, service, CLI, or library through its public interface. Use when asked to set up reusable verification steps for a project."
disable-model-invocation: true
---

# Create a verification skill

Generate the verification skill in `.agents/skills/verify-<app>/` at the project root. Give a future agent enough detail to run a real feature and capture evidence without prior knowledge of the project.

## 1. Inspect the project

Answer these from the codebase and only ask the user what you cannot observe:

- **Surface:** what does a user actually touch? A web UI, a CLI/TUI, a desktop app, an API, a mobile app, a library? A repo can have several; pick the primary one and note the rest.
- **Run:** how does the project run locally? Prefer documented commands for setup, build, and startup. List the configuration, test data, and access the run requires.
- **Drive:** how can an agent exercise the public interface? Reuse the project's existing tools. Use browser automation for web interfaces and HTTP requests for services when suitable. Run ordinary CLI commands directly and check their output and exit codes. Use a PTY or tmux when a terminal interface needs key input or terminal behavior. For libraries, call the public API through an existing test or example when available.
- **Observe:** what evidence can be captured? Screenshots, terminal transcripts, response bodies, logs, exit codes, DB state.
- **Isolate:** can concurrent runs use separate ports, data directories, or profiles? If runs share one instance, document how to run them serially.

## 2. Generate the skill

Write `SKILL.md` in the verification skill directory. Set `name: verify-<app>` in the YAML frontmatter. In `description`, name the project, the interface, and when to use the skill. Ground each section in the project. If a step is unknown, record what information is missing.

- **Launch:** give the exact setup and invocation commands. For a long-running app, show how to tell when it is ready. For a CLI or library, give the build or test setup needed before running a command or calling the API.
- **Doctor:** show how to check the applicable prerequisites without changing state. Examples include the build version, isolated test data, and readiness of a running service.
- **Drive:** the harness recipe with real selectors/commands from this repo, not examples. Prefer stable handles (ARIA labels, data attributes, prompt strings, route paths) over coordinates and tab order.
- **Evidence:** what to capture for a proof and where it goes. State the proof standards: exercise the real user path, not internal setters or test-only endpoints; capture the action and the resulting state, not just the final screen; verify side effects (files written, rows inserted, messages sent) alongside what's visible; mocks only where a production boundary already isolates the external system. When the safe path is a dry-run or test mode, verify what it actually skips by observing (files, network, git refs) rather than trusting its name: some dry-runs still touch the network or open a browser.
- **Cleanup:** how to tear down instances the run created. Never kill by process name; kill what you started. Cleanup removes instances and scratch state, never the evidence: proof artifacts survive the teardown, in a location the skill names.
- **Helpers:** give the exact command to run each bundled helper.

## 3. Seed the feature map

Create `features/README.md` and one file per mapped feature inside the verification skill directory. Start with three to five common features if the project has that many. Follow the [feature map example](references/feature-map-example/). Each feature file lists its entry points, how to exercise them, and the observable results. Use the headings `Sub-features`, `How to get to it (user POV)`, `Driving it with <harness>`, and `Gotchas`. Record which entry points each run covers.

## 4. Prove the generated skill before handing it over

Follow the generated instructions to run one mapped feature end to end. Set up the project, check prerequisites, exercise the feature, capture evidence, and clean up. Confirm the evidence still exists at the named location after cleanup. Clean up failed attempts too. Fix errors in the generated instructions or helpers and retry.

If a build, startup, or other project prerequisite blocks the run, record the attempted command, the error, and the steps that remain unverified. Deliver the skill as a draft until one mapped feature runs end to end. Leave product fixes to a separate task.

## 5. Point to maintenance

Point the user to `/maintain-verification-skill` to update the verification steps as the project changes.
