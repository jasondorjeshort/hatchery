---
date: 2026-12-05
kind: feature
related: [2026-12-05-private-container-around-hatchery.md]
---

# A blind A/B harness for testing practice changes

Source: the owner, asked for on 2026-12-05 after a three-arm test settled a practice question in an hour.

A change to the practice (a skill's wording, what a session loads, whether a note helps) is judged
today by argument. A blind test settled one question for about $13 in an hour, and its steps are
reusable. The harness would run the same prompt under different conditions with `claude -p` (and
forks of a session via `--resume --fork-session`), with every write disallowed and `git status`
checked before and after each run. It would shuffle the outputs into a grading sheet with a separate
key, so the grader does not know the arm, and read each run's cost from `--output-format json`.
A fork's reported `total_cost_usd` includes the source session's running total, so the harness
subtracts the fork baseline. A prompt that asks a model to summarize a session should call it a
design-rationale summary of a visible discussion, not "the reasoning": the API's
`reasoning_extraction` safeguard refused the second wording on 2 of 3 runs.

Anchor: `.claude/skills/brainstorm/SKILL.md`, and the skills generally, as what such a harness would
test: each skill is a prompt plus a procedure, and a variant of either is an arm.

The idea next door, `2026-12-05-private-container-around-hatchery.md`, is where such a harness and
its raw data could live; this one is the harness, whichever tree holds it.

## Open

- Where the harness lives: in the base, where every project inherits it, or in the container idea's
  tree, where it can sit beside raw data that must not be tracked.
- Its own rules for owner text: the digests and outputs carry the owner's words, so what is kept,
  where, and for how long, given the Personal data rule for tracked text.
- The grader's criterion: the test used insight, not the number of lines accepted, and hit a
  ceiling when every offer was excellent. A harder criterion or a blinder grader may be needed.
