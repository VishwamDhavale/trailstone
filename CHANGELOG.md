# Changelog

## Unreleased

- **Fixed — `report --anon` printed decision text.** For files stale at that moment it included the full "was → now" text, `--private` decisions too, although the README calls the output safe to paste. It now carries counts and short file extensions only. If you pasted a report that listed stale files, check what it said.
- **Fixed — an uncommitted edit let a stale file through the push guard.** One unrelated uncommitted line made the guard say "clean" while the old committed version was pushed. The guard, `trailstone stale` and `validate` now judge committed content; inside an agent session an uncommitted edit still clears the flag. The same goes for a staged rename, and for `private.yml` untracked but not yet committed as removed.
- **Fixed — the guard checked the checked-out branch, not the one being pushed.** The hook is now `stale --pre-push`, which reads the refs git hands it. Deleting a branch, or pushing a commit some remote already has, is no longer blocked. **Run `trailstone install` again in each repo** to get the new hook; `doctor` names an older one.
- **Fixed — a `private.yml` committed and then removed was still published.** The guard looked at the latest commit only, but a push sends every commit. It now blocks a push when any unpushed commit carries the file, names the commits, and says how to take it out.
- **Fixed — removing the Node version that ran `install` made every push fail.** An nvm or fnm upgrade takes the globally installed trailstone with it too. The hook now falls back to the node and trailstone on PATH, then npx. If none is there the push still fails, and the message says what to do.
- **Fixed — the same upgrade silenced the Claude Code and Codex hooks.** They now fall back to the node and trailstone on PATH, and `doctor` names a hook path that no longer exists. Run `trailstone install` again to get this; Codex then asks you to trust the changed hooks in `/hooks`.
- **Fixed — `install` could write a hook git never runs, and `doctor` called it installed.** This happened with `core.hooksPath` set (husky), in a linked worktree, and from a subdirectory. The location now comes from git. With `core.hooksPath` set, `install` prints the line to add and `doctor` reports no guard until it is there. `doctor` also notices a hook that is not executable.
- **Fixed — `uninstall` deleted any pre-push that mentioned trailstone**, including your own hook with our line added. It now removes only a file that is entirely ours.
- **Fixed — file names with non-ASCII characters were never flagged**, because git prints them quoted and escaped.
- **Fixed — a failing or timed-out `git log` read as "clean".** The guard now fails and says staleness was not checked.

## 0.3.10

- **Fixed — a merge could strip a decision's scope.** `merge=union` does not keep ledger rows whole: when two branches each appended a row ending in the same lines (the same scope, or the same `supersedes`), git kept one copy of those lines, attached to one row. The other decision lost its scope and its `supersedes`, so it governed nothing and reversed nothing, with no error. Rows are now written with `id` first and `at` last, so no two rows share a first or last line. Rows already in a ledger are unaffected; only rows appended concurrently were at risk.
- **Added — a decision reversed twice, in different directions, is flagged.** Two people reversing the same decision on their own machines leave both reversals in force after the merge. Session start, the edit hook (Claude Code, Codex, Cursor), `governing`, MCP `governing`/`stale` and `doctor` now name both sides and tell the agent to ask the user which one holds. The pre-push guard (`stale`) fails until a human reverses the side that loses. Two reversals with the same text agree and are not flagged.
- **Fixed — a reversal that was itself reversed still appeared as "now" in stale flags.** After a rule changed twice (A → B → C), stale flags listed both "now: B" and "now: C". Only the current rule is listed now. A re-scope (same rule, new files) still keeps the original reversal's flags.
- **Changed — hooks carry a decision's opening clause, not its whole text.** Each decision is cut to its first ~200 characters, at a sentence or clause boundary, and marked `…`. `governing <file>` and `list --full` print the full text. One file governed by many long entries added about 13 KB to every edit. `decide` now warns when a decision is over 300 characters, and suggests moving the detail into `--why`.
- **Changed — hook lines drop the full scope list.** The edit hook names the scope that matched the file. The prompt hook shows up to three paths and a count.
- **Changed — the "contradicting one? say so first" paragraph is said in full once per session**, then as one line. It used to repeat on every prompt.
- **Fixed — a re-scope read as "REPLACES" itself.** A decision re-scoped with the same text no longer tells the agent that the rule it must follow no longer applies.
- **Added — `doctor` flags decisions whose scope matches no tracked file.** A renamed or deleted path leaves a decision in force that never surfaces anywhere. `doctor` lists each one with `reverse <id> --scope <paths>` to re-point it.
- **Fixed — a trailing `# comment` was read into the value.** `decision: x, not y  # note` now reads as `x, not y`. A `#` inside quotes or in the middle of a word (`C#`) is kept.

