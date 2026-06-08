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

