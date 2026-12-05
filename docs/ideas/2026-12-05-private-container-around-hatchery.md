---
date: 2026-12-05
kind: feature
related: [2026-12-05-blind-ab-harness-for-practice-changes.md]
---

# A private container around Hatchery for work done from outside the template

Source: the owner, asked for on 2026-12-05 after a test left raw data with nowhere to live.

Some work on the base is not the base: experiment harnesses and raw data that carry the owner's
words, the propagation side clones (`<scratchpad>/propagate-<adr>/`), the machine's sibling list
(`~/.claude/hatchery-siblings.txt`, ADR 0029) and the worktrees beside the checkout. Today each
sits loose beside the checkout or under a scratchpad, untracked and easy to lose. The idea is one
private repository or folder with Hatchery cloned inside it as an ignored subfolder, holding all of
that. The owner will build it later.

Anchor: `docs/design/proposals/0024-chained-base.md`. Its status line records a downstream
multi-repo workspace built this way (option E): a private top-level folder with the shared work
cloned inside it. The container is the same shape pointed at Hatchery.

The idea next door, `2026-12-05-blind-ab-harness-for-practice-changes.md`, is one thing that would
live in this container; this one is the container itself and everything else that belongs in it.

## Open

- Whether sessions run rooted in the container. Hatchery's hooks, agreement and skills would not
  run there, since they load from the checkout's own `.claude/`; the container would need its own
  or sessions would start inside the inner clone.
- How practice facts still reach Hatchery from work done in the container (a finding, a skill edit,
  a reference fact) without the container's raw data going with them.
- Tracked-private (a private remote, with the owner's words in history) versus local-only (no
  remote, lost with the machine).
