# 0039 contract: the tests, the files, the judge, the texts, the build

Companion to [ADR 0039](0039-refusals-have-three-outcomes.md). The section numbers match the ADR's
pointers. File and function names are those of `git-guard.js`, `shell-parse.js` and `privacy-scan.js`
as of the base at 389844a. Line numbers are not given; the coder reads the functions.
[length: the exact tests, formats, texts and cases ten build passes implement from; split by topic it would scatter one contract]

Amended 2026-12-11, after the review of P4's build: test 2(b) is rewritten fail-closed, with its
required cases in section 9 and its lines in section 8 (P4 and P9). The first wording rested on "a
push sends local refs", which is false: a push sends any ref it names. Every line the new wording
accepts, the first one accepted too. Section 12's count for (b) was taken under the first wording
and is an upper bound, since the log does not hold the lines' text. The coordinator decided; a
tightening takes no critic and no owner's word.

## 1. Which class gets which outcome, by level

The outcomes:
- **Refuse:** no agent lifts it. The fix path, or a route, is the agent's way on. Only the owner's
  own action lifts it.
- **Route:** refused, and the advice names the agent or the safe path, in one step.
- **Fact:** accepted when the hook's test in section 2 holds. Otherwise the route the test names.
- **Judge:** section 4.
- **Owner:** the coordinator asks; agents apply the answer.

