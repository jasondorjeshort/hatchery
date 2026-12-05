# Handoff

Coordinator state. Subagents follow their brief, not this file.
Updated: 2026-12-05 by main session

## Now

- Nothing in flight; `main` is level with origin at `aeb178a`. Today: the thinking-note test is
  resolved (`03b3a5d`): a fresh `/brainstorm` matched a long session, so `brainstorm` and `handoff`
  now say no session is kept open for one (`5aa8ec1`); two new ideas at `aeb178a`.
- ADR 0030 (startup context) is built and pushed, Parts A to D (`cfd42c8`..`173bf9c`); not yet taken
  by any sibling. The local `7f7b35c` (its pre-renumber draft) lives only on branch `adr-0024-acd`.
- Carried, not re-checked: ADR 0023 sibling checkouts under `../` need a pull (2026-11-18).

## Next

1. Close the nested-agent-hook-probe finding below (`finding` skill, Resolve).
2. Triage `docs/ideas/` (`triage` skill): 24 untriaged. Unlanded on `../dystopo`'s origin
   (checked 2026-12-05): `carry-back/handoff-no-process-ids`, `carry-back/test-hooks-cb1-skip`.
3. Each sibling in its own session: update from Hatchery (ADRs 0026 to 0030), then its row of
   the 0026 migration table; ADR 0018 back; 0016, 0020, 0021; regenesis and droplet-management
   still lack `privacy.identities`. ADR 0027's table says what an update takes.
4. The ADR 0021 wave, T-a to T-g; fold the 2026-10-21 and 2026-10-19 guard ideas into T-b.
5. Chore: `.claude/worktrees/adr-0024-acd` and `startup-context` (both superseded by origin), their
   patch and msg files beside them, and branch `backup-pre-rewrite`; delete on the owner's word.

## Waiting on user

- ADRs 0028 and 0029: their defaults, each reversible with a word.
- ADR 0026, two defaults reversible with a word: at STOP nothing is offered and candidates in hand
  are dropped; the coordinator acts on words written under an `Answer:`.
- `2026-10-16-scheduled-architect-design-pass.md`: yes or no; the HOLD deny's pool sentences
  (ADR 0011) unseen; delete `~/.claude/usage-state.json` once all projects run the new scripts.
- The worktree and branch deletions in Next 5.

## Open findings

- `docs/findings/2026-10-11-bash-heredoc-apostrophes.md`
- `docs/findings/2026-11-23-nested-agent-hook-probe.md` (open: its facts await a reference entry)
