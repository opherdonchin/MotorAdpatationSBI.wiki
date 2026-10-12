| | |
|---|---|
| **Kind** | code |
| **Status** | needs-review |
| **Covers** | `.github/skills/scripts/wiki_status.py`, `.github/skills/scripts/session_context.sh`, `.claude/settings.json` |
| **As of** | `eb5e66b` |

## What it does

These three files are all the machinery behind the working process. Everything else in
the process is text that an agent reads and follows.

- **`session_context.sh`** prints a snapshot of the project: the branch and
  uncommitted files, the plan, the latest journal entry, commits made since the journal
  was last updated, open pull requests and issues, and the state of the wiki. It changes
  nothing in the repo. Its one side effect is updating the local wiki clone.
- **`wiki_status.py`** reads the wiki and reports, for each code page, how much the
  code it describes has changed since the page was written. With `--write` it also marks
  pages `stale` and rewrites the Status board page. It never commits or pushes.
- **`.claude/settings.json`** tells Claude Code when to run things by itself: the
  snapshot script at the start of a session, and two one-line reminders around context
  compaction.

## How and why

### `wiki_status.py`

A wiki page describes itself in a small table at its top: its kind, its status and, for
code pages, the files it covers and the commit on `main` that it describes (`As of`).

1. **Reading the table** ([parse_header, L42-L57](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L42-L57)). Rows of
   the form `| **Key** | value |` are collected until the first heading. Stopping there
   means a table further down the page cannot be mistaken for the header.
2. **Measuring change** ([lines_changed, L76-L84](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L76-L84)). For a
   code page, the script asks git for the lines added and deleted in the covered files
   between the page's `As of` commit and a reference, and adds them up. The reference
   is `origin/main` unless `--ref` says otherwise
   ([L252-L256](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L252-L256)), because pages describe `main`.
3. **The staleness rule** ([L129-L140](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L129-L140)). A code page is
   stale when more than `threshold` lines changed (10 by default) or a covered file no
   longer exists. A `stub` is never stale: there is nothing written to go out of date.
4. **Problems are reported, not hidden** ([L112-L128](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L112-L128)).
   A page with no header, an unknown status, a code page without `Covers` or `As of`,
   or a commit git does not know is listed as a problem, and the script exits with
   status 1 ([L287](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L287)).
5. **Writing** ([main, L248-L287](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L248-L287)). Only with `--write`:
   stale pages get their `Status` row rewritten
   ([set_status, L164-L173](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L164-L173)) and the board is regenerated
   ([render_board, L176-L216](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L176-L216)).

6. **Pages that are linked and not written** ([not_written, L145-L161](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L145-L161)).
   The script collects every wiki link (a page name in double square brackets) whose page does not exist and lists
   it on the board under `not-written`, with the pages that link to it. A page that is
   only proposed in a pull request cannot be found this way and is not listed.

The statuses the script accepts are `stale`, `needs-revision`, `needs-review`, `stub`,
`draft` and `understood` ([L33](https://github.com/opherdonchin/MotorAdpatationSBI/blob/eb5e66b/.github/skills/scripts/wiki_status.py#L33)).
`needs-revision` (added in [pull request #27](https://github.com/opherdonchin/MotorAdpatationSBI/pull/27)) marks a page that was read
and did not do its job; the script treats it like any other status.

Why count lines, when a smarter measure is possible? It is simple and visible. The
number appears on the Status board, so the reviewer can judge for themselves.

### `session_context.sh`

It is a plain sequence of sections, each of which prints something and tolerates failure
([L14-L65](https://github.com/opherdonchin/MotorAdpatationSBI/blob/1534c15/.github/skills/scripts/session_context.sh#L14-L65)). A missing tool or no network must never stop
a session from starting, which is why GitHub calls have a ten-second limit and a
fallback message ([L38-L50](https://github.com/opherdonchin/MotorAdpatationSBI/blob/1534c15/.github/skills/scripts/session_context.sh#L37-L50)) and the script always exits
with 0.

"Commits since the journal was updated" ([L28-L33](https://github.com/opherdonchin/MotorAdpatationSBI/blob/1534c15/.github/skills/scripts/session_context.sh#L28-L33)) is
how an unrecorded milestone is caught: it lists commits made after the last commit that
touched `docs/journal/`.

The wiki section ([L52-L65](https://github.com/opherdonchin/MotorAdpatationSBI/blob/1534c15/.github/skills/scripts/session_context.sh#L52-L65)) first pulls the wiki, so
that pages edited in the browser are picked up, then reports anything not committed or
pushed, then runs `wiki_status.py` in report-only mode.

### `.claude/settings.json`

Three hooks ([L3-L34](https://github.com/opherdonchin/MotorAdpatationSBI/blob/1534c15/.claude/settings.json#L3-L34)):

- **Session start, resume or clear:** run `session_context.sh`. Claude Code places
  what it prints in the agent's context. The agent does not speak first; the orientation
  appears when the reviewer sends a message.
- **Before compaction:** print a line asking the summary to keep unrecorded milestones.
- **After compaction:** print a line reminding the agent to record them.

A hook cannot make the agent do work, which is why there are two compaction hooks and
not one "update the journal before compacting" hook.

## How it fits the larger project

These files serve the side project in the plan: keeping the reviewer on top of the
work. The rules they support are in
[docs/process.md](https://github.com/opherdonchin/MotorAdpatationSBI/blob/main/docs/process.md)
(*Understanding map* and *How the tooling works*). The `orient` skill uses the
snapshot; the `understood` and `digest` skills run `wiki_status.py`. Nothing in the
scientific code depends on them.

## Invariants and pitfalls

- **The header table is an interface.** The script, the page templates and
  `docs/process.md` must agree on the field names (`Kind`, `Status`, `Covers`,
  `As of`) and on the list of statuses. Change them together.
- **`As of` must be a commit on `main`.** A branch commit can disappear from the
  local clone, and the page is then reported as a problem.
- **The comparison uses `origin/main` as last fetched.** If the local clone has not
  fetched recently, the report is about an older `main`.
- **`session_context.sh` must never fail or hang.** Any new section needs a timeout
  and a fallback, or it can block every session start.
- **The staleness threshold is arbitrary.** A code page becomes `stale` once more than
  10 lines of the files it covers have changed since its `As of` commit (see 'staleness rule' above; 10 is the default of the script's `--threshold` option). The number was
  chosen without data; expect to tune it.
- **The compaction hooks are untested in a live compaction,** and whether the
  pre-compaction line affects the summary is unknown.
- **Hooks are Claude Code only.** Other agents get the skills but not the automatic
  session start; they have to run the script themselves, as the `orient` skill says.
