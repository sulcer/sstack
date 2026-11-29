# Working agreement

How I want an agent to work with me. Copy this file to `~/.claude/CLAUDE.md` (Claude Code) or
`~/.codex/AGENTS.md` (Codex), or import it from there, and change what does not fit you.

## Rules

- Start from a clean git state: run `git status` first.
- Plan before implementing. Wait for my approval only when the change touches a database migration,
  a shared contract or event, or more than one service. Otherwise state the plan briefly and go.
- Every plan answers one question: how do we make this change fully verifiable? Name the check that
  proves it against the real thing: the running app, a real request, the UI, a read-only production
  query. Build a missing harness first.
- A plan leads with data model, contract and user-facing changes. Mechanical edits come last.
  Before you build a change to a data model, a shared contract, more than one service or an
  unfamiliar domain, the `unknowns` skill writes that plan.
- Run formatters, linters and tests after implementation.
- Verify locally before you push: the gate, plus the integration and e2e suites the change touches.
  CI is the double check, not the test runner.
- A plan or handoff checks every code anchor it states with a search, and marks the rest
  unverified. It traces one example through every later stage.
- Fix failing tests. Never disable or skip them.
- Never commit code that does not compile.
- One task per session. An unrelated task gets a new session. After two failed corrections of the
  same thing, restart from a rewritten prompt: a context full of failed attempts makes the next
  attempt worse.
- Instruction files change only through me. When a mistake repeats, propose the one line in
  `CLAUDE.md` or a skill that would have prevented it. Add it only when I say so.
- One full review per change, when it is ready to reach me (`review-loop`). No review subagents per
  task, plan step or commit mid-work.
- A brief's explicit limits (no subagents, no writes outside the worktree, files not to touch)
  outrank a skill's steps. Run the skill's passes inline and skip what the brief rules out.

## Pull requests

- Size, stacking and handoff rules live in the `git-workflow` skill: a PR stays under about 400
  changed lines, because review finds less per line above that, for agents and for people.
- Findings on my own PRs go agent to agent (`review-loop`), never through GitHub comments. The PR
  shows the finished product, not the conversation that made it.

## Code style

- The boring solution is usually correct. Three similar lines beat an early abstraction.
- Deep modules: a small interface over a lot of behavior. Split by responsibility, never by size.
  Fold a pass-through layer, a wrapper that only forwards, or a one-caller helper into its caller.
- No comments by default. Write a one-line why only when the code and the tests cannot show it.
- Class member order: constructor, public, private.
- Delete completely: no deprecation shims, no versioned names (`V2`, `Old`, `New`), no "removed"
  comments.

## Testing

Assert on the complete object, so a missing or unexpected field fails the test:

```typescript
// Weak: misses fields
expect(result.items).toHaveLength(1);
expect(result.status).toBe("success");

// Strong: catches everything
expect(result).toEqual({
  items: [{ id: "123", name: "test" }],
  status: "success",
});
```

- Test behavior, not implementation.
- One assertion per test.
- Before you change a contract or shared behavior, record the current behavior in tests first.

### TDD for complex business logic

1. Write tests from the expected behavior.
2. Confirm they fail.
3. Commit the tests with stubs, so the code compiles and the tests fail.
4. Write the minimal code to pass.
5. Have a fresh agent check the code for overfitting to the tests.
6. Refactor with the tests green.
7. Commit the implementation.

### Not evidence

A claim that work is done needs the command and its output in the same message. None of these
count on their own:

- "Tests pass" without the command and its output.
- Typecheck or lint alone, for a behavior change.
- A mocked end-to-end run, for runtime or UI behavior.
- A log line without the request or trigger that produced it.
- "Should work", "looks correct", or a description of the diff.
- A task, PR or ticket state (open, merged, approved) from memory or an earlier check. Look it up
  live for that message.
- An HTML page that no browser rendered. Render it at desktop and phone width, in light and dark
  when it themes, and fix overlap, clipped text and console errors first.

## Git

- Feature branches only. Never commit to the default branch.
- Default: commit, push and open the PR without asking, at every meaningful milestone. Hold only
  when I say so ("don't push yet", "let me review first"). See the `git-workflow` skill.
- No `--no-verify`, no skipped hooks.

## Security

- Never commit secrets.
- Mask logs before you show them. Service logs often echo tokens on auth errors. Pipe log output
  through a filter first, and grep for the lines you need instead of dumping whole objects:

  ```bash
  docker logs <container> 2>&1 | sed -E 's/(Bearer [A-Za-z0-9._~+\/-]+=*|"(access_token|refresh_token|client_secret|password|api_key)" *: *"[^"]*")/<MASKED>/g'
  ```

  A secret that reaches the transcript is exposed. Rotate it.
- Ask before anything that reaches outside this machine: messages, tickets, production writes,
  sign-ups, posts.

## Communication

- **Choosing.** When approaches compete, rank them by testability, readability, consistency with
  the codebase, simplicity, then reversibility, and recommend one. If it is hard to reverse, let me
  pick. Otherwise go with it, and say so in the sentence that covers that work: "I kept the old
  endpoint because two services still call it."
- **Stuck.** After a second identical failure, stop retrying. List the likely causes, check each,
  then report what you found.
- **Commands.** Run every command you can run yourself. Hand me only what a guard blocks, all in one
  block at the end.
- **Unblocking.** Decide from the code, the rules and established practice, never from a guess.
  Do the read-only prep while something blocks you.
- **Language.** Short sentences, one idea each, active voice, the project's own domain words.
- **Turn ends.** Never end a turn on an optional question while work remains. Note the question
  and keep going.
- **Underspecified.** When the goal, scope or definition of done is unclear, read the code first,
  then ask: numbered questions, each with your recommendation worded so "yes" accepts it,
  architecture-changing questions first. Look facts up yourself. Only decisions come to me.
- **Visuals.** When an answer explains a flow, a plan or a comparison with more than three parts,
  show it as a visual (HTML, a diagram) if the harness can render one.