## 0.3.9

- **Fixed — reading a file triggered the end-of-turn decision ask.** The Stop hook counted every tool call carrying a `file_path` as an edit, so a turn that only ran Read (and said "instead of") was asked "did this turn commit to a choice?". Only Edit, MultiEdit, Write and NotebookEdit count now.
- **Fixed — filler words matched unrelated decisions into prompts.** Prompt relevance needed two shared words of 4+ letters, and words like "with", "file", "what", "this" qualified, so most prompts pulled in decisions they had nothing to do with. Common filler no longer counts toward a match (prompt surface and the Stop ask's proposal list).
- **Changed — proposals no longer ride every prompt.** Pending proposals are listed once at session start (Claude Code, Codex, Cursor), then only beside an edit or prompt whose files they govern. Before, with no file touched yet, every unratified proposal was repeated on every prompt.
- **Changed — `list` prints one line per decision.** id, decision, scope; `--full` restores why, author and date (MCP `list_decisions` takes `full: true`). On a 49-decision ledger the default output drops from ~20.8k to ~7.6k characters.
- **Changed — a rule the user stated is recorded in force.** The end-of-turn capture ask told the agent to record every choice with `--proposed`, so users had to ratify rules they had stated themselves. Now only the agent's own choices are proposed; a rule the user stated binds at once.
- **Added — merging a proposal puts it in force.** A proposed decision that is in the ledger on origin's default branch now binds: the pull request that merged it was the review. A proposal only on your branch, or only on a local default branch, still waits. Goal proposals still need `ratify`. `ratify` stays for repos with no remote or no PRs.
- **Fixed — `decide` told you to commit a gitignored ledger.** In a repo that keeps its ledger local, it now says the decision binds in this checkout only.

## 0.3.8

- **Fixed — shell edits slipped past every hook.** A stale file changed with `sed -i`, a script or a heredoc never reached the edit hook, and an uncommitted file drops out of `stale`, so nothing told the agent and its next commit cleared the flag. The Stop hook now asks once about each stale file that became dirty this session without the edit hook seeing it. Files already uncommitted at session start are not asked about. Claude Code and Codex only; Cursor's stop hook does not run this check yet.
- **Added — `stats` and `report` count rebased clears.** A fire marked redone whose clearing commits were all written before the reversal (a rebase or amend moved old work past it) is counted separately: `of the redone, N cleared only by a rebase/amend`, and `rebased` in `report --json`. The gate is unchanged — a rebase still clears a flag, as VISION's "false clear" says — this measures whether that ever matters in real use.
- **Fixed — `decide --scope a b` put `b` in the decision text**; space-separated paths now join the scope. `stats` and `report` no longer count re-scope fires.

## 0.3.7

- **Added — re-scope a decision without flagging its files.** `reverse <id> --scope a,b` (CLI, or MCP `reverse` with no `decision`) keeps the rule's text and changes only where it applies. A reversal whose text equals the old decision's is a re-scope: `stale` flags only the files the new scope newly covers, not every file the rule already governed. Agents had been re-scoping by reversing with identical text, and each one produced a batch of false positives to validate away; rows already written that way are handled too.
- **Changed — a clean stale check says so at session start.** SessionStart (Claude Code, Codex, Cursor) now prints "Stale check ran at session start: clean" instead of nothing, so an agent can tell the check ran. Per-edit and per-prompt hooks stay silent when clean.
- **Fixed — an agent's own second decision raised "CHANGED WHILE YOU WORKED".** Two decisions recorded in one command: the second id followed a newline in the JSON transcript and was not recognised as the session's own.
- **Fixed — ratifying a decision raised "CHANGED WHILE YOU WORKED".** A proposal the agent was shown when it edited a file, once ratified, binds exactly the text it already read; the edit hook and the end-of-turn check no longer treat that as a rule change. A proposal made after the edit, then ratified, still asks, since the agent never saw it.
- `homepage` in package.json points at https://trailstone.work, so npm links to the site.

## 0.3.6

Includes everything in 0.3.5 (tagged, not published to npm).

**Fixed — agents stalled on "which rule is current".** Recorded in the interactive Claude Code app, agents
got the change notice every time but switched cleanly only half the time: shown a new rule, they read it
as a *second* rule contradicting the one they had, or trusted their branch's older ledger file over it.
A rule that replaced another now says so ("REPLACES the earlier rule … — that one no longer applies"),
and a rule that lives only on the default branch says it was committed there after this branch's copy
of the ledger — it is current, and the local file is behind. The drift notice says the same.

**Corrected — what a CLAUDE.md can and cannot do.** The README and VISION said an agent reads
CLAUDE.md once, at session start, so editing it mid-work reached 0 of 9 running agents. That was
measured with headless `claude -p` sessions. Recorded in the interactive Claude Code app, an agent
*did* notice a CLAUDE.md edited in its own checkout (4 of 4). The claim now says so, and says where a
CLAUDE.md genuinely cannot reach: an agent in another worktree, or a clone that has not pulled.

**Changed — the demo shows the case trailstone is for.** `npx trailstone demo` now runs three agent
sessions through the real hooks: each is told the rule before its first edit, you reverse it, and each
running agent's next edit says `was → now`. The README opens with that, and says exactly what `install`
touches and what `uninstall` removes.

**Changed — capture no longer asks after routine edits.** Claude Code labels every Stop-hook ask "Stop
hook error occurred", so asking after every editing turn made a typo fix look like a failure. The ask
now comes only when the turn looks like it chose something: the user stated a rule, the agent said what
it picked over what, or the turn created a file. Measured on 36 recorded sessions: 0/12 no-decision
turns asked, 24/30 decision turns asked. `TRAILSTONE_CAPTURE=always` restores asking every time.

## 0.3.5 (tagged, not published)

**Changed — an agent can only propose a new goal.** The goal is shown to the agent every session and
prompt, and the injection told it how to set a new one. Given an ambiguous "Nice." after it had asked
the user to choose, an agent rewrote the goal itself. Now `goal` (and `init --goal`) run from an AI
agent's shell — Claude Code, Codex, Cursor, or `TRAILSTONE_AGENT=1` — records a *proposed* goal; the
current goal stays in force, the pending change is shown as unconfirmed, and it takes effect when a
person runs `trailstone ratify <id>`. `--proposed` does the same from any shell.

**Fixed — four ways the ledger could quietly get worse**, found by testing in-session, cross-session
and cross-developer drift:
- **A narrower `reverse` dropped the rule everywhere else.** Reversing "money is integer cents" with a
  one-file scope to allow an exception left every other route governed by no version of the rule.
  `reverse` (CLI and MCP) now names the files it stops governing and how to keep the rule there.
- **The capture ask recorded drift beside the rule it broke.** When a turn followed the user away from
  an earlier decision or proposal, the agent recorded a second, contradicting row. The ask now lists
  the decisions *and proposals* that cover the work — including ones about the same rule scoped to
  another file — and says to `reverse` one instead of adding beside it.
- **The capture ask scoped general rules to the files one turn touched.** "Never offset/limit" was
  recorded for one file and later cited as the reason to page another by offset. The ask now asks for
  every path the rule governs.
- **The drift check told an agent about its own reversal.** It now stays quiet when every change to a
  file's rules is one the same session recorded — but still speaks when that change dropped the file
  from a rule, which is how a too-narrow reversal gets caught.

**Fixed — `install` left existing hooks on an old path.** Re-running it kept any trailstone hook entry
it found in `~/.claude/settings.json` / `~/.codex/hooks.json` as it was, so after moving between a
local checkout and an npm install (or to a new node version) the hooks kept pointing at the old
location — and a hook whose script is gone fails open, silently. `install` now repoints its own
entries to the current node and script, still without duplicating them or touching anyone else's.

## 0.3.4

Everything in 0.3.3, which was tagged but never published: its new cross-repo selfcheck failed on
Windows. The hook was right; the check searched raw JSON, where Windows backslashes are escaped. A
warning about a file outside the session's repo also now names it by the path the agent used.

## 0.3.3 (tagged, not published)

**Fixed — `install` on a repo it had already set up.** It reported its own pre-push hook as someone
else's and told you to add the line that hook already runs; it now recognises the hook it wrote,
refreshes the node and script paths in it (they change when you move between an npm install and a
local checkout), and never touches a pre-push it did not write. It now says when it adds
`.trailstone/private.yml` to `.gitignore`, and its closing line names every harness that gets the
pre-edit warning (Claude Code, Codex once trusted, Cursor), not Claude Code alone.

**Fixed — an agent editing a repo other than the one its session opened in got no warnings.** The
edit hook and the `Stop` drift check took the repo from the session's working directory and dropped
every path outside it as out of scope — silently, while `doctor` in the edited repo said "watching".
A session opened in one repo (or in a parent folder of several) that edited another was told nothing.
Both now follow each edited file to its own repo and ledger, and name files outside the session's repo
by full path. The `Stop` fetch now runs for the repos the agent edited, not for the session's folder.
Capture still asks only about the session's own repo, because `decide` writes to that ledger.

**Fixed — a ledger without a final newline swallowed the next decision.** `decide`, `reverse` and
`validate` append to `.trailstone/decisions.yml`; a file saved without a trailing newline (a hand edit,
a migration) got the new row glued onto its last line, so the row merged into the previous entry and
inherited its scope — a reversal then flagged files it never governed. Append now starts on a fresh line.

## 0.3.2

**New — Codex gets push.** Codex runs Claude-Code-shaped hooks from `~/.codex/hooks.json`; `install`
now writes them there when you have Codex, `uninstall` removes them, `doctor` reports them. Codex edits
arrive as `apply_patch` with the paths inside the patch, and the edit hook read only `file_path`, so it
had never fired on a Codex edit — now it reads every path in the patch. Codex runs a new or changed
hook only after you trust it: open `codex`, run `/hooks`, and trust the trailstone entries. `install`
says so and never sets `bypass_hook_trust`. Measured with Codex agents in worktrees and a reversal
mid-work: 1/9 reached before (the one ran the CLI itself), 6/6 after — the edit re-warning and the
Stop re-check both seen working in Codex.

**New — a reversal pushed from another clone reaches agents here.** Separate clones (cloud agents, a
teammate's machine) never saw a reversal someone pushed, because nothing fetched: 0/9 agents. The
decisions in force now also include `origin`'s copy of the default branch, and the hooks keep it fresh
— a background fetch at most every 30 s on session start and edits, a synchronous one (5 s cap) at
`Stop` and in the pre-push guard: 9/9. **This is trailstone's first network call:** a `git fetch` of one
ref from your own `origin`, with your git credentials, never prompting, failing open.
`TRAILSTONE_FETCH=0` turns it off. `SECURITY.md` spells it out.

Also verified with real agents: the private ledger in worktrees (15/15 reached, and no private text in
any commit or worktree). README's hook table updated for 0.3.x behaviour.

## 0.3.1

**Fixed — every hook fell silent in a repo reached through a symlink or a Windows short name.** git
reports the repository root with symlinks and short names resolved (`/private/var/…` on macOS,
`C:\Users\runneradmin\…` on Windows); a harness passes file paths as typed (`/var/…`, `RUNNER~1`). The
path comparison read every such file as outside the repo, so the edit hook, the Stop checks and capture
said nothing — no error, no warning. This is what the macOS and Windows CI jobs had been failing on
since 0.2.5, and it is the reason 0.3.0's CI is red. Paths are now compared by their real location
whenever the plain comparison says "outside"; a selfcheck assertion builds a symlinked repo to prove it.

## 0.3.0

**Fixed — agents in git worktrees and on feature branches never saw a reversal made on main.** Each
checkout read its own branch's copy of the ledger, so a decision reversed and committed on the default
branch reached no agent working in a worktree — and they kept being shown the reversed rule as current
(0/9 measured, one worktree per agent). The decisions in force are now this
checkout's ledger **plus** the ledger committed on the default branch (`origin/HEAD`, then
`init.defaultBranch`, then `main`/`master`; local refs only — a separate clone still needs a fetch).
Rows are append-only with unique ids, so the union is safe; rows that only the default branch has bind
here but are never written into this branch's file, and `ratify`/`reject` of one points you to that
branch. **The private ledger now follows the main checkout:** it is gitignored, so a new worktree had
none, and every private decision was invisible to agents working there. Also fixed: an internal ledger
rewrite could have copied private rows into the public file (no command reached it; now excluded).

**Fixed — a decision reversed while an agent works now reaches that agent's in-progress files.** With
several agents in one repo, one agent (or a human) reversing a decision reached every agent that
started a file afterwards — but an agent already mid-file kept the old rule, silently: the edit hook
spoke once per file per session, and `stale` skips uncommitted files, then reads the later commit as
"addressed" (0/3 such agents switched; in the same setup, updating CLAUDE.md
reached 0/9 running agents). Two changes: the edit hook now re-fires whenever the set of decisions
governing a file has changed since the agent last saw it, naming `was → now`; and at `Stop`, if a
decision governing any file the agent edited this session moved after it last saw that file, the
agent is asked once — before the turn ends, while it can still fix it — to re-check those files
(combined with the in-band capture ask when both apply).

**Fixed — on a busy file, the edit hook silently dropped the rules that mattered.** Before an edit,
the hook listed the decisions governing the file in ledger order and cut at 5. With a real-sized
ledger that means the 5 *oldest* broad rules: on a docs page 10 decisions governed, and a newer
`docs/` rule never reached the agent, which then broke it (2/6 followed vs 6/6 with the same rules in
CLAUDE.md). Governing decisions now rank the most specific scope
first (exact file, then the deepest directory), then newest; the edit hook shows up to 10; and
whatever the cap leaves out is named — `…and N more in force here — trailstone governing <file>` —
instead of disappearing.

## 0.2.5

**Changed — capture no longer spends a second model by default.** The default is now *in-band*:
when a turn that wrote a file ends, the `Stop` hook asks the agent that did the work, once, to
record any decision the turn committed to (`decide … --proposed`) or to say there was none. The detached `claude -p` haiku judge at `Stop` — which ran on every
turn, on the user's own plan or key, whether or not `claude` auth billed it the way they expected
— is now opt-in: `TRAILSTONE_CAPTURE=judge`. `TRAILSTONE_CAPTURE=0` still turns capture off.
`doctor` reports the mode. Measured first (42 headless sessions): same
recall as the judge, no false positives on typo/validation turns (the judge had one), rows that name
the rejected alternative, at about half the extra cost. Claude Code labels every Stop-hook block
"Stop hook error occurred" and no output shape avoids it, so the block carries a `systemMessage`
telling the user it is not an error. Asking at the turn's first edit instead avoids the label but
recorded unprompted decisions 3/6 against 9/9 (12 more sessions), so the ask stays at Stop.

**Fixed — the CI gate said "clean" on a shallow clone.** `actions/checkout` fetches one commit by
default, so every file's last commit is the tip, every file reads as touched after the reversal, and
`stale` printed `trailstone: clean.` over real stale files, exiting 0. `stale` now refuses on a shallow
clone when the ledger has a reversal to check (exit 1, naming `git fetch --unshallow` / `fetch-depth: 0`),
and `doctor` reports it.

**Fixed — a hand-edited ledger crashed `list`/`governing` or silently dropped decisions.** `scope:
[src/api/]` (flow list) or `scope: src/api/` (one path) parsed as a string, and `list` died with
`d.scope.join is not a function`. Both now read as lists, as do single-quoted scalars and a leading
`---`. Any other line the parser cannot read is no longer skipped in silence: `stale` exits 1 naming each
`file:line` (a dropped decision flags nothing, so it cannot pass as clean), and `doctor` reports them.
Hooks still fail open.

## 0.2.4

**Fixed — concurrent decisions from separate clones no longer conflict at merge.** The ledger is
append-only, so two clones each recording a decision add a row at EOF and a plain 3-way merge
collides there. `init` now writes a `.gitattributes` marking both ledgers `merge=union`, so git
keeps both sides instead of raising a conflict — the standard fix for an append log. Idempotent;
covered by `--selfcheck`. (Shared-worktree concurrent records were already safe via O_APPEND.)

Also a republish: the 0.2.3 on npm had drifted behind the repo under the same version number.

## 0.2.3

**Fixed — `.cursor/hooks/trailstone.sh` is committed, so it has to run on someone else's machine.**
It carried only this machine's absolute paths to node and to trailstone, which are meaningless in a
teammate's clone. It now tries those first (fastest, and the only thing that works when a GUI editor
has no PATH), then a `trailstone` on PATH, then `npx -y trailstone`. Verified by breaking the baked
path and confirming the fallback still denies a stale write.


