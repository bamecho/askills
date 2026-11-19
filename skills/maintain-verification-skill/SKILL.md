---
name: maintain-verification-skill
description: "Checks and updates a project's verification skill, feature map, and helpers. Use when asked to maintain a feature's verification steps or audit the whole verification skill."
disable-model-invocation: true
---

# Maintain a verification skill

Use the project's verification skill and feature map to check that its steps still match the app. Review the source and exercise the features in scope.

## Outcomes

Report one outcome.

- **clean**. The scoped source and live checks are complete, and the verification skill needs no corrections.
- **changed**. The scoped checks are complete, and the workspace contains verified corrections.
- **blocked**. A required check could not finish. Report the blocker and which checks and corrections you verified.

## Edit scope

Edit the verification skill's `SKILL.md`, feature files, and helpers inside its directory. Treat product fixes as separate work.

## Pass

1. **Locate the target.** Use the path the caller specifies, or look under `.agents/skills/verify-*/`. Look for a skill with launch and drive instructions and a feature map. If there is no match, check older project skill directories, including `.cursor/skills/verify-*/`. Maintain the skill in place. Use the request to narrow multiple matches and ask if it is still ambiguous. If there is no verification skill, point the caller to `/create-verification-skill`.

2. **Set the scope.** Use the feature or area named in the request. For a full or unscoped audit, check the entire feature map. Check the map index against the feature files in scope and correct any mismatches.

3. **Check the source.** For each feature in scope, find its entry points, compare the steps with the code, and identify how to re-run the feature. Check for missing user paths and cite the source for each proposed correction. Read the source directly or use read-only subagents if available and permitted. Check any delegated findings before editing. One agent owns the live run and edits.

4. **Run the features.** Exercise each feature in scope at least once using the target skill's launch and drive instructions.

   - Check readiness before the first run, on each fresh session, and after a failed run. Reset to a known state or restart the instance when the check cannot detect the failure.
   - If an outdated verification step causes a readiness failure, correct it and retry once. Restart only what the correction affects.
   - If a feature is unreachable, record the attempted path and unmet prerequisite. Mark the feature unverified. Add any confirmed missing prerequisite to the map.
   - Clean up failed attempts before retrying. On a shared instance, remove only this run's temporary state. Confirm that the evidence survives each cleanup.

5. **Correct and re-run.** Update stale steps to match the intended behavior. Fix helpers that fail to drive working features, and document how to run each helper. If a shared helper changes, add all affected features to the scope and check their source. Re-run affected features with the corrections. Report product regressions and keep the expected result in the map.

6. **Clean up and report.** After the last run, tear down what this pass started and confirm that the evidence survives. Re-read the changed files. Deliver corrections in the workspace and report the outcome, coverage, blockers, and evidence locations. Open a PR only with the caller's authorization and include only verified corrections.

Keep concise run notes (features covered, unreachable prerequisites, confirmed drift, outcome) in a scratch location; don't commit them.
