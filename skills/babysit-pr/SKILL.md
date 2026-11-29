---
name: babysit-pr
description: Carries an open PR through CI, reviewer feedback and base-branch changes until it is ready to merge - waits without polling loops, triages red checks with a repair cap, answers feedback, and hands off when only a human approval is left. Use when the user asks to monitor, watch or babysit a PR, or when full-send, full-stop or another skill has an open PR waiting on CI, reviews, comments or a base-branch change.
---

# Babysit PR

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).

Carry an open PR through CI, other people's feedback and base-branch changes until it passes the
merge gate in [merge-gate.md](merge-gate.md).

## Settings

Change these here; the rest of the skill refers to them.

| Setting | Value |
|---|---|
| Repair pushes | 2 per PR |
| Reruns | 1 per head, 2 per PR |
| Local reruns of a suspect test | 3 |
| Watch timeout | 1 hour, then start it again |

## 1. Wait

Never write your own polling loop or `sleep`. Run one watcher per PR: every watcher on the account
shares one GitHub rate limit.

- **If your harness can watch a PR for you** (T3 Code's `watch_pull_request`): handle what is
  already there, start the watch, and end your turn. Only the session that owns the PR watches it;
  a delegated child never does. Stop the watch before any handoff or question.
- **Otherwise:** run `gh pr checks <n> --watch --interval 60` as a background command, so the
  harness wakes you when it exits. It exits 0 when every check passed, and non-zero when one failed.
  Start it again after each push.
- **Right after a push,** CI may not have registered a check yet, and `gh pr checks` then exits at
  once with "no checks reported". That is not a red check and counts against no cap. Wait until the
  head has a check run (`gh api repos/<o>/<r>/commits/<sha>/check-runs --jq .total_count` is above
  0), then start the watcher. Still 0 after a few minutes: step 3, item 8.

Never watch a PR that waits only on a human approval. That is the handoff in step 2.

When an event needs no action, end your turn without a message.

Done when the watcher has exited or your harness has woken you with an event.

## 2. After green, check the rest

Run the checklist in [merge-gate.md](merge-gate.md). It covers the merge state, the review decision
and every unresolved thread.

- `BEHIND` or `DIRTY`: rebase onto the PR's base (`baseRefName`), run the checks again, push with
  `--force-with-lease` (this task's branch only), and wait for green again. In a stack, use
  `gh stack rebase` instead, as `git-workflow` says.
- Unresolved threads: handle them in step 4.
- Green, no unresolved threads, and `reviewDecision` is empty: the repo requires no review, so the
  PR is ready. Merge it if you own the merge; otherwise report it ready.
- Green, every thread answered, and only a person's action is left (`reviewDecision` is
  `REVIEW_REQUIRED`, or a person must resolve a thread you answered): only a human approval is left. That is a handoff, not something to fix or watch. Stop the
  watcher. If your harness can send a push notification, send "PR #N ready for review". End with the
  PR link, its checks, the requested reviewers
  (`gh pr view <n> --json reviewRequests --jq '.reviewRequests[].login'`), and the `Review depth`
  line from the PR handoff checklist in `git-workflow`.

Done when the PR passes the gate, or you have handed off with that report.

## 3. Red checks

A red check costs a CI run. Do the steps in order, and stop at the caps.

1. Read the failure: `gh run view <run-id> --log-failed | tail -60`. Mask tokens before you show it.
2. Infra failure, no test ran (runner lost, canceled, registry 5xx, network): `gh run rerun <run-id>
   --failed`, once. A rerun is not a repair push.
3. A test outside this diff that is red on the default branch too: not this PR's fault. Do not fix
   or skip it. Hand off with the URL of the default branch's run.
4. A test in or near this diff: run it alone 3 times locally.
   - It fails: fix it.
   - It passes 3 of 3 but failed in CI: rerun the failed jobs once. Red again: it is real, fix it.
     Green: it is a flake. Record `flaky: <test id>, <run url>` in your handoff and change nothing.
5. Never skip, quarantine, retry-wrap or loosen a test, or add `|| true`, to turn a check green. A
   hook can enforce this on commit and push. If only that would turn the check green, hand off.
6. Repair cap: 2 repair pushes per PR. A repair push moves the head of an open PR whose current
   head has a red check. A push while checks are pending is not one. Stop when you reach the cap, or
   when the same job and test fail on two heads in a row. Stop the watcher, send "PR #N: CI still red
   after 2 repairs" if your harness can notify, and end with the PR link, the failing job and test,
   what each push tried, and any flake you saw.
7. Reruns: 1 per head, 2 per PR. A third flaky red is a handoff: the suite is the problem.
8. A head with no CI: list its runs first (`gh api repos/<o>/<r>/actions/runs?head_sha=<sha>`).
   Rerun a run that exists, or start the workflow by hand. Never close and reopen a PR to start CI.
   In a stack, change the bases before the push.
9. Handing off is a normal result. Say "I cannot make this pass without changing the test" and stop.
   Do not look for another way.

Done when the checks are green, or you have handed off with the failing job and what you tried.

## 4. Feedback from others

Act only on feedback newer than the latest push. Check each point against the source first.

- **Real:** fix it, prove it, push, then reply in that thread (`Fixed in <sha> (<path>#L<a>-L<b>).`
  and the proof). On the user's own PR it is also a finding that every agent pass missed: add an
  `H<round>.<k>` line to the ledger, as in the Record step of `review-loop`.
- **Not worth doing:** reply in the thread (`Declining.` and the evidence).
- Push every fix before the first reply. Then post all replies back to back, so the reviewer gets
  them together and every cited commit is already on the remote.
- A human reviewer resolves their own thread. Never resolve it yourself. Resolve a bot's thread
  after your reply.
- On the user's own PR, agents post no new top-level comments. Answer a top-level comment in the
  code or the PR description, and name it in your handoff.

Reply with `gh api repos/<o>/<r>/pulls/<n>/comments/<comment-id>/replies -f body=...`. The reply's
shape and attribution come from `leaving-pr-comments`.

Keep the PR at the size the goal needs. Decline cheap-looking extras (guards for cases that do not
matter, extra tests, extra compatibility) with a reason, and list them as follow-ups.

Done when every new thread has a reply and every fix is pushed.

## Rate limits

`gh pr view` and `gh pr checks` use GraphQL. When it runs out, REST has its own limit:
`gh api repos/<o>/<r>/pulls/<n>` and `gh api repos/<o>/<r>/commits/<sha>/check-runs`. Check with
`gh api rate_limit --jq .resources.graphql` before you watch again.

## Merging

Merge only when the user asked for a merge, and only after the merge gate passes. Merge with the
pinned command in [merge-gate.md](merge-gate.md).
