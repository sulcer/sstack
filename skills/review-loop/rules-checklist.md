# Rules-pass checklist

Every rules-pass agent works through each item below, line by line through every changed file. The
repo's own rules decide what counts as a violation; this list says where to look. Report every
should. Report at most 5 nits, the ones a reader trips over first, and end with the count of nits
you left out. A quoted rule plus the quoted line is enough evidence.

## In the diff

1. **Complexity:** a method over ~40 lines or doing more than one thing, nesting deeper than 2,
   compressed or clever expressions, long parameter lists, boolean flags that switch behaviour.
   Say what the simpler shape is.
2. **Duplication:** the same logic, query fragment, constant, type shape or test setup written
   twice, within the diff, across the layers of a stack, or against code already on the default
   branch.
3. **Closed sets and literals:** a hand-typed string that belongs to a set the code already
   declares (an enum, a schema, a constant object), a repeated magic number, an identifier spelled
   by hand in several files.
4. **Statement shape and naming:** whatever the repo's style rules ban or require, and method names
   that promise less or more than the method does.
5. **Comments:** list every comment the diff adds. Keep one only if it states a reason the code
   cannot show: a hidden constraint, a workaround for a named bug or vendor quirk, a surprising
   invariant, or a link that explains such a constraint. Flag the rest: restated code,
   how-it-works, step headings, narration, history, task or caller names, TSDoc that repeats a
   name, a signature or a decision record. Before keeping a comment that says "must", "never",
   "do not remove" or "workaround", find the code that makes it true; flag it if you cannot. Flag a
   suppression (`eslint-disable`, `@ts-ignore`, `biome-ignore`) with no reason or whose rule
   catches a real bug. Flag a stale comment beside a changed line (read the unchanged lines around
   each change). Do not flag comments the diff did not add.
6. **Error paths:** a raw error that can reach a public boundary (HTTP, a queue, a CLI) without the
   repo's contracted shape.
7. **Tests:**
   - assertions on the complete value, one behaviour per test, behaviour over implementation;
   - production constants, enums and defaults imported, never copied;
   - a test deleted, skipped or loosened without an equivalent;
   - for each new branch, name an input the tests would not catch if the branch were wrong.
8. **Dead code:** unused exports, parameters, types, members or branches, and leftovers of earlier
   iterations.
9. **Shallow modules:** an interface about as complex as what it hides (pass-through methods,
   forwarding wrappers, a file per tiny step, callers that must know internals to use it). Name the
   module that should absorb it. For a wider restructure, use `mattpocock-skills:codebase-design`
   if installed.

## Claims

10. **Every behavioural sentence** in a changed doc, comment, spec, ADR or PR text: name the code
    line that makes it true, and the test that would fail if it were false. Report a sentence the
    code contradicts, and a test that cannot tell the claim from its negation (a one-row fixture
    for a rule about ordering, a single case for a fallback).

## Outside the diff

11. **Stale text:** run the repo's doc-impact tool when it has one; otherwise grep the docs, rules,
    skills and comments for the old names and wording this diff replaced. Report every sentence
    that still describes the old behaviour, wherever it lives.
12. **Links and indexes** the repo's rules require on both sides (decision records that amend or
    supersede each other, index rows, backlinks).

## Report

Group findings by file: `[blocker|should|nit] <file>:<line>`, the rule (file and section) or the
bug, the offending line quoted, and the fix. Verify each one against the code. End with a short
"checked and clean" list of the rule areas and files, so coverage is visible.