## 0.2.2

**Push reaches Cursor, not just Claude Code.** A reversed decision arrives before a Cursor agent
edits a governed file, unasked — verified live with every pull surface removed (no `AGENTS.md`, no
Cursor rules, no MCP server), so the agent had no way to ask: it was told, re-checked the file
against the reversal, rewrote it, and declined to commit.

Both routes are confirmed live, on two different models:

- **`.cursor/hooks.json`** — the standalone path, for Cursor users with no Claude Code at all.
  Proven by instrumenting the wrapper so it could be told apart from the imported hooks: it fired
  16 times in one task (every tool call), denied the stale write, and the agent (grok-4.6) named
  the reversal and fixed the file.
- **Cursor importing Claude Code's hooks** — Cursor reads `~/.claude/settings.json` and calls
  those entries under its own event names, so `hook` detects which harness is calling and answers
  in that dialect. Anyone who has run `install` for Claude Code gets Cursor push with nothing
  further to configure.

Cursor can only reach an agent from `preToolUse` by *denying*, so a stale write is denied exactly
once, carrying the reversal, and the retry proceeds. Merely-governed edits are never blocked.

**Fixed — every one of these failed silently**

- **`install` outside a repo skipped the pre-push guard and said nothing.** The README told you to
  run it in that order, so following the instructions left you with the advisory half and no gate.
