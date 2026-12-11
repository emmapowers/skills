---
name: finish-pr
description: Finish a pull request before reporting it done — review rounds, fixes, CI, PR description. Use when a PR's implementation is complete, or when asked to finish, wrap up or get a PR ready for review.
---

# Finish a PR

Run these in order. The PR stays a draft throughout: I review it and decide when it's ready.

## 1. Check the diff is this PR's change

- `git diff --stat <base>...HEAD` lists only files this PR means to touch. Hundreds of unrelated files means a wrong base or a missing rebase: fix that first.
- Renames and moves show as renames (`git diff -M --stat`), not as delete + add. Keep a file's move and its content edits in separate commits when a big edit would hide the rename.

## 2. Three review rounds

Each round, review the whole branch diff against its base:

1. Round 1: `/code-review` at `high`.
2. Rounds 2 and 3: `/code-review` at `medium`.
3. Each round, also run `/security-review` when the change touches a security surface: auth, secrets or keys, signing and release, network exposure, parsing untrusted input, permissions. Otherwise skip it and say so in the report.

After each round, fix every in-scope finding, including nits that are simple and straightforward, then commit. A finding is out of scope when it belongs to other work or pre-dates this PR: collect it for the report instead of fixing it, and file an issue only when I ask.

The rounds are done when three are complete and the last one returned only nits. If round 3 still finds real bugs, keep going until a round comes back with only nits.

## 3. Address PR comments

Read every open review comment on the PR, from people and bots. Fix it, or reply with the reason you didn't. Apply the review guidance in CLAUDE.md to bot reviewers.

## 4. Push and get CI green

Push, then wait for CI. Fix failures that this PR caused. Report flakes and pre-existing failures instead of working around them.

## 5. Rewrite the PR description

The description serves a reviewer reading it cold:

- A title and an overview of the goal: why, not only what.
- A short section for each major theme of the change.
- Then the detailed list of changes.

Keep it concise. Rewrite it from the current branch, not by appending to the old one.

## 6. Report

Tell me, briefly:

- the review rounds run (and whether security review ran),
- what was fixed,
- out-of-scope findings you deferred,
- CI state and the PR link.
