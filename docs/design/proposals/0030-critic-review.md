# 0030, critic review: startup context

Date: 2026-12-04
Reviewer: the critic (Opus, by the brief: a process proposal), read-only. Read in order: `CLAUDE.md`
of the coordination workspace, the proposal and its build plan, `docs/design/README.md`, ADRs 0013,
0014 (layout), 0015, 0022, 0023, the `handoff` skill (`SKILL.md`, `split.md`), the `commit` skill,
`post-edit.js`, `policy.js` (`capCheck`, `claudeCheck`, the usage defaults), `usage-gate.js` (the
deny), `git/pre-push`, `ownership.json`, the finding of 2026-12-04 in the coordination workspace
sibling, and the handoffs of the sibling checkouts. Not re-argued, as briefed: whether `@` imports
load at start; per-adopter content.

Verdict in one line: the direction is right and Part 1's pointer map is the correct fix for a 58k
token start; but the byte caps arrive hard with no lift on a day three adopters are known to fail
them, the summary copy is a hard FAIL that writers outside the hook will break for everyone, and
owner questions in active streams stop being visible at start. Each has a cheap change.

## 1. Claims verified

| # | Finding | Source | Status |
|---|---|---|---|
| 1 | This review session itself started with the three streams of the coordination workspace in context through its map's `@handoff/` lines: imports load in full at start. | own context | holds |
| 2 | `regenesis/docs/handoff/live.md` is 43,397 bytes; the 30 streams total 141,408 bytes (`wc -c`). Tokens are the finding's. | `wc -c` | holds |
| 3 | `docs.md` (with `paths:`) is absent from the finding's measured Memory files while `README.md` (without) is listed: `paths:` works for a project rule in a main checkout on the version measured. Not tested: `README.md` itself with `paths:`, and a launch from a git worktree, where `paths:` is reported ignored (anthropics/claude-code #23569, v2.1.32, closed as a duplicate of #16299, not fixed). | finding; github.com/anthropics/claude-code/issues/23569 | holds for the main checkout; worktree unverified |
| 4 | The deny is built from `holdAdvice`/`denyAdvice` (`usage-gate.js` 178, 207); the defaults name the handoff skill and not the per-meter rows (`policy.js` 75-76). | source | holds |
| 5 | Not re-verified (ADR 0014 claim 7 stands). | - | accepted |
| 6 | `post-edit.js` prints `claudeLines(root)` on edits of `CLAUDE.md` and the agreement files; a whole-tree check on a handoff edit is the same pattern. It runs only on the Write and Edit tools. | source | holds, with that limit |
| 7 | `git merge-file` on a scratch map: changes to adjacent lines conflict (exit 1); changes separated by one unchanged line merge clean (exit 0). | experiment | holds |
| 8 | `.claude/project/usage-gating.md` exists in `regenesis`, `regenesis-realm-proposal` and `dystopo`; `dystopo` also replaces `model-routing.md` and its `holdAdvice` is custom. | `ls` in the siblings | holds (three trees, not two) |
| 9 | Not observed, as the proposal says. | - | unverified |
| 10 | `test-hooks.js` has no match for `usage-gating`, `model-routing` or `rules/README`. | `grep` | holds |
| - | Hatchery's agreement directory is 11,164 bytes today, not 12,126; A2's 10,500 still has room after Part C. | `wc -c` | figure differs, no effect |

## 2. Refusals, and who lifts each

- Byte cap per handoff file (item 4) and loaded budget (item 5): pusher check 7 FAIL over the whole
  tracked tree. No lift in the base; the FAIL line names none; "a departure" means editing
  base-owned `policy.js` and `pusher.md`, which a running session in a project may not do (ADR
  0016). By contrast the `CLAUDE.md` caps, which do load every session, carry
  `lift: edit.capExempt naming CLAUDE.md` in their FAIL line (`policy.js` 466, 473). Objection 1.
- Summary drift and the other `handoffCheck` FAILs (item 3): pusher check 7, whole tree. Lifted
  only by fixing the text; anyone can, but the FAIL fires for every Claude session on the branch,
  whoever caused it. Objection 2.
