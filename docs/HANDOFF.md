# Handoff

Coordinator state. Subagents follow their brief, not this file.
Updated: 2026-11-25 by main session

## Now

- `carry-back/harness-home-fixture` landed at `5d5d113`; five reports from two downstream projects
  are filed as ideas at `b2fb6b2`; ADRs 0028 and 0029 follow. All unpushed: `main` is four ahead.
- ADR 0028: in a project every update from Hatchery ends in a brainstorm offer in two groups; an
  idea titled `For the base: ` waits for Hatchery's triage. ADR 0029: that triage also reads the
  owner's list `~/.claude/hatchery-siblings.txt`. Each was reviewed once and its findings fixed.
- Carried, not re-checked: ADR 0023 sibling checkouts under `../` need a pull (2026-11-18).

## Next

1. Push on request. Each sibling's next update then ends in its first update offer (ADR 0028).
2. Close the nested-agent-hook-probe finding below (`finding` skill, Resolve).
3. Triage `docs/ideas/` (`triage` skill); the five of 2026-11-25 are untriaged. Unlanded on
   `../dystopo-2`'s origin: `carry-back/handoff-no-process-ids`, `carry-back/test-hooks-cb1-skip`.
4. In `../dystopo-2`'s own session: update from Hatchery, then its row of the migration table in
   `docs/hatchery/decisions/0026-brainstorm-contract.md`, section 5.
5. The ADR 0021 wave, T-a to T-g; fold the 2026-10-21 and 2026-10-19 guard ideas into T-b.
6. Each sibling in its own session: ADR 0018 back; its 0016 migration; 0020 and 0021; regenesis
   and droplet-management still lack `privacy.identities`. ADR 0027's table says what an update takes.
7. Chore: worktrees `../hatchery-wt/T120`, `T121`, `usage-gate`; `.claude/worktrees/agent-*`.

## Waiting on user

- ADRs 0028 and 0029: their defaults, each reversible with a word. The push of the four commits.
- ADR 0026, two defaults reversible with a word: at STOP nothing is offered and candidates in hand
  are dropped; the coordinator acts on words written under an `Answer:`.
- `2026-10-16-scheduled-architect-design-pass.md`: yes or no; the HOLD deny's pool sentences
  (ADR 0011) unseen; delete `~/.claude/usage-state.json` once all projects run the new scripts.

## Open findings

- `docs/findings/2026-10-11-bash-heredoc-apostrophes.md`
- `docs/findings/2026-11-23-nested-agent-hook-probe.md` (open: its facts await a reference entry)
- `docs/findings/2026-12-05-thinking-note-against-memory-practice.md` (open: the owner picks the note's home)
