# 0030 build plan: startup context, and sizes as guidelines

Date: 2026-12-04
Status: revised to ADR 0030 (`../../hatchery/decisions/0030-startup-context.md`); "sibling" below is
`../../hatchery/decisions/0030-handoff-map.md`, which holds every shape, message and skill text.

Gate. The ADR is recorded, so Parts A, C and D may be built now, in that order. Part B is built
from the sibling as it stands, after D; the owner confirmed its wording on 2026-12-04 (the four
state words, the suffix, the marker line: four constants in `handoff-map.js`). Where the
ADR and this plan differ the ADR wins. One commit per part, each read once by the `reviewer` before
the `pusher`. Line numbers are Hatchery `f78e0dc`. Case ids are suggestions (not promised, ADR
0013). "Obj" is the critic's objection the row answers; "owner" is a decision of 2026-12-04.

## Decisions, and the file and test that carry each

| ADR item | Decision | Obj | Part | File | Test |
|---|---|---|---|---|---|
| 1 | Marker line and generated block; the header says read first and after a compaction; no `Updated:` on the map | 5 | B | `handoff-map.js`, `split.md` | HM01, HM02, PH18 |
| 2 | `Summary: <state>; <clause>`, four states, clause is purpose or blocker; invalid shows `?` and warns | 2 | B | `handoff-map.js` | PH21, PH22, PH23 |
| 3 | Sorted lines, blank line between, ` [owner question]` from a non-empty `Waiting:` | 2, 3 | B | `handoff-map.js` | PH19, PH20, HM06 |
| 3 | Run by the hook, the `commit` skill, by hand; never on a map without the marker | 2 | B | `post-edit.js`, `commit/SKILL.md`, `split.md` | PH18, PH25, HM03 |
| 4 | A stale line warns in `--claude-check` and `--check`; nothing about the map fails | 2, owner | B | `handoff-map.js`, `policy.js` | HM04, HM05, CL18 |
| 5 | Size limits guide, they do not block: `WARN`, no exit code, the pusher reports and pushes | 1, owner | D | `.claude/rules/docs.md`, `pusher.md` | CAP26, CL20 |
| 6 | New guidelines: stream 6,000 and 12,000 bytes, loaded 6,000 (hook from 4,800), summary 120; the stream count follows | 1, 6, 7 | B | `policy.js`, `post-edit.js`, `handoff/size.md` | PH24, PH26, PH27, CAP23, CAP24, CL17 |
| 7 | Each existing size check warns; `--claude-check` split into size and structure | owner | D | Part D's table | Part D's table |
| 7 | The map's 40 counts hand-written lines; the 120 is not counted for a marker map | 6 | B | `policy.js`, `post-edit.js` | PH28, PH29, CAP25, CL19 |
| 8 | A map without the marker reads as today | 7 | B | no new code path | PH06 to PH17, CL11 unchanged |
| 9 | `@docs/HANDOFF.md` stays; a brief names the stream | | B | `brief/SKILL.md` | PH10, CL01 unchanged |
| 10 | Rules README moves to the reference subtree | 8 | A | `docs/hatchery/reference/claude-rules.md`, `decant`, `adopt-hatchery` | A3, O1 |
| 11 | Gating rule stays; rows in `hold.md`; default deny and skill step 1 name it | 4 | C | `usage-gating.md`, `handoff/hold.md`, `policy.js`, `handoff/SKILL.md` | A2; `HOLD_MSG`; LIVE04 |
| 12 | Routing table loses "Why" | | C | `model-routing.md`, `docs/hatchery/reference/model-routing.md` | `--claude-check`; reviewer |
| 13 | The surface row; `FAIL` stops, `WARN` never | 9 | D | sibling, section 7 (written) | CAP26, CL20 |

## Part A. Rules README (item 10). Agent: `tester`

1. `git mv .claude/rules/README.md docs/hatchery/reference/claude-rules.md`; add `verified:
   2026-12-04` and `source:` frontmatter and one "Not verified" line: whether `paths:` is honoured
   from a git worktree. A row in `docs/hatchery/reference/README.md`. `ownership.json`: no edit.
2. `decant/SKILL.md` step 10 names the new path; `adopt-hatchery/SKILL.md` drops the README from
   its checkout list (`docs/hatchery` is already in it).
3. `test-hooks.js`: case `A3` beside `A1`, same SKIP: every `.claude/rules/*.md` opens with
   frontmatter holding a `paths:` key. Verify: the harness; `--claude-check` ends `0 FAIL`.

## Part C. Two agreement files and the HOLD pointers (items 11, 12). Agents: `tester`; `coder` for step 3

