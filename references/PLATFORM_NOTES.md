# Platform Notes

## OpenAI Codex

Copy the folder to one of Codex's skills locations, for example:

```text
.agents/skills/rabbit-hole/
```

Use direct invocation if needed. This is text to type in a Codex prompt, not a shell command:

```text
$rabbit-hole explore this unfamiliar API and produce the smallest verified experiment
```

Keep this as a skill, not a plugin, while iterating locally. Package as a plugin only if distributing broadly.

## Claude Code

Copy the folder to either:

```text
~/.claude/skills/rabbit-hole/
.claude/skills/rabbit-hole/
```

Invoke directly:

```text
/rabbit-hole investigate this bug with a minimal repro first
```

No `allowed-tools` frontmatter is included. This is deliberate: tool permissions should remain governed by the user's workspace trust and permission settings.

## Google ADK SkillToolset

Load the folder as a file-based skill with ADK's skill loader / SkillToolset pattern. Keep `SKILL.md` as L2 instructions and load reference files only if the agent needs audit or platform details.

## OpenClaw

Place the folder in the OpenClaw skills directory and test locally before sharing. This package is instruction-only and does not include `scripts/`, which reduces command-injection and dependency risk.

If publishing through ClawHub, confirm licensing with the maintainer first. MIT and MIT-0 are different permissive license postures, and ClawHub publication may place the hosted copy under MIT-0 terms.

## Hermes Agent

Copy to:

```text
~/.hermes/skills/rabbit-hole/
```

Hermes can load it as an on-demand skill. If used heavily, let Hermes' curator or skill-management flow refine it based on real sessions and repeated corrections.

## Generic Agent Skills-compatible clients

Use the runtime profile when the client indexes or uploads the whole skill folder into model-accessible context:

```text
rabbit-hole/
|-- SKILL.md
|-- LICENSE
\-- templates/
```

Use the full source/evidence package when you need local audit notes, platform notes, release history, security notes, or eval rerun material:

```text
rabbit-hole/
|-- SKILL.md
|-- README.md
|-- LICENSE
|-- references/
|-- templates/
|-- evals/
\-- security/
```

Do not treat the runtime profile as evidence deletion. It is an install profile for normal task execution. The source repository and release artifacts keep the full evidence trail.

The `name` matches the folder name, uses lowercase letters and hyphens, and stays under 64 characters. The `description` is under 1024 characters and front-loads trigger terms.

## Cross-vendor packaging notes

The `templates/` directory is intentional because `SKILL.md` references those exact paths. Some clients describe copyable templates as `assets/`; do not add an empty `assets/` directory or rename `templates/` unless making a target-specific package and updating the paths in `SKILL.md`.

Keep `evals/`, `references/`, `security/`, and `CHANGELOG.md` out of runtime-only bundles unless the target client needs local audit or rerun material. They are source/evidence files, not normal execution instructions.
