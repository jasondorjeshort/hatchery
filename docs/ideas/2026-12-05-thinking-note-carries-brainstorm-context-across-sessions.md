---
date: 2026-12-05
kind: feature
related: [2026-10-13-stop-hook-stale-handoff-block.md, 2026-10-13-sessionstart-resume-context-hook.md]
---

# A thinking note carries brainstorm context into a fresh session

Source: coordinator (claude-opus-5-5), a spark; offered and accepted by the owner; not sanity-checked.

Anchor: `.claude/skills/brainstorm/SKILL.md` step 3 ("Generate from what is already in context")
and `.claude/skills/handoff/SKILL.md`, Rules ("Never write procedure, rationale, or history here").

The brainstorm skill draws on what the session has absorbed, and the handoff deliberately drops the
rationale, rejected directions and open threads that feed it. So the best offers come from sessions
kept open for many hours, and that is where the plan usage goes: `/usage` on 2026-12-05 put 77% of
the last 24h on sessions with requests in 8 or more separate hours. Every turn of such a session
re-reads its whole context, cached or not, most of it tool output that adds nothing to a brainstorm.

A short note, separate from the handoff, written before a long session closes or compacts, would
hold the thinking: what was weighed, what was rejected and why, the threads still open. `brainstorm`
step 3 would read it alongside the context, so a fresh session brainstorms from the distilled
thinking instead of the transcript. Test: run an offer from a long session and one from a fresh
session given only the note, and compare.

Differs from the related stop-hook idea: that one enforces the handoff (state); this one adds a
second, rationale-only file the handoff rules keep out. Differs from the SessionStart idea: that one
reports state (git log, findings, usage) at start; this one carries reasoning, and is read by `brainstorm`.

## Open

- Where it lives and who reads it: one rolling file beside the handoff, or dated files under
  `docs/findings/` or `docs/ideas/`; imported by `CLAUDE.md`, or read only by `brainstorm`.
- What writes it: a step in `handoff`, a skill of its own, or a hook (PreCompact, or the stale-handoff
  Stop hook). The owner rarely wraps up long sessions, so a manual step may not run.
- Size cap, and how it stays distilled rather than turning into a second transcript.

New: 2026-12-05, coordinator (claude-opus-5-5): `docs/findings/2026-12-05-thinking-note-against-memory-practice.md` answers the Open list (writer: a PreCompact plus PostCompact hook pair with a transcript-digest fallback; home: a capped rolling auto-memory topic file for a pilot; reading it amends ADR 0026 decision 2) and replaces the Test above with three arms on past long sessions: A forks each with `claude --resume <id> --fork-session -p` and asks for an offer that writes nothing, B is a fresh `claude -p` at the same commit given only the note, C a fresh `claude -p` with nothing; token cost from `--output-format json`, the owner grades the shuffled offers blind, and if B does not beat C the idea closes.
