# Skills

Reusable skills for Claude Code, Codex, and Cursor.

## Install

Paste this into Claude Code, Codex, or Cursor:

```text
Install every skill in the `shared/` directory of https://github.com/arup-kumar-maiti/skills for this client.

Derive the selected skills from immediate directories under the downloaded `shared/` directory that contain `SKILL.md`. Do not treat `.policies` as a skill or hardcode skill names.

If one skill is requested, select only its named directory; otherwise select every skill directory.

Use the client’s own user-level skill location when available; otherwise use its own project location. Do not install into compatibility-only locations belonging to another client. If the chosen location is shared by multiple clients, report that the installation affects all clients using it. Each skill directory must be copied unchanged.

For each skill or command discovery location, use `.skills-recovery/arup-kumar-maiti-skills` in its parent as the recovery area. It must be outside all client discovery locations and on the target's filesystem; otherwise preserve existing files, report the limitation, and stop. Before classifying targets, recover recorded incomplete operations affecting the selected locations, regardless of client.

Record each operation as JSON in its recovery area with `kind`, `target`, `staged`, `backup`, `original`, and `replacement`. `kind` is `install`, `refresh`, or `uninstall`; the next three are absolute paths (`backup` is null for a fresh install and `staged` is null for uninstall). `original` and `replacement` are manifests of relative paths, entry types, file SHA-256 hashes, and symlink targets (`original` is null for a fresh install and `replacement` is null for uninstall). Include hidden entries. Write the record before moving any target.

To recover an install or refresh, compare the target and backup with the recorded manifests: if the target matches the replacement, finish the install and retain a differing backup; if the target is absent and the backup matches the original, restore the backup without overwriting; if the original is still in place and the backup is absent, or a fresh target is absent, abandon the staged copy. To recover an uninstall, if the target is absent and the backup matches the original, finish removal and retain the backup; if the original is still in place and the backup is absent, leave it installed. Otherwise preserve all copies, report the paths, and stop. Report retained backup paths and remove the record only after recovery or the operation completes.

Also install `shared/.policies` beside the skill directories, even when installing one skill. If the target is absent, install it; if its `.agent-skills-origin` equals `https://github.com/arup-kumar-maiti/skills` after removing trailing line endings, refresh it using the same safe replacement process as a skill. Otherwise preserve it, report the conflict, and stop installation.

For each selected skill, classify its target directory independently:
- If it is absent, install it.
- If its `.agent-skills-origin` equals `https://github.com/arup-kumar-maiti/skills` after removing trailing line endings, refresh it.
- Otherwise preserve it and report a conflict.

For a fresh skill, policy, or command wrapper installation, prepare and verify it in the recovery area first. Record the operation, then publish it with a non-overwriting same-filesystem move. If publication definitely did not occur, preserve any target, report the conflict or failure, then remove the operation's temporary copy and record. If publication is uncertain or interrupted, preserve the copies and use the recorded recovery procedure.

For a refresh, copy and verify the replacement in the recovery area. Record the operation before moving the marked target to a unique backup there. Publish the replacement and restore the backup only with non-overwriting moves. If replacement fails and the target remains absent, restore the backup. If an unexpected target appears or recovery is ambiguous, preserve the target, backup, and prepared replacement and report the conflict. Once the replacement is verified, retain any backup that differs from it and report its path; remove the backup only if the copies are identical. Never copy a skill directory into an existing target directory or leave a nested skill directory.

Use the client’s normal mechanism to make each installed skill invocable. When a command wrapper is required, mark it with `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`. Preserve and report any existing same-name wrapper without that marker, and report that the installed skill could not use that wrapper. Before replacing a marked wrapper, verify its replacement and use the same identifiable recovery process as for skills. After success, retain any differing backup outside command discovery and report its path.

Verify copies against their originals, including hidden entries and symlink targets. Clean up temporary files, but preserve retained backups and incomplete recovery data. Report installed, refreshed, and skipped skills.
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

Inspect only the client's own user-level skill and command installation locations and, when applicable, its own locations in the current project; do not scan other projects or compatibility-only locations belonging to another client. If a selected location is shared by multiple clients, report before removal that it affects all clients using it.

Before selecting removal targets, inspect `.skills-recovery/arup-kumar-maiti-skills` in the parent of each discovery location for incomplete operations affecting the selected locations, regardless of client. Each recovery area must be outside all client discovery locations and on the target's filesystem; otherwise preserve existing files, report the limitation, and stop. Each JSON record has `kind` (`install`, `refresh`, or `uninstall`); absolute `target`, `staged`, and `backup` paths (`backup` is null for a fresh install and `staged` is null for uninstall); and `original` and `replacement` manifests of relative paths, entry types, file SHA-256 hashes, and symlink targets (`original` is null for a fresh install and `replacement` is null for uninstall).

To recover an install or refresh, compare the target and backup with the recorded manifests: if the target matches the replacement, finish the install and retain a differing backup; if the target is absent and the backup matches the original, restore the backup without overwriting; if the original is still in place and the backup is absent, or a fresh target is absent, abandon the staged copy. To recover an uninstall, if the target is absent and the backup matches the original, finish removal and retain the backup; if the original is still in place and the backup is absent, leave it installed. Otherwise preserve all copies, report the paths, and stop. Report retained backup paths and remove the record only after recovery completes. Do not treat retained backups as removal targets.

Derive removal targets by scanning these locations independently for marked skill directories and command wrappers, including orphaned wrappers. Do not hardcode skill names or treat `.policies` as a skill.

If one skill is requested, select only its named directory and matching command wrapper; otherwise select all matching skills and wrappers.

For each eligible marked skill, policy directory, or wrapper, record an `uninstall` operation before moving the target with a non-overwriting same-filesystem move to a unique backup in the recovery area. Verify the backup against the original manifest. If verification fails, preserve all copies and the record, report their paths, and stop. After successful verification, retain the backup, report its path, and remove the operation record. Do not delete targets in place.

Remove only skill directories whose `.agent-skills-origin` equals `https://github.com/arup-kumar-maiti/skills` after removing trailing line endings and only command wrappers marked `<!-- agent-skills-origin: https://github.com/arup-kumar-maiti/skills -->`.

After removal, consider `.policies` separately in each location. For a single-skill request, leave it untouched unless that skill directory was removed there. Remove it only if it has the same origin marker and no remaining skill depends on it. Inspect remaining skills regardless of origin; if their dependencies cannot be determined, preserve the policy.

Preserve everything else. Clean up temporary files and report removed and skipped skills.
```

To uninstall one skill, replace “every skill” with its directory name, such as `repo-standards`.
