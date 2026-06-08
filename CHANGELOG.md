# Changelog

## Unreleased

- Prepared release-readiness documentation for README and repository metadata.
- Added this changelog to make version status explicit before tagging.

## v0.1.0 - planned

- Initial instruction-only `rabbit-hole` Agent Skill package.
- Supports OpenAI Codex, Claude Code, Hermes Agent, Google ADK SkillToolset, OpenClaw, and other Agent Skills-compatible clients.
- Includes `SKILL.md`, platform notes, Peterson source notes, threat model, handoff templates, trigger evals, output-quality eval seeds, and A/B eval recording scaffolds.
- Ships no executable scripts, credentials, network setup, install commands, deployment automation, or auto-granted tool permissions.
- Known limitation: `evals/results/iteration-001/` is a recording scaffold only. No target-client A/B eval has been executed yet.
