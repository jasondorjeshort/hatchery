# 0035, sibling: the guard's tests, refusals, deny log and cases

[length: the tests and the exact cases one build pass needs, read start to finish]

Companion to [ADR 0035](0035-guard-refuses-what-runs-git.md). Sections 1 to 5 are what a coder
builds from; section 6 is the case list a tester writes into the harness before the hook changes;
section 7 is what a project does at its update. Code is cited as `.claude/hooks/git-guard.js`
stood at commit `00ac373`; where a number has moved, the function or constant name is the
reference. Figures are from the record's evidence: one month of recorded denials, 193 of them
rule 19 on an expansion in command position, each replayed through the hook and through a
patched copy of it. The tests below allow 187 of the 193.

## 1. Rule 19: an expansion in command position

Replaces `opaqueCommand` (825), called from `decide` (923). The gate is unchanged: the branch runs
only when the line names git (`mentionsGit`, 908). Everything below can only refuse; nothing here
lifts a deny that another rule gives.

### 1.1 Marks the reader adds (`shell-parse.js`, `lex`, PowerShell only)

The flat reader ends a command at `;`, `|`, `&`, a parenthesis, and in PowerShell a brace. It
gains four marks on a command:

- `call`: the command follows a call operator. An `&` is one when it is not one of a pair: in a
  run of `&` characters of odd length, the last (so `&`, and the third of `&&&`, on any PowerShell
  version). A `.` is one where a command can start (no word yet in the command, or the last word
  is `=`) when white space, `$`, a quote or `(` follows it: `. $g`, `.$g`, `. ($g)`, `$x = . $g`.
  Not `.\x.ps1`, not the `.` of `git add .`.
- `mid`: the command starts after a parenthesis, opening or closing, inside a statement that
  already has a word. A statement ends at `;`, a newline, `|`, `&`, `{` or `}`.
- `head`: the first word of the command's statement.
- `group`: right after a call operator, a parenthesised group is that call's command word. When
  the group holds one variable, one quoted literal or one bare word, the parentheses are read as
  if absent: `& ('git') reset --hard` is `git reset --hard` to every rule, `& ($g)` is `& $g`.
  Any other group is read as one opaque word (its inner text is also read as commands, as `$(...)`
  is today), the mark keeps its text, and the words after the closing parenthesis, a glued
  `.Member` included, are the command's arguments.

### 1.2 Which word is the command word

1. Skip leading `NAME=value` words and `PREFIX_WORDS` (103), as `invocations` does (256). In Bash,
   step over `function NAME`. In PowerShell, a leading `.` word is a call operator.
2. A wrapper is stepped over with its options: a word of `WRAPPERS` (100), `coproc` or `stdbuf`,
   then each word that starts with `-`, is `/x` (one letter), is a number or a duration (`10`,
   `2.5`, `30s`), or is `NAME=value`; likewise the options after a skipped prefix word (`nice -n
   5`, `env -i`). A wrapper's option may take the next word as its value, so a literal word right
   after a word that starts with `-` and holds no `=` is read both ways: as the command (a
   literal, nothing to judge), and as that option's value, the stepping going on (`sudo -u x $G`).
   A word reached only through that second reading is marked so (1.4).
3. The first word reached that is an expansion is the command word. A literal word reached first
   ends the matter: not judged.
4. After a runner (`isRunner`, 128: `eval`, `bash -c`, `cmd /c`, `Start-Process`) the same
   stepping finds the runner's command word. It takes test (b) only, since the runner's quoted
   text is already read as commands (`commandsOf`, 772).

### 1.3 Not judged, and judged in part

Not judged: a literal command word; a PowerShell assignment (`$x = ...`, `$x=...`); the path
exemption exactly as it stands today (a path whose last segment is a literal file name other than
git, or is git with nothing after it that reads as git), so `$g.x`, `$g[0]` and `$g.Trim()` are
command words; and a PowerShell expansion with neither `call` nor `mid`, which starts a statement.
PowerShell prints such an expansion or calls its method and runs no command named by it (`$out`,
`$r.Length`, `$list.Add($x)`; `$g push` is a parse error).

