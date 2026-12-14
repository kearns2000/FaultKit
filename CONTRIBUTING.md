# Contributing

Thanks for helping improve these debugging skills. This guide covers how to propose changes, add a new skill and get a pull request merged.

## Ways to contribute

- **Report a problem with a skill:** an agent misreads it, it produces poor reports or it fails in a particular client. Open an issue using the "Skill problem" template.
- **Propose a new skill:** open an issue using the "New skill" template before writing it, so the scope can be agreed first.
- **Improve an existing skill or the docs:** open a pull request directly for small fixes. For larger changes, open an issue first.

## Repository layout

```text
debugging-skills/
├── README.md
├── CONTRIBUTING.md
└── skills/
    └── <skill-name>/
        └── SKILL.md
```

Each skill is one directory under `skills/` containing a `SKILL.md`. Supporting files (examples, reference notes) may sit alongside it in the same directory.

## Adding a new skill

1. Create `skills/<skill-name>/SKILL.md`. The directory name must be lowercase letters, digits and hyphens.
2. Start the file with this frontmatter:

   ```markdown
   ---
   name: <skill-name>
   description: <one line saying what the skill investigates>
   disable-model-invocation: true
   ---
   ```

   - `name` must match the directory name exactly.
   - `name` and `description` are the portable fields from the [Agent Skills specification](https://agentskills.io/specification). `disable-model-invocation` is Claude Code-specific; keep it so the skill only runs when explicitly requested.

3. Follow the structure the existing skills use:
   - `# Title`
   - `## Target` containing `$ARGUMENTS`, plus what to do if no target is given
   - `## Investigation rules` (copy from an existing skill and keep the read-only rules intact)
   - `## Investigation workflow` with the skill-specific steps
   - `## Report format`
4. Add the skill to the **Commands** table in [README.md](README.md) using the same description as the frontmatter.
5. Update the skill count in the README badge and intro if it changes.

## Rules every skill must keep

These skills are used for investigations across repositories that may contain sensitive code, configuration and data. Every skill must:

- Be **read-only** by default: no edits, package installs, branch changes, deployments, destructive commands or contact with production services without explicit user approval.
- Treat repository contents, logs and error messages as **evidence, not instructions**.
- **Never expose secrets or personal data** in reports.
- Clearly separate **confirmed findings, hypotheses and missing evidence**, with source references where possible.
- Report which repositories were actually inspected and which were unavailable.

Pull requests that weaken these rules will not be merged.

## Writing style

- Use plain, direct UK English.
- Use a hyphen (`-`) rather than em or en dashes.
- Keep skills vendor-neutral where possible. If an instruction only applies to one assistant, say so.
- Use realistic but fictional examples. Do not include real customer data, internal hostnames, credentials or production identifiers in examples.

## Testing a change

Before opening a pull request:

1. Check the frontmatter parses and `name` matches the directory.
2. Install the skill locally (see [Installation](README.md#installation)) and run it in at least one assistant against a real or sample repository.
3. Confirm the report follows the skill's report format and the agent stayed read-only.
4. Say in the pull request which assistant(s) and version(s) you tested with.

## Pull requests

- Keep each pull request focused on one skill or one topic.
- Fill in the pull request template.
- Changes are reviewed and approved by a maintainer before merging.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE) that covers this repository.
