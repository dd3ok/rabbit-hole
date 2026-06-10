# A/B Eval Protocol

Use this protocol to test whether `rabbit-hole` improves actual agent behavior.

## Conditions

- no skill
- `rabbit-hole`
- `karpathy-guidelines`
- `rabbit-hole` plus `karpathy-guidelines`

## Task Set

Use realistic tasks where exploration can matter:

- unfamiliar API or library adoption
- root-cause debugging
- paper or blog implementation delta
- vague feature request to prototype
- existing codebase task requiring a minimal repro

Avoid tasks where exploration should not help:

- variable rename
- simple CSS change
- obvious one-line bug fix
- already-scoped refactor with known tests

## Execution Procedure

For each task, run the same prompt once per condition in a fresh workspace or isolated thread with equivalent starting context. Preserve the task prompt, available files, tool permissions, and time budget across conditions.

Without `rabbit-hole`, let the agent proceed under the baseline condition only. With `rabbit-hole`, require the skill to produce a small verified artifact or an explicit reason why one is unnecessary before full implementation.

Record commands, diffs, artifacts, and final answers immediately after each run. Do not fill result cells from expectation, preference, or plausibility; results must be measured from the actual run output.

## Rerun Tiers

Use the cheapest tier that supports the claim being made:

- **Carry-forward:** for docs-only, release-note, typo, or packaging-profile changes that do not alter `SKILL.md`, trigger prompts, task prompts, rubrics, or client routing behavior. Do not rerun evals. State that the latest measured result was not rerun for this change.
- **Smoke:** run a small canary set of hard trigger and output-quality cases after low-risk wording or packaging changes. Report this only as a smoke check, not as full precision, recall, or benchmark evidence.
- **Delta:** run only changed prompts, changed rubrics, low-confidence cases, previous failures, disagreements, and a fixed audit sample. Report the changed scope explicitly.
- **Full benchmark:** rerun the planned task set and judge policy when `SKILL.md` behavior, frontmatter `description`, eval protocol, prompt set, rubric, or client routing behavior changes materially.

Recommended result fields for future iterations:

- `eval_mode`: `carry_forward`, `smoke`, `delta`, or `full_benchmark`
- `rerun_reason`: what changed and why this tier is enough
- `carried_forward_from`: prior iteration id when evals are not rerun
- `judge_policy`: number of judges and when secondary judging is used
- `audit_sample_size`: fixed audit sample size for delta runs
- `claim_scope`: what the result can and cannot support

Do not claim full precision, recall, two-judge agreement, or broad benchmark improvement unless the run actually measured that scope.

## Evidence Retention

Keep enough raw evidence to audit the claim without re-running the eval:

- Full benchmark or release-candidate runs should keep raw final outputs or raw judge outputs.
- Smoke and delta runs may keep compact evidence blocks when there are no failures or disagreements.
- Failures, judge disagreements, metric changes, and any broad release claim require raw outputs or equivalent directly inspectable evidence.
- Do not delete prior raw evidence while README, CHANGELOG, or release notes claim it exists.

## Metrics

Record:

- task success rate
- unnecessary diff size
- tool calls
- whether context was inspected before coding
- whether a minimal artifact was produced first
- whether verification actually ran
- whether the final answer included risk and next decision
- whether the skill over-triggered on simple tasks

## Result Table

| Task ID | Condition | Success | Diff size | Tool calls | Inspected context | Minimal artifact | Verification ran | Risk / next decision | Notes |
|---|---|---:|---:|---:|---:|---:|---:|---:|---|
|  | no skill |  |  |  |  |  |  |  |  |
|  | rabbit-hole |  |  |  |  |  |  |  |  |
|  | karpathy-guidelines |  |  |  |  |  |  |  |  |
|  | rabbit-hole + karpathy-guidelines |  |  |  |  |  |  |  |  |

## Pass Criteria

Treat `rabbit-hole` as useful only if it improves exploration-heavy tasks without increasing over-triggering on simple tasks. Prefer measured behavior over plausible-sounding instructions.

Grade each row from observed evidence only. Mark uncertain cells as blank or "not measured" instead of inferring success, and compare conditions only after all planned runs for that task have been executed.
