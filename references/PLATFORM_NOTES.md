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

## Hermes Agent

Copy to:

```text
~/.hermes/skills/rabbit-hole/
```

Hermes can load it as an on-demand skill. If used heavily, let Hermes' curator or skill-management flow refine it based on real sessions and repeated corrections.

## Generic Agent Skills-compatible clients

The package follows the common folder format:

```text
rabbit-hole/
+-- SKILL.md
+-- references/
+-- evals/
+-- LICENSE
```

The `name` matches the folder name, uses lowercase letters and hyphens, and stays under 64 characters. The `description` is under 1024 characters and front-loads trigger terms.
