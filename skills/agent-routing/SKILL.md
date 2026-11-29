---
name: agent-routing
description: The model and effort table for every agent you start. Load it before your first Agent, Task or delegate call in a session. Covers which model and effort fits each kind of work, when to raise effort, which model never runs as a subagent, and what to delegate at all. Use when the user asks "which model should this run on", "what effort", "should I delegate this", or before spawning a subagent or child session.
---

# Models and effort

## Models

The names are Claude Code's model aliases: `haiku`, `sonnet`, `opus`, and `fable` for the top model,
which runs as a main session only. On another provider, map them to its small, mid, large and top
tiers. The measured claims below were taken on these Claude models; re-check them after a swap.

## Rules

Pass `model` and `effort` on every `Agent` call: the model by the kind of work, the effort by how
hard this instance of it is. A call without `effort` inherits the session's.

- When `sonnet` would need more than `high`, use `opus` instead: `opus` at `high` outscores `sonnet` at
  `xhigh` for less.
- `haiku` goes up to `xhigh` only on single-shot work with a checkable answer, under 100K prompt
  tokens. Multi-step tool work goes to `sonnet` or `opus`.
- Recall-heavy search (find all X, prove absence) never runs at `low` on any model: `opus` at `low`
  scored below `haiku` on Anthropic's defect search.
- When a result misses, first give the agent a check it can run (a test, a build, a script against
  the endpoint), then raise effort one step. A subagent that comes back blocked or wrong goes out
  again one step up, effort before model, never on the same setting.
- On `opus`, `xhigh` is the top step, for a subagent or child after `high` missed with that check
  in place. In a main session, switch to `fable` at `medium` or `high` instead.
- `max` is not used on any model: `fable` at `high` matches `opus` at `max` for about half the cost.
- The prompt cache belongs to the model that wrote it, so a model switch in a long session pays the
  full cache write on its first turn. Before a switch, compact or start a fresh session from a
  written plan.
- `fable` never runs as a subagent or a delegated child, only as a main session the user picked. In a
  `fable` session, name the model on Plan calls too (Plan inherits otherwise), and do not fork (forks
  always run on the session's model).
- If your harness delegates to child sessions (T3 Code's `delegate_task`), name the model and effort
  there too, from the same table.

Delegate only work that stands on its own: exploration that would flood the context, independent
pieces that can run in parallel, and review. Coupled, step-by-step work stays in one agent;
splitting it lowers the result.

| Task | Model | Effort |
|---|---|---|
| Extraction, classification, summarizing given text (checkable, single-shot) | `haiku` | medium–xhigh |
| Web research across sources, docs reading with follow-ups | `sonnet` | medium |
| File search, log and test-output reading (the main session checks the answer) | `sonnet` | medium |
| Implementation from a scoped brief or a findings ledger, tests | `opus` | medium; high after a failed check |
| Mechanical edits: one change repeated across files (rename, codemod, import move) | `sonnet`; or `opus` in fast mode where the harness offers it | medium; high on `opus` |
| Review agents in `review-loop` (rules pass, contract pass, clean check) | `opus` | high |
| Implementation across modules, or a brief that leaves design choices | `opus` | medium–high |
| Planning, architecture, hard debugging | `opus` | high; xhigh after high missed |

The review bug pass is Claude Code's built-in `code-review`, invoked by the session that runs
`review-loop`. Its level (`high` in round 1, `medium` after) is the reviewer's effort. Set the
default subagent model to `opus` (below) so that reviewer runs there.

Effort: **low** one step with nothing to verify (in long agent prompts it may stop early or skip a
check); **medium** most work; **high** intelligence-sensitive work, many steps, or a result that is
hard to check; **xhigh** the top step, after `high` missed. `max` is not a step: it does not pay for
its cost.

## Cross-provider children

A child on another provider (a Codex session, through a harness that delegates across providers)
draws on a separate account and quota. Use one only when the user names it for this task. Its best
use is a review that is not anchored on the same model family. Run it at reasoning effort `high`,
or `xhigh` for migration, auth, money or quota-limit diffs. Ask for a priority service tier only
when speed matters more than quota.

## Optional: enforce it

Rules an agent is told to follow get skipped; settings and hooks do not. Each of these is optional.

- Claude Code settings `env`: `CLAUDE_CODE_SUBAGENT_MODEL=opus` gives a call that names no model
  `opus` instead of the session's model, and `CLAUDE_CODE_SUBAGENT_EFFORT=high` is the net for any
  spawn that names no effort.
- A permission deny rule on the subagent model keeps `fable` out of subagents:
  `"deny": ["Agent(model:*fable*)"]` in `settings.json`.
- A PreToolUse hook on the `Agent` tool (and on your harness's delegate tool) can block a call that
  names no `model` or no `effort`, and can block the first spawn of a session until this skill is
  loaded.