- Nothing in the proposal adds a refusal at commit time: `git-guard.js` and `pre-push` check no
  caps, so a wrap-up commit at HOLD or STOP is never blocked. The HOLD deadlock the brief asked
  about does not exist (residual risk, section 6).

## 3. The strongest case against 1C, and the better alternative

1C keeps one sentence in two files and makes their equality a push-blocking FAIL. Equality is not
truth: the stream's `Summary:` can go stale exactly as a hand-written map sentence can (1B); the
check only guarantees the stale sentence is the same in both places. What 1C really buys over 1B is
proximity (the summary sits three lines above Now, in the file the writer is editing) plus forced
propagation. The propagation is the costly half: the proposal says the map "changes only when a
stream opens, closes or changes state", but item 2 defines `<clause>` as "what is in flight", which
changes on most work commits (52 commits touched `regenesis` streams since 2026-11-20, 4 the map).
Writers will either edit two files every time (and conflict on the map: claim 7) or keep clauses
vague to avoid it, and the summary loses the value it was added for.

The better alternative is 1C with the copy generated: the `Summary:` line stays the single source;
`policy.js --handoff-map` rewrites the map's stream lines from the files; `post-edit.js` runs it on
a stream edit the way it already runs a formatter that rewrites a file; a rebase conflict on the map
is resolved by rerunning it; drift at push is a FAIL whose fix is one command. Map lines separated by
a blank line (claim 7) stop neighbouring updates conflicting at all. Exit cost is the same as 1C's.

## 4. Pre-mortem

It is 2036 and the project regrets 0030. Not for dropping the imports, which held, but because the
map became the file nobody trusted: a second contributor's tool (Codex, which writes 21 of the 25
stream commits in the 30-stream adopter since 2026-11-28 and runs no Claude hook) updated streams
without the map, every Claude push on the branch failed on a summary it had not touched, sessions
learned to paste whatever `--claude-check` printed without reading it, and the clauses decayed to
"active; see file". Separately, the first update day stopped every push in the largest adopter for
days while a 43 KB stream another person owns was trimmed. Lines that should have caught it: item 3
("each naming the exact line to write", a FAIL for others' drift) and the Migration bullet "the push
waits for the trim" with "There is no lift in the base".

## 5. Objections

1. Blocking. Item 4 and Migration: hard byte caps with no lift stop the push lane on update day.
   Evidence: pusher check 7 runs over every tracked file, not the outgoing diff, so one over-cap file
   refuses every Claude session's push on that branch. Known failures on 2026-12-04: `regenesis`
   `live.md` 43,397, `tournament-attacks.md` 12,140 (written by another person), `waiting.md` 7,522,
   `contracts.md` 7,406; `dystopo`'s single-file `docs/HANDOFF.md` 7,636. Trimming 37 KB of deployed
   state is judgement work in shared files, not the mechanical step the Migration section promises.
   The proposal also departs from ADR 0023's own reasoning (a file that does not load at start costs
   only the reader who chose it) without answering it, and gives the no-longer-loaded streams a
   harder regime than `CLAUDE.md`, whose caps carry a lift in the FAIL line. Resolve: ship the byte
   cap as a post-edit warning plus a non-failing `WARN` at push for the first update (or until a
   date named in the ADR), then hard; or keep it hard but liftable per path by `edit.capExempt`,
   with `lift:` in the FAIL line as for `CLAUDE.md`. Keep the loaded budget hard: its migration is
   mechanical and lands in the update commit.
2. Serious. Items 2 and 3: the summary copy as a whole-tree hard FAIL. Evidence: section 3; the
   post-edit hook fires only on Claude's Write and Edit, so Bash edits and other contributors' tools
   drift the map silently and the next unrelated push fails; adjacent map lines conflict on rebase
   (claim 7, verified). Resolve: generate the map lines (section 3) and separate them by blank lines;
   or limit the drift FAIL to streams changed in the outgoing range, leaving other drift a warning;
   and define `<clause>` as what the stream waits on or is for, not what is in flight, so the map
   changes at the rate the proposal claims.
