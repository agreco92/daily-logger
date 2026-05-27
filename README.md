# daily-logger

Automated daily project logger using [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI and the Notion API. Runs unattended (e.g. via cron), analyzes your git history, reads output documents, selects figures, and creates a structured Notion page — like a lab notebook entry written by an AI.

## Quick Start

### 1. Clone and configure

```bash
git clone https://github.com/AlGreco92/daily-logger.git ~/.local/share/daily-logger
# or wherever you prefer — the scripts resolve paths relative to themselves
```

Edit `config.conf` to match your setup:

```bash
PROJECTS_ROOT="$HOME/projects"
LOG_DIR="$HOME/.local/share/daily-logger/logs"
NOTION_API_KEY_FILE="$HOME/.config/notion/autologger.env"
MODEL="opus"
```

Create your Notion API key file (permissions 600):

```bash
mkdir -p ~/.config/notion
echo 'NOTION_AUTOLOGGER_API="ntn_..."' > ~/.config/notion/autologger.env
chmod 600 ~/.config/notion/autologger.env
```

### 2. Add a project

```bash
./daily-logger --init ~/projects/my_project
```

Then edit the generated `.daily_logger.conf`:

```bash
PROJECT_NAME="My Project"
FIGURES_DIR="figures"
SCAN_DIRS="docs logs/reports"   # dirs to read for enriching the report (optional)
NOTION_DB_ID="your-data-source-uuid"
NOTION_PROJECT_URL="https://www.notion.so/your-project-page-id"  # optional
```

### 3. Run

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

### 4. Schedule with cron (optional)

```cron
15 3 * * * /path/to/daily-logger/daily-logger --all >> /path/to/logs/cron.log 2>&1
```

## How It Works

```
cron (3:15 AM)
  └─ daily-logger --all
       └─ for each .daily_logger.conf:
            ├─ render prompt template
            └─ claude -p --model opus
                 ├─ git add -A + commit (prefixed [DAILY LOG])
                 ├─ git diff analysis
                 ├─ read SCAN_DIRS outputs
                 ├─ find figures modified in last 24h
                 ├─ create Notion page
                 └─ upload figures via Notion API
```

The shell script orchestrates; Claude does the analysis. Each project gets a structured Notion page with:

- **Analysis Progress** — lab-notebook-style summary of what moved forward
- **Key Code Changes** — important diff blocks
- **Changes Summary** — table of modified files
- **Figures** — uploaded with scientific captions (max 5)

## Files

| File | Purpose |
|---|---|
| `daily-logger` | Main orchestrator. Finds projects, renders prompts, invokes Claude. |
| `notion-upload-figure` | Uploads PDFs/images to Notion via the file upload API. |
| `prompt.md` | Prompt template with `{PLACEHOLDERS}` filled from each project's config. |
| `config.conf` | Global settings: paths, model, allowed tools. |
| `<project>/.daily_logger.conf` | Per-project config (name, figures dir, Notion IDs). |

## Notion Setup

You need two things:

**1. AutoLogs database** with these properties:
- `Name` (title) — filled with `"ProjectName — YYYY-MM-DD"`
- `Date` (date)
- `Project(s)` (relation to your Projects database)

**2. Notion API integration** ([create one here](https://www.notion.so/profile/integrations)):
- "Read & Write" content capabilities
- Shared with the AutoLogs database
- API key stored in the file pointed to by `NOTION_API_KEY_FILE` in `config.conf`

To find your `NOTION_DB_ID`, open your database in Notion and use the Notion API or MCP tools to find the `collection://` data source UUID.

## Per-Project Configuration

The `.daily_logger.conf` file is a shell-sourceable config:

```bash
# Required
PROJECT_NAME="Gata4KO"
FIGURES_DIR="figures"
NOTION_DB_ID="uuid-here"

# Optional
SCAN_DIRS="docs"
NOTION_PROJECT_URL="https://www.notion.so/..."
```

`SCAN_DIRS` accepts space-separated paths (relative to project root or absolute). Claude reads the contents of new/modified files in these directories to extract results and conclusions that supplement the git diff. This is separate from `FIGURES_DIR`, which is only used for figure selection and upload.

## Requirements

- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) (`claude -p`)
- Notion API key with read/write access
- `curl`, `python3`, `git`
- Notion MCP server configured in Claude Code (for `notion-search`, `notion-fetch`, `notion-create-pages`, `notion-update-page`)

## Troubleshooting

**Logger runs but creates no Notion page** — Check the project log file. If there are no git changes AND no new figures, the logger skips page creation by design.

**Figure upload fails** — Verify your API key is valid and the integration is shared with the AutoLogs database. Files must be under 20MB.

**Cron doesn't run** — Check `crontab -l`. Ensure `claude` is in PATH for the cron environment.

## License

MIT
