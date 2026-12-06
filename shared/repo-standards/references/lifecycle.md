# Repository Lifecycle

1. Determine the repository's default branch from the hosting provider or remote configuration. For a new local repository without a remote, use its configured initial branch. If the default cannot be established, report the limitation rather than guessing.
2. For a new repository without a baseline commit, establish a minimal project skeleton and applicable repository standards before implementing product features. Keep the initial baseline commit limited to repository initialization, foundational configuration, and required tooling. The baseline may be committed directly to the default branch; create a commit only when authorized.
3. After the baseline, make changes on a separate working branch. Reuse an appropriate existing working branch or create one from the default branch. Do not commit or push subsequent changes directly to the default branch; integrate them through pull requests.
4. Preserve existing history and established workflows. Do not rewrite history or create a retrospective baseline for an existing repository.
