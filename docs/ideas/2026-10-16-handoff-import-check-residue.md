---
date: 2026-10-16
kind: chore
related: [docs/design/decisions/0014-handoff-layout.md]
---
# Handoff import check: two residues of ADR 0014's own text

ADR 0014 item 4 specifies the hook and pusher checks that resolve `@` imports. Two things in that
text, now settled differently in the code, are left for the architect to write into the ADR.

- Every `@` target is joined onto the importing file's directory. The documented `@~/...` and
  absolute forms therefore warn in the hook and fail in pusher line 3 although Claude Code accepts
  them. Nothing here uses either form today.
- The hook treats any run of three or more backticks as a fence token, so a four-backtick block
  holding an inner three-backtick line closes early. Pusher line 3 skips no fences at all. Hook and
  pusher disagree on fenced `@` lines.

A third residue, ADR 0014 item 6's verbatim pusher lines (denied by `git-guard`, split on spaces),
was settled by ADR 0030: pusher check 7 no longer carries a handoff line of its own, and
`--claude-check` covers the handoff files.

## Open

- Does the ADR keep the join-everything rule and say so, or resolve `~` and absolute targets?
- One fence rule for hook and pusher: which, and does the pusher gain one?

Plan: `architect`, an amendment of ADR 0014 (`adr` skill, "Amend without superseding"). The code has settled both: `.claude/hooks/imports.js` serves both the post-edit hook and pusher check 7 (`policy.js --claude-check`), treats `~/`, absolute and climbing targets as outside the root (an info line, not a warning), and has one fence rule (three or more backticks or tildes, any indent). The amendment rewrites item 4 of `docs/hatchery/decisions/0014-handoff-layout.md` to say what the code does, from the `imports.js` header, and deletes this file. Verify: `node .claude/hooks/test-hooks.js`; the ADR stays under 300 lines. Out of scope: any code change.
