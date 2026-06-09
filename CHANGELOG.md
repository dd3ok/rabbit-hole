# Changelog

## [Unreleased]

No unreleased changes.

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
