# Changelog

## [Unreleased]

No unreleased changes.

## [0.3.2] - 2026-06-10

### Added

- Documented runtime install and source/evidence package profiles to reduce model-accessible context without changing skill behavior.
- Added eval rerun tiers, claim-scope rules, and evidence retention guidance to the A/B eval protocol.

## [0.3.1] - 2026-06-09

### Fixed

- Normalized corrupted Korean judge evidence strings in iteration-002 trigger eval artifacts.

### Changed

- Updated README release version to `v0.3.1`.
- Refreshed validation report timestamp without changing iteration-002 metrics.

## [0.3.0] - 2026-06-09

### Added

- Added executed trigger activation eval results for iteration-002.
- Added raw independent judge outputs for the trigger eval.
- Added README summary for measured trigger precision and recall on the curated seed set.

### Changed

- Updated validation reporting to point at iteration-002 as the latest measured eval.
- Clarified that measured results remain small evals and should not be treated as production routing telemetry.

### Known limitations

- Trigger activation was measured with model-based judges over curated prompts, not with live client auto-trigger logs.
- The result measures the current description against representative seed prompts only.
- It does not prove broad production precision or recall across arbitrary user requests.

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
