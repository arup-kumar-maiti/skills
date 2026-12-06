# Skills

Reusable skills for Claude Code, Codex, and Cursor.

## Install

Paste this into Claude Code, Codex, or Cursor:

```text
Install every skill in the `shared/` directory of https://github.com/arup-kumar-maiti/skills for this client.

Download one source revision. Discover skills from immediate directories containing `SKILL.md`; do not treat `.policies` as a skill or hardcode skill names. If one skill is requested, select only that skill.

Use the client's normal user-level skill location when available; otherwise use its normal project location. Copy selected skills unchanged. Install `shared/.policies` unchanged beside the skill directories whenever selected skills reference it, so their relative links work. Before replacing a policy, if an unselected installed skill references it, preserve the policy and stop unless the new policy is identical or compatibility is established; report any conflict.

Before making changes, check all selected skills and required policies for conflicts. Install a target if absent; refresh it only if its `.agent-skills-origin` contains `https://github.com/arup-kumar-maiti/skills`. Otherwise preserve it and report a conflict. If a required policy cannot be installed or refreshed safely, do not install or refresh skills that depend on it. Do not replace a policy while any dependent skill would be left incompatible.

For a refresh, copy and verify the replacement in a temporary directory outside discovery, then replace the marked target. Preserve existing files if replacement fails. Never copy a skill directory into an existing target directory or leave a nested skill directory.

Use the client's normal mechanism to make each installed skill invocable. When a command wrapper is required, mark it with `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`; preserve and report unmarked same-name wrappers.

Clean up temporary files and report installed, refreshed, and skipped skills.
```

To install one skill, replace “every skill” with its directory name, such as `repo-standards`.

If using another installer, also copy `shared/.policies` beside the installed skill directories. The repository lifecycle policy is required by `repo-standards`, `create-commit`, and `create-pull-request`.

## Use

Invoke a skill by name:

- Claude Code: `/repo-standards`
- Codex: `$repo-standards`
- Cursor: `/repo-standards`

## Uninstall

Paste this into Claude Code, Codex, or Cursor:

```text
Uninstall every skill from https://github.com/arup-kumar-maiti/skills for this client.

Discover marked skills and command wrappers in the client's skill and command locations; do not hardcode skill names or treat `.policies` as a skill. If one skill is requested, select only that skill and its wrapper.

Remove only skill directories whose `.agent-skills-origin` contains `https://github.com/arup-kumar-maiti/skills` and only command wrappers marked `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`. Preserve unrelated files and unmarked wrappers.

Remove a marked `.policies` directory only when no remaining installed skill depends on it. If dependencies cannot be determined, preserve it. Preserve unmarked policies and all unrelated skills. Clean up temporary files and report removed and skipped skills.
```

To uninstall one skill, replace “every skill” with its directory name, such as `repo-standards`.
