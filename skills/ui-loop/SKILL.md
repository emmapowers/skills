---
name: ui-loop
description: Hill-climb a UI's design quality with the council. Use when the user asks for a UI loop.
---

# UI loop

A hill climb on design quality: a change stays only when the shots are better for it. It runs unattended: decide, record why, continue.

Scope is the UI of the product as it exists: restructure, regroup, restyle and remove freely. Restyle reaches the design system itself: fonts, palette, radius, tokens and shared primitives. New features, pages or data go in the final report as proposals. For this run, this scope and the stop rule below replace the `council` skill's scope rule and any rule to stop at nitpicks.

The target is the user's, or: under every criteria heading, every reviewer scores the app level with its references or higher.

## 1. Capture set

Build a repeatable capture of the app as its owner uses it:

- every page and tab, on each form factor the app supports, at a real viewport size
- data shaped like real use: enough rows to fill a page, uneven values, every optional feature connected
- the populated state as the main shot of each page, with empty, blocked and error states as extra shots
- the main journeys as sequences, with their dialogs and menus
- a check on every shot for what a machine can measure: clipped or overflowing content, contrast, target size

Write one purpose line per page: what the user comes here to do or learn.

Done when every route maps to a shot or to a stated reason for leaving it out.

## 2. References

Pair each page with one or two screens of the same kind from products known for excellent design (Mobbin, when available). A reference is a screen you would score 9 or higher; a page with none stays unpaired. Replace a reference the first review scores below the app; after that the references stay fixed.

## 3. Criteria

Reviewers judge against the smell baseline in [`CRITERIA.md`](CRITERIA.md) and, when the project has one, its UI criteria file, which extends and overrides the baseline (`docs/ui-criteria.md`, unless the repo keeps design notes elsewhere).

The project file is the user's. It holds only what the user says during a run, in the baseline's form:

- taste the user states
- a smell the user reports that reviewers missed
- a contested decision the user settles, which reviewers then take as fixed

A rule the council agrees a reference follows and the app breaks goes in the final report as a proposed criterion.

## 4. Brief

One file for reviewers: the purpose lines, the shots, the reference pairs, the criteria, and what to return:

1. Per page, against its purpose line: every smell it shows. Subtraction comes before polish. Where a page has two versions, first say which is better, then list the smells of that one.
2. Per pair: which screen is better, and the rule it follows that the other breaks.
3. Scores out of 10 under each criteria heading, for each version of the app and for each reference.
4. The changes that would raise the lowest scores most, largest first, however large.

From round 2, a page that changed appears in two versions: the new shot and its **kept** shot, the last one reviewers preferred.

Reviewers work **blind**: every screen carries a neutral label, in shuffled order, with file names to match. The brief leaves out the target, earlier scores and which version is newer.

Post the shot list and the pairs to the user, then carry on.

## 5. Rounds

Keep a **ledger** beside the brief, in a folder that builds and test runs leave alone: every finding, its round, who raised it, what you did and why. Save each review there as returned.

1. Run the capture and look at every shot at full size. Done when the measured checks pass, nothing is plainly broken, every change in the ledger shows as intended, and no page is worse than its kept shot. Fix or revert until then.
2. Ask the council (the `council` skill names the members) with fresh eyes: new delegates who get only the brief and its shots.
3. Keep or revert. A changed page is kept when most reviewers prefer the new shot; otherwise restore its kept version and enter the change in the ledger as reverted. A shared change stands or falls on all the pages it touches.
4. Enter the findings in the ledger. A finding that returns after its fix is a failed fix, and goes first.
5. Apply what reviewers agree on, largest first. A change that more than one page needs goes in a shared component or token, made by one agent before page work starts.

**Scores** compare only inside one review: the same screens score up to a point apart in the next. Read two gaps per reviewer: the new version against the kept one, and the app against its references. A gap counts when it is larger than the **noise** and most reviewers agree on its direction; a smaller gap is level. Measure the noise in round 1: run one reviewer twice and take the largest difference between the two runs. After the first review, post the reference scores and the noise to the user beside the target, then carry on.

Decline a finding only on its merits. A decision made before the run is not a merit when fresh eyes raise it again. A finding that undoes a change kept earlier in this run is a **reversal**: show reviewers the shots of both versions, and apply it only when they prefer the old one.

**Plateau:** the app is below the target and reviewers agree only on single-page fixes. Give each reviewer the ledger's structural changes and ask for the one change that would reach the target if nothing were off limits. Make those that fit the scope. The review that follows is not a plateau.

Stop at the target met in two reviews running, at a second plateau, or when you judge that another round will not pay for itself. End with every agreed finding of the last review applied or declined in the ledger, and a capture after them that passes step 1.

## 6. Report

Commit each round. Finish with the `council` score table by round beside the reference scores and the noise, the ledger's open findings and reverted changes, the contested decisions that shape a whole page (reviewers split or reversed; decide the rest yourself), before-and-after pairs for the pages that changed most, the proposals outside scope, the criteria you propose for the project file or the baseline, and why you stopped.