- **`stale` reported only ONE reversal per file.** Two reversed decisions governing one file: you
  re-checked the cause you were shown, validated, the flag cleared — and the file still rested on
  the other reversal. Keyed by file *and* reversal now.
- **`stale` said "clean" when there was no ledger at all**, so a CI gate on a repo whose ledger was
  never committed went green forever, gating nothing. It still exits 0 (a repo that never opted in
  must never be blocked) but no longer claims to have checked.
- **Every generated command said bare `node`** — the four Claude Code hooks, the pre-push guard,
  the Cursor wrapper. A GUI editor inherits no shell PATH, and bare `node` is absent from a clean
  one for anyone using nvm, fnm or asdf. They now carry the absolute node that ran `install`,
  resolved through realpath, with a PATH fallback.
- **A fresh Cursor user got no Cursor hooks at all**: `install` keyed off the repo already having a
  `.cursor/` directory, which a new repo does not. It now keys off the user having Cursor.
- `reverse` with an empty ref silently became `decide`: the old decision stayed in force, nothing
  went stale, and two contradictory rules sat in the ledger. Refused now.
- `validate` printed a confident "holds" while clearing nothing (a typo in `--scope`). It now
  reports what it actually cleared, and says so when that is nothing.
- `governing` answered "ungoverned" for a path that does not exist, a path outside the repo, and
  no path at all — telling an agent it was clear to proceed on ground the tool could not see.
