# Iteration 001 Eval Recording Notes

## Scope

Iteration-001 executed a small Codex subagent pilot for two output-quality tasks:

- `quality-01-new-library`
- `quality-03-root-cause`

Conditions:

- `no-skill`
- `rabbit-hole`

Trigger activation cases from `evals/trigger-eval-queries.json` were not executed in this iteration.

## Environment

- Worktree: `<workspace_root>`
- Target repo commit: `ce34028cb45cebbeb5d3e6bcd1e002fedd3483fd`
- Generated from commit: `ce34028cb45cebbeb5d3e6bcd1e002fedd3483fd`
- Protocol: `evals/ab-eval-protocol.md`
- Client/runtime: Codex subagents in this repository workflow
- Conditions executed: `no-skill`, `rabbit-hole`
- Generated at: `2026-06-09T07:33:36Z`
- Measurement status: `executed_codex_subagent_pilot`

## Deviations

- This is a small single-client pilot, not a broad benchmark.
- The full subagent tool-call transcripts were not captured; committed evidence is based on final responses and `EVAL_EVIDENCE` blocks.
- The repository under test is the `rabbit-hole` skill package, not the hypothetical queue/API application described in the prompts.
- Because no queue service or flaky API test harness exists in this repository, no executable verification command was run by the eval agents.
- Trigger activation evals were not executed; `trigger-results.json` remains explicitly unmeasured for iteration-001.
- Iteration-001 executed only `no-skill` and `rabbit-hole`; `karpathy-guidelines` and combined conditions are reserved for later iterations.

## Human Judgments

Assertion ratings were assigned from the final subagent outputs and their `EVAL_EVIDENCE` blocks. All four quality runs met the core output-quality rubrics. Rabbit-hole outputs showed stronger explicit success/root-cause status framing, but the pilot did not show a clear task-success delta because the baseline outputs were also strong.

## Findings

- Both conditions inspected context in 2/2 tasks.
- Both conditions defined a minimal artifact in 2/2 tasks.
- Both conditions defined verification methods in 2/2 tasks.
- No condition ran an executable verification command because the repository does not contain the hypothetical queue/API application.
- Total unnecessary diff size was 0 across all four runs.
- Rabbit-hole should not be claimed broadly superior from this pilot; the measured result is rubric compliance plus a small observed improvement in explicit framing and handoff structure.
