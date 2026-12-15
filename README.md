# Skills

Reusable skills for Claude Code, Codex, and Cursor.

## Install

Paste this into Claude Code, Codex, or Cursor:

```text
Install every skill in `shared/` from https://github.com/arup-kumar-maiti/skills for this client.

Verify one complete source revision. Discover immediate `shared/` directories containing `SKILL.md`, excluding `.policies`; never hardcode names. For a named request, select only that skill. Stop before changes if source or discovery is incomplete.

Use the client's normal user-level skill root, or its normal project-level skill root if unavailable, and its command root if needed. Stop if scope is ambiguous. Stay within these roots without following symlinks, including markers.

Check targets, policies and same-name wrappers first. Install absent targets. Refresh directories only when their regular `.agent-skills-origin` equals `https://github.com/arup-kumar-maiti/skills` apart from trailing whitespace. A wrapper must contain the exact comment `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`. Preserve and report foreign, unmarked, symlinked or ambiguous targets.

Copy skills and required `shared/.policies` unchanged, keeping policies beside skills. Verify policy ownership before replacement and compatibility with remaining dependents. If ownership or compatibility is unknown, preserve the policy. For unselected dependents, require identical or verified compatible policies. Block dependent installs or refreshes if policies cannot be installed safely.

Stage and verify replacements outside discovery before swapping. Preserve existing files on failure; never nest skills. Use native invocation, creating or replacing required wrappers only with the exact ownership comment above.

Clean up temporary files and report installed, refreshed, skipped and conflicting items.
```

For one skill, replace “every skill” with its directory name.

If using another installer, copy `shared/.policies` unchanged beside the installed skill directories when their relative links require it.

## Use

Invoke a skill by name:

- Claude Code: `/repo-standards`
- Codex: `$repo-standards`
- Cursor: `/repo-standards`

## Upgrade

Paste this into Claude Code, Codex, or Cursor:

```text
Upgrade every skill from https://github.com/arup-kumar-maiti/skills for this client.

Verify one complete source revision. Read Install and Uninstall in that revision's README.md; stop if either cannot be verified. Follow Install's discovery rule for the complete source and installed skill inventories: immediate directories containing `SKILL.md`, excluding `.policies`. Identify the client's exact roots. Apply both prompts' scope, ownership and no-symlink safeguards. Stop before changes if either inventory is incomplete or scope is ambiguous or unverified.

Use Install from that revision for selected skills, policies and wrappers. Verify every selected installation, policy and wrapper before retiring anything. On conflict, failure or incomplete verification, report it and retire nothing.

For a full upgrade only, use Uninstall to retire exact repo-owned skill names absent from the verified inventory and their matching repo-owned wrappers. Never infer renames. For a full upgrade only, remove a repo-owned policy only if provably no remaining skill depends on it. Preserve uncertain items.

Clean up temporary files and report installed, refreshed, retired and conflicting items.
```

For a named upgrade, replace “every skill” with the directory name. Never retire other skills or remove shared policies.

## Uninstall

Paste this into Claude Code, Codex, or Cursor:

```text
Uninstall every skill from https://github.com/arup-kumar-maiti/skills for this client.

Identify the client's exact skill and command roots. Stop if ambiguous. Stay within them without following symlinks, including markers. Exclude `.policies` from skill discovery.

Remove only skills whose regular `.agent-skills-origin` equals the repository URL apart from trailing whitespace, and corresponding wrappers containing the exact comment `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`. Preserve foreign, unmarked, symlinked or ambiguous items.

For a named request, remove only that skill and its owned wrapper. Leave shared policies and other skills untouched. For a full uninstall, remove `.policies` only with the matching regular origin marker and proof of no remaining dependents. Otherwise preserve it.

Report removed and skipped items.
```

For one skill, replace “every skill” with its directory name.
