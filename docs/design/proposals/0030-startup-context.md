# 0030. Startup context: the handoff map points at its streams, and three always-loaded files shrink

Date: 2026-12-04
Status: promoted to ADR 0030

Companions: `0030-critic-review.md` (nine objections, answered in the last section) and
`0030-build-plan.md` (files, tests and order for a coder). Promoted to
`../../hatchery/decisions/0030-startup-context.md` with its sibling `0030-handoff-map.md`. Revised
in place after the review and two owner decisions of 2026-12-04: the Recommendation, the Migration
and the "no longer sees" sections below are the revised text; the options are as first written,
and the last section says what changed and why.

## Question

What should Claude Code load at session start in Hatchery and in every project that took the
practice? Three things load in full for every session and every subagent launch and are acted on by
few of them: the stream files of a split handoff (the map imports each with an `@` line), the
`.claude/rules/README.md` that explains the rules slot, and the long halves of two agreement files
(the HOLD and STOP behaviour table, the "Why" column of the routing table). The owner decided on
2026-12-04 that the handoff shape is fixed in Hatchery first and the adopters follow by update. In
ten years the rule should still read the same: what loads at start is what every session acts on,
it is capped in the unit that costs (bytes, not lines), and everything else is one named file away.

Why a proposal: Part 1 changes a promised surface in an incompatible way (ADR 0013, the handoff
paths row: the caps and the map's `@handoff/<file>.md` lines as the index), which ADR 0012 makes a
major choice. Part 3 keeps every agreement file name and import line (ADR 0016, item 7) but moves
text out from under the replacement files two adopters hold, so it rides here for the critic's
eye. Part 2 is not a major choice; it rides for one record. The proposal skill's skip ("a reversal
the user explicitly asked for") covers dropping the imports, not the caps, the summary mechanism or
the migration, so the critic pass is required.

## What was measured

Source: the finding of 2026-12-04 in the coordination workspace sibling
(`docs/findings/2026-12-04-claude-code-startup-context.md` there, `claude -p "/context"`), and
byte counts taken the same day in the sibling checkouts beside this one.

- An `@path` line loads its target in full at launch, at every hop; a backticked path loads
  nothing; a file under `.claude/rules/` without `paths:` loads every session.
- One adopter with 30 streams starts at about 91k tokens, 58k of them the handoff chain (141,408
  bytes: about 2.4 bytes per token, the text being shas, paths and figures). Three other split
  adopters pay 3 to 4k. Every subagent launch pays the same again (ADR 0002: imports reach
  subagents).
- The line caps held and the tokens did not. That adopter's largest stream is 40 lines and 43,397
  bytes (18.6k tokens): lines of up to 4,190 characters. Its 120-line total is at 1,184 under a
  departure that made the total a report. Single-file handoffs in five trees run 2,178 to 7,636
  bytes for 36 to 40 lines.
- `.claude/rules/README.md` is 369 tokens; `usage-gating.md` 2,302 bytes (about 850 tokens),
  `model-routing.md` 1,806 bytes (about 690); the agreement directory 11,164 bytes (first written
  as 12,126, which counted the rules README; corrected by the critic).

## Constraints that matter here

- ADR 0013's promise: a file written against an older base loads under a newer one with the same
  meaning; an incompatible change names how each sibling migrates.
- ADR 0015: the split exists for parallel writers on one branch. Anything every session must
  rewrite in the map brings back the conflicts the split removed.
- ADR 0016: base-owned files are edited in Hatchery only; a project's replacement file under
  `.claude/project/` wins for its section.
- The checks are stateless scripts with Node built-ins (ADR 0013); the hook warns, the pusher
  refuses, both print the same `FAIL` lines (`policy.js --claude-check`).
- Not re-researched: the Claude Code docs. The finding's "unconfirmed" items stay unconfirmed and
  nothing below rests on one.

## Part 1. The handoff split shape

### 1A. Keep the `@` lines, cap what loads in bytes

The map stays as ADR 0014 wrote it; the 120-line total becomes a byte total on everything the map
loads. Meets the promise (nothing changes form). At a 6,000-byte total a project fits two or three
small streams, so the adopter with 30 either closes 27 or departs again, as it did from the 120.
Exit cost: none. Moving parts: one constant changes unit.

### 1B. Pointer and a hand-written summary in the map only

Each stream line is a backticked path and a sentence the session writes in the map. Nothing checks
the sentence against the stream; the only mechanical test is a date on the line compared with the
stream's `Updated:` line, which forces a map edit on every day a stream is touched: the map becomes
the file every session rewrites. Exit cost: delete the sentences. Moving parts: a date comparison.

### 1C. Pointer and a checked copy of the stream's own `Summary:` line (recommended; after the review the copy is generated)

The stream file carries one `Summary:` line under its `Updated:` line; the map's line for the
stream is the backticked path and that text, byte for byte. The hook warns and the pusher refuses
when the two differ, printing the line the map should hold. The map changes only when a stream
opens, closes or changes state. Cost: one more line per stream, one function in `policy.js`, about
a dozen harness cases; two sessions that change neighbouring map lines conflict on rebase, resolved
by pasting the lines `--claude-check` prints. Exit cost: delete the `Summary:` lines and the check;
the map lines stay readable prose. Moving parts: the check, nothing that runs at session start.

### 1D. Pointers only; summaries listed on demand

The map holds the paths; `node .claude/hooks/queue-list.js handoff` prints each stream's summary
from the files (ADR 0017's pattern). No copy, so no staleness and no map conflicts. A session
starts knowing the names of the streams and nothing of their state, and pays a tool call to learn
which stream waits on the owner; a session that skips the call works blind, the miss ADR 0015
named for a README index. Exit cost: none. Moving parts: one listing mode on a promised CLI.

### 1E. A SessionStart hook prints the summaries

No map list; a hook prints the stream summaries into context at startup, resume, clear and compact
(the finding, item 5: stdout enters context, 10,000 characters per string). No copy and it loads.
But continuity then depends on a hook running: a failure is a session with no stream list and no
message, the silent miss of ADR 0014; the file a person reads on the forge shows nothing; and the
base has no SessionStart hook today (the idea of 2026-10-13 waits on a trigger that has not
fired). Exit cost: restore the map. Moving parts: a hook on every session start, in every tree.

## Part 2. `.claude/rules/README.md`

### 2A. Give it `paths:` frontmatter naming `.claude/rules/**` (recommended in the draft; not chosen)

It becomes a path-scoped rule about rules: it loads when a rule file is read, written or edited,
which is when its content (how to write one) is wanted, and it obeys the sentence it carries. One
file changes; the ownership map, `decant` and `adopt-hatchery` keep their lines. An adopter that
moved its copy takes the base's file back and deletes its own. Rests on the documented behaviour
that a README there is a rule file like any other; one `/context` run checks it. Exit cost: 2B.
Moving parts: none.

### 2B. Move it to `docs/hatchery/reference/claude-rules.md` (chosen after the review)

Certain: nothing outside `.claude/rules/` loads by itself. Costs a `verified:` header, an index
row, two skill lines and a delete-plus-add in every adopter's update; the slot's explanation then
sits two directories from the slot. Exit cost: move it back. Moving parts: none.

### 2C. Delete it; fold two sentences into `.claude/rules/docs.md`

Smallest tree, but `docs.md` loads on every docs edit, so the text would load more often than now
where docs work is most of the work. Rejected on the measure this proposal uses.

## Part 3. `usage-gating.md` and `model-routing.md`

### 3A. Keep the rule loaded; move the per-meter table to `.claude/skills/handoff/hold.md` (recommended)

Always loaded: what the meters and thresholds are and where they are set, that the gate refuses
launches from HOLD and never blocks Bash, the one sentence that holds for every HOLD (no new
subagents or tasks, in-flight agents finish, handoff, commit from the main session), that what
follows depends on the meter and is in `hold.md`, the `n/a` line. Moved verbatim: the three rows
(session-meter HOLD with its wake-up, weekly HOLD, STOP), with the ADR pointers. The handoff skill
is what every deny already tells the session to run (`holdAdvice` and `denyAdvice` defaults) and
its description names HOLD and STOP as triggers; its step 5 names `hold.md`. For routing: the
intro rule, the cost ratio and a three-column table (task, agent, model); the "Why" column and the
effort note go to a reference entry. No hook changes. Exit cost: paste the rows back. Moving parts:
one skill file, one reference entry.

### 3B. Put the per-meter steps in the gate's deny line

The deny is the moment the rows are read, so the hook could print the row that applies. It makes
the hook carry procedure a project can already replace through `holdAdvice`, lengthens every deny,
and rewrites some forty harness expectations. Deny wording is not promised, so this stays open as
the follow-up if 3A's pointers are missed once (see "What would change").

### 3C. A skill of its own, `usage-hold`

Found by description, but a description is always loaded (about 60 tokens) to say what the
`handoff` description already says. Rejected.

## Recommendation

Revised after the critic review and the owner's decisions of 2026-12-04; ADR 0030 and its sibling
carry the exact text. 1C with the copy generated, 2B, 3A with two more pointers. Each numbered item
is one decision; the build plan names the file and test for each.

1. The map points, it does not import. In the split shape `docs/HANDOFF.md` ends in a marker line
   and a generated block, one line per stream: the backticked path, a colon, the stream's summary.
   The header says to read a stream's file before working on it and again after a compaction. No
   `Updated:` line on the map.
2. Each stream carries `Summary: <state>; <clause>` in its first six lines; the state is `active`,
   `waiting on owner`, `blocked` or `idle`; the clause says what the stream is for or what it
   waits on, not what is in flight. Nobody writes a map line by hand.
3. `.claude/hooks/handoff-map.js` writes the block from the streams: sorted, a blank line between
   lines, `?` for a stream without a valid summary, ` [owner question]` after the summary of a
   stream with a non-empty `Waiting:` line. The post-edit hook runs it after a handoff edit, the
   `commit` skill before a commit touching `docs/handoff/`, anyone by hand.
4. Nothing about the map refuses: a stream whose generated line is not in the map, a missing or
   malformed summary and stray text below the marker each print a `WARN` in `--claude-check`.
5. Size limits guide, they do not block (the owner, 2026-12-04, twice): a limit on the size or
   length of a file, or on what loads, prints a `WARN` naming the file, its size against the
   guideline and what to do; the pusher reports it and pushes. New: a stream trims at 6,000 bytes
   and splits at 12,000; what `docs/HANDOFF.md` loads is 6,000, said from 4,800; a summary is 120
   characters. The guideline text is the `handoff` skill's new `size.md`.
6. The stream count is bounded by the loaded guideline, on purpose: about 30 at full-length lines.
7. The existing size checks become guidelines too: the handoff's 40 and 120, a doc over 300 lines
   without its marker, `CLAUDE.md`'s 40 and 190, the agreement's 150. `--claude-check` is split:
   sizes warn, structure still fails. The map's 40 counts its hand-written lines and the 120 is
   not counted for a map with the marker. One size stays hard, for the owner to confirm: a commit
   adding a file over 5 MB. The ADR sibling's sections 4 and 8 name each check with file and line.
8. A map without the marker reads by its `@handoff/` lines as before; the base writes the marker
   form only; a marker map may keep one `@` line for a small fixed file.
9. `@docs/HANDOFF.md` stays in `CLAUDE.md` in both shapes. Subagents get the map, not the streams;
   a brief names the stream file when the task needs it.
10. `.claude/rules/README.md` moves to `docs/hatchery/reference/claude-rules.md`.
11. `usage-gating.md` keeps the rule; the three rows move word for word to
    `.claude/skills/handoff/hold.md`; the default `holdAdvice` and the handoff skill's step 1 name
    that file, as the loaded rule does.
12. `model-routing.md` keeps the intro, the cost ratio and task, agent, model; the "Why" column
    goes to `docs/hatchery/reference/model-routing.md`.
13. The state words, the suffix, the marker line and the script's interface are a promised surface
    (ADR 0013) once the first adopter migrates; the owner confirms the wording first.

ADR 0030 supersedes in part 0002, 0013, 0014, 0015, 0016, 0022 and 0023: 0016 and 0023 for the
caps they called hard, nothing else in them.

## Migration (ADR 0013 asks how each sibling migrates)

Nothing is edited in a sibling from Hatchery, and nothing below is forced by a refusal: after the
update no size stops a push in any tree. What can still make one refuse in an adopter is its own:
a departed `pusher.md`, a project script or test that counts lines; no `policy.json` key does. The steps are the ADR
sibling's section 6: a split tree adds a `Summary:` line per stream, replaces its `@handoff/` lines
by the marker line and runs the script, in one commit; a file over 6,000 bytes is trimmed or split
by `size.md`, as part of the adopter's update by the owner's direction; the tree that moved the
rules README deletes its copy; a tree that replaces `usage-gating.md` (three measured, not two) is
sent to the new text by the update report and keeps its own behaviour meanwhile.

## What a session no longer sees at start, and why that is safe

- Stream text. It sees one generated line per stream, with the state, what the stream is for or
  waits on, and whether an owner question is open. The rule to read the file first, and again
  after a compaction, is on the map itself.
- The per-meter HOLD and STOP steps. Each is acted on only after a deny, which arrives as the
  result of the refused launch in the turn that must act. Three pointers name `hold.md`: the
  loaded rule, the default deny text, and step 1 of the skill the deny tells the session to run.
  If all are missed the session stops where it should have waited: it loses a wait, never spends.
- Why each agent has its model; how to write a rule file. Each is read when someone changes one.

## What would change this recommendation

Revised with the recommendation.

- The generated map found wrong in practice (drift warnings that persist, or a hook rewrite that
  costs sessions more than it saves): 1D, pointers only with the summaries listed on demand.
- The first real HOLD where a session stops instead of waiting although three pointers name
  `hold.md`: 3B, the deny printing the row itself.
- Streams over the split point in a migrated adopter after three months of warnings: guidelines
  alone do not hold a state file; the question goes back to the owner with the figures.
- Claude Code gaining a lazy or summarising import: the generated block goes, the map imports again.

## Claims to verify

1. `@path` loads in full at launch at every hop; a path in a code span loads nothing (the finding,
   item 2; `imports.js` header; ADR 0014 Context).
2. The 40-line stream of 43,397 bytes and the 141,408-byte chain: `wc -l`, `wc -c` in the sibling
   with 30 streams; 58k and 18.6k tokens are the finding's `/context` figures.
3. A rule file with `paths:` loads only when a matching file is read, written or edited, and a
   README under `.claude/rules/` is a rule file (the finding, items 2 and 3; one `/context` run).
4. The session learns of HOLD only from the gate's deny: `statusline.js` output is not model
   context; `usage-gate.js` builds the deny from `holdAdvice` and `denyAdvice` (`policy.js`
   defaults name the handoff skill).
5. Subagents receive `CLAUDE.md`'s resolved imports (ADR 0002; ADR 0014 Context, claim 7 of its
   review).
6. `post-edit.js` can run a whole-tree check on one edit: it already prints `claudeCheck` lines.
7. Two rebased edits to adjacent lines of one file conflict; edits separated by an unchanged line
   do not (a `git rebase` experiment on a scratch map).
8. Both adopters that replace `usage-gating.md` state their own HOLD behaviour there, as prose
   (their `.claude/project/usage-gating.md`, read 2026-12-04), so the precedence line is needed.
9. After compaction the `CLAUDE.md` chain is re-injected and tool-read content is not
   (`docs/hatchery/reference/agreement-loading.md`; the compaction event itself was never observed).
10. No harness case reads the text of an agreement file or of the rules README (`grep` in
    `test-hooks.js`), so Parts A and C change no existing expectation.

The critic's findings on each claim are in section 1 of its review: all hold except that claim 3
is unverified for a README and for a worktree (hence 2B), claim 8 is three trees, and claim 9
stays unobserved.

## Critic's objections and responses

Review: `0030-critic-review.md`, nine objections (one blocking, three serious, five minor). Three
owner decisions of 2026-12-04 arrived with and after it: the HOLD and STOP step tables may leave
the always-loaded rule; "We never want a hard bind to refuse a push. What we want is guidelines
that tell us when to split up files."; and, on the caps that already existed, "Yes, make the
existing caps guidelines too. The goal is never to block pushes. It's always to guide future work
to improve the workflow in the repo."

1. Blocking: hard byte caps with no lift stop the push lane; ADR 0023's argument is not answered.
   Response: the objection is right, and the owner's decision goes further than either remedy the
   critic offered. No size this proposal introduces refuses a push or fails a check: the per-file
   figure, the loaded budget, an `@` map over the budget and the 120-character summary all print a
   `WARN` that names the file, its size against the guideline and what to do. No exemption list is
   needed, and a stream another person writes with another tool warns like any other. ADR 0023's
   argument is accepted as it stands: a file that does not load costs only its reader, so its
   size is a guideline; the figure is kept because a state file nobody is told to trim becomes a
   log. The guideline itself is new text for the `handoff` skill (`size.md`: aim, trim point,
   split point, what moves where, how to split). By the owner's third decision the existing size
   checks follow: each prints a `WARN` and stops nothing. Resolution: accepted, with a change
   larger than the one asked for.
2. Serious: the hand-copied summary as a whole-tree hard FAIL. Response: the map's stream lines
   are generated by `.claude/hooks/handoff-map.js` from each stream's `Summary:` line and
   separated by blank lines; the post-edit hook runs it after a handoff edit, the `commit` skill
   before a commit touching `docs/handoff/`, and an editor without hooks runs the command the
   marker line names. The clause is redefined as what the stream is for or waits on. A stale
   line, a missing summary and a malformed one each warn at push and none fails: a first revision
   failed a stale line for the streams the push touched, and that was withdrawn on the owner's
   third decision, since a stale line misleads no session past the next hooked edit and refusing
   it costs a commit and a second pusher launch. Resolution: accepted, the generated variant,
   without the hard check.
3. Serious: owner questions in active streams vanish from startup. Response: the generator
   appends ` [owner question]` to the line of every stream with a non-empty `Waiting:` line, so it
   cannot be forgotten and needs no separate check; the map's Waiting line names both marks.
   Resolution: accepted, with a change (generated instead of checked).
4. Serious: the session-meter wait is out of reach. Response: the default `usage.holdAdvice` ends
   with a pointer to `.claude/skills/handoff/hold.md` (two harness literals change; the example
   policies take the sentence too), and the handoff skill names `hold.md` in its first step, so
   the row saying "report first" is read before the rewrite. Resolution: accepted.
5. Minor: re-reading after compaction lives in a file that is not loaded. Response: the map's
   shape line says it. Resolution: accepted.
6. Minor: the budget silently caps the stream count. Response: stated in the ADR as intended:
   about 30 streams at full-length lines, about 50 at usual length; past that the warning says to
   close streams. With blank lines in the block the map's 40 lines would have been passed at about
   16 streams, so the 40 counts the hand-written lines only. Resolution: accepted.
7. Minor: "it migrates when it grows" lands mid-work. Response: nothing lands as a refusal any
   more; the loaded warning fires from 80 percent at the edit of a handoff file and names the
   Migrate section. Resolution: accepted.
8. Minor: Part A verified by analogy, not in a worktree. Response: 2B instead of 2A. The file
   moves to `docs/hatchery/reference/claude-rules.md`, which loads nowhere by itself, so the
   result does not depend on `paths:` in any launch mode; the adopter that already moved its copy
   deletes it. Whether `docs.md`'s own `paths:` holds in a worktree is a Deferred item of the ADR.
   `ownership.json` needs no edit: both paths sit under base-owned entries. Resolution: accepted.
9. Minor: the state words and line grammar become a promised surface. Response: the ADR's
   rewritten ADR 0013 row says so, from the first adopter's migration, and the wording goes to
   the owner before the build. Resolution: accepted.

Also corrected from the review: the agreement directory is 11,164 bytes; three trees replace
`usage-gating.md`. Where the result differs from the coordinator's lean: a stale map line warns
and does not fail, even for a stream the push touched; no harness case counts the agreement's
bytes; and one size is kept hard for the owner to confirm, the 5 MB added-file limit, because a
pushed blob cannot be taken back and a warning read after the push guides nothing.
