# Best-Practice Audit

Verdict: **best-practice aligned for the rabbit-hole exploration skill**.

This is not a final production deployment skill. Its job is narrower: help an agent turn uncertainty into a small verified artifact, then hand off to a cautious implementation workflow.

## Scorecard

| Area | Verdict | Notes |
|---|---:|---|
| Format compatibility | Pass | Uses a folder with `SKILL.md`, YAML frontmatter, `name`, `description`, and a separate root `LICENSE` file. |
| Name | Pass | `rabbit-hole` is lowercase, hyphenated, under 64 chars, and matches the folder. |
| Description | Pass | Front-loads trigger terms: unfamiliar code, APIs, papers, prototypes, vague features, root-cause debugging. |
| Scope | Pass | One coherent job: exploration before full implementation. |
| Activation boundaries | Pass | `Use When` and `Avoid When` reduce false positives. |
| Progressive disclosure | Pass | Core instructions remain in `SKILL.md`; audit, handoff, platform notes, source notes, templates, and security notes are separate resources. |
| Concision | Pass | Main skill is short enough to stay in context after activation. |
| Procedure over philosophy | Pass | Uses an operating loop, debugging pattern, output contract, and safety constraints. |
| Verification | Pass | Requires real signal: tests, typecheck, lint, build, benchmark, repro, logs, or demo. |
| Safety | Pass | Instruction-only; no scripts; untrusted content warning; explicit approval for irreversible actions; release threat model included. |
| Evals | Pass | Includes trigger evals, a trigger matrix, output-quality eval seeds, golden-output rubrics, and an A/B eval protocol. |
| Portability | Pass | Keeps `SKILL.md` frontmatter to common `name` and `description`; license metadata lives in the root `LICENSE` file. |

## What changed from the earlier draft

1. Shortened the `description` so it survives truncation and works better as L1 metadata.
2. Added `Use When` and `Avoid When` to prevent over-triggering.
3. Added a stricter `Output Contract` so the agent ends with evidence, not narrative.
4. Kept Peterson's method as operational rules instead of biography or career advice.
5. Added explicit security constraints for untrusted repo/web/email/issue content.
6. Left out scripts and `allowed-tools` to keep permissions conservative across clients.
7. Added eval files so trigger behavior can be tested and improved.
8. Added anti-rationalization checks, handoff support, golden-output rubrics, and a release threat model.

## Why this is meaningfully different from a generic coding skill

A generic coding skill often says "write clean code, test it, avoid overengineering." That is too broad. This skill targets a specific failure mode: the agent enters an unfamiliar technical area and either hallucinates confidence, overbuilds, or edits too much before it has a working signal.

The skill forces a concrete loop:

```text
uncertainty -> small artifact -> gaps -> recursive resolution -> verification -> demo/decision -> cautious implementation
```

## Fit with Karpathy-style guidelines

This skill is an accelerator for exploration. Karpathy-style guidelines are a brake for final code changes.

Recommended composition:

```text
Rabbit Hole -> minimal verified artifact -> cautious implementation -> final tests/review
```

Do not use this skill alone as permission to make broad production changes.

## Known limitations

- It is intentionally generic across domains. For a specific stack, add a stack-specific companion skill.
- It does not include runnable validators. That is appropriate for v1 because the workflow is procedural, not a deterministic file transformation.
- It includes an A/B eval protocol, not completed A/B results. Run the protocol before claiming measured utility.
- It cannot guarantee good trigger behavior in every client. Use `evals/trigger-eval-queries.json` and `evals/trigger-matrix.md`, then revise the `description` if false positives or false negatives appear.
- Recent research suggests agent skills do not automatically improve software-engineering results; quality depends on fit, specificity, and compatibility with the target repo. This skill is therefore scoped narrowly and includes evals.

## Maintenance loop

After real use, update the skill only when there is repeated evidence:

- Same false trigger appears multiple times.
- Same relevant task fails to trigger.
- Agent repeatedly skips verification.
- Agent over-edits existing code.
- A project-specific gotcha appears often enough to deserve a companion skill.

Prefer small patches over large rewrites.
