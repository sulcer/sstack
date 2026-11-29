# Merge gate

The checklist a PR passes before anyone merges it, and before a handoff calls it ready. Run it on
the live PR, never from memory: each item is a fact GitHub reports now.

## Read the facts

```bash
gh pr view <n> --repo <o>/<r> --json state,isDraft,baseRefName,headRefOid,mergeable,mergeStateStatus,reviewDecision,autoMergeRequest,latestReviews,statusCheckRollup
gh repo view <o>/<r> --json defaultBranchRef --jq .defaultBranchRef.name
```

Unresolved review threads, with the URL of each opener and the login of the last reply:

```bash
gh api graphql -f o=<o> -f r=<r> -F n=<n> -f query='
query($o: String!, $r: String!, $n: Int!) {
  repository(owner: $o, name: $r) {
    pullRequest(number: $n) {
      reviewThreads(first: 100) {
        pageInfo { hasNextPage }
        nodes {
          isResolved
          opener: comments(first: 1) { nodes { url author { login __typename } } }
          last: comments(last: 1) { nodes { author { login } } }
        }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviewThreads | {more: .pageInfo.hasNextPage, open: [.nodes[] | select(.isResolved | not)]}'
```

`more: true` means the PR has over 100 threads and this read missed some: the gate fails until
you read the rest with a cursor.

## The checklist

Every item must hold. Fix what fails, then read the facts again.

1. **State:** open, not a draft, and the base is the default branch. In a stack, only the bottom
   layer can pass; land a stack bottom-up with `gh stack merge`.
2. **No automation:** auto-merge is off and the PR is not in a merge queue. If auto-merge is on,
   turn it off: `gh pr merge <n> --disable-auto`.
3. **Checks:** at least one check ran on the head, and the newest run of every check passed or was
   skipped. No checks on the head means CI did not run, not that it passed.
4. **Threads:** no unresolved review thread.
   - The last reply is not yours: reply in the thread.
   - You answered a bot: resolve the thread yourself.
   - You answered a person: they resolve it. That is a handoff, like a missing approval.
5. **Reviews:** nobody requests changes, and every approval covers the head. An approval of an
   older head is stale: ask for a new one.
6. **Mergeable:** `mergeable` is `MERGEABLE` and `mergeStateStatus` is `CLEAN` or `HAS_HOOKS`.
   `BEHIND` or `DIRTY`: rebase onto the PR's base, run the checks again, push.
7. **Base drift:** if the base moved since the last green run, the new base commits touch none of
   this PR's files (`gh api repos/<o>/<r>/compare/<head>...<base> --jq '[.files[].filename]'`).
   Overlap: rebase and run the checks again.
8. **Late comments:** no top-level comment from someone else after the last push is left
   unanswered.
9. **Head stable:** the head did not move while you checked. Merge pinned to it.

Two rules the checklist cannot check:

- The proof covers every change in the diff.
- `review-loop` is clean on the final behavior diff.

When only a person's action is missing (a required approval, or resolving a thread you answered),
you cannot pass the gate yourself. That is a handoff, not a failure.

## Merge

Squash, pinned to the head you checked, so a push that lands in between fails the merge instead of
merging unchecked code:

```bash
gh pr merge <n> --repo <o>/<r> --squash --match-head-commit <head-sha>
```

Never `--admin` and never `--auto`. Check that the repo allows squash first:
`gh repo view <o>/<r> --json squashMergeAllowed`.
