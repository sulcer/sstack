---
name: git-workflow
description: Git and pull request conventions - Conventional Commits without scope, the co-author trailer, atomic commits, branch names, commit authority, PR titles and bodies, PR size, stacked PRs, the PR handoff checklist and git safety rules. Use whenever performing git operations - staging, committing, pushing, creating branches, opening PRs, amending, rebasing, force-pushing, splitting commits - or when about to run `git`, `gh pr` or `gh issue`. Triggers on any request that mentions commit, push, PR, pull request, rebase, branch, stage, merge or amend.
---

# Git workflow

## Settings

Change these here; the rest of the skill refers to them.

| Setting | Value |
|---|---|
| PR size limit | about 400 changed lines, lockfiles, generated files, recorded fixtures and snapshots aside |
| PR body limit | 200 words outside code blocks, aim for about 120 |
| PR title limit | 70 characters |

These rules can be hook-enforced, so a broken rule blocks the tool call instead of relying on the agent
to remember it. If a hook rejects a command, fix the command and retry. Never work around the hook.

## Commit messages

Follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):

```
<type>[!]: <description>

[optional body]

[optional footer(s)]
```

- **Type:** one of `feat`, `fix`, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`,
  `revert`. Undoing an earlier commit is `revert: <what it undoes>` with a `Refs: <sha>` footer, never
  `feat:`.
- **Scope:** never. The spec makes it optional; the branch name already isolates scope. Write
  `feat: ...`, not `feat(billing): ...`.
- **Breaking change:** `!` before the colon, a `BREAKING CHANGE:` footer, or both. The footer is
  uppercase.
- **Description:** imperative, lowercase first word, no trailing period.

```
feat: add refresh-token handling
feat!: drop Node 18 support
fix: reject empty parser input

BREAKING CHANGE: parser now throws on empty input.
```

### Co-author trailer

Every commit message ends with a `Co-Authored-By` trailer for the model that made it. Use the exact
trailer line your harness gives for the running model. The model name changes over time, so never copy
one from old commits or from this file. Pass the message through a heredoc so the trailer formats
correctly:

```bash
git commit -m "$(cat <<'EOF'
fix: short subject in imperative mood

Optional body explaining the why.

Co-Authored-By: <the trailer your harness gives>
EOF
)"
```

When a second agent contributed (wrote code, or reviewed it and its findings shaped the change), add its
trailer on the next line. For Codex, verbatim, because the GitHub noreply address links the `codex`
account and its avatar:

```
Co-Authored-By: Codex <267193182+codex@users.noreply.github.com>
```

Never add a trailer for an agent that did not touch the commit. PRs need nothing extra: GitHub carries
commit co-authors into the squash-merge commit.

### Atomic commits

One logical change per commit. Each commit compiles and passes tests. If one working tree holds several
independent changes, split them (see "Splitting work into commits").

## Commit authority

**Default: commit, push and open the PR without asking.** After every meaningful change (a completed
feature step, fix, refactor or other milestone), commit it and push the feature branch. Once the task is
complete and verified, open the PR. Message and branch rules still apply; never `--no-verify`.

**Hold mode, opt-in only:** wait before committing, pushing or opening the PR only when the user says so
for a task ("ask before committing", "don't push yet", "no PR yet", "let me review first", or clearly the
same). A hold lasts for the session. When unsure whether it still applies, ask once.

Why: the user reviews progress in the git history as it arrives, local and remote, and can correct
course early. Asking before every commit cost more waiting than it saved.

## Branch names

`<type>/<short-description>`: lowercase kebab-case, the commit types. Examples: `feat/user-auth`,
`fix/login-redirect`, `chore/bump-deps`. Feature branches only; never commit to `main` or `master`.

## Pull requests

### Size

Keep a PR under the PR size limit: review finds less per line above it, for agents and for people. Size
the task before you start:

- **Stack** when the change splits into ordered layers that each make sense alone and touch mostly
  different files.
- **One PR** when the parts only make sense together: one behavior change, a rename or move, a sweeping
  mechanical edit.
- A PR that only adds tests and docs for one behavior stays one PR whatever its size. Ask the user to
  accept the size instead of stacking it.

### Title

- Under the PR title limit.
- Conventional Commits, no scope: `feat: add refresh-token rotation`.
- Merge-commit quality: the squash-merge subject inherits it.
- No emoji.

### Body

Write the body with the public `mattpocock-skills:pr` skill if installed
(https://www.aihero.dev/skills-pr); load it before every draft. Without it, use the same shape:

- `## Summary`: the change's shape as a visual (pseudocode, a call tree, a file tree, Mermaid, a shaped
  `diff`), with prose cut to a line beside it. Not a bullet list of what the diff already shows.
