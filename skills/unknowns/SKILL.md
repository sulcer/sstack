---
name: unknowns
description: Finds the unknowns before code exists and writes the SPEC.md a fresh session builds from. Use before building a change to a data model, a shared contract or event, more than one service, or an unfamiliar domain; when the user says "find the unknowns", "blind spot pass", "spec this first" or "write a spec"; and as the first step of an unattended pipeline.
---

# Unknowns

Review checks a diff against its brief, so a wrong brief passes every round. This skill makes the
brief right. An unknown found here costs a question; the same unknown found in review-loop's contract
pass, a teammate's review or production costs a rewrite. Source: Thariq Shihipar, "A field guide to
Claude Fable: finding your unknowns" (Anthropic, Jul 2026).

| Kind | What it is | Found by |
|---|---|---|
| Known knowns | stated in the request, the ticket, CLAUDE.md or AGENTS.md, the code | step 1 |
| Unknown unknowns | nobody has considered them yet, including how much better the result could be | step 2 |
| Known unknowns | open decisions | step 3 |
| Unknown knowns | obvious to the user, never written down, recognised on sight | step 3's prototype, the Deviations log |

## Settings

Change these here; the steps refer to them by name.

- **Spec location:** `$(git -C <repo> rev-parse --git-common-dir)/unknowns/<kebab-slug>/SPEC.md`.
- **PR size limit:** about 400 changed lines, lockfiles, generated files and fixtures aside.
- **Plan approval:** required for a database migration, a shared contract or event, or more than one
  service, unless your CLAUDE.md or AGENTS.md says otherwise.

## Branches

- **Attended** (default): the user is in the conversation. Run every step.
- **Unattended** (an unattended pipeline, a scheduled job, a task launched from a tracker): nobody is
  watching. Step 3 settles decisions from the code and the rules and records each in `## Decisions`.
  Only a decision that changes the data model, a contract or user-facing behaviour goes to the user,
  through the harness question tool (`AskUserQuestion` in Claude Code) with full context. Step 4
  waits for approval only where **Plan approval** requires it. Skip step 5 and build in this session
  from "Building from a SPEC.md".

## Steps

SPEC.md lives at the **Spec location**, where `<repo>` is the main checkout of the repo the change
lands in (for a cross-repo change, the repo whose PR merges first). Every worktree of that repo
shares it, and it is never committed. Hand-offs use its absolute path. Read sibling repos at their
fetched default branch (`git -C <repo> fetch`, then `git -C <repo> show origin/HEAD:<path>`), never
their working tree: a local checkout can sit on a months-old branch.

1. **Start point.** Read the request, the linked ticket, the repo's `CLAUDE.md` or `AGENTS.md` and
   `.claude/rules/`, and the code the change touches. Write `## Start point`: the goal in two
   sentences, what the user has already decided, and which parts are unfamiliar, to the user and to
   you. Done when each later step can be aimed from it.
2. **Blind spot pass.** List the unknown unknowns: what a senior owner of this domain would ask
   first, how this kind of change usually fails, what to avoid, and what a clearly better outcome
   than the one requested would look like. Every run also covers:
   - **Consumers:** every service that reads what the change touches (event, table, endpoint, shared
     type, search index, payload): repo, file:line, and open PRs there that touch the same contract.
     Find them by name, not by memory: `git -C <sibling> grep -n '<term>' origin/HEAD` across the
     sibling checkouts, your code host's search (`gh search code '<term>' --owner <org>`), and open
     PRs on the same contract (`gh search prs '<term>' --owner <org> --state open`). Search for every
     spelling the name takes on the wire: the topic or route string, the table name, the type name.
   - **Reference implementation:** code that already does this, in this repo or a sibling (backoff,
     pagination, token refresh, a similar sync or migration). Name the file:line whose behaviour to
     copy; another language is fine.
   - **Data and rollout:** the existing rows or documents the change meets, backfill, old and new
     versions running side by side during deploy, rollback.
   - **What good looks like:** in a domain the user or you cannot judge yet (a vendor API, a search
     index mapping, a queue's or workflow engine's delivery semantics), first teach it: how it works
     and the criteria to judge a result by.

   Write `## Blind spots`, `## Consumers`, `## Reference`, and `## What good looks like` when that
   bullet applied. Done when every item carries evidence (file:line, a read-only query, a doc URL)
   or is listed as an open question for step 3.
