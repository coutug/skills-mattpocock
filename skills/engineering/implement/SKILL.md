---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Before editing, create a dedicated worktree and a short, descriptive branch unless instructed otherwise. Follow local worktree conventions. Start at the supplied base branch or commit, or at the repository's default branch if none was supplied. If the requested base cannot be resolved, stop and ask.

Verify the working directory, branch and starting SHA against the intended worktree and base. On resumption, verify the recorded base is still an ancestor of the current tip instead of starting over.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

When authorized, check off ticket items as you complete them.

Once all required checks pass, commit only your changes to the current branch if authorized. Otherwise report what remains uncommitted.

Report the worktree path, branch and validation results.
