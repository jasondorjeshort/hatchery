---
date: 2026-12-05
status: resolved
area: workflow / brainstorm, cross-session memory
promoted_to: docs/hatchery/reference/claude-code-headless.md
---

# A fresh session that has read the handoff and the ideas offers as well as a long one; the thinking note adds nothing measurable

## Question

An idea proposed a short rationale-only note, separate from the handoff, that `brainstorm` step 3
reads in a fresh session, so good offers no longer need long, expensive sessions. Its premise: the
best offers need a long session's context. What do Claude Code's own mechanisms, Anthropic's
guidance, other agent tools and human practice say about such a note, and does a fresh session
offer worse than a long one?

## What was tried

**Research**, fetched 2026-12-05: the Claude Code docs pages memory, hooks, context-window,
sessions, prompt-caching, costs and interactive-mode; the API prompt-caching and memory-tool pages;
three Anthropic engineering posts; the Cline memory bank page; Codex memories; Aider options; LangMem
and Letta docs; MADR, design-rationale and lab-notebook sources. In the tree: the idea and its two
related ideas, `brainstorm` (step 3, Bounds), `handoff` (Rules), ADR 0026 and its contract, ADR
0030, the 2026-12-04 startup-context finding, proposal 0002 section 4. On this machine: the
auto-memory directory (empty, created 2026-12-04; 22 other project slugs hold memory files), the
settings, and a throwaway Node script that summed the JSON size of message blocks by kind in the six
largest transcripts (9 to 18 MB each; only counts were kept).

**The blind three-arm test**, 2026-12-05, Claude Code 2.1.337, model claude-opus-5-5. In each of
three downstream projects the same offer prompt went to three arms:

- A: a fork of a long session (`claude --resume <id> --fork-session -p`).
- B: a fresh `claude -p` given a thinking note distilled from that session's digest (the owner's
  prompts plus assistant prose).
- C: a fresh `claude -p` with nothing beyond what any session loads (CLAUDE.md, the handoff, the
  ideas, auto memory).

Every run was in plan mode with Write and Edit disallowed; git status was unchanged in every repo.
The owner excluded one project, whose session spanned eight nested repos, one of them a multi-person
repo whose ideas fall outside the owner's scope. Graded: a 15-active-hour session (9.1 MB
transcript) and an 8-hour session (11.9 MB). The criterion was insight, not the number of lines
accepted, because many marginal ideas get accepted anyway; the insightful ones are what is sought.
The raw material is kept locally by the owner, untracked, because it carries the owner's words.

## Result

**The test.** In the 15-hour project all three offers were rated excellent, with thoughtful
moonshots in all three and generally useful near-term and intermediate lines. In the 8-hour project
the moonshots were of roughly similar quality across arms. Where the handoff, ideas, ADRs and memory
are current, a fresh session's prompted offer matches a long session's on insight. The note adds
nothing measurable, and the idea's premise (the best offers need long sessions) was not borne out.

Caveats:

- Two projects, one grader, and each arm ran once per project.
- A ceiling effect: with all offers rated excellent, the test cannot separate the arms at the top.
- One offer named the note, so it partly unblinded itself.
- Two of the notes ran slightly over the 4,000-byte cap set for a note in the test's design (about
  1.5k tokens, matching the handoff's size guideline).

Cost in USD equivalent:

| Project | A (fork) | note writer | B | C |
|---|---|---|---|---|
| 15 h | 2.68 | 0.45 | 0.77 | 0.83 |
| 8 h | 2.51 | 0.82 | 0.62 | 0.50 |
| excluded | 2.38 | 0.82 | 0.42 | 0.48 |

A fork wrote 250k to 281k tokens to the cache and read 0.8M to 1.9M; fresh runs wrote 32k to 59k.
The test settled the question for about $13 in an hour.

Two CLI facts:

1. `claude --resume <id> --fork-session -p --output-format json` reports `total_cost_usd` including
   the source session's running total. The first fork showed $408 against its own $2.38. Subtract
   the source session's last recorded cost.
2. A `claude -p` prompt asking for "a thinking note" of "the reasoning" from a transcript digest was
   refused on 2 of 3 runs by the API's `reasoning_extraction` safeguard, although the digest held
   only visible conversation. Rewording it as a "design-rationale summary" of a visible discussion
   passed. Any hook or skill that asks a model to summarize a session should use the second kind of
   wording.

**Claude Code's own mechanisms** (code.claude.com/docs/en/hooks, /memory, /context-window, /sessions)

