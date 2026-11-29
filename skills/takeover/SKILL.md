---
name: takeover
description: Finishes someone else's PR, branch or agent session toward its original goal while keeping the original contributors' credit - inherits the real state, continues on a replacement PR, proves it, and credits every author. Use when the user asks to take over, finish, adopt or continue someone else's PR, branch or agent thread (a teammate's or another session's).
---

# Takeover

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).

Own finishing the original goal, and keep the original contributors' credit. Do not defend an
implementation because another agent already built it.

## 1. Inherit

Read the source PR, branch or session, including review findings and the user's later corrections.
Resolve it to the actual code and the current head, and account for uncommitted work. Treat the
handoff as context, not proof. If your harness can read another session, read it before you act on
it.

Done when you can name the goal, the current head and what is still open.

## 2. Continue

- **Replacement PR (the default):** bring the original commits onto a new branch, and add your
  fixes as separate commits.
- **In-place or stacked continuation:** only when the user asks for it.
- Never overwrite unrelated work, and never change the original PR without the user's OK.

Bring the work up to date with its base before you build on it:

1. Rebase onto the latest default branch. Resolve each conflict toward the original intent, and the
   code around it as it is now.
2. Check what changed around it since it was written: a helper it duplicates, a pattern the repo
   has moved away from, a fix that already landed. Rework only what finishing the same goal needs.

Simplify without dropping intended behavior. Check the source PR again before you file: it may have
moved while you worked.

Done when the continuation builds on the current default branch and does the original goal.

## 3. Credit

- Keep the git authorship and every existing co-author trailer.
- For a human contributor, add `Co-Authored-By: <name> <email>` with an identity taken from their
  commits (`git log --format='%an <%ae>'`), never a guessed email. GitHub carries it into the
  squash commit.
- Credit them in the PR description, and link the original PR. The model attribution line does not
  replace this.

Done when every original author is in the commits and the PR description.

## 4. Prove and finish

Verify the original failure and the realistic workflows yourself. Green mocked tests do not prove
the experience. State what stays unverified.

When the finish includes a PR: run `review-loop`, open or update the PR per `git-workflow`, then
run `babysit-pr`. Comments follow `leaving-pr-comments`. Merge or close the original PR only when
the user says so.

Done when the proof is in the PR and the PR is handed off.

## 5. Report

What you inherited, what you changed, how you verified it, how you kept the credit, and any
decision left for the user.