- `## Evidence`: before and after. A screenshot for a visual change; otherwise the exact test that failed
  and now passes, or the output that changed. For a new guard or check, revert the guard once and paste
  the failing test line.
- `## Merge Danger`: **Door** (one-way or two-way) and **Blast Radius**, plus what breaks if the change is
  wrong: who relies on the old behavior, and whether there is an escape hatch. A one-way door ships in
  two releases (expand, then contract). First a PR with everything that can be reverted: new columns,
  fields, endpoints or events beside the old ones, new behavior behind a flag. Its Door then reads
  two-way. Once that is deployed and verified, a later PR from the default branch goes through the door
  (drop, rename, remove the flag). Never stack the second on the first.

No preamble: the body starts at `## Summary`. A trivial PR keeps the three headings with one line each.

Rules on top of the shape:

- **Tickets:** the ticket URL and `Closes #N` go after Merge Danger, just above the footer. Include them
  when one was shared; never guess a link.
- **Checklists:** the author ticks (`- [x]`) every Evidence item they ran before the handoff, so the body
  is a trace of what was done. An item left for someone else stays `- [ ]` and says who and why.
  Reviewers do not tick them.
- **A repo's required PR template wins.** Keep its headings and carry the Evidence and Merge Danger
  content inside them.
- **Footer:** end with the public model name and the harness that made the change:
  `Created with Claude Opus 5.5 in Claude Code.` The harness is the agent runtime (Claude Code, Codex),
  never the app around it (an IDE, a desktop app, a multiplexer). Name each subagent model that wrote part
  of the change, with its harness: `GPT-5 in Codex wrote the migration.` Use the model name the harness
  reports; if it reports none, name the harness only. Never the "Generated with Claude Code" badge. The
  footer does not replace the commit trailer.
- **No emoji.**
- **Humanize before posting,** with a humanizer skill if you have one. It edits prose only: the headings,
  code blocks, visuals, checklists and footer stay as they are, and these rules win where they disagree.
- **Short and plain: the PR body limit.** The body guides a reviewer through the PR; it is not the design
  doc. One idea per line, no paragraph over two sentences, no section beyond the three headings. Details
  that do not change the review go in commit messages or code comments. Use established software terms
  and the repo's own domain words. Never: internal check ids, design-doc section refs, commit SHAs,
  investigation narratives, notes about commit discipline. Where an internal id carries a consequence,
  state the consequence. A design decision the reviewer must see is one sentence plus where it is
  recorded. Prefer a visual over prose. One first body ran to about 10,000 characters and was cut to
  3,800 with nothing a reviewer needed lost.

```bash
gh pr create --title "fix: ..." --body "$(cat <<'EOF'
## Summary

<visual>

## Evidence

- **Before:** <failing test run or output>
  **After:** <passing test run or output>

## Merge Danger

**Door:** two-way

**Blast Radius:** <one word>

https://tracker.example.com/task/123
Closes #N

Created with <model> in <harness>.
EOF
)"
```

When `gh pr create` fails on the GraphQL rate limit (`gh api rate_limit --jq .resources.graphql`), open
the PR through REST, which has its own limit:
`gh api repos/<owner>/<repo>/pulls -f title="fix: ..." -f head=<branch> -f base=<default-branch> -F body=@<body-file> --jq .html_url`.

