# Scope

1. Build the candidate file list from every available regular working-tree file. Do not use Git tracking state or follow symlinks.
2. Every candidate-file discovery pass must honor repository ignore files and exclude `.git/`, generated, vendored, dependency, build-output, cache, virtual-environment, and lockfile paths.
3. Keep eligible repo-standards-managed files in the candidate list so their formats can expand the selected suite.
4. Check known managed configuration and workflow locations for managed files excluded by ignore rules, without traversing excluded artifact directories or following symlinks. Report any conflict and stop before modifying standards; do not override ignore rules.
5. Inspect before modifying anything:
   - root and workspace-level package/build manifests, lockfiles, and language configuration from the working tree;
   - existing formatter, linter, pre-commit, Cocogitto, hook, and CI configuration from the working tree, including pre-existing staged, unstaged, or untracked changes; and
   - generated, vendored, dependency, build-output, cache, and virtual-environment paths.
6. Classify every language and authored markup or configuration format in the candidate file list, plus explicit user selections.
7. Treat a language or format found only in an excluded path as out of scope.
8. For a blank repository, ask which languages and authored formats it should contain. The answer may include multiple values and confirms that scope. In a nonblank repository, use the detected scope without confirmation.
9. Read [tool selection](tool-selection.md) and [common standards](common-standards.md). Plan the suite and draft managed configuration in memory or temporary storage; do not modify repository files during planning.
10. Plan to a fixed point: include the formats of draft managed files in the candidate scope, then reselect the suite and revise the drafts until scope, suite, and drafts are unchanged.
11. Check for convergence first. If the complete planning state repeats without converging, stop and report the cycle.
12. Present one compact summary:
    - detected and requested languages and formats;
    - the selected combined formatter and linter suite;
    - existing user-owned tooling to preserve;
    - proposed additions, replacements, and removals; and
    - conflicts requiring a decision.
13. Ask before modifying files when existing user-owned tooling conflicts or pre-existing local changes to managed files would be overwritten or removed. If the decision changes the plan, revise it before applying changes.