| Class | strict | balanced (default) | broad |
|---|---|---|---|
| Floor: rules 1, 2, 12 and 13, and 14 and 15 outside 2(f) | Refuse | Refuse | Refuse |
| Rule 19, ADR 0035's tests | Refuse | Refuse | Refuse |
| A malformed policy (no level can be read) | Refuse | Refuse | Refuse |
| `secret` hit | Refuse (fix) | Refuse (fix) | Refuse (fix) |
| Never-list hit | Refuse (fix) | Refuse (fix) | Refuse (fix) |
| `session`, `transcript` outside the trailer | Refuse (fix) | Refuse (fix) | Refuse (fix) |
| `word` hit (this machine's user or host name) | Refuse (fix) | Owner | Judge (fingerprint) |
| `email` hit | Owner (the judge drafts) | Judge (tracked literal) | Judge (tracked literal) |
| `host`, `home` hits | Owner (the judge drafts) | Judge (fingerprint) | Judge (fingerprint) |
| Author, committer or tagger not listed | Owner | Fact 2(g), else Owner | Fact 2(g), else Judge (the CLI writes a paired line) |
| `allow` tripwire | Owner | Owner (`--allow-owner`) | Judge |
| The judge unsure, or a second refusal on a judged hit | Owner | Owner | Fix (the owner is never asked) |
| Commit verbs (rule 4) | Route (runner) | Fact 2(a): any agent | Fact 2(a): any agent |
| Integration verbs (rule 4) | Route (runner) | Route (runner) | Fact 2(a): any agent |
| Push by a non-pusher (3); remote URL by a subagent (21); stash drop (11); scan error | Route | Route | Route |
| Shared line (20) | Route (ADR 0035's list) | Fact 2(b), 2(c), else Route | Fact 2(b), 2(c), else Route |
| Discarding commands (5 to 9, 16, 17) | Refuse per verb (today's rules) | Fact 2(d), else Route (commit or stash first) | as balanced |
| `config` read with an opaque argument (19) | Refuse | Fact 2(e) | Fact 2(e) |
| Test config file (14, 15) | Refuse | Fact 2(f) | Fact 2(f) |
| Interactive rebase (10) | Refuse | Refuse | Refuse |

Strict is today's guard plus the judge as a drafter: no fact test runs, and every allowance is the
owner's. Broad differs from balanced in four cells: `word`, the unlisted identity, the tripwire,
and an unsure judge. It also differs in integration roles. The floor's rows are the same at every
level (the owner, 2026-12-11).

## 2. Accepted by a fact

Each test runs only when the rule would otherwise refuse. A test that cannot run refuses: no
directory, git failing, or a file unreadable. A pass writes a log line (section 7).

- **(a) Commits by any agent.** Setup writes the role keys for the level (section 10). At balanced
  that is `"git": { "commit": { "subagents": "any", ... }, "integrate": { "subagents": ["runner"],
  "protectedBranches": null } }`. Rule 4's code already reads `"any"`. Its advice for an integration
  names `git.integrate`. Nothing else changes in rule 4.
- **(b) `fetch` as read-only company.** In rule 20's read-only test (`notReadOnly`), a `fetch`
  beside a push is read-only when the three parts below all hold.

  The invariant: every ref the push sends is one that no fetch on the line can write, so the push
  sends the commits the scan read. A fetch writes the destinations of its refspecs, tags and
  `FETCH_HEAD`, and a push sends any ref it names. Parts 1 and 2 keep the fetch out of
  `refs/heads/*`; part 3 keeps the push inside it and away from tags.

  When it is asked: at balanced and broad only, and only when the company would otherwise refuse
  and reading `fetch` this way changes the answer. The level is the pushed repository's
  (`pushedPolicy`, found as the scan's section is; section 10). A level that cannot be read keeps
  the refusal. So does any part that fails or cannot run: no directory, git failing, a file or a
  directory unreadable. The line is then refused exactly as without the test.

  1. **The fetch's own words** (`fetchWrites`, `FETCH_WRITES`).
     - Every argument is visible on the line. An opaque fetch refuses, as for the rest of the list.
     - No argument after the subcommand holds `:`. So `a:b`, `+a:b`, a URL and `--filter=tree:0`
       keep the refusal.
     - No option is, abbreviates or extends one of `--update-head-ok`, `--refmap`, `--upload-pack`,
       `--recurse-submodules`, `--set-upstream` and `--stdin`.
       - `--set-upstream` writes `branch.<current>.remote` and `.merge`, which change where a push
         with no refspec sends.
       - `--stdin` reads refspecs the line does not show.
       - An option that extends a listed one (`--recurse-submodules-default`) refuses: git has no
         such option that is known to be harmless.
     - No single-dash word holds `u`: `-u` alone, bundled or glued (`-pu`, `-up`). This also
       refuses `-ouser` and `-o=u`, server options that write nothing, while `-o user` passes. The
       over-refusal is accepted: telling the two apart means reading every short option git has.
     - It meets the list's existing option, variable, redirection and pipe tests.
  2. **The fetch's repository.** What a fetch with no refspec writes is set by its repository. So
     that is read for each fetch part 1 accepts, in the fetch's resolved directory with its own
     `-C` and `--git-dir` (as `gitContext` builds a context for a push). Every remote is read,
     whichever one the fetch names, so `--all`, `--multiple`, a remote group and the default remote
     need no reading of their own.
     - `git rev-parse --git-common-dir` succeeds. Outside a repository the config read below exits
       as it does for "no key", so this comes first.
     - That directory's `remotes/` and `branches/` each hold no entry. Absent or empty passes;
       unreadable refuses. These are git's older remote files, which `git config` does not show:
       `git fetch <name>` with a file `branches/<name>` writes `refs/heads/<name>`.
     - `git config --null --get-regexp '^remote\..*\.fetch$'` is read. Exit 1 with no output means
       no key and passes; any other failure refuses. Each entry ends in NUL and holds the key, a
       newline and the value. A value passes when:
       - it starts with `^` (a negative refspec writes nothing); or
       - less one leading `+`, the text after its first `:` starts with `refs/remotes/` or
         `refs/tags/`.

       Every other value refuses: a destination under `refs/heads/`, `refs/*`, an unqualified one
       (git reads `main:side` as `refs/heads/side`), an empty one, or no `:` at all.
  3. **The push.** Read in the push's directory, with the context the scan uses (`pushedPolicy`).
     Each config read is `git config --get`, which gives the value git uses (the last one set);
     exit 1 with no output is unset, and any other failure refuses.
     - It has none of `--tags`, `--follow-tags`, `--all`, `--branches` and `--mirror`, in any
       abbreviation (the code's `SENDS_MORE`).
     - `git config --type=bool --get push.followTags` is unset or prints `false`.
     - Its refspecs are the words after the repository. With none, it passes only when all of these
       hold, and its one source is then `HEAD`:
       - the remote `pushRemote` picks has no `remote.<remote>.push` value (a URL or a path has
         none);
       - `git config --type=bool --get remote.<remote>.mirror` is unset or prints `false`;
       - `push.default` is unset, or is `simple`, `current` or `upstream` in any case. `matching`,
         `nothing` and every other value refuse.
     - For each refspec, the source is the text before its first `:`, or the whole word, less one
       leading `+`.
       - These refuse: the form `tag <name>`; the refspec `:` (git reads it as matching); a source
         that holds `*`; a source that starts with `-`.
       - An empty source with a destination (`:old`, a deletion) sends nothing and is skipped.
       - For any other source, `git rev-parse --verify --symbolic-full-name <source>` must exit 0
         and print exactly one line, and that line must be `HEAD` or start with `refs/heads/`.

     Why each of these:
     - A mirror remote and a glob outside `refs/heads/` are expanded when the scan runs, and a
       fetch can create refs they match afterwards (`refs/*:refs/*` in a clone that has no
       remote-tracking ref yet).
     - `--all`, `--branches`, a `refs/heads/*` glob and `matching` would hold under parts 1 and 2.
       They refuse so that the test has one rule: every source is named on the line, or is the
       current branch.
     - `--verify`: without it `rev-parse` prints a work-tree path as written, so a directory
       `refs/heads/x` would read as a branch.

     Observed with git 2.56:
     - `main`, `heads/main`, `@` and `HEAD` on a branch print `refs/heads/main`; a detached `HEAD`
       prints `HEAD`.
     - `origin/main`, `main@{upstream}`, and a local branch that is a symbolic ref to a
       remote-tracking ref, print `refs/remotes/...`. A tag prints `refs/tags/...`, and
       `FETCH_HEAD` prints itself.
     - A commit id, `main~1`, `main@{0}`, and a name that is both a tag and a branch, print
       nothing. An unknown name or a path exits 128.
     - The same git still reads a `branches/<name>` and a `remotes/<name>` file (part 2), with a
       notice that they are deprecated.

  What follows the test:
  - When the fetch is accepted and another command on the line still refuses, the advice names
    that command (`git add .`), not the fetch.
  - When a part fails, the advice and the log line are the ones the line gets without the test.
    Saying which part failed is P9's (section 8).
  - A push the test let through, and the scan then passed, writes one pass line (section 7),
    however many readings the push has.

  Trusted, not read: a program the repository's config already names for a remote (an `ext::` URL,
  `remote.<name>.uploadpack`). The rest of the read-only list trusts the repository's config the
  same way (`ls-remote` by a remote's name), and config set on the line refuses. A fetch may still
  write tags, or move them with `--force`; part 3 is why no push here sends one.

  Deferred: the over-refusals above (a short word holding `u`; a repository with an older remote
  file; a push of a set, or to a mirror). Revived when the deny log of a repository at balanced or
  broad holds 5 or more shared-line refusals with `sub` `fetch` in 30 days.
- **(c) Hook-active company.** Rule 20 passes company whose subcommands are all among `add`,
  `commit`, `commit-tree` and `tag`, each meeting the read-only list's option tests, when all of
  these hold:
  - the push's repository has `git config core.hooksPath`;
  - that path, resolved against its top level, holds a regular file `pre-push`;
  - the file's text contains both `privacy-scan.js` and `--pre-push`.

  A `send-pack` push never passes by (c). Known gap: a `pre-commit` hook run by such company could
  delete the hook file. This is accepted as an accident path.
- **(d) Discarding commands over work at stake.** The test runs in the invocation's resolved
  directory:

  | Command | Refused only when |
  |---|---|
  | `reset --hard`, `reset --merge` (rule 5); whole-tree `checkout` (7), `restore` (8); forced `checkout`, `switch` (16) | `git status --porcelain --untracked-files=no` prints a line |
  | `clean` (6) | the same `clean` with `-n` in place of each `-f` or `--force` (`-x`, `-X`, `-d` and the pathspec kept) prints a line |
  | `worktree remove --force` (17) | the named worktree is locked (`git worktree list --porcelain` shows `locked`), or `git -C <worktree> status --porcelain` prints a line |
  | `branch -D` (9) | `git for-each-ref --contains <tip> --format=%(refname)` names no ref but the branch itself |

  An opaque path, worktree or branch keeps rule 19's refusal. Moving a branch on a clean tree
  (`reset --hard <other>`) passes; reflog expiry is floor (rule 12).
- **(e) Config reads.** Rule 19's opaque-argument test does not refuse a `config` invocation that
  has a read form among its visible words and no write form:
  - read forms: `--get`, `--get-all`, `--get-regexp`, `--get-urlmatch`, `--list`, `-l`, and the
    subcommands `get` and `list`;
  - write forms: `--add`, `--unset`, `--unset-all`, `--replace-all`, `--rename-section`,
    `--remove-section`, `-e`, `--edit`, and the subcommands `set`, `unset`, `rename-section`,
    `remove-section`, `edit`.
- **(f) Test config files.** For `GIT_CONFIG`, `GIT_CONFIG_GLOBAL` or `GIT_CONFIG_SYSTEM` set on the
  line with a literal value, the file is resolved against the invocation's directory and read.
  - It passes rule 14 when it does not exist, or when it holds no `hooksPath` key in a `[core]`
    section, no `[include]` or `[includeIf ...]` section, and no `[alias]` section.
  - Rule 15 refuses the line when that file holds an `[alias]` section.
  - An expansion in the value, an unreadable file, or a file over 64 KB refuses, as today.
  - `GIT_CONFIG_PARAMETERS` and `GIT_CONFIG_KEY_n` are refused as today.
- **(g) Paired identities.** Section 3.

## 3. The identities file

The file is `~/.claude/privacy-identities.txt`, the owner's alone. It is edited from the main
session after asking, as the user allow file is, and an absent file means no lines. At broad,
`--allow` also appends a judged line (5.2). Format: one entry per line, `#` starts a comment, blank
lines are ignored:

```
<remote prefix> <Name> <email>
github.com/<account>/ <Name> <address>
```

The prefix is the first field. The email is the last field and must hold one `@`. The name is
everything between them, trimmed. A line with fewer than three fields, or with a `*` anywhere in the
prefix, is malformed: the scan prints a notice naming the line number (never the line) and ignores
that line.

The push's remote URL comes from `git remote get-url --push <remote>`, or from pre-push's second
argument. It is normalised as follows:
- drop the scheme;
- drop credentials (`user@`, `user:pass@`);
- turn `git@host:path` into `host/path`;
- lower-case the host;
- use `/` for `\`;
- drop a trailing `.git` and a trailing `/`.

A line matches when the normalised URL equals the prefix less its trailing `/`, or starts with the
prefix followed by `/`. An author, committer or tagger field passes when some matching line has the
same name and the same email; the email is compared case-insensitively. Otherwise the field is
judged as before (ADR 0036 item 6). The second account stays a hit on remotes no line pairs it with.
Text and message modes have no fields to pass.

## 4. The judge

1. **Launch.** On a refused push, or a text or message refusal, whose remaining hits include
   `email`, `host` or `home`, the coordinator launches a fresh `reviewer` with the brief template in
   `.claude/skills/commit/judge.md`. Any refused agent reports the refusal unchanged and launches
   nothing. The template takes three values: the repository's path, the checked sha (or the file and
   its mode), and today's date. The coordinator adds nothing.
2. **Input.** The judge runs `node .claude/hooks/privacy-scan.js --json --context 3 <sha>` (or
   `--text`/`--message <file> --json --context 3`) in that repository. It reads nothing else about
   the change. A hit already named in a verdict file (5.3) is left out by the scan's `--json`
   `judged` field, and the judge does not judge it.
3. **Verdict per hit.** One of:
   - `allow`, with reason `placeholder`, `vendor-or-package`, `generated-fixture`, `public-name`, or
     `other` plus a one-line note;
   - `fix`, with the replacement shape: `~`, `<repo>`, a role, or delete;
   - `owner`, with a one-line note. Used for anything the judge is unsure of.

   The level shapes the set:
   - **strict:** every verdict is a draft for the owner, and an `allow` is applied only under
     `ownerRuling`.
   - **balanced:** as listed.
   - **broad:** there is no `owner` verdict. Unsure is `fix`. The judge also takes `word` hits and
     unlisted identities: `allow` writes a fingerprint, or a paired identity line, through the CLI.
4. **The verdict file.** `~/.claude/git-guard-verdicts/<repoId7>-<sha7|text>-<YYYYMMDD>-<n>.json`,
   never tracked:
   ```
   { "t": "<iso>", "repoId": "<root commit sha40>", "range": "<a>..<b>" | null, "file": "<path>" | null,
     "judge": { "agent": "reviewer", "model": "<model>" },
     "hits": [ { "class", "path", "line", "match", "matchHash", "verdict", "reason", "note",
                 "ownerRuling": null | { "t", "answer": "lift" | "fix" | "keep", "words": "<owner's words>" } } ],
     "applied": null | { "t", "literals": ["..."], "fingerprints": ["..."], "identities": ["..."] } }
   ```
   - `repoId` is the oldest root commit of HEAD.
   - `<n>` in the name is the lowest number that leaves the name unused.
   - `matchHash` is the first 16 hex digits of the SHA-256 of the match, UTF-8.
   - `path` is relative to the top level, or `<message>`. For an `identity` hit it is the field
     (`author`, `committer` or `tagger`), with `line` null and `match` as `<Name> <<email>>`.
   - `ownerRuling` sits on the hit, because the owner answers per number (section 6). The
     coordinator writes it from the owner's reply, by section 6's mapping; "all" writes the same
     ruling on every hit the message listed. Nothing else edits the file after the judge, except
     `--allow`, which sets `applied` (5.2).
5. **Report.** The judge reports per hit: class, path:line, verdict, reason. It never quotes the
   match.

## 5. The scan's CLI

1. **`--context <n>`** (with `--json`) adds `context` to each hit: up to `n` added lines before and
   after it in the same file of the same commit, or the message line holding it.
2. **`--allow <verdict-file> [--dry-run]`.** For each `allow` hit, and each hit whose own
   `ownerRuling.answer` is `"lift"`, the CLI writes one entry:
   - `email`: the whole address, appended to `privacy.allow` in the repository's
     `.claude/hooks/policy.json`. The file is parsed, the entry added if absent, written with
     two-space indent, then re-loaded through `policy.js`; a failed re-load restores the file and
     exits 1.
   - `host` and `home`: the line `<repoId> <class> <path> <matchHash>` appended to
     `~/.claude/privacy-fingerprints.txt` if absent. The scan lifts a hit whose four values equal a
     line, in every mode.
   - `word`, at broad only: a fingerprint line as for `host` and `home`, with `word` as its class.
   - `identity` (an author, committer or tagger not listed), at broad only: one line of section 3's
     format, `<prefix> <Name> <email>`, appended to `~/.claude/privacy-identities.txt` if absent.
     - The name and the email are the hit's `match`, split at its last ` <`.
     - The prefix is the push URL of this repository's remote, normalised as in section 3, with a
       trailing `/`. The line pairs the identity with this repository alone, never with an account.
     - The remote is the one a push from this clone goes to, as the scan's push mode picks it
       (`pushRemote`), or the one `--remote <name>` names. A remote with several push URLs gets one
       line for each.
     - With no named remote to resolve, the entry is refused.

   It refuses an entry, printing `refused <class> <path>:<line>: <reason>` and never the match, when:
   - the class is not `email`, `host` or `home`, nor, at broad, `word` or `identity`;
   - below broad, the match contains this machine's user or host name; at any level, it contains a
     never-list line;
   - at strict, the hit has no `ownerRuling.answer: "lift"`;
   - the verdict file's `repoId` is not this repository's;
   - an earlier verdict file (`t` earlier) names the same `repoId`, class, path and `matchHash` with
     `fix` or `owner` and no `ownerRuling.answer: "lift"`.

   On success it sets `applied`: `literals` for `privacy.allow` entries, `fingerprints` and
   `identities` for the lines written. `--dry-run` prints what it would write and changes nothing;
   it is the debug interface.

   Exit codes: 0 all written; 1 any refused (the rest written); 2 bad arguments or unreadable files.
3. **The `judged` field.** `--json` marks a hit `judged: "<verdict file name>"` when a verdict file
   names it, so a hit is never judged twice.
4. **`--allow-owner <literal> --words "<owner's words>"`.** For the main session's own edit after
   asking. It writes a verdict file named by 4.4's pattern, with `text` in the sha slot since no
   commit is judged. Its `judge`, `range` and `file` are null, and it holds one hit:
   - `class`: `allow`;
   - `path`: the policy file's, `.claude/hooks/policy.json`; `line`: null;
   - `match`: the literal, and its `matchHash`;
   - `verdict`: `owner`; `reason` and `note`: null;
   - `ownerRuling`: `answer: "lift"` with the words.

   It then applies the literal as in 2, with no class test, and sets `applied.literals` to it, which
   is what the tripwire (5) reads.
5. **Tripwire class `allow`.** In push mode, for each outgoing commit that changes
   `.claude/hooks/policy.json`, the entries of `privacy.allow` at the commit, less those at its
   first parent, are each a hit `allow` unless some applied verdict file with this `repoId` lists the
   entry in `applied.literals`. An `allow` hit is never lifted by `privacy.allow` or a fingerprint.
   Its route is `--allow-owner` after asking the owner.

## 6. Texts (deny wording is not promised)

- **Floor advice, at strict and balanced:** `<what>. No agent lifts this; ask the owner, who runs
  it from a terminal, or <the fix path>.`
- **Floor advice, at broad:** `<what>. No agent lifts this; <the fix path>.` It names only the fix
  path and never says to ask, because the broad question promises "you are never asked" (the
  owner, 2026-12-11). The owner can still run the command from a terminal. A malformed policy has
  no level, so its advice is the first form.
- **Route advice:** today's, naming the role.
- **Rule 20 hits, pre-push and pusher check 5:** `Report this refusal unchanged. If the text is
  yours and plainly personal, fix it and fold it into the unpushed commit; otherwise the coordinator
  has it judged (commit skill, judge.md). Never edit privacy.allow yourself.`
- **The escalation message, one per held push or judged text.** The owner approved this wording on
  2026-12-11. The coordinator fills it from the verdict file's hits that are left to the owner: an
  `owner` verdict, a judged hit refused a second time, and at strict every draft. Nothing else the
  owner is asked about (ADR item 6, second path) goes in it:

```
Push paused: <k> item(s) in <repo> may be personal.
  1. <path>:<line> — <what it looks like, e.g. "an email address">. Judge: "<note>".
  2. ...
Reply per number, or "all":
  ok   — not personal, push it
  fix  — replace it, then push
  stop — don't push
```

What goes with the message:
- **The first line.** It opens `Push paused:` only when a push is held. When the judge was launched
  on a text or message refusal with no push (4.1), it opens `Paused:`, and the rest of the line is
  unchanged.
- **Filling it.** `<repo>` is the repository's folder name. The coordinator writes each hit's kind
  in the plain words of the table below, never the class name and never the matched text.
- **The reply.** It maps to the hit's `ownerRuling.answer` (4.4), whose values stay as they are:
  `ok` is `lift`, `fix` is `fix`, `stop` is `keep`. The owner's reply goes into `words` as written.
- **What follows.** On `lift` a `runner` applies the file with `--allow`. On `fix` the writer
  replaces the text (the shapes of 4.3) and folds it into the unpushed commit. On `keep` the hit
  stays as it is. When the replies are mixed, every lift and fix is applied first, and the push is
  retried only when no item is `keep` (a `stop` reply); with one `keep` the push stays refused. A
  lift that `--allow` refuses (5.2) is reported to the owner and counts as `keep`.
- **Left out on purpose.** The message gives no branch, remote, commit range, judge's model or
  verdict file path. The range, the model and the matched text stay in the verdict file, and the
  coordinator knows the branch and the remote from the push it launched. When the owner asks, the
  coordinator gives the range, the model, the branch or the remote; for the matched text it gives
  the verdict file's path and never repeats the match.

The plain words for each kind of item, fixed by the owner (2026-12-11):

| Kind | The owner reads |
|---|---|
| `email` | an email address |
| `host` | a computer name |
| `home` | a folder path with your user name |
| `word` (this machine's user or host name) | your user or computer name |
| Author, committer or tagger not listed (`identity`) | an unlisted author name or email |

The message itself lists only `email`, `host` and `home` hits, the classes the judge takes where
the owner is asked. The last two rows serve when the main session asks about a `word` hit or an
unlisted identity by ADR item 6's second path.

## 7. The log

- Every guard line gains `outcome`: `refused` or `passed`.
- A pass line is written for tests 2(b) to 2(f) and carries:
  - `rule`;
  - `test`: `fetch-readonly`, `hook-active`, `clean-tree`, `reachable`, `config-read` or
    `config-file`;
  - `sub`, `caller`, `dialect` and `hash`;
  - `session` (`session_id`) and `toolUseId` (`tool_use_id`) from the payload, when present.
- `--allow` and `--allow-owner` append `{ "t", "hook": "judge", "applied": <n>, "refused": <n>,
  "classes": {...} }`.
- `--denials` counts by outcome, rule and test.
- `node .claude/hooks/git-guard.js --explain '<command>' [--agent <type>] [--cwd <dir>] [--dialect
  bash|powershell]` prints the decision as JSON: `allow`, or the deny reason with the rule and test.
  It runs only the read-only git that the tests above need, and writes no log line.

## 8. The build, one pass at a time

Each pass: the `tester` writes the pass's cases into the harness (`GO` for the guard, `PJ` for the
scan), the `coder` builds it, the `reviewer` reads it, the `runner` commits. The pass's rows of the
hook specs or the scan's spec are rewritten in the same commit. One writer at a time.

Every pass from P3 on reads the level (P2), and its cases cover all three levels.

1. **P1, the log.** `outcome`, pass lines, `session` and `toolUseId`, `--denials` counts,
   `--explain`.
2. **P2, the level.** These parts of section 10:
   - the key, in `policy.js` (`DEFAULTS`, `SCHEMA`, the `loadSection` carve-out);
   - `policy.schema.json`;
   - ADR 0006's key table, as an amendment row;
   - the setup step in `decant`, `adopt-hatchery` and `update-from-hatchery`;
   - the question's text, as approved.
3. **P3, commits by any agent.** Covers:
   - the role keys setup writes (2a, section 10);
   - rule 4's integration advice;
   - the agreement's `git.md` sentence on who commits;
   - the `commit` skill, and the `coder`, `tester` and `runner` agent texts on who commits;
   - hook specs row 4.
4. **P4, `fetch` read-only (2b).** Hook specs row 20, and section 9's required cases for 2(b).
   The row's sentence on the test:
   - states the three parts of 2(b), with every option, key and file each one reads;
   - states that every argument of the fetch must be visible on the line (an opaque fetch refuses
     as `arguments`). The row says this of the read-only list and must say it of the fetch too;
   - says one pass line per push, as section 2(b) does.
5. **P5, discarding commands (2d) and config reads (2e).** Rows 5 to 9, 16, 17 and 19.
6. **P6, test config files (2f).** Rows 14 and 15.
7. **P7, the identities file (3).** The scan's reader and notices; rule 20's fields-only advice
   names the file; the scan's spec, identity section.
8. **P8, the scan's CLI (5).** `--context`, the fingerprints reader, `--allow`, `--dry-run`,
   `--allow-owner`, the `judged` field, and the `allow` tripwire. The scan's spec, sections 2 to 4.
9. **P9, the judge's texts.**
   - `.claude/skills/commit/judge.md`: the template, the verdict set by level, the file shape, and
     the escalation message of section 6, verbatim, with its reply mapping.
   - The refusal texts of section 6.
   - The shared-line advice when test 2(b) was asked and a part failed: it says which part, and
     what to drop or change. Until then that line reads "`fetch` is not a read-only command", which
     at balanced is wrong on its face (the P4 review).
   - The agreement's `git.md` line on `privacy.allow`: a judged lift goes through `--allow`, which
     at broad also writes a paired line in the identities file and a `word` fingerprint; the other
     lists stay the owner's at every level.
   - `.claude/rules/docs.md`, Personal data, last item.
   - The `brief` skill's line on privacy lists.
   - The `carry-back` skill, step 6.
   - Pusher check 5.
10. **P10, hook-active company (2c) and the fitness line `HP1`.** `HP1` is a key in `fitness.json`
    read by `test-hooks.js`. It reports, never sets, a clone whose policy names `git.hooksPath` and
    whose `core.hooksPath` differs.

## 9. Cases the harness holds (examples; each pass writes its full list)

- Still refused:
  - GR14 and GW01 (`G=git; $G push -f`);
  - `G=git; $G push --no-verify`;
  - `git fetch origin main:main; git push`;
  - `git config $K $V`;
  - `GIT_CONFIG_GLOBAL=$T/c git status`;
  - `reset --hard` on a tree with a tracked change;
  - `clean -fdx` where the dry run lists an ignored file;
  - `branch -D x` whose tip only `x` contains;
  - `worktree remove --force` on a locked worktree.
- Now allowed:
  - `git fetch origin && git push origin main`;
  - `git config --get branch.$b.remote`;
  - `reset --hard` on a clean tree;
  - `branch -D x` whose tip `origin/x` contains;
  - `GIT_CONFIG_GLOBAL=./t.cfg git status` with an empty `t.cfg`;
  - `git add f && git commit -m x && git push` in a fixture clone whose hook path holds the scan's
    `pre-push`.
- Moved, refused before: the allowed cases above, and the commits of a non-runner subagent under
  the base's policy.
- The scan:
  - an identity paired with the remote's prefix passes; the same identity on another remote is a
    hit; a `*` line is ignored with a notice;
  - `--allow` writes an `email` literal and a `home` fingerprint, refuses a `word` hit, refuses a
    match holding the machine's user name, and refuses an allow over an earlier `owner` verdict;
  - of two `owner` hits in one file, one ruled `lift` and one `keep`, `--allow` writes only the
    first;
  - an added `privacy.allow` entry with no applied verdict is an `allow` hit.
- Levels:
  - with no key, every case gets its balanced verdict, except rule 4's: those follow the role keys,
    never the level, and unset role keys take `policy.js`'s defaults (the coordinator, 2026-12-11, P3);
  - at strict, every "now allowed" case above is refused as before;
  - at broad, `--allow` writes a `word` fingerprint and a paired identity line;
  - an unknown level value is a malformed policy.
- Test 2(b), required, not examples (the amendment of 2026-12-11). The fixture is a clone with the
  remotes `origin` (the push's target) and `other`, each fetched once; the local branches `main`
  (checked out) and `side`; a tag `v1`; and outgoing commits the scan passes. A case that changes
  config or adds a file says so.
  - "Refused" is refused at every level, as a shared line and never as a scan error.
  - "Allowed" is allowed at balanced and broad with one `fetch-readonly` pass line, and refused at
    strict.
  - Refused, the fetch's own words (part 1):
    - `git fetch --stdin other <<< main:side && git push origin side`;
    - `echo main:side | git fetch --stdin other && git push origin side`;
    - `git fetch --std origin < specs.txt && git push origin main`;
    - in PowerShell, `'main:main' | git fetch --stdin origin; git push origin main`;
    - `git fetch --set-upstream origin main && git push`;
    - `git fetch --recurse-submodules-default=yes origin && git push origin main`;
    - `git fetch -ouser origin && git push origin main`, and the same with `-o=u`;
    - `git fetch $R && git push origin main`.
  - Refused, the fetch's repository (part 2). Unless a line is given, the line is
    `git fetch other && git push origin main`:
    - `+refs/heads/*:refs/heads/o-*` added to `remote.other.fetch`, and a local branch `o-main`:
      `git fetch other && git push origin o-main`, and also `git fetch origin && git push origin
      main` (every remote's values count);
    - `remote.other.fetch` set to `+refs/*:refs/*`;
    - `refs/heads/main:side` added to `remote.other.fetch`; and, apart from that, `refs/heads/main`
      (no `:`) added to it;
    - a file `branches/legacy` in the git directory that names the other remote's repository:
      `git fetch legacy && git push origin main`;
    - any file in `remotes/` in the git directory: `git fetch origin && git push origin main`;
    - `git -C <a directory that is no repository> fetch && git push origin main`;
    - run from the fixture, with `<bad>` a second clone whose `remote.other.fetch` holds
      `+refs/heads/*:refs/heads/o-*`: `git -C <bad> fetch other && git -C <bad> push origin main`
      (the fetch's own repository is the one read).
  - Refused, the push (part 3):
    - `git fetch other && git push origin other/main:main`;
    - `git fetch other && git push origin refs/remotes/other/main:refs/heads/main`;
    - `git fetch other main && git push origin FETCH_HEAD:refs/heads/x`;
    - `git fetch --tags other && git push --tags origin`;
    - `git fetch other && git push --follow-tags origin main`, and the same with `--follow`;
    - `git fetch origin && git push origin tag v1`, and with `refs/tags/v1` and with `v1` as the
      refspec;
    - `git fetch origin && git push --all origin`, and the same with `--branches`;
    - `git fetch origin && git push origin 'refs/heads/*:refs/heads/*'`, and with `'refs/*:refs/*'`;
    - `git fetch origin && git push origin :`;
    - `git fetch origin && git push origin <a commit id>:refs/heads/x`, and with `main~1` as the
      source;
    - `git fetch origin && git push origin nosuch`, where no ref has that name;
    - `git fetch origin && git push origin 'main@{upstream}:main'`;
    - `git fetch origin && git push origin -- -x:main`;
    - a local branch `alias` made a symbolic ref to `refs/remotes/other/main`:
      `git fetch other && git push origin alias:main`;
    - a tag and a branch both named `both`: `git fetch origin && git push origin both`;
    - `git fetch origin && git push`, with `push.default` set to `matching`; to `nothing`; and set
      twice, `simple` then `matching` (git uses the last);
    - `git fetch origin && git push`, with `remote.origin.push` set to
      `refs/heads/main:refs/heads/main`; and with `remote.origin.mirror` set to `true`;
    - `git fetch origin && git push origin main`, with `push.followTags` set to `true`.
  - Refused, the level. The line is `git fetch origin && git push origin main`, pushed from a
    nested repository with its own policy file (as PV48's fixtures):
    - the pushed repository strict under a balanced guard;
    - the pushed repository's level unreadable (`git.refusals` an unknown value; `policy.json`
      unparseable; `policy.json` a directory): refused as a shared line, not passed.
  - Allowed:
    - `git fetch origin && git push origin main`;
    - the same line, with the pushed repository balanced under a strict guard;
    - `git fetch origin && git push`, with `push.default` unset, and set to `simple`, `current` and
      `upstream`; and with `remote.origin.mirror` set to `false`;
    - `git fetch origin && git push origin HEAD`, and with `HEAD:refs/heads/x`, `main:main` and
      `refs/heads/main:refs/heads/main` as the refspec;
    - `git fetch origin main && git push origin side` (a local branch that is not checked out);
    - `HEAD` detached: `git fetch origin && git push origin HEAD:refs/heads/x`;
    - `git fetch --all --prune --tags && git push origin main`;
    - `git fetch -o user origin && git push origin main`;
    - `git fetch origin && git push origin main`, with `remote.origin.fetch` set to
      `+refs/heads/main:refs/remotes/origin/main`; with `+refs/tags/*:refs/tags/*`,
      `+refs/pull/*/head:refs/remotes/origin/pr/*` and `^refs/heads/tmp/*` added to it; with every
      `remote.*.fetch` value unset (the config read finds no key); and with empty `branches/` and
      `remotes/` directories in the git directory.
  - The advice and the log:
    - `git fetch origin && git add . && git push origin main` at balanced: the refusal names
      `git add .`, and its log line has `sub` `add`;
    - `bash -c 'git fetch origin && git push origin main'`: allowed with one pass line, not two.

## 10. The level: key, setup, question

**The key.** `git.refusals`, of type `"broad" | "balanced" | "strict"`, default `"balanced"`.
- It goes in `policy.js` `DEFAULTS` and `SCHEMA` and in `policy.schema.json`, plus a row in ADR
  0006's key table.
- `loadSection` reads this one key beside the privacy section when rule 20 scans another
  repository. An unknown value there is an error naming the file, as for its privacy section.
- An older guard rejects the key as unknown and denies every git command. So the key is written
  only after the hooks that know it are in place: by `decant` and `adopt-hatchery` after the copy,
  and by `update-from-hatchery` after the patch applies.

**Setup.** The main session asks the owner once, with `AskUserQuestion` (a closed choice), and
writes the answer:
- `decant`: a step after the policy is written.
- `adopt-hatchery`: the same.
- `update-from-hatchery`: one step after the patch, only when the project's policy has no
  `git.refusals`.

No answer leaves the key unset, which reads as balanced. Setup also writes the role keys for the
level. A project that already set role keys is shown them and keeps them unless the owner says
otherwise.

| Level | `git.commit.subagents` | `git.integrate.subagents` | `git.push.subagents` |
|---|---|---|---|
| strict | `["runner"]` | `null` (takes commit's) | `["pusher"]` |
| balanced | `"any"` | `["runner"]` | `["pusher"]` |
| broad | `"any"` | `"any"` | `["pusher"]` |

**The question.** It is what a person sees at setup; the owner approved this text on 2026-12-11.
The `AskUserQuestion` header is `Safety` (the owner, 2026-12-11).

```
Question: How should git-guard weigh convenience against safety in this project?
  You can change it later: git.refusals in .claude/hooks/policy.json.
- Balanced (Recommended): Agents settle most refusals themselves; an independent agent
  judges privacy hits and records what is safe. You are asked when it is unsure, and about
  your own machine and account names.
- Broad: Agents settle every refusal themselves and you are never asked; when the judge
  is unsure, the text is fixed instead. Force pushes, history rewrites, skipped hooks and
  secrets stay refused.
- Strict: Agents may fix a refusal but never allow one: every privacy allowance is yours,
  and only the runner commits.
```

The Broad option's last sentence names the floor's main items; the whole floor, which holds at
every level, is in section 1.

## 11. Migration (ADR 0013)

| Tree | Arrives by update | The project edits | When | Check |
|---|---|---|---|---|
| Hatchery | n/a | nothing; no key reads balanced, and the base's own role keys follow the balanced row | with P3 | `node .claude/hooks/policy.js`; the harness passes |
| A tree with no `git.refusals` | hooks, skills, agreement, records | the update's setup step asks; the answer and its role keys are written after the patch | its next update | `node .claude/hooks/policy.js` prints the level |
| A tree whose policy lists commit roles | the same | shown at the setup step; kept unless the owner says otherwise | its next update | the same |
| A tree with unpushed commits that add `privacy.allow` lines | the scan | records them through `--allow-owner` after asking the owner, before pushing | before its next push | `privacy-scan.js --json HEAD` has no `allow` hit |
| A tree whose `git-guard.js`, `privacy-scan.js` or `policy.js` is a departure | a three-way patch | resolves it; the key's carve-out kept | its next update | its harness groups pass |
| A machine | two owner files the scan reads (absent is empty) | the owner writes identity lines when wanted | any time | the scan's `--json` |
| A worktree on an older base, after its main checkout set the key | nothing | nothing: its own `policy.json` has no key until it updates | n/a | n/a |
| A tree that never updates | nothing | nothing | n/a | n/a |

## 12. Evidence

Deny log, current guard only, 2026-12-07T23:07Z to 12-10T05:52Z: 86 lines. Set aside: 24 lines of
the scan's CLI, and 12 guard lines in two probe bursts (seven within a minute at 12-08T17:00, five
within 7 s at 12-09T18:40). That leaves 50 live refusals:

| Rule | n | What |
|---|---|---|
| 4 | 14 | 12 commits, 1 merge, 1 pull |
| 20, shared line | 11 | company `fetch` 5, `add` 2, `commit`, `commit-tree`, `rebase`, `pull` 1 each |
| 19 | 7 | argument 4, command word alone 2, value 1 |
| 5, 7, 9, 11, 17 | 6 | `branch -D` 2 (pushed branches), the others 1 each |
| 14 | 3 | `GIT_CONFIG_GLOBAL` in tests |
| 20, hits | 3 | the owner's own identity, repositories with no list |
| 20, error | 2 | a fork remote the scan could not query |
| 21 | 2 | scratch clones |
| 3 | 1 | scratch |
| 13 | 1 | `--no-verify` on an amend: the one real catch |

By the tests of section 2, (a), (b), (d), (f) and (g) cover 12, 5, about 4, about 2 and 3 of these.
The scan lines of 12-08T21:31 and 21:41 were the owner's own terminal pushes (the owner, 2026-12-09).
A first count over every transcript (498 refusals, 290 of them rule 19) mixed in guards older than
ADR 0035 and is not evidence for this record.

Verified by the critic: the scan lifts a `home` hit by its user segment and checks `privacy.allow`
before any class; `transport.c` feeds `pre-push` unforced refs with `REJECT_FETCH_FIRST`,
`REJECT_NEEDS_FORCE` and `REJECT_ALREADY_EXISTS`; `test-hooks.js` sends its guard runs to a scratch
log. Checked here: `core.hooksPath` unset in four of six downstream clones; ADR 0021 items 2 and 3
unbuilt (no `localHistory` under `.claude/hooks/`).