Done when the PR is open with a valid title, the three sections (or the repo's template), and the footer.

### Stacked PRs

The mechanics live in the `gh-stack` skill from GitHub, if installed (strictly linear, one stack per
story, layers planned before coding). On top of it:

- **2 to 3 layers.** Deeper only when the early layers change no behavior.
- **Each layer leaves the default branch working and safe to release:** refactor, plumbing and readers
  before writers and behavior changes.
- **Each PR body opens with what to review in this layer.** No stack position, stack link or "merge #N
  first": GitHub's stack view shows them, and a new layer would make every lower body stale.
- **Review fixes go in the layer they fix,** then the layers above rebase onto it. A reviewer reading one
  PR sees that PR's final code, never a version a later layer already fixed.
- **A layer ships code:** docs and tests go in the layer whose code they describe or prove, never in a
  docs-only or test-only layer.
- **Restack once per lower-layer change, not per fix round:** finish a lower layer's fixes, then rebase
  the layers above in one go, and run the gate on each layer's head. In a repo that only squash-merges
  (`gh repo view --json squashMergeAllowed,mergeCommitAllowed,rebaseMergeAllowed`), the commits inside a
  layer never reach the default branch, so checking each one adds nothing.
- **Re-sync after raw git edits.** After `git rebase --onto`, `git push --force-with-lease`, or a fix
  pushed while `gh stack` could not fetch, the local stack record keeps the old heads, and the next
  `gh stack rebase` or `sync` replays stale bases. Before a handoff or merge, compare each layer's head in
  `gh stack view --json` with `gh pr view <n> --json headRefOid`. When they differ, take the record from
  GitHub again (`gh stack unstack --local`, then `gh stack checkout <n>`) before any command that rewrites.
- **Land the whole stack bottom-up in one sitting** once every layer is approved, and hand it back as one
  stack with every PR link.
- Never merge a PR into another PR's branch. Never branch two PRs from the same unmerged parent.
- Work that edits the same files, including a shared list or registry every change appends to, goes one
  PR at a time, each from the fresh default branch. Only work on separate files runs in parallel.

### Comments posted as the user

A review, comment or thread reply an agent posts under the user's account follows `leaving-pr-comments`:
its shape, its one attribution line, and the checks before and after posting. It has no PR footer.

## PR handoff checklist

A PR reaches a human reviewer only when all of this holds on its final head. Do not wait for CI between
pushes or before the handoff: the full local gate is the gate, and CI is the double check.

1. `review-loop` ran clean on the final head. Done when its final gate passes.
2. The proof is in `## Evidence`. A behavior change has a test that fails without it. Done when each
   claim in the body has its command and output.
3. A green local gate hands the PR off at once: push, set the body, reply on every review thread, and
   re-request review from everyone who asked for changes. Check `gh pr checks <n>` once after; fix red
   checks and rerun runner faults, but never hold the handoff for CI. Done when the PR is marked ready.
4. End the report with `Review depth: normal | careful, <why>`. Migrations, shared contracts or events,
   auth, billing and changes across services are always careful.

## Safety

- **Never** `--no-verify`. If a pre-commit hook fails, fix the cause and make a new commit. Do not
  `--amend` after a hook failure: the commit did not happen, so amend changes the previous one.
- **Never** force-push to `main` or `master`.
- **Never** change git config or run a destructive command (`reset --hard`, `push --force`,
  `checkout --`, `clean -f`, `branch -D`) unless the user asks.
- **Never** commit secrets (`.env`, credentials, keys). Warn if the user asks you to.
- A push to a branch whose open PR is approved can dismiss the approval. Ask first.
- Commit work instead of `git stash`: a stash is easy to lose and invisible to worktree cleanup. If you
  must stash, make the pop run even when the command in between fails.
- Stage named files (`git add <file>`), not `git add -A` or `git add .`: that avoids staging secrets or
  large binaries by accident.
- **Conflicts in generated files** (snapshots, recorded fixtures, lockfiles, codegen): never merge them
  by hand. Take the default branch's version, regenerate with the repo's own command, and commit that.

## Before every commit

1. `git status`: confirm what is about to be staged.
2. `git diff --cached`: review the staged hunks.
3. Build, lint and tests pass, or the commit is docs only.
4. The message is a Conventional Commits subject plus the co-author trailer, through a heredoc.

Done when all four hold.

## Splitting work into commits

When asked to commit changes separately and they overlap in one file:

1. Save the file's final content to a scratch location.
2. Edit the file back to one logical change, with your editor or the Edit tool, never
   `git checkout -- <file>` (it destroys unstaged work without asking).
3. Stage and commit that change.
4. Edit the file forward to the next logical change.
5. Repeat until every change is committed.

Done when the final commit's file equals the saved copy.