3. **Interview.** Seed the frontier with the open questions from steps 1 and 2. In every round, put
   first the questions whose answer changes the data model, a contract or user-facing behaviour.
   - Attended: grill the user, one question at a time, each with your recommendation worded so
     "yes" accepts it (`mattpocock-skills:grilling` does this, if installed). When an answer depends
     on something the user has to see (a UI, a state model, a payload shape), build a throwaway
     prototype and ask about it instead (`mattpocock-skills:prototype`, if installed). When a
     question depends on a flow or a shape across services, show it as a picture and ask about the
     picture: a small HTML visual if your harness can show HTML in the answer, else a mermaid or
     ASCII diagram.
   - Unattended: work the same frontier yourself, settling each decision from the code and the
     rules, and ask only per the Unattended branch.

   Write `## Decisions`, each with who decided and why. Done when the frontier is empty.
4. **Plan.** Write `## Plan`, ordered by how likely the user is to change each part: data model and
   migrations, then contracts and types other code reads, then user-facing behaviour, then internal
   logic, then mechanical edits (renames, moves, codemods) in one line each. Each item names its
   files. Add `## Verification` (the check that proves the change against the real thing: the
   running app or stack, a real request, the UI, a read-only production query), the PR split (one PR
   or a stack, per the **PR size limit**), and an empty `## Deviations`.

   Show the spec to the user. If your harness can show HTML, render it as one self-contained page
   (`SPEC.html` beside `SPEC.md`, inline CSS, no external assets) that leads with one worked example
   (before and after, with real numbers), then the flow, comparisons as bars, open risks in their
   own block, decisions in one line each, and the Plan; put the full Blind spots and Consumers below,
   collapsed. Use colours that read in light and dark themes, or font weight, for emphasis.
   Regenerate SPEC.html whenever SPEC.md changes before approval. Otherwise show SPEC.md itself.
   SPEC.md stays the build agent's file: give its path for a quick skim. Then ask: "Approve the spec
   and start the build in a fresh worktree?" Done when approved; unattended without a required
   approval, done when every section is written.
5. **Hand off,** as approved in step 4. The build starts in a fresh session: the spec is the
   planning compiled, and the planning conversation would only crowd the builder's context. The
   prompt: `Build from <SPEC.md absolute path>, following the unknowns skill's "Building from a
   SPEC.md" section.`
   - Default: create a fresh worktree at the fetched default branch with the worktrees skill, and
     start a new agent session inside it with that prompt (`claude "<prompt>"`, `codex "<prompt>"`).
   - If your harness can hand a thread off to a new worktree (T3 Code's `t3_worktree_handoff` from a
     main checkout, `t3_thread_launch` elsewhere), pass the prompt as the continuation prompt.
   - If you run in a terminal multiplexer that can open agent panes (Herdr), open the new session in
     its own pane inside the worktree.

   Done when the build session is running; report its link, pane or worktree path.

## Building from a SPEC.md

- Build in the Plan's order. The worktrees skill's definition of done, or the pipeline's own steps,
  still apply.
- When the code or an edge case forces a different choice than the spec, take the conservative
  option (the one easier to reverse, closer to the existing code), append it to `## Deviations` at
  that moment as `<spec said> -> <did> — because <evidence>`, and keep going. A deviation that
  changes the data model or a contract stops the build: ask the user.
- The final report names each deviation and its reason where it describes that work. One that came
  from something the user knew but never wrote down gets a proposed line for that repo's
  `CLAUDE.md` or `AGENTS.md`.
- In the PR body (`mattpocock-skills:pr`, if installed), name the failure points from
  `## Blind spots` that the change handles and how, so reviewers see they were anticipated.
- End the final report with where the work runs: worktree path, branch, PR link, and any local
  service or stack it started.