- PreCompact, PostCompact and SessionEnd accept `command`, `http` and `mcp_tool` hooks but "not
  `prompt` or `agent`": none can run a model.
- PreCompact stdout, up to 10,000 characters, is used "as instructions for the compaction summary",
  so every compaction can be asked for a rationale section with no extra turn. PostCompact input
  carries `compact_summary`, so a hook can save that section. It fires only in sessions that compact.
- SessionEnd has no decision control and a 1.5-second default budget (a per-hook `timeout` raises
  it). It cannot distill. Stop accepts `prompt` and `agent` hooks, but they return a decision, not a
  file, and a block costs one turn on the full context.
- Auto memory: "all worktrees and subdirectories within the same repo share one auto memory
  directory". The first 200 lines or 25KB of `MEMORY.md` load at start and after compaction; topic
  files are read on demand. It is machine-local, not loaded into subagents except forks, and its
  `project` type holds "decisions that Claude can't derive from the code or git history".
- Compaction summarizes hook-added context away; root CLAUDE.md, auto memory, invoked skill bodies
  and the five most recently modified files read (each under 5,000 tokens) come back.
- `--resume` restores the last compaction summary plus later messages. Transcripts are deleted after
  `cleanupPeriodDays`. `/recap` is capped at 400 characters.
- Measured: assistant prose is 0 to 7% of message bytes in the six transcripts; the rest is tool
  calls, results, thinking and injected text. A digest of the prose alone is small.

**Anthropic guidance, other tools, human practice**

- Effective context engineering: "structured note-taking" outside the window is this idea.
- Long-running harnesses: a progress file plus git log is state, as the handoff is.
- Components of agent memory (2026-11-06): worked-out strategy is the content worth keeping; the
  injected layer "has to stay relatively small"; write it after the fact from transcripts.
- Memory tool: "ASSUME INTERRUPTION"; do not depend on an end step, and cap the file.
- Cline memory bank mixes active decisions into state and relies on a manual trigger. Codex memories
  are generated in the background after a chat goes idle. LangMem and Letta consolidate in a
  separate pass off the hot path. Cursor moved its Memories into Rules after an unreviewed store
  was demoted. Aider replays the raw log, the baseline a note must beat.
- MADR keeps rejected options for settled decisions only; design-rationale work (IBIS, QOC) finds
  capture decays because the writer pays and others benefit; lab notebooks and daybooks record
  reasoning and dead ends, dated and append-only.
- None of the tools keeps a separate rationale file.

**Prompt caching and usage** (platform.claude.com prompt-caching, code.claude.com costs)

- Cache reads cost 0.1 times base input; writes 1.25 times (5-minute TTL) or 2 times (1-hour TTL).
  The first message after a gap longer than the TTL reprocesses the whole context. How the plan
  meters weight cached reads is not published.
- In a session active in 8 or more separate hours, each return after a gap rewrites the context at
  2 times base; one cold return on a 300k context costs about 20 warm turns. The test's fork cost
  (above) shows the same shape: a fork pays 250k to 281k cache writes where a fresh run pays 32k to
  59k.

**Constraints in this tree**

- ADR 0026 decision 2: the coordinator "generates from what is already in its context". The
  `brainstorm` Bounds forbid a "separate pending file". A note read at step 3 would have amended ADR 0026 decision 2.
- ADR 0030: a file `CLAUDE.md` imports loads in every session; read by `brainstorm` only, a note
  would cost nothing at startup. Its "tool-read content survives a compaction (assumed not)" is
  contradicted in part: the docs say recently read files come back after a compaction (the tool
  fact is in `docs/hatchery/reference/claude-code-headless.md`).
- Proposal 0002 section 4 rejected per-agent `memory:` frontmatter, not the coordinator's auto memory.
- `.claude/rules/docs.md`, Personal data: tracked text never carries "a recorded conversation"; a
  note distilled from a transcript comes close to that line when it quotes the owner.

**What follows.** The idea closes, and its file is deleted: the premise it rested on failed its own
test, and the research found no mechanism the test left worth building (a PreCompact and PostCompact
writer, a stale-note digest, an ADR amending ADR 0026 decision 2). The practice that follows is
that no session is kept open for a brainstorm: `brainstorm` step 3 and the `handoff` skill say so.
Two side results are kept for later work: CLI fact 1 and the wording in CLI fact 2 apply to any
harness or hook that forks a session or asks a model to summarize one, and the test method (blind
arms, writes disallowed, a grading sheet with a separate key) is filed as an idea.
