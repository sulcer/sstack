# sstack

The agent skills I use every day. They work in Claude Code and Codex.

An agent is fast, so the expensive part is everything around the code. Know what you are building
before the first line. Review your own change before a person reads it. Prove every claim with a
command and its output.

```bash
/plugin install sstack --marketplace sulcer/sstack
```

## Skills

| Skill | Say | What it does |
|---|---|---|
| [`unknowns`](skills/unknowns/SKILL.md) | "find the unknowns" | Finds the open decisions and writes the SPEC.md a fresh session builds from. |
| [`review-loop`](skills/review-loop/SKILL.md) | "review loop" | Reviews your own change with fresh reviewers each round, until it is clean. |
| [`teammate-review`](skills/teammate-review/SKILL.md) | "review this PR" | Reviews someone else's PR. Nothing is posted until you say so. |
| [`agent-routing`](skills/agent-routing/SKILL.md) | (before any subagent) | Which model and effort fits each kind of agent work. |
| [`worktrees`](skills/worktrees/SKILL.md) | "start a task" | One task per git worktree, with a definition of done and safe cleanup. |
| [`git-workflow`](skills/git-workflow/SKILL.md) | (any git or PR step) | Commits, PR size and stacking, PR bodies with evidence. |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | "babysit this PR" | Carries an open PR through CI and feedback until it is ready to merge. |
| [`leaving-pr-comments`](skills/leaving-pr-comments/SKILL.md) | (any comment posted as you) | How a review, an inline finding and a reply look. |

[`WORKING-AGREEMENT.md`](WORKING-AGREEMENT.md) is my global instruction file. Copy it to
`~/.claude/CLAUDE.md` or `~/.codex/AGENTS.md` and change what does not fit you.

Each skill keeps its settings (models, paths, limits) in one table near the top.

## License

[MIT](LICENSE)