1. `.claude/skills/handoff/hold.md` (new, before step 2): sibling, section 5, last paragraph.
2. `.claude/agreement/usage-gating.md`: the statements of ADR item 11, about 1,000 bytes.
3. `.claude/hooks/policy.js` 75: the default `usage.holdAdvice` ends `then report; what follows per
   meter: .claude/skills/handoff/hold.md.`; the two `policy.examples/` files that set their own
   likewise. `test-hooks.js`: `HOLD_MSG` (1413), the literal at 1519, the fixture `LIVE04` reads.
4. `handoff/SKILL.md`: step 1 gains the sentence of sibling section 5; step 5 points to `hold.md`.
   `commit/SKILL.md` opening: the same pointer. `grep -rn "usage-gating" .claude` finds any other.
5. `docs/hatchery/reference/model-routing.md` (new, `verified:`, `source:`): today's table with its
   "Why" column, the cost ratios, the effort pin; an index row. Then `model-routing.md` as item 12.
6. `test-hooks.js`: case `A2` (same SKIP): `usage-gating.md` names `.claude/skills/handoff/hold.md`,
   the file exists, and the default `holdAdvice` names it. No case counts bytes. Verify: the
   harness; `--claude-check` ends `0 FAIL`; `claude -p "/context"` from PowerShell.

## Part D. Existing size checks become guidelines (items 5, 7, 13). Agents: `coder` for the hooks, `tester` for text

Old and new texts: sibling, section 4. Nothing here needs the owner's wording.

| Check | Code | Change | Tests (`test-hooks.js` line) |
|---|---|---|---|
| handoff file over 40 lines | `policy.js` 375 to 378, 388 to 393, 429; `post-edit.js` 101 to 102 | `WARN`, exit 0; hook says "guideline 40" | CAP03, CAP05, CAP19 (1306 to 1333); P02 (1091); PH01 (1204); O14 (2789) |
| handoff total over 120 | `pusher.md` 22; `post-edit.js` 64, 106 to 118 | shell line deleted; `WARN handoff total` from `claudeCheck`; constant to `policy.js` | PH03 (1210), PH05 (1217); new CL21 |
| doc over 300 without the marker | `policy.js` 374, 430; `post-edit.js` 98 to 99 | `WARN`, exit 0; hook sentence "Nothing refuses it; the pusher reports it." | `BIG` (1300) and its cases, CAP17, CAP18, the case at 1379; `overDoc` (1047) |
| `CLAUDE.md` over 40 | `policy.js` 399, 466 | `WARN`, not counted in the last line | CL06 (2527), CL08 (2531); CL07 stays silent; PX12 (1112) |
| `CLAUDE.md` loads over 190 | `policy.js` 400, 473 | the same | CL09 (2534 to 2536) |
| agreement over 150 (`A1`) | `test-hooks.js` 2622 | `contract('A1', 'WARN', ...)`, counted as passed (2598 already counts it so) | the reviewer reads it; Hatchery's own run |
| `--cap-check` result | `policy.js` 406 to 433, 496 to 501 | `capCheck` returns `warns` and `lines`; last line `cap-check: <N> files, <W> over guideline, <F> FAIL`; exit 1 only on `F` | every CAP case's last line (21 places); CAP06 and CAP12 keep exit 1; new CAP26: a 41-line handoff and a 301-line doc, exit 0, `2 over guideline, 0 FAIL` |
| `--claude-check` result | `policy.js` 440 to 492, 502 on | `claudeCheck` returns `warns` beside `lines`; `code` from `lines` only; the CLI prints `WARN` lines before the last line | new CL20: an unimported section and a 41-line `CLAUDE.md`, exit 1, one `FAIL`, one `WARN` |
| the hook's `claudeLines` | `post-edit.js` (its call near 250) | prints `lines` and `warns` | PX12 |

Text, same commit; reword every sentence that says a size refuses, fails, is a cap or is hard:
1. `.claude/agents/pusher.md` 19 to 25: "Doc size guidelines and the handoff chain"; line 22 goes;
   line 25 becomes: a `FAIL` line means stop and report it; a `WARN` line is quoted in the report
   under one heading and never stops the push. Check 6 (5 MB) is not touched.
2. `.claude/rules/docs.md` 15 to 37: heading "Size guidelines (reported, never refused)", then the
   principle of ADR item 5 in one sentence; line 25 "the pusher reports it"; "hard" leaves 31 to 34.
3. `handoff/SKILL.md` 9 to 10; `handoff/split.md` 12, 22; `decant/SKILL.md` 136, 139;
   `adopt-hatchery/SKILL.md` 71, 95 to 96 (step 9 lists the files and nothing waits on the answer),
   108, 111, 122, 129 and `template-adr.md` 28; `update-from-hatchery/SKILL.md` 95 (the report
   carries the `WARN` lines); `brief/SKILL.md` 30; `proposal/SKILL.md` 36 to 37; `triage/SKILL.md` 76.
4. Comments: `policy.js` 22, 32, 368 to 373, 388, 395 to 398, 403; `post-edit.js` 61 to 70.
5. `docs/hatchery/decisions/0002-hook-specs.md` section 2: the message table and the two commands.
   Verify: the harness; both commands print no `FAIL` in Hatchery; `grep -rn "over cap\|hard cap\|refuses a push" .claude` is empty.

