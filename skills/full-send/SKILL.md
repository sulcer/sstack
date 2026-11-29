---
name: full-send
description: Takes a change from its current state to a merged PR with nobody watching - finds the unknowns, finishes and proves the change, runs review-loop, opens the PR, babysits it and merges once the merge gate passes. Use when the user says "full send", or asks to take a change all the way to merged without checking in.
---

# Full send

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).

The user is not watching this session. Your updates go unread until long after you stop. You own the
work from its current state to a merged PR, and the PR the user finds is the finished product: no
half-done rounds, no review comments, no open threads.

If the user did not ask for "full send" in some clear way, do not assume this autonomy.

The request grants permission to:

- Merge the PR once the merge gate passes.
- Rebase and push this task's branch with `--force-with-lease`.
- Use the test methods that Proof needs without asking first, even where a project file says to ask
  first or to leave testing to the user. Rules about how to test still apply. This never overrides
  the safety rails: credential files, production systems, customer data, deleting data.

## Steps

1. **Find the unknowns.** When the change touches a data model, a shared contract or event, more
   than one service, or an unfamiliar domain, run `unknowns` on its unattended branch. Otherwise go
   to step 2. Done when the SPEC.md exists, or the change needs none.
2. **Finish the change.** The smallest change that fully does the goal. Fix the case that happened.
   On the default branch, branch first (`worktrees`, branch names from `git-workflow`). Commit and
   push at each milestone. Done when the change is complete on its own branch.
3. **Prove it.** See Proof. Done when every change in the diff has evidence you observed.
4. **Review it.** Run `review-loop` until it is clean. Start round 1 as soon as the checks are green,
   alongside the proof steps that change no code. Proof must still cover the diff after the review
   fixes. Done when the final gate of `review-loop` passes.
5. **Open the PR.** Rebase onto the latest default branch and run the checks again. Then open a real
   PR (not a draft) per `git-workflow`. In `## Evidence`, add one line on how you proved it and the
   `Self-reviewed:` line from `review-loop`. Done when the PR is open and ready for review.
6. **Babysit.** Run `babysit-pr`. Every fix gets proof before you push it. A behavior change after
   `review-loop` goes back through `review-loop`. Done when the merge gate passes.
7. **Merge** with the pinned command in the merge gate (squash, `--match-head-commit`). Done when
   GitHub shows the PR as merged.
8. **Report:** the PR link, the merge commit, the proof, the review rounds, each decision you made
   for the user, the follow-ups, then the `## Where it runs` list. Full send ends at the merge: name
   the release or deploy as the next step, and do not run it.

Stay active from step 1 to step 8. Ending your turn while checks are pending stops the work, because
nobody will prompt you again. Wait with the watcher from `babysit-pr`.

## Proof

Evidence you observed yourself in this session, the most direct the change allows:

- Reproduce the failure, apply the fix, and watch the same reproduction pass.
- Run what the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none.
- Runtime or UI behavior: run it and look. Green mocked tests do not prove the experience.

No way to prove it means no full confidence: ask the user.

## Where it runs

The diff hides behavior that runs through code it never shows. End the report with
`## Where it runs`: at most 4 bullets, one line each, `<behavior> — file:line`. Cover a path outside
the diff, the main failure mode, and how to undo the change. No questions in this list.

## Merge gate

Run the checklist in [merge-gate.md](../babysit-pr/merge-gate.md) from `babysit-pr`. Fix every item
that fails and run it again. Never merge with `--admin` or `--auto`. A hook can enforce this: run
the checklist on every `gh pr merge`, and block `--admin`, `--auto` and a merge without
`--match-head-commit`.

When only a required human approval is missing, you cannot pass the gate yourself. Stop with the
"waiting for required approval" handoff from `full-stop`.

## Asking the user

A question in a normal message goes unseen, and the session looks done. Use the harness's question
tool (`AskUserQuestion` in Claude Code), with all the context: the PR link, what blocks you, and the
options with your recommendation first. If a watcher runs, stop it first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The gate cannot pass, and you cannot fix it.
- The next step deletes data, touches production, changes things outside the repo, closes a PR, or
  force-pushes another branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else and list it in the report.

If the question tool returns no answer, take the safe path: leave the PR open and unmerged, and
start your final message with the question.
