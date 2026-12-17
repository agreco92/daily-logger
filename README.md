# daily-logger

Automated daily project logger using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI. Runs unattended (e.g. via cron), analyzes your git history, reads output documents, selects figures, and writes a structured report — either as a **Notion page** or a **local markdown file**.

## Human summary

### What is it?

An automated tool to generate daily reports (including figures!) on any project you're working on. It works by looking at recent git commits and selected subfolders, then prompting Claude to analyze them and extract relevant progress. Works with Notion too!

### Why should I use it?

I did this for myself, since I typically end my days by trying "just another thing" until time runs out and I don't spend enough time to write proper reports. This tool takes care of the reporting for me and helps me keep the thread on many projects at the same time.

### How does it work?

The core logic lives in the `daily-logger` shell script. On each run it (1) computes the diff since the last `auto-log` commit tag — and hands it to Claude along with any recently-changed files in your configured subfolders, (2) lets Claude analyze everything, write the report, then (3) tags the new commit with a fresh `auto-log` tag so the next run resumes from here.

Additionally, the commit tag is also used to retrieve figures from `FIGURES_DIR`and additional docs from `SCAN_DIR`to enrich context for Claude to run the analysis!

Configuration is in two bash files:
- (All projects) `config.conf`contains parameters for Claude, Notion and git 
- (Project-specific) `.daily_logger.conf` sits in the project directory and contains project specific info such as figure directories and additional folders to scan when writing the report.
### How it looks like (in my Notion)

<video src="https://github.com/user-attachments/assets/7fdbb01c-2e7b-432e-8a8a-405b3921ae53" controls width="100%"></video>

## Less-human but in-depth guide
### Quick Start

#### 1. Clone and configure

```bash
git clone https://github.com/agreco92/daily-logger.git ~/.local/share/daily-logger
# or wherever you prefer — the scripts resolve paths relative to themselves
```

Copy the example config and edit it:

```bash
cp config.example.conf config.conf
```

```bash
PROJECTS_ROOT="$HOME/projects"
LOG_DIR="$HOME/.local/share/daily-logger/logs"

# Output mode: "notion" or "markdown"
OUTPUT_MODE="notion"

# Only needed for Notion mode
NOTION_API_KEY_FILE="$HOME/.config/notion/autologger.env"
```

For **markdown mode**, that's all you need. For **Notion mode**, also create your API key file:

```bash
mkdir -p ~/.config/notion
echo 'NOTION_AUTOLOGGER_API="ntn_..."' > ~/.config/notion/autologger.env
chmod 600 ~/.config/notion/autologger.env
```

#### 2. Add a project

```bash
./daily-logger --init ~/projects/my_project
```

Then edit the generated `.daily_logger.conf`:

```bash
PROJECT_NAME="My Project"
FIGURES_DIR="figures"
SCAN_DIRS="docs logs/reports"   # dirs to read for enriching the report (optional)

# Notion settings (only needed if OUTPUT_MODE="notion")
NOTION_DB_ID="your-data-source-uuid"
NOTION_PROJECT_URL="https://www.notion.so/your-project-page-id"  # optional
```

#### 3. Run

```bash
# Single project
./daily-logger --project ~/projects/my_project

# All configured projects
./daily-logger --all

# Dry run — see the rendered prompt
./daily-logger --test ~/projects/my_project

# List configured projects
./daily-logger --list
```

#### 4. Schedule with cron (optional)

```cron
15 3 * * * /path/to/daily-logger/daily-logger --all >> /path/to/logs/cron.log 2>&1
```

### How It Works

```
cron (3:15 AM)
  └─ daily-logger --all
       └─ for each .daily_logger.conf:
            ├─ resolve baseline (last auto-log tag → HEAD~N → first commit)
            ├─ [AUTO_COMMIT=true] git add -A + commit "[AUTO LOG] YYYY-MM-DD"
            ├─ render prompt (BASE_COMMIT, BASE_TS, project config)
            └─ claude -p --model opus
                 ├─ amend commit message to a descriptive summary
                 ├─ git diff BASE_COMMIT..HEAD analysis
                 ├─ read SCAN_DIRS files modified since BASE_TS
                 ├─ find figures modified since BASE_TS (max 5)
                 └─ write report (Notion page or local markdown)
            └─ place auto-log/<timestamp> tag on HEAD
```

The shell script orchestrates; Claude does the analysis. Each project gets a structured report with:

- **Analysis Progress** — lab-notebook-style summary of what moved forward
- **Key Code Changes** — important diff blocks
- **Changes Summary** — table of modified files
- **Figures** — uploaded to Notion with captions, or embedded as image links in markdown

### Output Modes

#### Notion mode (`OUTPUT_MODE="notion"`)

