# sstack

The agent skills I use every day, cleaned up so anyone can use them. They work in Claude Code and
Codex.

The idea behind all of it: an agent is fast, so the expensive part is everything around the code.
Know what you are building before the first line. Review your own change until it is clean before a
person reads it. Prove every claim with a command and its output.

## Skills

| Skill | Say | What it does |
|---|---|---|
| [`unknowns`](skills/unknowns/SKILL.md) | "find the unknowns", "spec this first" | Finds what nobody has thought of yet, interviews you on the open decisions, and writes the SPEC.md a fresh session builds from. |
| [`review-loop`](skills/review-loop/SKILL.md) | "review loop" | Reviews your own change with fresh bug, security, rules and contract reviewers each round, answers findings by class, and stops at a final gate. Nothing goes to GitHub. |
| [`teammate-review`](skills/teammate-review/SKILL.md) | "review this PR" | Reviews someone else's PR to a depth set by its risk tier. Every finding has evidence and a second reader. Nothing is posted until you say so. |
| [`agent-routing`](skills/agent-routing/SKILL.md) | (before any subagent) | Which model and effort fits each kind of agent work, when to raise effort, and what to delegate at all. |
| [`worktrees`](skills/worktrees/SKILL.md) | "start a task" | One task per git worktree from a fresh default branch, with a definition of done and cleanup that never deletes work. |
| [`git-workflow`](skills/git-workflow/SKILL.md) | (any git or PR step) | Conventional Commits, atomic commits, PR size and stacking, PR bodies with evidence, and the handoff checklist. |
| [`full-send`](skills/full-send/SKILL.md) | "full send" | Takes a change to a merged PR with nobody watching: unknowns, proof, `review-loop`, PR, babysitting, and a merge once the gate passes. |
| [`full-stop`](skills/full-stop/SKILL.md) | "full stop" | The same work as `full-send`, but it stops with the PR ready for you to merge. |
| [`takeover`](skills/takeover/SKILL.md) | "take over this PR" | Finishes someone else's PR or agent session toward its goal, on a replacement PR that keeps every author's credit. |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | "babysit this PR" | Carries an open PR through CI, reviewer feedback and base changes, with a cap on repair pushes, until it passes the [merge gate](skills/babysit-pr/merge-gate.md) or only a human approval is left. |
| [`leaving-pr-comments`](skills/leaving-pr-comments/SKILL.md) | (any comment posted as you) | The shape of a review, an inline finding and a reply, one attribution line, and the checks before and after posting. |

Some skills use others. `unknowns` hands off to `worktrees`. `git-workflow` runs `review-loop` before
a PR reaches a person. `full-send` and `full-stop` chain `unknowns`, `review-loop` and `babysit-pr`.
Every skill that starts agents reads `agent-routing`.

## Working agreement

[`WORKING-AGREEMENT.md`](WORKING-AGREEMENT.md) is my global instruction file: plan before code, what
counts as evidence and what does not, code style, testing, git and how to talk to me. Copy it to
`~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md` and change what does not fit you.

## Install

### Claude Code

```bash
/plugin install sstack --marketplace sulcer/sstack
```

On Claude Code older than 2.1.275, add the marketplace first:

```bash
/plugin marketplace add sulcer/sstack
/plugin install sstack@sstack
```

Skills show up as `/sstack:<name>`.

### Codex, or Claude Code without the plugin

```bash
git clone https://github.com/sulcer/sstack
cp -R sstack/skills/* ~/.codex/skills/     # Codex
cp -R sstack/skills/* ~/.claude/skills/    # Claude Code
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- Optional, and used when installed: [mattpocock/skills](https://github.com/mattpocock/skills)
  (`grilling`, `prototype`, `pr`) and GitHub's `gh-stack` skill.

## Make them yours

These are starting points. Each skill keeps its settings (models, paths, size limits) in one table
near the top, so you can change them in one place. Put personal choices in your own `CLAUDE.md` or
`AGENTS.md`, so you can update the skills without losing them.

## Credits

[mattpocock/skills](https://github.com/mattpocock/skills), [t3dotgg/tstack](https://github.com/t3dotgg/tstack)
and [pstack](https://github.com/cursor/plugins/tree/main/pstack) showed that sharing a workflow
this way is useful.

The PR skills started from tstack's skills of the same name. Its license is at the end of
[LICENSE](LICENSE).

## License

[MIT](LICENSE)