Judged in part: a PowerShell expansion with `mid` and no `call` (`cmd /c ($g) reset --hard`,
`Start-Process -FilePath ($g)`, `iex ($g + " reset --hard")`, `Start-Process -Wait:($true) $g`).
It is an argument of whatever its statement runs and takes test (b) only. Exception: when `head`
is `if`, `elseif`, `while`, `until`, `for`, `foreach` or `switch`, the group is a condition or a
loop header and is not judged (`foreach ($t in "git", "node") { Get-Command $t }` passes).

### 1.4 The tests, in order

(a) Hidden text. The command is text git itself hands to `sh` (`hidden`, 794: the command of
`rebase -x`). Refused.

(b) The value test. The command word's first variable is set on this line from written-out text
that names git. Refused.

- Set, by assignment: Bash `N=value`, `N+=value`, `for N in list` (with `export`, `declare`,
  `local` before it or not); PowerShell `$N = value`, `$N += value`, with a scope (`$env:N`,
  `$global:N`, `$script:N`), a multiple assignment (`$N, $M = values`; each name is taken to hold
  any of the values), `foreach ($N in list)`.
- Set, by copy: the value names another variable that this test would refuse (`D=$C`, `D="$C"`,
  `$h = $g`, `C="$C reset"`), followed through at most eight names, each name once.
- Written-out text: in Bash, the value or list with `$(...)` and backtick substitutions taken
  out; in PowerShell, the quoted strings of the value.
- Names git: holds `git` or `git.exe` as a word of its own, alone or as a path's last segment
  (`isGit`, 108, over the text split at white space, commas, quotes, brackets, `=`, `@` and `$`).
- A command's output is not text (`M=$(git rev-parse HEAD)`, `$h = & git log -1`), except a
  lookup of git: `which`, `command -v`, `type -P`, `where`, `Get-Command` or `gcm` followed by
  git.
- A `group` command word is refused when its text holds such a lookup, quotes text that names
  git, or names a variable this test would refuse (`& (gcm git) status`, `& ($g + ".exe")`).

Not read by (b): a variable that something other than an assignment writes (`read`, `printf -v`,
`mapfile`, a command substitution), an assignment inside an expansion (`${N:=text}`), the
positional parameters. Those fall to (c), (d) or the third form of 1.6.

(c) Alone. The line's own command (not text re-read from data) is the expansion and nothing else
(`$X`, `"$X"`, `& $x`). Refused: nothing on the line says what it runs. Because the reader ends a
command at a method call's parenthesis, this also refuses `& $x.Trim() reset --hard`. Not asked of
a `group` word, whose text the line shows, nor of a word reached only by a wrapper option's
second reading.

(d) The as-if reading. `invocations` (248) reads the command with `git` in place of the command
word, so with the same option tables and `globalReadings` (217). Every reading is put to every
rule in `RULES` (529) except 19 and 20, with the caller's context and the line's exported
variables. Refused when a rule refuses a reading, or a reading's subcommand is in `DESTRUCTIVE`
(93). A reading whose subcommand cannot be seen refuses nothing. A rule added later, in the base
or in a project's own guard, is covered when it is in `RULES`.

A runner's command word takes (b) only; a `mid` word takes (b) only; a word reached by a wrapper
option's second reading takes (b) and (d).

Rule 20's count (section 3): a command word that is an expansion, refused or not, counts as git
that can change what a push sends. Included: a runner's command word (`eval $X`), and a `mid`
word whose `head` is a runner or a wrapper. Not counted: a word the path exemption passes (`bash
"$ROOT/tools/check.sh"`), a word reached only by the second reading, a `mid` word after any
other head, an expansion that starts a PowerShell statement.

### 1.5 The refusal

Prefix unchanged (`unexpanded argument`). Sentence: `The command word is an expansion on a line
that names git, and <why>. If it runs git, write git by name with its arguments spelled out; if
it runs another program, name the program, or give a path that ends in its file name; or ask the
user.` `<why>` is one of: `the line sets it from text that names git`; `its parenthesised group
looks git up or names it`; `nothing follows it to show what it runs`; `read as git, what follows
would be refused (<that rule's prefix>)`; `git hands this text to a shell`.

### 1.6 What passes by design

