---
name: full-stop
description: Does the same work as full-send but stops with the PR ready for the user to merge, and never merges it. Use when the user says "full stop", or asks to take a change to ready-to-merge without merging.
---

# Full stop

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).

Do the same work as `full-send`, but stop with the PR ready for the user to merge. Never merge it.

Follow the steps, Proof, `review-loop` and babysitting of `full-send`. A "full stop" request grants
that work, including the testing permission of `full-send`, without a separate "full send". Its
merge permission does not apply. The rules below win.

## No merging

You may commit, push, rebase, fix conflicts, and use `--force-with-lease` on this task's branch.

Never merge, turn on auto-merge, enter a merge queue, push to the default branch, bypass branch
protection, or delegate any of those. If auto-merge is already on, turn it off
(`gh pr merge <n> --disable-auto`) before the work begins, and report that.

Done when the PR has no auto-merge and is not in a merge queue.

## Stop at the gate

Use the merge gate as the readiness check. Replace the merge and report steps of `full-send` with a
handoff. Proof and `review-loop` must cover the final diff: check behavior changes and real
conflict fixes again before the handoff.

Fetch the default branch and check the live PR: head, base, checks, reviews, mergeability. Confirm
that it is open, not a draft, and not set to merge without the user. If someone else merged it,
report that instead.

End in one of three states:

- **Ready to merge:** the gate passes. Leave the PR open and unmerged.
- **Waiting for required approval:** only a human approval is left. Confirm that it is the actual
  blocker.
- **Blocked:** what prevents readiness, what you tried, and what is needed. Ask as `full-send` says.

Stop any watcher before the handoff or a question.

Done when the PR is in one of the three states and the report says which.

## Report

The PR link, the final head, the state, the proof, the review rounds, the decisions you made, the
remaining risks, the follow-ups, that the PR is still open and unmerged, and the
`## Where it runs` list from `full-send`.
