---
date: 2026-12-04
status: resolved (ADR 0030)
area: claude code / startup context size
promoted_to: docs/hatchery/decisions/0030-startup-context.md
---

# What a fresh Claude Code session loads, and what the docs say about trimming it

## Question

A fresh session in a Hatchery project starts large. Where do the tokens go, what do the Claude Code
docs say about size limits, imports, rules, skills and hooks, and what can be trimmed?

## What was tried

- Measured: `claude -p "/context"` run in each repository audited.
- A docs-research agent read the Claude Code docs (memory, skills, settings, hooks, costs,
  prompt-caching) on 2026-12-04. The coordinator did not re-read the docs; every doc-derived claim
  below is the agent's report. Marks "unconfirmed" are the agent's and are kept.

## Result

Measured, one adopter, a fresh session: about 33.4k tokens. System prompt 2.8k, built-in tools 9.5k,
skill descriptions 7.1k (about 3.6k from skills synced from claude.ai, 1.2k the repository's own),
memory files 11.2k (three handoff streams 3.8k, the user-level CLAUDE.md 2k, agreement files 3.2k,
`.claude/rules/README.md` 369), agents 0.5k, messages 2.4k. About 22k is fixed.

Measured across adopters the same day by audit agents with the same `/context` command: one adopter
with 30 handoff streams started at about 91k tokens, 58k of it the handoff's `@` imports (18.6k tokens
in one stream file of 40 lines and 43 KB); other adopters started between 25k and 37k; the base itself
at 30k. The split handoff's `@` imports are the one large cost.

Reported by the docs agent:

1. Size. The docs target under 200 lines per CLAUDE.md file; a warning shows at startup and in /status
   above it. No official token target for startup exists. The "40,000" figure is a character limit for
   files loaded on demand (subdirectory CLAUDE.md, rules loaded later) at a 200K window; 200,000 or
   150,000 at 1M. Auto-memory MEMORY.md has its own 200-line / 25 KB cap. Files over 4 MiB are skipped.
2. Imports and loading. `@path` imports expand at launch, nest up to four hops, and do not reduce
   context cost. A backticked `@path` is not imported. Path-scoped rules load when a matching file is
   read, written or edited. Subdirectory CLAUDE.md files load on demand.
3. Rules. Discovered recursively under `.claude/rules/`; one without `paths:` loads at launch; no README
   exemption is documented. `claudeMdExcludes` as a workaround: unconfirmed.
4. Skills. `skillOverrides` per skill ("on", "name-only", "user-invocable-only", "off"; `/skills` writes
   it to settings.local.json); permission deny rules `Skill(name)`; `syncClaudeAiSkills: false`
   (honoured from user, local, managed or --settings, not from the project's shared settings.json; pdf
   and xlsx reported to sync regardless; whether skillOverrides applies to synced skills:
   unconfirmed); `disableBundledSkills`; frontmatter `disable-model-invocation: true` removes a skill
   from context. Listing budget: 1% of the context window (unit unconfirmed), raised by
   `skillListingBudgetFraction` or `SLASH_COMMAND_TOOL_CHAR_BUDGET`; `skillListingMaxDescChars` caps a
   description (default combined cap 1,536 characters).
5. Hooks. SessionStart hook stdout and `additionalContext` enter context on startup, resume, clear and
   compact; each string is capped at 10,000 characters, beyond which Claude sees a 2,000-character
   preview.
6. Placement and caching. Procedures in skills, CLAUDE.md for essentials and gotchas (costs page). The
   CLAUDE.md layer is cached; an edit reaches a running session only after /clear, /compact or
   restart; a status file edited often costs a cache rebuild at each new session. Diagnostics:
   `/context`, `/doctor`.

Observed the same day while applying it (the coordinator's own observations and the independent
reviews of that day's trims in three adopters, not from the docs):

- A rule moved out of CLAUDE.md into a skill or a path-scoped rule file is not loaded when it applies
  unless the session invokes the skill or touches a matching path. Three independent reviews each
  caught a safety, privacy or licence rule moved that way, so those stay in CLAUDE.md and only
  procedure and reference move out.
- A CLAUDE.md that another tool reads through an AGENTS.md pointer must keep what that tool needs: it
  runs no Claude hooks and does not read `.claude/rules/`.
- `syncClaudeAiSkills: false` took the skills listing from 7.1k to 3.7k tokens when measured; moving a
  user-level file's reference sections out took that file from 2k to 1.1k, and memory files overall
  went from 11.2k to 9.9k.
- A line cap did not bound tokens: the 40-line stream file was 43 KB.
- The build's own check: a scratch three-stream tree went from 31.2k to 27.5k at session start when
  migrated from `@` imports to the generated map (memory files 8.9k to 5.2k; the three stream files,
  1.3k each, no longer loaded; the map 177 to 316).

Decision: ADR 0030 (`../hatchery/decisions/0030-startup-context.md`) took this finding as its
evidence. Still unconfirmed, as reported: `claudeMdExcludes` as a workaround for a rule without
`paths:`; whether `skillOverrides` applies to synced skills; the unit of the skill listing budget. The
re-measurement after the ADR's passes lands is the build's, not this finding's.
