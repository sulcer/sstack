---
name: worktrees
description: "One task per git worktree, branched from the fresh remote default branch, with a definition of done and safe cleanup. Use when starting a coding task, working inside a worktree, making the first commit on a new branch, launching several tasks at once, or on any worktree create, remove or cleanup request."
---

# Worktrees

Each task runs in its own worktree, branched from fresh `origin/HEAD`. The main checkout stays on the
default branch and is never edited. Parallel agents never share a working tree, and no task starts from
a stale local branch.

## Settings

| Setting | Default |
|---|---|
| Worktree root | `~/code/.worktrees`: `<root>/<repo>/<branch with / as ->`, a sibling of your repos |
| Dependency dirs to copy | `node_modules`, `vendor` |
| Env files to link | `.env`, `.env.local` |

The root sits outside every repo, so no test runner, linter, file watcher or search in the main
checkout sees a second copy of the code, and no repo needs a `.gitignore` entry.

Set `git config --global push.autoSetupRemote true` once: a new branch has no upstream, and the first
plain `git push` then creates `origin/<branch>`.

## 1. Create

From the repo's main checkout (`<main>`):

```bash
git -C <main> fetch origin
git -C <main> worktree add -b <type>/<kebab> <root>/<repo>/<type>-<kebab> origin/HEAD
git -C <main> config core.bare false
```

- Branch from `origin/HEAD` after the fetch, never from local `main`: a local default branch is often days
  behind.
- Name the branch `<type>/<kebab>` (`feat/user-auth`) before the first commit, so nothing needs a rename.
- `git worktree add` and `remove` can flip `core.bare` to `true` on the main checkout (seen on git 2.50
  and 2.54). Every later git command there then fails with "must be run in a work tree". Run
  `git -C <main> config core.bare false` after each add or remove.
- To stack on unmerged work, use that branch as the base instead of `origin/HEAD`.

Done when the worktree exists at the fetched tip and `git -C <main> status` works.

## 2. Set up

Only for sources that exist in the main checkout:

- **Dependencies:** copy each dependency dir instead of a fresh install. On macOS `cp -cR` makes a
  copy-on-write clone: a 351 MB `node_modules` with 17,073 files cloned in 3 s. On Linux use
  `cp -R --reflink=auto`. The copy is the worktree's own, so a later install never touches the main
  checkout's.
- **Env files:** symlink them to the main checkout's, so secrets live in one place.
- If the lockfile differs from the main checkout's (`cmp -s <main>/<lockfile> <lockfile>` fails),
  reinstall in the worktree (`npm ci`, `composer install`, ...).

A symlinked env file is shared by every checkout: a write lands everywhere. Edit it only to refresh a
shared value, never for a worktree-specific setting.

Done when the repo's test command runs in the worktree.

## 3. Start the agent

Start a new agent session in the worktree directory with the task as its prompt. Never move a running
session into a new worktree (`EnterWorktree`, `claude --worktree` mid-session): the session cannot follow,
and its hooks stay rooted where it started. A session in a main checkout whose task needs edits says, in
one line, to start the task in a worktree. Read-only work in the main checkout is fine.

For several tasks, create the worktrees one after another, never in parallel: every add fetches and
touches the same main checkout. Tell the user which task did not start, or which agent stopped at a
startup dialog (a folder-trust prompt, for one): its prompt did not land.

From tickets: skip a ticket that is closed or assigned to someone else, and say so. Put the ticket URL on
the first line of the prompt, then the title and the description. When the user asked for a task to run
end to end, put that grant in the prompt in the user's own words, so the worktree agent sees it.

Done when each task has a worktree and an agent working in it, and the user knows which ones did not start.

## Definition of done

An agent in a worktree reports a task as done only after, in order:

1. The repo's formatters, linters and tests pass.
2. The harness's review ran on the diff and its findings are fixed: in Claude Code, the built-in
   `code-review` with args `medium --fix`; in Codex, `/review`. If the review changed code, step 1 ran
   again. When the repo has its own PR review skill, it ran once on the final diff.
3. The change is committed, pushed and the PR opened without asking (`git-workflow`). If the user asked
   for a hold ("don't push yet", "let me review first"), stop before the step they named.
4. The report says what changed, what was verified, and what was not.

Deeper reviews (`review-loop`) run only when the user asks.

## 4. Clean up

A worktree goes only when its PR merged, or when it holds no work of its own. Before you remove one,
check every guard. Any one that holds keeps the worktree:

| Guard | Check |
|---|---|
| Open session | a shell, an agent or a dev server has its working directory inside it (`lsof -d cwd`) |
| Docker mount | a running container bind-mounts a path inside it |
| Uncommitted work | `git status --porcelain` is not empty |
| Ignored files | `git status --porcelain --ignored=matching` lists a path other than dependency dirs, IDE folders and the env symlinks. `git worktree remove` deletes ignored files without asking, and some cannot be replaced: one worktree held a git-ignored sandbox credentials file, another its own real `.env` |
| Stash | `git stash list` has an entry made on its branch |
| Locked | `git worktree list --porcelain` says `locked` |

It may go when one of these holds:

- **Merged:** the branch's PR is merged, and its head sha equals the local tip
  (`gh pr list --state merged --json headRefName,headRefOid`). A commit after the merge, or an unpushed
  one, fails the tip check and keeps it.
- **Abandoned:** it has no commits of its own (`git merge-base --is-ancestor HEAD origin/HEAD`), and it
  is not brand new: a worktree made a minute ago and not entered yet also has no commits.

Then:

```bash
git -C <main> worktree remove <path>     # no --force: git still refuses modified or untracked files
git -C <main> branch -D <branch>         # squash merges defeat -d; the tip check made this safe
git -C <main> worktree prune
git -C <main> config core.bare false
```

Guards fail closed: if `lsof`, `docker` or `gh` errors, keep everything and say why. Never `--force`.

Done when every removed worktree passed every guard, and the report lists what was kept and why.

## Docker

To test a worktree in the repo's compose stack, point the stack at the worktree, and point it back at the
main checkout when done. Never check out another branch in the main checkout to test it. Retargeting does
not run new migrations: apply them explicitly. Bring a worktree's own stack down before the worktree
goes away.

## If your harness manages worktrees

Some harnesses (T3 Code, for one) create and clean up their own worktrees. Then the harness owns them:
steps 1 and 4 are its job.

- Make step 2 its setup step.
- Start each task from the default branch fetched fresh from origin (T3 Code: `t3_thread_launch` with
  `workspaceStrategy: {type:"worktree", baseRef:"<default branch>", startFromOrigin:true}`).
- A child agent that edits gets its own worktree. It starts at the parent's last commit, so commit
  first. Set its model and effort from `agent-routing`.
- Step 3's rules, the definition of done and Docker still apply.