- `decide` accepted a scope matching no tracked file as an ordinary success, recording a decision
  that reads as in force and can never fire.
- The capture judge's timeout was 90s; a trivial transcript already took 45s. Now 300s.
- `doctor` printed `✗ pre-push guard installed` — a cross beside the word "installed".

**How the last two were found, because it is the useful part.** Everything above was first tested
on a machine where Trailstone was already installed. Simulating a stranger — empty HOME, `npm i -g`
from the release tarball, a repo with no prior config — surfaced both immediately. A working setup
hides exactly the defects a new user hits first.

`preToolUse` fires on *every* tool call, not just writes — 16 spawns in one task. The hook exits
before touching git for anything that is not a write: **88 ms per call, flat with repo size**
(measured on a 494-file repo).

**Known limitation:** two runs, one repo. The mechanism works on both routes and two models; how
reliably it works across real projects is not yet measured.

## 0.2.1

**Fixed**

- **The version it reported was wrong.** `VERSION` was a hardcoded literal that never got
  bumped, so the published 0.2.0 announced itself as **0.1.0** to every MCP client and
  stamped 0.1.0 on every `report --anon` — misattributing the one number this project
  asks users to send back. It now reads `package.json`, and the selfcheck asserts the two
  can never drift again.
- **`trailstone --help` outside a git repo said "not a git repo" and exited 2.** That is
  precisely where a fresh `npm i -g trailstone` is first run. Help and `--version` now
  answer anywhere; only real commands hit the guard, and the guard says what to do about it
  (`cd` into a repo, `git init`, or `trailstone demo`).

