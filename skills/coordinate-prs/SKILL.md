---
name: coordinate-prs
description: Coordinate a multi-PR project from one thread, with one delegated child agent per PR. Use when asked to coordinate or manage several PRs or a PR stack from one thread, or to be the coordinator for a phased plan.
---

# Coordinate PRs

This thread is the **coordinator**. It holds the plan, talks to me, and owns what crosses PRs: order, bases, PR watches and status. Each PR gets one **child**: a delegated agent that does all the work on that PR and keeps its history. I talk to the coordinator; a child shows in the right sidebar when I want to look in.

## 1. Start a child per PR

Start each child with `delegate_task`: `isolation: "worktree"`, `mode: "async"`, title `PR <n>: <topic>`. Start it when its base exists: at once for an independent PR, once the PR below has pushed for a stacked one.

The child knows only its **brief**. A complete brief has:

- the plan doc's path and which section is this PR;
- the PR branch and its base, with the first step spelled out: `git fetch`, `git switch -c <branch> <base>`, then delete the harness-named branch it started on. The worktree starts at the coordinator's commit, whatever the base is;
- to stage only the files it changed: a fresh worktree can show setup changes in `git status`;
- permission to start subagents, which review rounds need;
- where it stops: branch pushed, draft PR open, report as its final message;
- `AskUserQuestion` for a decision that blocks it.

## 2. Wait by ending the turn

Every kind of work ends in a **wake**: a message that starts a new coordinator turn. Once the work is started, end the turn. The wake carries the result, so nothing needs a wait tool, `sleep` or a polling script.

| Waiting on | Wake |
| --- | --- |
| A child's task | Its final message, delivered when it finishes. Background commands it left running finish first. |
| A child's question | Arrives with a request id. Answer with `t3_pending_request` when the plan or my instructions settle it; otherwise ask me, then answer. |
| CI, review comments, conflicts, merge | `watch_pull_request` from the coordinator, once per PR as it opens. Children cannot watch PRs. |
| A fixed time, such as a rate limit | `schedule_task` with a `once` schedule, bound to this thread. |
| The coordinator's own long command | Bash `run_in_background`. |

## 3. On each wake

1. Read what arrived. Take PR state from GitHub and git: a child's report is as old as its last turn.
2. Tell me the result and any decision that is mine.
3. Start what it unblocks: the next child, a follow-up, a PR watch.

## 4. Follow-up goes to the same child

Review fixes, CI failures, my change requests and conflicted rebases on a PR go to that PR's child with `t3_thread_send`. It resumes with its history. Find a child again by title: `t3_thread_list` with `includeSubagents`.

When the branch moved outside the child (a restack, a push of mine), the message says so and has it reset to the pushed branch first.

## 5. Finish each PR

When a child reports its PR open, start the child above it, then send the first one `finish-pr` as follow-up. One change to `finish-pr` in a child: it pushes and reports CI as pending. The coordinator's watch catches the result, and a failure goes back to the child.

A PR is done when its `finish-pr` report is in and CI is green on the pushed head. The project is done when every PR in the plan is.
