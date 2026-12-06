# A change to the base

The steps of one change to the Hatchery base, made from its workshop once the gate of `SKILL.md`
holds. The base's clone is `hatchery/`; the workshop's own `.claude/` and `docs/hatchery/` are its
installed copy and are never edited for a base change (`SKILL.md`, "The two copies").

1. Intake: an ordinary idea in the workshop's `docs/ideas/` (its README, "Before adding"), anchored
   to the base files it names by `hatchery/<path>`. A sibling's request arrives the same way
   (`land.md`, "Filing a sibling's idea").
2. Triage, in the workshop (`triage` skill, with the lines of `SKILL.md` that a workshop replaces).
3. A major choice (the `major-decisions` agreement section): a proposal and its critic review in
   the workshop's `docs/design/proposals/` (`proposal` skill). The proposal stays there.
4. The record, on the side ADR 0031 item 8 names: a decision a shipped file cites, or that changes
   what a project receives or must do, is the base's, written in
   `hatchery/docs/hatchery/decisions/` with the number `SKILL.md` gives for `adr` step 1 and indexed
   in that directory's README; a decision about how this base is developed is the workshop's own,
   in its `docs/design/decisions/`. A base record names no sibling, account or machine, and its
   `Record:` or `Evidence:` line names a file kept in the base's workshop without its path.
5. The build under `hatchery/`, from a brief that names every file by its `hatchery/<path>` and has
   the agent open the first with the Read tool (which loads the base's own `CLAUDE.md` and rules).
   One writer at a time: one brief that edits `hatchery/` is out at any moment, and its files are
   committed before the next goes out.
6. The test command: `cd hatchery && node .claude/hooks/test-hooks.js`, with the base's other
   checks where the change touches them (`node .claude/hooks/ownership.js --check`, the two lines of
   pusher check 7, `node .claude/hooks/queue-list.js <dir> --check` for the three queues), each run
   after `cd hatchery &&`.
7. The commit, by the committing agent of the base's policy, with `git -C hatchery commit`. The
   message names no workshop and no sibling outside a landing or filing line (`land.md`). The
   workshop's own files of the change (the idea's deletion, a proposal, a workshop record) are
   committed in the workshop.
8. One review of the base's unpushed commit and of the workshop's (`one-review` agreement section):
   one reviewer, both ranges, the base's handoff back at its fixed text.
9. The push. While the two Deferred changes of ADR 0031 (rule 20 scanning a nested repository by
   its own privacy section, and the pusher following a nested repository's own rules) are unbuilt,
   the base is pushed only from a session started in `hatchery/`, by that session's own pusher; for
   a change to a hook, the status line or `settings.json`, that session first exercises the changed
   file once through its seam (`node .claude/hooks/test-hooks.js --input <file> <hook>`) and once
   live, and reports both. No main session pushes the base. Once both are built, the push is a fresh
   pusher's single call `git -C hatchery push origin <checked-sha>:refs/heads/main` from the
   workshop session.
10. Then `update-from-hatchery` in the workshop, which brings the change into its installed copy
    and bumps its base line; `node .claude/skills/workshop/check.js` passes after it.
