# Changelog

## [Unreleased]

No unreleased changes.

## [0.2.0] - 2026-06-09

### Added

- Added executed Codex subagent A/B eval results for iteration-001.
- Added raw final outputs for the iteration-001 pilot.
- Added a measured evidence summary to README.

### Changed

- Updated validation reporting from scaffold-only to measured iteration-001 results.
- Updated iteration-001 benchmark and quality results from `not_run` / `not_measured` placeholders to completed pilot results.

### Known limitations

- Evaluation is a small single-client pilot and should not be treated as a broad benchmark.
- Full subagent tool-call transcripts were not captured; committed evidence is based on final responses and `EVAL_EVIDENCE` blocks.
- No executable verification command ran because the repository is the skill package, not the hypothetical queue/API app used in the prompts.

## [0.1.0] - 2026-06-09

### Added

- Initial instruction-only `rabbit-hole` Agent Skill package.
- Release-readiness README sections and changelog.
- Supports OpenAI Codex, Claude Code, Hermes Agent, Google ADK SkillToolset, OpenClaw, and other Agent Skills-compatible clients.
- Includes `SKILL.md`, platform notes, Peterson source notes, threat model, handoff templates, trigger evals, output-quality eval seeds, and A/B eval recording scaffolds.

### Security

- Ships no executable scripts, credentials, network setup, install commands, deployment automation, or auto-granted tool permissions.

### Known limitations

- `evals/results/iteration-001/` is a recording scaffold only. No target-client A/B eval has been executed yet.