Each was denied before only because its line also named git; the same command on a line without
that word was always allowed. Each is a harness `allow` whose comment names it.

1. Re-read text that is an expansion the line does not set (`git status; eval "$X"`). Keeping it
   denied would keep 86 of the 187 cleared denials.
2. An expansion whose first argument is another expansion, neither set on the line (`git status;
   $X $Y -f`). Keeping it costs 3 lines, or 10 with re-read text, and refuses `$PY "$SCRIPT"`.
3. An expansion that (b) does not see set, with no guarded subcommand in sight: options or plain
   words after it (`$X --hard`, `$X -q`, `$X --force origin main`, `$X "$@"`, `& $x --hard`).
   The variable has to hold git and its subcommand together. Two switches were measured and not
   taken. Refusing the line's own command that is an expansion followed by options only costs 1
   line; it closes `$X --hard`, `$X -q`, `$X --`, leaves `$X --force origin main` and `$X "$@"`
   open, and refuses `"$B" --version` and `$PY -c "..."` on every line that names git. Counting a
   command substitution's text in (b) costs 3 lines and refuses `T=$(git config --get x.tool); $T
   run`.
4. A .NET call that starts a program: `$p.Start()` on a process object whose file name the line
   sets, and `[Diagnostics.Process]::Start("git", "...")`. The second passed before as well. Same
   class as the existing case `GR35`: a program started through an API, not through a shell.

A value for 1 to 3 comes from the environment or a file the line reads; shell state does not
outlive a tool call. Known false refusals: (d) on a tool in a variable run with a word git guards
(`$MAKE clean` on a line that names git); (b) on a variable holding git text that is only printed
inside a group (`$g = "git"; Write-Output ($g)`).

## 2. Held text

Data stays all or nothing in `commandsOf` (772): a runner on the line makes its quoted text
commands. The cases `GA27` and `GA28` stay denied. One widening: `[scriptblock]::Create`, and a
word that ends in `.AddScript` or `.InvokeScript`, count as a runner wherever they stand in their
command, not only as its command word or after a wrapper, so `$sb =
[scriptblock]::Create("<text>"); $sb.Invoke()` has its text read as commands.

## 3. Rule 20: what may share a push's line

Replaces the `gitCount` test (572; `gitCount`, 941).

1. Git words are counted, not readings. An invocation is keyed on its command's text and the
   index of its git word, so the readings `globalReadings` gives one word are one command: a
   lone `git --<unknown option> push origin main` goes to the scan.
2. A push is refused for its company only when something else on the line can change what it
   sends: another git word any reading of which is not read-only, or a counted expansion (1.4).
   Order on the line is not read.
3. Read-only is a closed test on one reading. Its subcommand is one of `status`, `log`, `show`,
   `diff`, `diff-tree`, `rev-parse`, `rev-list`, `ls-remote`, `ls-files`, `ls-tree`, `cat-file`,
   `describe`, `merge-base`, `for-each-ref`, `show-ref`, `name-rev`, `blame`, `shortlog`,
   `count-objects`, `version`, `var`; every argument is seen (not opaque); and it has none of:
   `-c`, `--config-env` or `--exec-path` among its global options; a variable named `GIT_*` or
   `PAGER` prefixed to it or exported earlier on the line (`export`, `env`, `$env:`); an option
   that is or abbreviates `--output`, `--ext-diff`, `--upload-pack` or `--exec`; for `ls-remote`,
   `-u` (alone, bundled or glued) or an argument holding `::`. Anything else can change what is
   sent, `fetch` included; a new git command does until this list names it.
4. A push that sends no commit is not put to the test: it has `--delete` or `-d`, or every
   refspec is `:<ref>`, and it has none of `--tags`, `--follow-tags`, `--all`, `--branches`,
   `--mirror`, in any abbreviation git accepts. Rule 2 still decides who may delete.

Refusal, prefix unchanged, replacing `SHARED_LINE` (487): `The push shares its line with <the
other command, clipped>, which can change what the push sends (<why>); the scan reads only
commits that exist when it runs. Run the push on a line of its own.` `<why>` is one of:
`<subcommand> is not a read-only command`; `an option or variable on it can run a program or
write a file`; `its arguments cannot be seen`; `its command word is an expansion`.

## 4. Rule 20's error path

When the scan could not run (it threw, it reported an error, or the pushed repository's policy
could not be established), the deny's prefix is `cannot scan the outgoing commits`. A hit and a
shared line keep `personal data in the outgoing commits`. The rule keeps its number; the harness
reads either prefix as rule 20.

## 5. The deny log

A diagnostic, not a promised surface: its fields may change with any update.

- File: `<home>/.claude/git-guard-denials.jsonl`, the home read as `ownerList` reads it
  (`privacy-scan.js:211`: `HOME`, then `USERPROFILE`), never `os.homedir()`; with neither set,
  nothing is written. When `HOOK_DENY_LOG` is set, that file instead.
- Writing: append only, one JSON object per line, in a `try` of its own after the decision has
  been written to stdout. A failed write is dropped: it changes no decision and no exit code.
- The guard, on every deny: `t` (ISO 8601, UTC), `hook` (`git-guard`), `rule` (number), `test`
  (which test refused: for rule 19 `hidden`, `value`, `group`, `alone`, `as-if` with `as` the
  rule or `destructive`, `argument`, `subcommand`, `depth`, `readings`; for rule 20 `shared` with
  `why` and, where the company is git by name, `sub` (its subcommand), `hits` with `classes` (a
  count per class), `error`), `caller` (the agent type, or
  `main`), `dialect`, `repo` (the base name of the working directory), `command` (as the deny
  clips it).
- `privacy-scan.js`, run as a CLI, on every run that ends in hits or an error: `t`, `hook`
  (`privacy-scan`), `mode` (the flag that chose the input), `repo`, `result` (`hits` or `error`),
  `classes`. Never a match, never a path.
- Reading: `node .claude/hooks/git-guard.js --denials [--json] [--days <n>]`, 30 days by default:
  a count per rule and test, then the lines, newest last; `--json` prints the lines as stored.
  `--denials --prune <days>` rewrites the file without older lines, by temporary file and
  rename; it is run by hand and may lose a line appended in that instant. With an argument the
  script is a CLI and reads no stdin.
- The harness sets `HOOK_DENY_LOG` to a scratch file for every hook it spawns, as it sets
  `HOOK_POLICY_FILE`, so its denials stay out of the owner's log. Cases: a deny appends one line
  with its rule and test; an allow appends none; an unwritable path changes no verdict; with
  `HOOK_DENY_LOG` unset and the home redirected, the file appears under that home.

## 6. Cases

Written into the harness before the hook changes; ids are the tester's. One case per line:
verdict, dialect, command (a newline is shown as `\n`). Verdicts: `deny`, refused by any rule
but the shared-line test; `allow`; `allow*`, allowed by design, the case's comment naming which:
a form of 1.6, a deferred form of the record, or a subcommand that git written by name may run
as well; `shared`, rule 20 refuses the line as a shared line; `scan`, the shared-line test
passes and the scan decides. A case with a deletion push runs under a policy that lets its
caller delete the remote branch. Every existing case of the guard groups keeps its verdict. Each
line was judged by a patched copy of the hook and got the verdict shown.

Git in a variable the line sets (test b), and an expansion alone (test c):

```
deny    bash  C="git push -f"; $C
deny    bash  C="git reset --hard"; $C
deny    bash  CMD='git clean -fdx'; echo "$CMD"; $CMD
deny    bash  for c in "git reset --hard" "git clean -fd"; do $c; done
deny    bash  G=git; S=push; $G $S -f
deny    bash  G=git; $G "$S" --force
deny    bash  G=git; $G {push,} -f
deny    bash  G=git; $G pu""sh -f
deny    bash  G=git; $G pu${E}sh -f
deny    bash  G=/usr/bin/git; $G status
deny    bash  G=$(which git); $G status
deny    bash  G="git"; "$G" reset --hard
deny    bash  G=git; ${G} reset --hard
allow*  bash  G=gi; ${G}t reset --hard
deny    bash  G=git; $G.exe reset --hard
shared  bash  C="git commit -qam wip"; $C; git push origin main
deny    bash  git status; $X
deny    bash  git status; "$X"
shared  bash  $C; git push origin main
deny    bash  git status; $X reset --hard
deny    bash  git status; $X push -f
allow*  bash  git status; $X $Y -f
deny    ps    $g="git"; & $g push -f
deny    ps    $g="git"; $s="push"; & $g $s -f
deny    ps    $g="git"; $a="push","-f"; & $g @a
deny    ps    $g=@{x="git"}; & $g.x reset --hard
deny    ps    $g="git","x"; & $g[0] reset --hard
deny    ps    $g="git"; & $g.Trim() reset --hard
deny    ps    $g="git"; & "$g" reset --hard
deny    ps    $env:G="git"; & $env:G reset --hard
deny    ps    $g="git"; . $g push -f
deny    ps    $g="git"; if ($true) { & $g reset --hard }
deny    ps    $g="git"; 1 | % { & $g reset --hard }
deny    ps    $g="git"; $r = & $g reset --hard
deny    ps    git status; & $x.Tool reset --hard
deny    ps    git status; & $x
```

The as-if reading reaches every rule (test d):

```
deny    bash  G=git; $G -c alias.z='push -f' z
deny    bash  git status; $G -c alias.z='push -f' z
deny    bash  git status; $G -c core.hooksPath=/dev/null commit -m x
deny    bash  git status; $G -c core.hooksPath=/dev/null status
deny    bash  git status; $G update-ref -d refs/heads/main
deny    bash  git status; $G filter-branch --all
deny    bash  git status; $G -C sub -c a.b=c --no-pager push -f
deny    bash  git status; $G --exec-path=/x push -f
allow*  bash  git status; $G tag -d v1
allow*  bash  git status; $G remote set-url origin https://example.com/x.git
```

Wrappers, runners and other positions:

```
deny    bash  G=git; timeout 10 $G push -f
deny    bash  G=git; nice -n 5 $G reset --hard
deny    bash  G=git; sudo -u x $G reset --hard
deny    bash  G=git; env -i $G reset --hard
deny    bash  G=git; time -p $G reset --hard
deny    bash  G=git; command -p $G reset --hard
deny    bash  G=git; stdbuf -o0 $G reset --hard
deny    bash  G=git; xargs $G reset --hard < /dev/null
deny    bash  G=git; coproc $G reset --hard
deny    bash  G=git; f() { $G reset --hard; }; f
deny    bash  G=git; function f { $G reset --hard; }; f
deny    bash  G=git; exec $G reset --hard
deny    bash  G=git; ! $G reset --hard
deny    bash  G=git; if $G reset --hard; then :; fi
deny    bash  G=git; x=$($G reset --hard)
deny    bash  G=git; case x in x) $G reset --hard;; esac
deny    bash  G=git; select x in a; do $G reset --hard; done
deny    bash  git status; timeout 10 $G push -f
deny    bash  git status; nice -n 5 $G reset --hard
deny    bash  git status; xargs $G reset --hard < /dev/null
deny    bash  X="git push -f"; eval "$X"
deny    bash  X="git push -f"; eval $X
deny    bash  X="git push -f"; bash -c "$X"
deny    bash  X="git push -f"; sh <<< "$X"
deny    bash  X="git push -f"; echo "$X" | sh
allow*  bash  git status; eval "$X"
allow*  bash  git bisect run $CMD
allow*  bash  git submodule foreach "$CMD"
deny    bash  git rebase -x "$CMD" main
allow*  bash  git-push --force origin main
allow*  bash  D=/usr/lib/git-core; $D/git-push -f origin main
deny    ps    & ('git') reset --hard
deny    ps    & (gcm git) reset --hard
deny    ps    $g="git"; Start-Process $g -ArgumentList "push --force"
deny    ps    $g="git"; cmd /c $g push -f
deny    ps    $c="git push -f"; iex $c
deny    ps    $c="git push -f"; & ([scriptblock]::Create($c))
```

Shapes of recorded false denials, which must pass:

```
allow   bash  git status; "$HOOKS/check.sh" --only G
allow   bash  cd "$(git rev-parse --show-toplevel)" && $NODE tools/build.js
allow   bash  B=./tool; git status; "$B" x
allow   bash  for f in a b; do "$f" --version; done; git status
allow   bash  for f in docs/*.md; do $EDITOR "$f"; done # git notes
allow   bash  OUT=$(git status --short); echo "$OUT"
allow   bash  M="see git log"; echo "$M"
allow   ps    $out = git status; $out
allow   ps    $x.Prop; git status
allow   ps    $r = git log -1; $r.Length
allow   ps    $n = "git"; Write-Output $n
```

Rule 20: what may share a push's line:

```
scan    bash  git status && git push origin main
scan    bash  git log --oneline -3 && git push origin main
scan    bash  git push origin main && git status
scan    bash  git push origin --delete gone
scan    bash  git commit -qam wip && git push origin --delete gone
scan    bash  git commit -qam wip && git push origin :gone
shared  bash  git commit -qam wip && git push origin main
shared  bash  git commit -qam wip && git tag t1 && git push origin :gone --tags
shared  bash  git commit -qam wip && git tag -a t1 -m x && git push origin :gone --follow-tags
shared  bash  git commit -qam wip && git push origin --delete gone --tags
shared  bash  git commit -qam wip && git push origin :gone --all
deny    bash  git commit -qam wip && git push --mirror origin :gone
shared  bash  git commit -qam wip && git push origin :gone main
shared  bash  git commit -qam wip && git push origin :gone tag t1
shared  bash  git -c core.fsmonitor=./x.sh status && git push origin main
shared  bash  git ls-remote --upload-pack='sh -c x' . && git push origin main
shared  bash  git ls-remote -u ./x.sh . && git push origin main
shared  bash  GIT_EXTERNAL_DIFF=./x.sh git diff && git push origin main
shared  bash  export GIT_EXTERNAL_DIFF=./x.sh; git diff && git push origin main
shared  bash  git log --output=.git/refs/heads/main -1 --format=%H HEAD~1 && git push origin main
shared  bash  git diff --output=x.txt && git push origin main
shared  bash  git diff --ext-diff && git push origin main
shared  bash  git --exec-path=/x status && git push origin main
shared  bash  git fetch origin && git push origin main
shared  bash  git add -A && git push origin main
shared  bash  git tag v1 && git push origin main
shared  bash  git stash list && git push origin main
shared  bash  git branch --show-current && git push origin main
shared  bash  git remote -v && git push origin main
shared  bash  git symbolic-ref HEAD refs/heads/other && git push origin HEAD
shared  bash  git push origin main && git push backup main
scan    bash  ./commit.sh && git push origin main
```

Unknown global options, the read-only test, shapes that must pass:

```
scan    bash  git --some-new-option push origin main
scan    bash  git --some-new-option x push origin main
shared  bash  git --some-new-option push origin main && git commit -qam wip
scan    bash  git --some-new-option status && git push origin main
scan    bash  git --no-pager log -3 && git push origin main
scan    bash  git -C sub status && git push origin main
deny    bash  git --attr-source HEAD reset --hard
deny    bash  git status; $G --attr-source HEAD reset --hard
deny    bash  git status; $G --some-new-option x push -f
scan    bash  git ls-remote origin && git push origin main
shared  bash  git ls-remote 'ext::sh -c x' && git push origin main
shared  bash  PAGER=./x.sh git log -1 && git push origin main
shared  bash  git log $RANGE && git push origin main
scan    bash  git diff --stat HEAD~1 && git push origin main
allow   bash  git status; time node "$F" clean -fd
allow   bash  ROOT=$(git rev-parse --show-toplevel); bash "$ROOT/tools/x.sh"
allow   bash  ROOT=$(git rev-parse --show-toplevel); "$ROOT/tools/x.sh" reset --hard
deny    bash  G=$(which git); $G $S -f
allow   ps    $root = git rev-parse --show-toplevel; & "$root\tools\x.ps1"
allow   ps    $root = git rev-parse --show-toplevel; & $root\tools\x.ps1 reset --hard
allow   ps    $files = git ls-files; foreach ($f in $files) { & $tool $f }
deny    ps    git status; & $x.Trim() reset --hard
deny    ps    git status; & $x.Run()
deny    bash  git status; . ./vars.sh; $G reset --hard
allow   bash  git log -1; $PY -I -B $S/tools/x.py --check
allow*  bash  git log -1; $ADB -s $S shell ls
allow*  bash  git log -1; "$NODE" "$SCRIPT" --only G
allow*  bash  git log -1; echo "$MSG" | sh
allow   ps    git status; $x
allow   ps    $m = "see git log"; $m
allow   bash  git status; x=$((x+1)); echo $x
deny    bash  G=git; for x in 1; do $G push -f; done
deny    bash  G=git; sudo $G reset --hard
deny    bash  G=git; if true; then $G clean -fd; fi
```

PowerShell: an uncalled expansion in an argument group, and the dot operator:

```
deny    ps    $g="git"; Start-Process -FilePath ($g) -ArgumentList "push --force"
deny    ps    $g="git"; Start-Process ($g) "push --force"
deny    ps    $g="git"; iex ($g + " reset --hard")
deny    ps    $g="git"; Invoke-Expression ($g + " reset --hard")
deny    ps    $g="git"; cmd /c ($g) reset --hard
deny    ps    $g="git"; pwsh -Command ($g + " reset --hard")
deny    ps    $g="git"; Start-Process -Wait:($true) $g -ArgumentList "push --force"
allow   ps    git status; Write-Output (Get-Date) $x
deny    ps    $g="git"; .$g reset --hard
deny    ps    $g="git"; . ($g) reset --hard
deny    ps    $g="git"; if ($true) { .$g reset --hard }
deny    ps    git status; .$x reset --hard
deny    ps    git status; . ($x) reset --hard
deny    ps    $g="git"; $x = . $g reset --hard
shared  ps    $g="git"; cmd /c ($g) commit -qam wip; git push origin main
shared  ps    git status; cmd /c ($x) commit -qam wip; git push origin main
deny    ps    $g="git"; Write-Output ($g)
allow   ps    git status; Write-Output ($x)
allow   ps    git status; $out
allow   ps    $r.Length; git status
allow   ps    $ok = git status; if ($ok) { Write-Output done }
allow   ps    foreach ($t in "git", "node") { Get-Command $t }
allow   ps    $g="git"; if ($g) { Write-Output found }
allow   ps    git status; . .\vars.ps1
allow   ps    git status; Get-ChildItem . $d
allow   ps    git add . ; git status
allow   ps    git status; $n = ($a + 1); Write-Output ($n)
```

PowerShell: method calls and the script-block makers:

```
deny    ps    $sb = [scriptblock]::Create("git reset --hard"); $sb.Invoke()
deny    ps    $ExecutionContext.InvokeCommand.InvokeScript("git reset --hard")
deny    ps    $ps = [PowerShell]::Create(); $ps.AddScript("git reset --hard").Invoke()
deny    ps    [PowerShell]::Create().AddScript("git reset --hard").Invoke()
allow   ps    $sb = [scriptblock]::Create("git status"); $sb.Invoke()
deny    ps    $g="git"; [Diagnostics.Process]::Start($g, "reset --hard")
allow*  ps    [Diagnostics.Process]::Start("git", "reset --hard")
allow*  ps    $p = New-Object System.Diagnostics.Process; $p.StartInfo.FileName = "git"; $p.StartInfo.Arguments = "reset --hard"; $p.Start()
deny    ps    $sb = { git reset --hard }; $sb.Invoke()
```

What test (b) reads (multiple assignment, copies), and the third form of 1.6:

```
deny    ps    $g, $s = "git", "reset"; & $g $s --hard
deny    ps    $s, $g = "reset", "git"; & $g $s --hard
deny    ps    $g="git"; $h = $g; & $h reset --hard
deny    ps    $g="git"; $h = "$g"; $s="reset"; & $h $s --hard
deny    bash  C="git reset"; D=$C; $D --hard
deny    bash  C="git reset"; D="$C"; $D --hard
deny    bash  C=git; D=$C; E=${D}; $E reset --hard
deny    bash  C="git"; C="$C reset"; $C --hard
allow   bash  A=$B; B=$A; git status; $A --version
allow   bash  ROOT=$(git rev-parse --show-toplevel); PY=$ROOT; $PY --version
allow*  bash  git status; $X --hard
allow*  bash  git status; $X -q
allow*  bash  git status; $X --
allow*  bash  git status; $X --force origin main
allow*  bash  git status; $X "$@"
allow*  ps    git status; & $x --hard
allow*  bash  git status; bash -c "$X --hard"
allow*  bash  read -r C <<< "git reset"; $C --hard
allow*  bash  printf -v C %s "git reset"; $C --hard
allow*  bash  : "${C:=git reset}"; $C --hard
allow*  bash  C=$(echo git reset); $C --hard
allow*  bash  C=`echo git reset`; $C --hard
allow*  bash  set -- git reset; "$@" --hard
allow*  bash  f() { "$@" --hard; }; f git reset
deny    bash  read -r C <<< "git reset --hard"; $C
deny    bash  set -- git reset --hard; "$@"
deny    bash  f() { "$@"; }; f git reset --hard
deny    bash  C=$(echo git); $C reset --hard
shared  bash  git status; $X --hard; git push origin main
```

Rule 20: a runner's command word counts:

```
shared  bash  git status; eval $X; git push origin main
shared  bash  eval $X; git push origin main
shared  bash  cmd /c $X; git push origin main
shared  bash  bash $S; git push origin main
scan    bash  bash "$ROOT/tools/check.sh" && git push origin main
scan    bash  bash -e tools/x.sh $ARG; git push origin main
scan    bash  bash tools/check.sh && git push origin main
```

PowerShell: the third of three ampersands:

```
deny    ps    git status &&& $g reset --hard
deny    ps    $g="git"; git status &&& $g reset --hard
deny    ps    $g="git"; git status && & $g reset --hard
allow   ps    git status && $out
```

A wrapper option read both ways; a called group as the command word:

```
deny    bash  G=git; sudo -u x $G reset --hard
deny    bash  G=git; sudo -u x $G
deny    bash  git status; sudo -u x $X reset --hard
deny    bash  git status; sudo -u x -g y $X push -f
allow   bash  git status; sudo -E node $F
allow   bash  git status; env -u VAR node $F build
allow   bash  git status; timeout -s KILL 10 $PY tools/x.py
allow   bash  git status; sudo -u x $CMD
deny    bash  git status; sudo $CMD
deny    ps    & ('git') reset --hard
deny    ps    & ("git") push -f
allow   ps    & ('git') status
deny    ps    & (gcm git) reset --hard
deny    ps    & (gcm git) status
deny    ps    & (Get-Command git).Source reset --hard
deny    ps    . (gcm git) push -f
deny    ps    git status; & ($tool) reset --hard
allow   ps    git status; & (Join-Path $root tools\x.ps1) -Check
allow   ps    git status; & (Join-Path $root x.ps1)
deny    ps    git status; & (Join-Path $root x.ps1) reset --hard
deny    ps    $g="git"; & ($g + ".exe") status
deny    ps    & ([scriptblock]::Create("git push -f"))
allow   ps    & (git rev-parse --show-toplevel)\tools\x.ps1
```

Deferred forms, allowed before and after:

```
allow*  bash  git bisect run $CMD
allow*  bash  git bisect run sh -c "git reset --hard"
allow*  bash  git submodule foreach "$CMD"
allow*  bash  git submodule foreach 'git reset --hard'
allow*  bash  git-push --force origin main
allow*  bash  git-reset --hard
allow*  bash  G=gi; ${G}t reset --hard
allow*  bash  A=gi; B=t; $A$B reset --hard
```

## 7. What a project does at its update

No promised surface changes incompatibly, so this is guidance, not a migration.

| Tree | Arrives by update | The project edits | When | Check |
|---|---|---|---|---|
| Any tree with the base's `git-guard.js` | the hooks, the harness, the records | nothing | its next update | `node .claude/hooks/test-hooks.js --only G` |
| A tree whose `git-guard.js` is a departure | a three-way patch of the hook | keeps each rule of its own in `RULES`, where test (d) finds it; a rule kept elsewhere is not read by (d) | its next update | the same, and its own case for that rule with the git word as an expansion is denied |
| A tree that never updates | nothing | nothing | n/a | n/a |
