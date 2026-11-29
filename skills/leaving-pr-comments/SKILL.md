---
name: leaving-pr-comments
description: How an agent writes and posts GitHub reviews, inline comments, comments and thread replies under the user's account - review findings on a teammate's PR, replies to reviewers on the user's own PR, the attribution line and the checks before and after posting. Use whenever posting a review, inline comment, comment or thread reply on GitHub as the user, or when drafting one for the user to post.
---

# Leaving PR comments

Adapted from [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).

A comment under the user's account speaks for the user. It has to be short, exact and checked.

On the user's own PRs, agents post no reviews and no new comments: findings go through
`review-loop`. Replies inside existing threads are fine. A plain comment is fine only when the user
OKs that comment in the conversation. A hook can enforce this: block `gh pr review`,
`gh pr comment` and their API calls on PRs the user authored.

## Settings

Change these here; the rest of the skill refers to them.

| Setting | Value |
|---|---|
| Attribution line | `— <model> in <harness>, for <your name>` |
| Inline comment anchor | at most 10 lines |
| Reply length | one or two sentences plus links |

## Attribution

End every review body, inline comment, comment and thread reply with the attribution line:

```md
Comment text.

— Claude Opus 5.5 in Claude Code, for Alex
```

- `<model>`: the public name of the model that wrote the comment, as the harness reports it. No
  model name available: the harness only, never a guess.
- `<harness>`: the agent runtime (Claude Code, Codex), not the app around it.
- It is the only attribution: no callout, no emoji, no second signature. The comment already shows
  the user's account, and the commit trailer records the agent.
- Not on commit messages, PR descriptions (they keep their `Created with` footer from
  `git-workflow`), or text the user asked to post word for word.

## Reviewing a teammate's PR

Post a COMMENT review. REQUEST_CHANGES is the user's call. When the user's go covers a "Ready to
merge." verdict, that go is the approval: post APPROVE, with an empty body or only the non-blocking
questions.

A review carries text only when it requests changes or asks something. The body opens with 2 to 5
sentences:

- The verdict first: "Ready to merge." or "Do not merge this revision yet."
- The head sha you reviewed, and how you checked it (commands, versions, the real app).
- Counts: findings, how many are blockers, which are inline, and which existing threads already
  cover which point.

When a review skill produced a full report, put it after those sentences, collapsed in
`<details><summary>Full report</summary>` and a blank line. The author's agent then does not redo
the review.

Each inline finding stands alone at its file and line:

1. `Blocker:` prefix only for a blocker, `Pre-existing:` for a failure the PR did not introduce. A
   should-fix gets no label. Every inline finding names a failure. Style, naming, wording and
   simplification notes stay out of a teammate's review.
2. The consequence in user terms first ("a configured agent can bypass supervised mode").
3. How you showed it: the reproduction and its control case, or the file and line you read. Write
   "I reproduced" only when you ran it.
4. The cause, in one or two sentences.
5. The direction of the fix. A patch only when it is a line or two.

Keep each inline body to one paragraph plus the fix. Anchor it on the smallest line range that
shows the failure.

A point another reviewer or bot already raised gets your answer in their thread, not a duplicate:
"This claim is incorrect: <evidence>.", "The impact is larger than this comment states: <...>.", or
"I did not establish a user-visible failure. Treat this as cleanup."

When you are the reviewer and the author fixed a thread, resolve it without a reply.

Done when the review is posted with a verdict, a reviewed sha and one inline comment per finding.

## Replying to feedback

Lead with the outcome, then one or two sentences:

- `Fixed in <sha> (<path>#L<a>-L<b>).` The confirmed cause, what changed, and the proof: the test
  that fails without the fix, or what you checked in the real app. Link the changed lines, so the
  reviewer lands on the diff.
- `Fixed in <sha>, but not the way suggested.` Why the suggestion would not work.
- `Declining.` The evidence: file and line, fixture, test or output.
- `Already fixed in <sha>. This review ran on <older sha>.`

Never resolve a person's thread after you reply, even when the reply says "Fixed". A resolved
thread collapses, so the reviewer misses the reply. The reviewer resolves it. Resolve a person's
thread only when the user asks for that thread. A bot's thread is the exception: resolve it yourself
after your reply, because no bot comes back to read it.

Done when every thread has a reply and every cited sha is on the remote.

## Before posting

1. Humanize the prose with a humanizer skill, if you have one. Keep code, paths, shas, links and
   the attribution line as they are. This skill's formats win where the two disagree.
2. Re-read the PR's head sha, its reviews and threads, and the user's pending review.
   - A new head: say in the body which sha the review read.
   - A point raised since: answer in that thread.
   - A pending review of the user's: GitHub allows one per PR, so ask the user first.
3. Check each inline comment's `path` and `line` against `gh pr diff <n>`, at the head you name in
   `commit_id`. The line must be in a hunk: an added or kept line with `side: RIGHT`, or a deleted
   line with `side: LEFT`. A point with no such line goes in the review body.
4. Check the text, quotes and attachments for tokens, keys and private data. Mask or remove them.
5. Link with a short label (`[File.ts#L20-L74](url)`, `[test](url)`), never a bare URL.
6. Conclusion first. Cite the code, check or reproduction. No thanks and no status narration. Keep
   verified facts apart from judgment.
7. Preview the Markdown, so the attribution line and blank lines render.

Done when each body passed all seven checks.

## After posting

Confirm GitHub returned the URL of the comment or review. No URL means it was not posted.

Done when you have the URL of every comment and review you posted.