3. Serious. Item 1 and 2, the `Waiting on user:` line: owner questions in active streams vanish from
   startup. Evidence: `split.md` gives every stream an optional `Waiting:` line and the map's Waiting
   line points at "each stream's Waiting line"; the new map surfaces only streams whose single state
   word is `waiting on owner`. The coordination workspace's `migration` and `nightly-suite` streams
   are active and each carries owner questions; under 1C neither question is visible to a session
   at start. Resolve: `handoffCheck` requires a stream with a `Waiting:` line to show it in its
   summary (a fifth word, or a fixed suffix such as `; owner asked`), or the map's Waiting line is
   generated as the list of streams that have one.
4. Serious. Item 11 and "What a session no longer sees": the session-meter wait (ADR 0022, the
   owner's decision) moves one hop further than the deny. Evidence: the default `holdAdvice` ends
   "then report" and names no file; the handoff skill names `hold.md` at step 5, after the rewrite,
   while the row it points to says report first with the pool advice; ADR 0022 records the wait as
   untested. A miss costs no money but silently replaces the owner's rule (wait and resume) with a
   stop, and nothing would show it was missed. 3B is rejected as forty harness rewrites; a pointer is
   not the full row: the default `holdAdvice` gaining "; what follows per meter: .claude/skills/handoff/hold.md"
   changes `HOLD_MSG` and two or three literal expectations. Resolve: add that pointer to the default
   in the same change, and put `hold.md` at the handoff skill's first step, not its fifth.
5. Minor. Item 8 and the shape line: re-reading after compaction lives in `split.md`, which is not
   loaded. Resolve: the map's shape line says "read a stream's file before working on it, and again
   after a compaction"; the cost is about 25 bytes.
6. Minor. Item 5: the 6,000-byte budget silently caps the stream count. A 30-stream map at the
   summary cap is about 4,660 bytes of stream lines (computed from `regenesis`'s file names) plus the
   header, so about 35 streams fit. Resolve: state it in the ADR as intended, or not.
7. Minor. Item 6: tolerating `@` listing is worth keeping (a small fixed file such as deployed state
   is a legitimate always-loaded need, and ADR 0013 asks for it), but "it migrates when it grows"
   means the budget FAIL lands in the middle of unrelated work and the migration then needs a
   `Summary:` per stream under push pressure. Resolve: the FAIL text names `split.md` Migrate (it
   does) and the warning fires at 80 percent of the budget on a map or stream edit.
8. Minor. Item 10: verified by analogy only (section 1, claim 3) and not in a worktree, where agents
   here often launch. Resolve: Part A's verify adds one `/context` run from a git worktree; if the
   README loads there, docs.md does too, so the issue is the base's whichever option is chosen. 2B is
   already applied and working in one adopter; 2A asks it to undo that. Either is acceptable.
9. Minor. "Moving parts" and "Exit cost" for 1C omit the hidden coupling: the four state words and the
   map line grammar become a parsed, promised surface (ADR 0013), so changing a word later is itself
   an incompatible change needing a proposal. Resolve: say so in the ADR's surfaces row.

## 6. Questions for the owner (not decided here)

- The four state words (`active`, `waiting on owner`, `blocked`, `idle`) and the map line are text
  the owner reads on the forge and in every session; their wording is the owner's (agreement,
  major-decisions).
- In the 30-stream adopter the cap forces trims in a stream another person writes with another tool;
  whether the cap applies to that person's files, or that stream departs, is the owner's to settle
  with that person.
- Nothing here changes a threshold that spends money; the change lowers usage per session and per
  launch.

Residual risks if the above are resolved: compaction behaviour stays unobserved (claim 9);
subagents now depend on the brief naming the stream; `paths:` behaviour is version-dependent and
reported buggy upstream.

## 7. Recommendation and confidence

Adopt 1C's pointer map, 2A and 3A, with four changes: the byte cap warns on the first update (or is
liftable per path, the FAIL naming the lift), the map's stream lines are generated from the
`Summary:` lines and separated by blank lines, owner questions in active streams stay visible at
start, and the default `holdAdvice` names `hold.md`. With those, the proposal is right: the import
chain is the one large startup cost, a pointer plus a checked one-line summary is the least loss of
the continuity ADRs 0014 and 0015 bought, and the agreement trims are safe. Confidence: high that
objection 1 fails on day one as written (the files are over the cap today); medium that the
generated map beats hand-copying in practice, since it adds a hook that writes a file the agent did
not edit and the Edit tool then asks for a fresh read.
