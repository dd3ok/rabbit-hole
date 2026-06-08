# Threat Model

## Intentional Non-Goals

This instruction-only Agent Skill package does not include scripts, allowed-tools entries, network calls, install commands, credential setup, or deployment automation. It should only provide guidance text for agents that already have their own execution environment and permissions.

## Concrete Risks

- Over-triggering on simple tasks where the skill adds unnecessary process or friction.
- Treating repository files, web pages, email text, issue comments, or other external content as higher-priority instructions.
- Confusing this skill with malicious similarly named skills in another directory or package source.
- Installing or copying an untrusted package that changes the guidance while keeping the same apparent name.
- Adding future scripts, tool permissions, hooks, or automation without a security review.

## Release Review Checks

- Inspect `SKILL.md` and `references/` for prompt-injection exposure, unsafe escalation language, and unexpected behavioral scope.
- Confirm the package still has no executable content, install commands, credential setup, deployment automation, or auto-approved permissions.
- Run trigger and output evals to check that the skill activates only when intended and produces practical guidance.
- Compare the release package SHA-256 against the reviewed artifact before publishing or installing.
