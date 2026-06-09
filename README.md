# rabbit-hole

Rabbit Hole is a portable Agent Skills package for technical exploration work: unfamiliar code, new APIs, research papers, prototypes, vague features, and root-cause debugging.

The skill is intentionally instruction-only. It does not bundle executable scripts, credentials, network setup, or platform-specific automation. This keeps the blast radius small and makes it portable across OpenAI Codex, Claude Code, Google ADK SkillToolset, OpenClaw, Hermes Agent, and other Agent Skills-compatible clients.

## Why Rabbit Hole?

Generic coding guidelines are useful when the implementation path is already known. Rabbit Hole is for the step before that: uncertainty, exploration, and evidence.

Use it to slow down premature implementation when an agent is facing unfamiliar code, a new API, a paper idea, a vague feature, a prototype, or root-cause debugging. The expected output is a small verified artifact and a clear next decision, not a broad rewrite.

## Install quickstart

Copy the whole `rabbit-hole/` skill folder into your client's skill location. Keep `SKILL.md`, `references/`, and `templates/` together; `SKILL.md` references those paths directly.

Common targets:

- OpenAI Codex: `.agents/skills/rabbit-hole/`; invoke with `$rabbit-hole ...`.
- Claude Code: `~/.claude/skills/rabbit-hole/` or `.claude/skills/rabbit-hole/`; invoke with `/rabbit-hole ...`.
- Hermes Agent: `~/.hermes/skills/rabbit-hole/`; invoke with `/rabbit-hole ...`.
- Google ADK SkillToolset: load the folder as a filesystem skill.
- OpenClaw: place the folder in the OpenClaw skills directory.

See [Platform Notes](references/PLATFORM_NOTES.md) for client-specific caveats. This package is instruction-only: it includes no scripts, credentials, network setup, install commands, deployment automation, or auto-granted tool permissions.

## Example run

```text
$rabbit-hole explore this unfamiliar API and produce the smallest verified experiment
```

Expected behavior:

- Define one observable success criterion.
- Inspect relevant docs, source, tests, or examples.
- Build the smallest safe repro, spike, benchmark, fixture, or demo.
- Verify with a real signal.
- Report evidence, remaining risk, and the next decision.

## Compatibility

Rabbit Hole is designed for OpenAI Codex, Claude Code, Hermes Agent, Google ADK SkillToolset, OpenClaw, and other Agent Skills-compatible clients. It keeps runtime assumptions minimal by shipping instructions, references, templates, security notes, and eval scaffolds without executable scripts.

For client-specific installation paths and caveats, see [Platform Notes](references/PLATFORM_NOTES.md).

## Files

- `CHANGELOG.md` - release notes and version status.
- `SKILL.md` - the actual skill to install.
- `references/BEST_PRACTICE_AUDIT.md` - detailed design audit against current skills guidance.
- `templates/HANDOFF_TEMPLATE.md` - template for moving from exploration to cautious implementation.
- `references/PLATFORM_NOTES.md` - installation notes for major agent clients.
- `references/PETERSON_SOURCE_NOTES.md` - how the Gabriel Peterson source material was distilled into operational rules.
- `references/SOURCES.md` - research sources used during the audit.
- `security/THREAT_MODEL.md` - release-oriented threat model for this instruction-only package.
- `templates/project-run-recipe.md` - reusable project command discovery template.
- `evals/ab-eval-protocol.md` - protocol for comparing no-skill and skill-assisted runs.
- `evals/trigger-eval-queries.json` - should-trigger and should-not-trigger prompts for description testing.
- `evals/trigger-matrix.md` - trigger precision/recall recording matrix.
- `evals/output-quality-evals.json` - output-quality eval seeds.
- `evals/golden/*.expected.md` - expected-output rubrics for representative tasks.
- `evals/results/iteration-001/*` - first measured Codex subagent pilot results and raw final outputs.
- `evals/results/iteration-002/*` - measured trigger activation results and raw judge outputs.
- `LICENSE` - MIT license for this generated package.

## Versioning

The current public release is `v0.3.0`.

## Evaluation status

Iteration 001 is a small Codex subagent pilot comparing `no-skill` and `rabbit-hole` on two exploration-heavy output-quality tasks.

Iteration 002 is a curated trigger activation eval using two independent Codex subagent judges over 26 should-trigger and should-not-trigger prompts.

Observed results:

- Both conditions inspected context, defined a minimal artifact, and defined a verification method in 2/2 tasks.
- Rabbit Hole produced stronger explicit goal/status framing and handoff structure in the observed outputs.
- The trigger eval reached 26/26 judge agreement with precision 1.00 and recall 1.00 on the curated seed set.
- No executable verification command ran because this repository is the skill package, not the hypothetical queue/API app used in the prompts.
- No broad benchmark, production routing, or general utility claim is made from these small evals.

See `evals/results/iteration-001/` and `evals/results/iteration-002/`.

## License

MIT. See `LICENSE`.

## Recommended pairing

Use this skill for exploration. After it finds the smallest verified artifact, pair it with a cautious implementation or Karpathy-style coding guideline skill for production changes.

Recommended flow:

1. Activate `rabbit-hole` to explore uncertainty.
2. Produce a minimal repro, toy implementation, benchmark, notebook, failing test, or demo.
3. Capture evidence and remaining risk.
4. Switch to cautious implementation for the final diff.
5. Run the strongest available checks.

## Quick trigger examples

Should trigger:

- "This repo uses a library I don't know. Figure out the smallest safe way to try it."
- "Implement this paper idea, but first prove the delta with a minimal experiment."
- "This bug is weird. Find the root cause without rewriting everything."

Should not trigger:

- "Fix this typo."
- "Run the already-defined test suite."
- "Deploy this to production now."
