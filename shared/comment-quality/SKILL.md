---
name: comment-quality
description: "Review comments, including docstrings, in changed author-maintained implementation and configuration files before reporting completion, or when the user requests comment review."
---

# Comment Quality

- Review authored source, configuration, CI, build, infrastructure, shell, SQL and templates, including hidden markup comments in authored docs. Change visible documentation only on request.
- Skip generated, vendored, dependency, lockfile and build-output files entirely. Preserve tool directives and ownership markers, including `Managed by repo-standards`. Explicitly requested managed or generated edits belong to the owning workflow.
- Follow the user's explicit request, then required markers and directives, then repository conventions, then these guidelines. For reviews and audits, report findings without edits. When editing, limit changes to new, changed or directly affected comments unless broader cleanup is requested. Leave accurate existing rationale alone unless the task invalidates it or the user expressly requests broader rewriting. Clarify directly affected vague documentation in the field that requires it. Report unrelated findings.
- Check applicable formatting, linting, language and documentation conventions. Supply the smallest useful required docstring or comment. Include sections only when required or needed to explain a non-obvious contract, side effect or failure.
- Separate checkable claims about behavior from reasons for that behavior. For a consequential claim, choose an input or failure that distinguishes the promised result from a plausible alternative. Trace that case through the implementation. If the result is uncertain, use a safe existing check or a harmless interpreter expression. Report the contradiction only when the evidence shows one; quote the claim, give the actual result and explain the consequence.
- Preserve external constraints, invariants, safety boundaries, trade-offs and concise explanations of complex logic. An implementation can satisfy a constraint without proving its source. Qualify an unverified premise when it matters. Correct vague, stale or misleading prose while retaining its valid reason.
- Add otherwise optional context only when the file cannot convey it. Remove optional narration of obvious behavior. Avoid refactoring code solely to drop a comment.
- Verify edits through the normal repository checks with their existing rules.