Creates a page in your Notion AutoLogs database with structured content and uploads up to 5 figures via the Notion file upload API. Requires the Notion MCP server configured in Claude Code and an API key.

#### Markdown mode (`OUTPUT_MODE="markdown"`)

Writes a local markdown file to `{LOG_DIR}/{PROJECT_NAME}_{DATE}.md` with embedded figure paths. No external services needed — just Claude Code and git.

### Files

| File | Purpose |
|---|---|
| `daily-logger` | Main orchestrator. Finds projects, renders prompts, invokes Claude. |
| `elabftw-upload` | Publishes a markdown report to eLabFTW as an experiment (optional). |
| `notion-upload-figure` | Uploads PDFs/images to Notion via the file upload API (Notion mode only). |
| `prompt.md` | Prompt template for Notion mode. |
| `prompt-markdown.md` | Prompt template for markdown mode. |
| `config.example.conf` | Example global config — copy to `config.conf` and edit. |
| `<project>/.daily_logger.conf` | Per-project config (name, figures dir, Notion IDs). |

### eLabFTW publishing (optional, markdown mode)

Set `ELABFTW_PUBLISH="true"` in `config.conf` to publish each markdown report as an eLabFTW experiment after the run. `elabftw-upload` creates one experiment per report through the eLabFTW API v2:

- title from the report heading, Markdown body
- tags `daily-log` and the project name
- local figures the report links to are attached as files

Create a Read/Write API key in eLabFTW (Settings > API keys) and store it on the host:

```bash
mkdir -p ~/.config/elabftw
printf 'ELABFTW_URL=https://elabftw.example.org\nELABFTW_API_KEY=...\n' > ~/.config/elabftw/elabftw.env
chmod 600 ~/.config/elabftw/elabftw.env
```

A `<report>.elabftw` file next to each report stores the experiment id, so a rerun updates that experiment instead of creating a second one. Publish a single report by hand with `./elabftw-upload <report.md> <project_name> [project_dir]`.

### Notion Setup

Only needed if `OUTPUT_MODE="notion"`. You need:

**1. AutoLogs database** with these properties:
- `Name` (title) — filled with `"ProjectName — YYYY-MM-DD"`
- `Date` (date)
- `Project(s)` (relation to your Projects database — optional)

**2. Notion API integration** — create an internal connection at [developers.notion.com](https://developers.notion.com/guides/get-started/quick-start), grab the token from the Configuration tab, then share your AutoLogs database with it (`•••` → Add connections). Store the token in the file set by `NOTION_API_KEY_FILE` in `config.conf`:
```bash
echo 'NOTION_AUTOLOGGER_API="ntn_..."' > ~/.config/notion/autologger.env
chmod 600 ~/.config/notion/autologger.env
```

**3. Find your `NOTION_DB_ID`** — this is the **data source UUID**, not the database URL ID (they differ). In Notion: open your AutoLogs database → `•••` → **Manage data sources** → copy the UUID. See [working with databases](https://developers.notion.com/guides/data-apis/working-with-databases) for details.

**4. Notion MCP server** configured in Claude Code (provides `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page` tools).

### Per-Project Configuration

The `.daily_logger.conf` file is a shell-sourceable config:

```bash
# Required
PROJECT_NAME="Gata4KO"
FIGURES_DIR="figures"

# Optional
SCAN_DIRS="docs"
AUTO_COMMIT="true"       # set to false to skip auto-committing unsaved changes

# Notion mode only (required if OUTPUT_MODE="notion")
NOTION_DB_ID="uuid-here"
NOTION_PROJECT_URL="https://www.notion.so/..."  # optional
```

`SCAN_DIRS` accepts space-separated paths (relative to project root or absolute). Claude reads the contents of files modified since the last `auto-log` tag to extract results and conclusions that supplement the git diff. `FIGURES_DIR` uses the same time window but is for figure selection only — files are embedded/uploaded, not read as text.

### Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (`claude -p`)
- `git`

For Notion mode additionally:
- Notion API key with read/write access
- Notion MCP server configured in Claude Code
- `curl`, `python3`

### Troubleshooting

**Logger runs but creates no report** — Check the project log file. If there are no git changes AND no new figures, the logger skips report creation by design.

**Figure upload fails (Notion mode)** — Verify your API key is valid and the integration is shared with the AutoLogs database. Files must be under 20MB.

**Cron doesn't run** — Check `crontab -l`. Ensure `claude` is in PATH for the cron environment.

### License

MIT

## Next steps:
- Summary for Notion database
- Flexible reporting structure included in project configuration (just need to edit the prompt)
- (Initial) project summary: to clarify project context for ongoing projects, I need to add a project summary that explains the project and its key aspects, goal etc. 