Adopters (their update, not this plan). No `policy.json` key makes a size refuse; `edit.capExempt`
only silences a warning. What still can is the project's own: a departed `pusher.md` with the old
stop-on-size wording; a script, CI job or test that counts lines or reads the old `FAIL ... cap`
texts or exit 1 from `--cap-check`; a `.claude/project/` section calling a cap hard (sibling 6.8).

## Part B. The generated map (items 1 to 4, 6 to 9). Agents: `coder` for 1 to 4, `tester` for 5 to 8; one commit

1. `.claude/hooks/handoff-map.js` (new, SPDX header, Node built-ins): sibling, sections 1 and 2.
   Exports `generate(root)` and `check(root)`; the write-mode table and the `--check` lines as
   given; line endings kept; nothing written without the marker; a stale line never exits 1.
2. `policy.js`: `HANDOFF_BYTES = 6000`; `handoffLines(text)` (lines up to the marker line, else
   all) for the 40 of `docs/HANDOFF.md`; `capCheck` adds the two stream `WARN` lines of sibling
   section 3; `claudeCheck` adds the loaded-bytes `WARN` over 6,000 and the stale lines from
   `check(root)` (guarded require), and skips `WARN handoff total` when the map has the marker.
3. `post-edit.js`: the 40 by `handoffLines`; the total message skipped for a marker map; the
   stream and loaded-bytes warnings (the latter from 4,800); in a marker tree `generate` after an
   edit of a handoff file, then the "regenerated" message; the "not imported" check only where the
   map has no marker. Guarded requires, exit 0 always (O14 holds).
4. `test-hooks.js`. Unchanged and green: PH06 to PH17, CL01, CL11.
   - Group HM: HM01 write mode rewrites and prints the count; HM02 a second run prints
     `unchanged`; HM03 no marker, nothing written; HM04 `--check` on a stale line prints the
     `WARN`, `1 stale`, exit 0; HM05 a deleted stream still in the block is stale; HM06 a CRLF map
     stays CRLF.
   - PH18 a stream edit in a marker tree regenerates the block and says so; PH19 sorted with blank
     lines; PH20 a `Waiting:` line adds the suffix, `Waiting: none` does not; PH21 no `Summary:`
     shows `?` and warns; PH22 a fifth state; PH23 an `@`; PH24 121 characters warns, the line is
     still generated; PH25 a map without the marker is never written; PH26 a stream of 6,001 bytes
     warns the trim text, 12,001 the split text, 6,000 nothing; PH27 the loaded warning at 4,800;
     PH28 a marker map of 30 pointer-listed 40-line streams prints no 40 and no total; PH29 a map
     with 41 hand-written lines warns its 40.
   - CAP23 and CAP24 the stream `WARN` texts, exit 0; CAP25 a marker map of 60 lines with 8
     hand-written prints nothing; CL17 the loaded-bytes `WARN`, `0 FAIL`; CL18 a stale line is a
     `WARN`, `0 FAIL`, exit 0; CL19 a marker map whose streams total over 120 lines prints no total.
5. `.claude/agents/pusher.md` check 7: its sentence on the handoff names the generated map; no new
   command (`--claude-check` carries the map's lines). `.claude/rules/docs.md`: the handoff bullet
   points to `size.md`; the Indexes exception (the generated block, or the `@handoff/` lines of a
   map without the marker).
6. The `handoff` skill: `size.md` (new; sibling section 5, the quoted text as it stands);
   `split.md` (Layout, who runs the script, read-before-work, Migrate, the "Claude Code only"
   sentence removed); `SKILL.md` step 4 names `size.md`, the last Rules bullet names the map only.
7. `decant/SKILL.md` step 6 (the templates of sibling section 1) and step 11; `adopt-hatchery`
   verify wording; `update-from-hatchery/SKILL.md` step 9 (`WARN` lines go in the report with the
   Migrate and `size.md` pointers); `brief/SKILL.md`, the paste rule; `commit/SKILL.md` (run the
   script before a commit touching `docs/handoff/` and stage the map; a map conflict is resolved
   by taking either side and running it).
8. Same commit: `0002-hook-specs.md` section 2 (the script, group HM); the `HANDOFF.md` row of
   `docs/README.md`; delete `docs/ideas/2026-10-16-handoff-import-check-residue.md`.
9. Verify: `node .claude/hooks/test-hooks.js` (allow ten minutes); the two check commands print
   no `FAIL` in Hatchery. On a scratch copy of a split tree: Migrate, then `/context` shows the map.

Not built from this plan: any sibling's migration or trim (the coordinator's, per adopter). Saving
per session and per subagent launch: about 1.1k tokens single-file, 4.5k with three streams, 56k with 30.
