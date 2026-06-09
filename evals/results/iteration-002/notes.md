# Iteration 002 Notes

## Scope

Iteration-002 executed a trigger activation eval for the `rabbit-hole` skill description.

The eval used all 26 prompts from `evals/trigger-eval-queries.json`:

- 13 expected should-trigger prompts
- 13 expected should-not-trigger prompts
- English and Korean prompt coverage

## Method

Two independent Codex subagent judges classified each prompt using only the skill name and description under test. They were not given expected labels and were instructed not to inspect repository files.

The final observed label was accepted when both judges agreed. They agreed on all 26 prompts.

## Environment

- Worktree: `<workspace_root>`
- Target repo commit: `f76b8c73464b1707d6d490179c9fdaea2770183f`
- Generated from commit: `f76b8c73464b1707d6d490179c9fdaea2770183f`
- Source file: `evals/trigger-eval-queries.json`
- Generated at: `2026-06-09T11:10:18Z`
- Measurement status: `executed_codex_subagent_trigger_judgment`

## Results

- Completed prompts: 26/26
- True positives: 13
- True negatives: 13
- False positives: 0
- False negatives: 0
- Precision: 1.00
- Recall: 1.00
- Accuracy: 1.00
- Judge agreement: 26/26

## Limitations

- This is a curated description-level trigger eval, not live client telemetry from OpenAI Codex, Claude Code, ADK, Hermes, or OpenClaw.
- The judges were model-based and classified prompt text; no platform auto-trigger logs were captured.
- The prompt set is small and intentionally representative, so the result should not be treated as broad production precision/recall.
- The eval measures whether the description separates obvious should-trigger from should-not-trigger examples, not whether every real user request will be routed correctly.

## Next Decision

Keep the current `description` unchanged. A useful next iteration would run the same trigger set against one or more actual clients that expose skill-selection logs or observable activation behavior.
