# daily-logger — working notes

[README.md](README.md) covers what the tool is and how to use it. This file holds
the things that are not obvious from the code, plus whatever is currently open.

## Install layout (matters)

`~/.local/bin/daily-logger` is a **symlink** into this repo, and the script
resolves `config.conf`, `prompt.md` and `notion-upload-figure` via
`readlink -f "$0"`. Two consequences:

- The **checked-out branch is what runs**, including from cron. Checking out a
  different branch silently changes tonight's behaviour.
- If the PATH entry is ever a stale *copy* instead of a symlink, runs use old
  logic and edits here appear to do nothing. Re-link with
  `ln -sf ~/projects/daily-logger/daily-logger ~/.local/bin/daily-logger`.

## Gotchas that have already bitten

**`claude -p` reads stdin.** `run_project` is called from a `while read` loop fed
by a here-string of the config list, so without `< /dev/null` on the claude call
it eats the remaining lines and `--all` silently stops after the first project.
This ran undetected for 37 nights: cron logs read `Found configs: 4` then
`Done: 1/1 succeeded`, and only Gata4KO (alphabetically first) was ever logged.
Any new subprocess added inside that loop needs the same treatment.

**`$HOME` is shared across beast and beauty (CephFS), but the Notion MCP server
is named differently on each.** beauty uses the Notion plugin
(`mcp__plugin_Notion_notion__notion-*`), beast a manually added server
(`mcp__notion__notion-*`). `--allowedTools` hardcodes those names, and a mismatch
fails **silently** (exit 0, nothing written). `ALLOWED_TOOLS_NOTION` therefore
lists **both** variants; allow-listing a tool that does not exist on a host is a
no-op. Re-derive from `claude mcp list`, not the README, if a Claude Code update
renames the server again, and add rather than replace.

**The AutoLogs data source has no `Project(s)` relation.** Its schema is only
`Name` (title), `Date` (date), `Notion Summary` (rich_text), confirmed against
the API under both `2022-06-28` and `2025-09-03`. `prompt.md` still asks for a
`Project(s)` property; Claude works around it by omitting the property, but the
prompt is wrong and worth fixing. `NOTION_PROJECT_URL` in a project config is
consequently decorative at present.

**`NOTION_DB_ID` is the data source UUID, not the database URL id.** For the
shared AutoLogs DB those are `329d3917-0814-80a4-a117-000bf25bbe79` (data source,
what goes in the config) and `329d3917-0814-8012-9b28-ed24c4ff4c8b` (database).

**Two Notion credentials, different jobs.** The MCP connector (OAuth, per host)
creates and edits pages. `notion-upload-figure` uses a separate internal
integration token from `~/.config/notion/autologger.env` and only attaches files
to an existing page. The integration must be shared with each database it
touches (`•••` > Add connections); the `Projects` DB was added on 2026-07-20.

## Open right now

**Notion OAuth is broken on beauty.** `claude mcp list` reports
`plugin:Notion:notion ... Needs authentication`. It last worked on 2026-07-18
(see `Gata4KO_2026-07-18.log`, which created a page). Re-authenticating fails
because the callback is served on beauty while the browser is on the laptop, so
`localhost` resolves to the wrong machine; `ssh -L <port>:localhost:<port> beauty`
matching the `redirect_uri` port is the usual fix but did not work in practice.
**Until this is fixed every Notion-mode run burns opus tokens and writes
nothing.** Markdown mode (`OUTPUT_MODE="markdown"`) needs no token or MCP and is
the fallback.

**The nightly cron is DISABLED** (2026-07-20), to stop it burning opus tokens
while Notion cannot be written to. The line is commented out in
`~/backup/greco.crontab` and the change is installed. Re-enable by uncommenting
it and running `crontab ~/backup/greco.crontab`; confirm with `crontab -l`. The
03:00 home backup and its weekly log prune are untouched and still running.

Do not re-enable before the OAuth issue above is resolved: the `--all` fix means
a run now covers 5 projects rather than 1, so a broken night costs five times
what it used to.

**Branch `fix/all-loop-and-list` is unmerged** (commit `1d23153`, on top of
`6f0f885`). It carries the two bug fixes above plus `--date YYYY-MM-DD` and
`PROMPT_FILE`. Merge to master when happy, or a later `git checkout master`
reverts the fixes for cron too.

**lab_atlas is onboarded but mid-backfill**, see below.

## The lab_atlas historical backfill (paused)

`~/projects/lab_atlas` had no git repo. Its history was reconstructed as 7 dated
commits (2026-07-07 to 07-19) plus an empty root commit so day one is diffable,
from the dated `notebook.md` entries (code and docs) and file mtimes (figures).
Branch `full-history` on that repo is the safety ref.

**The hard limitation:** file *content* is final-state, because no earlier content
exists to recover. Only *when* each file appeared is accurate. The 2026-07-07
scaffold commit already contains `datasets: [... "nicd_cdaa"]` and a comment
reading "COMPOSITE batch (decided 2026-07-19)". A diff-driven report for an early
day therefore attributes twelve days of later decisions to day one, which is why
the first replay run correctly refused to write a page.

The fix (implemented, never run) is `PROMPT_FILE` pointing at
`~/.local/share/daily-logger/lab_atlas-backfill-prompt.md`, which makes the
per-day `notebook.md` entries the authority and demotes the diff to "which
artifacts appeared". `notebook.md` *is* reconstructed correctly per day and has
zero forward references.

Replaying a day means walking HEAD forward, which needs mtime restamping after
each `git reset --hard` (reset sets mtimes to checkout time, and figure selection
is `find -newermt <baseline>` with no upper bound, so unstamped files leak into
every earlier day). Everything needed lives in
`~/.local/share/daily-logger/lab_atlas-backfill/`:

| file | role |
|---|---|
| `build_manifest.py` | assigns every file to a day, code by narrative, figures by mtime |
| `day_manifest.tsv` | the resulting `day<TAB>path` assignment, 125 entries |
| `replay_commits.py` | builds the 7 dated commits and the truncated `notebook.md` |
| `replay_step.py` | moves HEAD to one day and restamps mtimes, run before each logger pass |
| `lab_atlas.daily_logger.conf.bak` | the config as it stood mid-backfill |

The prompt itself is `~/.local/share/daily-logger/lab_atlas-backfill-prompt.md`.
Keep it and `.daily_logger.conf` **outside** the tracked tree during a replay, or
`reset --hard` removes them mid-run. The per-day loop is:
`replay_step.py <day>` then `daily-logger --date <day> --project ~/projects/lab_atlas`.

**To abandon the backfill and go back to normal operation**, in
`~/projects/lab_atlas/.daily_logger.conf` set `AUTO_COMMIT="true"` and delete the
`PROMPT_FILE` line.

## Conventions

- Cron is system `crontab`, managed in `~/backup/greco.crontab`; reinstall the
  whole file with `crontab ~/backup/greco.crontab`. `\%` must be escaped there.
  Cron needs `claude` on PATH, which is why the script prepends `~/.local/bin`.
  Edit the master file and reinstall, never `crontab -e`, or the next reinstall
  silently reverts the edit. The daily-logger entry is currently commented out.
- Validate config changes with `daily-logger --test <project>` (renders the
  prompt, no Claude and no Notion calls) before spending a real run.
- Real runs have side effects worth stating up front: `git add -A` of the whole
  working tree, opus token spend per project, and Notion writes.
