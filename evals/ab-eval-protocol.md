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
