# Repository Guidelines

## Project structure

- Edit the plugin's skills in `skills/<skill-name>/SKILL.md`. Skills in `deprecated-skills/` are kept for reference only and are not loaded. The manifest at `.codex-plugin/plugin.json` points Codex to `skills/`, and `README.md` lists the skills by purpose.
- Keep scripts, references, and examples with the skill that uses them.
- Use `rules/` for companion rules. Treat `copy/skills-main/` as a reference copy and `.agents/` as local runtime configuration.

## Local development commands

- Run commands from the repository root. Invoke a skill as `/<skill-name>` in a supported assistant, for example `/shape Design the authentication module`.
- Run `node skills/answer-me-with-html/scripts/am.mjs render <draft.md> --no-open` to render an HTML page locally. Use the same script's `lint` command to check a draft against its writing rules.
- Run `python3 skills/wayfinder/scripts/frontier.py --help` for map commands. Pass an effort directory to list its ready, claimed, and blocked tickets.

## Style and naming

- Use lowercase, hyphenated skill directories and match the YAML `name` to the directory. In `description`, say what the skill does and when to use it. Update the README index when adding or renaming a skill.
- Follow the README's ASD-STE100 guidance. Use concrete words, consistent terms, and one idea per sentence. Aim for 20 words or fewer per sentence.
- Match the indentation in the file you edit. The plugin manifest uses two spaces, and the Wayfinder Python script uses four.

## Testing

- Check the affected skill with a representative prompt and confirm the expected output or action. For script changes, run the script on a relevant example and inspect the result.
- Run `node --check` on changed `.mjs` files to check syntax. Use `git diff --check` to catch whitespace errors.

## Commits and pull requests

- Prefer a short, imperative subject with a type and optional scope, such as `fix(shape): correct flow diagram syntax`.
- In the PR, summarize the behavior change and how you checked it. Link a related issue when one exists and include a screenshot or sample output for visual changes.
