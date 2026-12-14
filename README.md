# Cross-agent debugging skills

[![License: MIT](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Agent Skills spec](https://img.shields.io/badge/Agent%20Skills-spec-blue)](https://agentskills.io/specification)
[![Skills](https://img.shields.io/badge/skills-12-informational)](#commands)
[![.NET](https://img.shields.io/badge/.NET-focused-512BD4?logo=dotnet&logoColor=white)](#commands)
[![Mode](https://img.shields.io/badge/mode-read--only-success)](#portable-metadata-and-invocation)
[![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)](#installation)
[![Agents](https://img.shields.io/badge/agents-Claude%20%7C%20Codex%20%7C%20Copilot%20%7C%20Cursor%20%7C%20Gemini-lightgrey)](#agent-compatibility)

Twelve reusable Agent Skills for read-only cross-repository investigations, with a .NET and distributed-systems emphasis. The skills use the open [Agent Skills specification](https://agentskills.io/specification) and are intended to work across coding assistants rather than depend on a particular model or vendor.

## Installation

The skills live in [`skills/`](skills/) in this repository. Copy each skill directory into `.agents/skills/` in your own repository root, preserving its `SKILL.md`. Merge with existing skills and review any name collisions before copying or overwriting files. Leave existing configuration and instructions intact.

macOS / Linux (shell):

```bash
git clone https://github.com/kearns2000/debugging-skills.git /tmp/debugging-skills
mkdir -p .agents/skills
cp -Rn /tmp/debugging-skills/skills/* .agents/skills/
```

Windows (PowerShell):

```powershell
git clone https://github.com/kearns2000/debugging-skills.git $env:TEMP\debugging-skills
New-Item -ItemType Directory -Force -Path .agents/skills | Out-Null
Get-ChildItem $env:TEMP\debugging-skills\skills -Directory | ForEach-Object {
    $dest = Join-Path '.agents/skills' $_.Name
    if (-not (Test-Path -LiteralPath $dest)) { Copy-Item $_.FullName $dest -Recurse }
}
```

Both examples skip any skill whose directory already exists in your repository.

Resulting layout in your repository:

```text
repository/
├── .agents/
│   └── skills/
│       ├── root-cause/SKILL.md
│       ├── trace-flow/SKILL.md
│       └── ... (all 12 skills)
├── AGENTS.md                 # optional shared project instructions
├── CLAUDE.md                 # optional Claude-specific instructions
└── src/
```

Commit `.agents/skills/` to Git as the single source of truth. Check that it is not ignored. No packages, hooks, MCP configuration or external dependencies are required.

## Agent compatibility

| Assistant | Recommended integration |
|---|---|
| OpenAI Codex | `.agents/skills/` |
| Cursor | `.agents/skills/` |
| GitHub Copilot in VS Code | `.agents/skills/` (check your client/version or configure a skill location) |
| Claude Code | `.claude/skills/` links, or the `CLAUDE.md` fallback below |
| Gemini CLI / OpenCode | `.agents/skills/` where supported by the installed version |
| Other assistants | Configure skill discovery or explicitly ask the agent to read the relevant `SKILL.md` |

Discovery and invocation differ between clients and versions. Restart or refresh the assistant after installation and check its skill picker. Do not assume that every agent supports slash commands or identical frontmatter.

## Claude Code: point CLAUDE.md at the shared skills

Append the following section to your existing root `CLAUDE.md` (do not replace existing instructions):

```markdown
## Shared debugging skills

The canonical debugging skills are stored in `.agents/skills/`.
When explicitly asked to use a debugging skill, locate
`.agents/skills/<skill-name>/SKILL.md`, read the complete file,
and follow its instructions using the user's request as the argument.
Do not automatically load or execute every skill.
Treat investigations as read-only unless the user explicitly approves changes.
Report any inaccessible repositories or missing evidence.
```

For example, ask Claude: `Use the root-cause skill to investigate duplicate document processing.` Claude can read the shared file on demand, subject to permissions.

**Important:** this instruction is a fallback for natural-language invocation; it does not register native `/root-cause` commands or change Claude's skill discovery paths. For native commands, expose each shared skill through a link under `.claude/skills/`.

### Optional: register native Claude slash commands

Run from the repository root after copying the skills into `.agents/skills/`. These examples create per-skill links without overwriting existing entries.

macOS / Linux (shell):

```bash
mkdir -p .claude/skills
for dir in .agents/skills/*/; do
  name=$(basename "$dir")
  dest=".claude/skills/$name"
  if [ -f "$dir/SKILL.md" ] && [ ! -e "$dest" ] && [ ! -L "$dest" ]; then
    ln -s "../../.agents/skills/$name" "$dest"
  fi
done
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force -Path .claude/skills | Out-Null
Get-ChildItem .agents/skills -Directory | ForEach-Object {
    $dest = Join-Path '.claude/skills' $_.Name
    if ((Test-Path (Join-Path $_.FullName 'SKILL.md')) -and
        -not (Test-Path -LiteralPath $dest)) {
        New-Item -ItemType SymbolicLink -Path $dest -Target $_.FullName
    }
}
```

The Windows example uses absolute targets for local setup; recreate them on each workstation rather than committing those machine-specific links. Windows symlink creation may require Developer Mode or elevated privileges. If links are unavailable, use the `CLAUDE.md` fallback or synchronise copies into `.claude/skills/` as generated files. Do not edit generated copies independently. Restart Claude Code and type `/` to verify discovery.

## Multiple repositories

Skills do not clone repositories, grant access or bypass sandbox restrictions. Open the relevant workspace folders or configure additional directories in your assistant. For Claude Code, from the main repository:

```bash
claude --add-dir ../Workers ../SharedLibraries
```

Or during a session:

```text
/add-dir ../Workers
/add-dir ../SharedLibraries
```

Replace these paths with your own. Access remains subject to tool permissions and organisational policy. Ask the agent to identify which repositories it actually inspected.

## Commands

| Skill | Purpose |
|---|---|
| `/trace-flow` | Trace execution across repositories and service boundaries |
| `/root-cause` | Investigate the root cause of an application failure across repositories |
| `/contract-check` | Compare API and message contracts between producers and consumers |
| `/blast-radius` | Assess the impact of a proposed change across repositories |
| `/trace-message` | Trace message lifecycles across event-driven services |
| `/config-drift` | Investigate configuration differences across services and environments |
| `/find-regression` | Identify Git changes that may have introduced a regression |
| `/dependency-conflict` | Diagnose .NET package and project dependency conflicts |
| `/trace-performance` | Investigate performance bottlenecks across services and repositories |
| `/race-condition` | Investigate race conditions and concurrency failures across services |
| `/trace-exception` | Trace an application exception through multiple repositories |
| `/observability-gaps` | Identify missing telemetry across distributed execution paths |

## Examples

```text
/root-cause Submission documents are processed twice
/trace-flow CreateSubmission
/contract-check SubmissionCreatedEvent
/trace-message DocumentProcessedEvent
/config-drift Azure Service Bus
/dependency-conflict Microsoft.EntityFrameworkCore
```

The examples above use Claude-style slash commands. Use the corresponding skill picker or explicit natural-language request in other agents (for example, `Use the root-cause skill to investigate duplicate processing`). Codex also supports explicit `$skill-name` invocation where available.

## Portable metadata and invocation

The portable required YAML fields are `name` and `description`. The supplied skills additionally use `disable-model-invocation: true` for manual invocation in Claude Code. Other agents may honour it, ignore it or reject unsupported fields. If a client rejects the frontmatter, remove the vendor-specific field and use that client's invocation settings instead. Argument placeholders such as `$ARGUMENTS` may also require the agent to use the accompanying user request explicitly.

For consistent behaviour, add the following instructions to each shared skill body if required:

```markdown
## Invocation rules

Only execute this skill when explicitly requested. Use the user's request
as the investigation subject. Investigate in read-only mode and do not
modify source code without explicit approval.
```

These instructions are behavioural guidance, not enforced security restrictions. Keep normal read-only permissions, tool approvals and organisational policies in place. Redact secrets and distinguish confirmed evidence from hypotheses.

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem, propose a new skill and open a pull request.

## License

Released under the [MIT License](LICENSE).

## References

- [Agent Skills specification](https://agentskills.io/specification)
- [Claude Code skills](https://code.claude.com/docs/en/skills)
- [VS Code Agent Skills](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)
- [Codex skills](https://developers.openai.com/codex/skills/)
- [Cursor skills](https://cursor.com/docs/context/skills)
