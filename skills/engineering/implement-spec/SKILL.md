---
name: implement-spec
description: "Implement the result of /to-spec and /to-tickets in code."
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Delegate ticket implementation and debugging to subagents, each started with a fresh context window. The orchestrator owns the task graph, independent reviews, and integration.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

**Implementer subagents** should be run in the background where possible. Parallel writers need separate worktrees and branches. Integrate one ticket at a time.

## Steps

1. Read the spec and tickets to understand the task graph.

2. (optional) Use a fresh **exploration subagent** for relevant codebase or documentation research. Pass its findings as context pointers to implementers; use a shared notes location only if the subagent can write there and the user has authorized it.

3. Create the integration branch once authorized. Agree on a remote before pushing. If the user requested incremental commits and pushes for this run, push the integration branch after each reviewed ticket lands and passes integration checks; never push ticket branches. Otherwise request authorization before any push. If the issue tracker closes work through PRs, or the user asks for one, propose a draft PR after the first integration. Obtain authorization before publishing it, changing remote ticket state, or doing worktree cleanup. Having permission to use a tool is not authorization for these actions.

4. For each ticket on the frontier, create a distinct worktree and branch from the current integration tip. Start a fresh **implementer subagent** assigned that ticket, branch, worktree and base SHA. Confirm the child session is actually attached to that worktree before it writes: mentioning a directory in its prompt does not move the session. If dispatch cannot set the child's directory, use a two-stage handoff: start the child with instructions to inspect and report its directory without writing; attach or move its session to the assigned worktree; then resume that same child session and verify its directory, branch, and base. If the harness cannot attach a child to its worktree, stop instead of running parallel writers in the same checkout. The implementer calls the Skill tool with `tdd`, runs relevant checks, and reports a reviewable commit or diff. On a mismatch it stops and reports; it does not reset the branch.

5. Before integration, start an independent **reviewer subagent** with a fresh context window for this ticket. Supply the issue acceptance criteria, the exact base and candidate SHAs, the diff and test results. If the reviewer cannot run shell commands or access the worktree, supply the diff contents rather than only a path or command. Return actionable findings to the same implementer session for correction and review the changed candidate again.

6. The orchestrator integrates approved candidates into the integration branch one at a time in dependency order, committing each ticket's change separately. Independent tickets may still be in flight on an older tip. If reconciliation produces a conflict, stop and tell the user which tickets and files conflict; agree on a resolution before changing either branch. Review any resolution that changes the approved patch. Validate the integrated result and push the integration branch if the run has explicit authorization for incremental pushes. A ticket counts as landed only when its change is present in the integration tip, not when the tracker reports it closed. Recompute the frontier from the original blocking edges and landed tickets; start newly ready tickets from that tip. Never use the same checked-out branch in multiple worktrees.

7. Once all tickets are integrated, review the entire spec against the integration branch using `code-review` with a fixed base revision. Where the review's subagents cannot inspect the diff themselves, supply them the required diff and source material. Fix actionable findings in a fresh, isolated worktree, review the corrections, and run focused and overall checks. Report remaining findings rather than repeating a broad review indefinitely.

8. Report the integration branch and the status of each ticket. If authorized, update the draft PR while keeping closing references, or resolve tickets the way the tracker closes work. Do not treat a local integration as an automatically closed GitHub issue.

9. Offer to clean up worktrees after checking for uncommitted or untracked work. Use the skill "Cleanup" to do so.
