# Repository Lifecycle

1. When a branch decision is needed, determine the default branch from reliable repository or remote metadata, established context, or explicit configuration. For a new local repository without a remote, use its current branch, including an unborn branch. If the default remains unclear, ask; continue work that does not require that decision.
2. For a new repository, establish a minimal project skeleton and applicable standards before implementing product features. If Git is unavailable or not initialized, report the requirement without installing or initializing it.
3. By default, keep the initial baseline commit separate and limited to repository initialization, foundational configuration, and required tooling. The developer may choose to include the first feature. An authorized initial commit may be made directly on the default branch.
4. After the initial commit, work on a separate branch. Do not commit or push subsequent changes directly to the default branch; integrate changes through pull requests. Use the appropriate base for established integration, release, or maintenance workflows.
5. Preserve existing history and established workflows. Do not rewrite history or create a retrospective baseline. If an established workflow conflicts with this policy, report the conflict and stop before branch-dependent actions.