**Added**

- `--version` / `-v` prints just the version; the help banner carries version and node.

## 0.2.0 — Apache-2.0

**Fixed**

- **`stale` was O(files) git processes.** It ran `git log -1` once per file in scope — 2000
  files took **11.3 seconds**, inside a hook that runs on every prompt. Now one `git log`
  builds the whole map: **0.13 seconds**, same results.
- **`git` calls had no `maxBuffer`**, so on a repo of roughly 30k+ files `git ls-files`
  exceeded node's 1 MB default, threw, was caught, and staleness silently stopped firing.
- `doctor` reported *"only 0/4 hooks installed"* while all four were live. `install`
  started quoting the script path, and doctor's regex could not match across the closing
  quote — a false "not watching" in the one command whose whole job is answering that.
  Hooks are now counted structurally, and the selfcheck asserts doctor sees what install
  wrote.

**Added**

- `uninstall` — removes the hooks and the pre-push guard it wrote. It deliberately leaves
  your ledger and any `AGENTS.md` block alone; those are your decisions and your repo.

**Changed**

- Licence is **Apache-2.0** (0.1.0 remains available under MIT). Equally permissive, plus
  an express patent grant and, via section 5, inbound contribution terms with no CLA.

## 0.1.0 — published to npm 2026-09-18 (MIT)

First release. The whole loop: record a decision with the files it governs, surface it to
your agent when it edits one of those files, and when the decision is reversed flag every
file that still rests on it — at edit time, at `git push`, and in CI.

- `init` / `decide` / `reverse` / `list` / `governing` / `validate` / `stale`
- Claude Code hooks (session, prompt, pre-edit, and passive capture at Stop)
- `mcp` — an MCP server on stdio for any MCP client (Cursor, Claude Desktop, Codex)
- `install` — wires the hooks, the pre-push guard, and an `AGENTS.md` rules block for
  harnesses without a hook API
- `doctor`, `report --anon`, `stats`, `demo`, `--selfcheck`

Licensing note: 0.1.0 shipped under MIT and stays available under MIT.
Everything from 0.2.0 on is Apache-2.0.
