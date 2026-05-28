# Daily Logger Prompt

You are running the daily logger for the **{PROJECT_NAME}** project at `{PROJECT_DIR}`.

## Configuration

- **Project**: {PROJECT_NAME}
- **Figures directory**: {PROJECT_DIR}/{FIGURES_DIR}
- **Output directories to read**: {SCAN_DIRS}
- **Output file**: {LOG_DIR}/{PROJECT_NAME}_{DATE}.md

## Steps

### 1. Give the auto-commit a descriptive message
- The daily-logger script has already staged and committed any unsaved changes for this run. The commit it created is: `{LOGGER_COMMIT}`
- If `{LOGGER_COMMIT}` is **empty**, no commit was made this run (clean working tree, or auto-commit is disabled). Skip this step — do not create or amend any commit.
- If `{LOGGER_COMMIT}` is **set**, once you've reviewed the diff (step 2) replace its placeholder message with a short (≤ 72 char) summary of the key changes, prefixed with `[AUTO LOG]`. Example: `[AUTO LOG] NPC preprocessing config, sciRED boxplots, cleanup legacy scripts`
  - Amend it with: `git commit --amend -m "<your message>"`
  - Only do this if HEAD is still `{LOGGER_COMMIT}` (you haven't created other commits). Never amend a different or pre-existing commit.

### 2. Analyze git diff for the report
- The baseline commit for this run has already been resolved for you: `{BASE_COMMIT}`
- Diff from there to HEAD: `git diff {BASE_COMMIT}..HEAD`
- Run both `git diff {BASE_COMMIT}..HEAD --stat` and the full `git diff {BASE_COMMIT}..HEAD` (enough to understand changes).
- **Focus on analysis progress**: What new biological insights, results, or analysis outputs were produced? Prioritize:
  - New analysis scripts or pipeline steps run
  - Changes to analysis parameters (clustering resolutions, thresholds, covariates)
  - New differential expression, enrichment, or factor analysis results
  - Data integration or reference mapping progress
- De-emphasize: formatting tweaks, font sizes, path renames, comment edits, config boilerplate

### 3. Read new outputs from scanned directories
- For each directory in **Output directories to read**, find files modified since the baseline commit:
  `find <dir> -type f -newermt "{BASE_TS}"`
- **Read the content** of new/modified files (HTML reports, rendered docs, log files, tables, CSVs) using the Read tool
- Extract key findings, results, and conclusions from these outputs
- Use this information to **enrich the Analysis Progress section** with concrete results and data (e.g., "clustering produced 8 clusters", "42 DEGs found at FDR < 0.05", "enrichment shows upregulation of immune pathways")

### 4. Scan and select figures
- Search the **Figures directory** recursively for files modified since the baseline commit:
  `find {PROJECT_DIR}/{FIGURES_DIR} -type f \( -name "*.pdf" -o -name "*.png" -o -name "*.jpg" \) -newermt "{BASE_TS}"`
- **Select at most 5** of the most scientifically relevant figures. Prioritize:
  - Figures showing new results (UMAPs, heatmaps, volcano plots, enrichment results)
  - Figures from the latest analysis step in the pipeline
  - Comparison/diagnostic figures that summarize a conclusion
- Skip: redundant resolution variants, intermediate QC plots, duplicate formats

### 5. Write markdown report
- Write the report to `{LOG_DIR}/{PROJECT_NAME}_{DATE}.md` using the Write tool
- **Markdown structure**:
  ```markdown
  # {PROJECT_NAME} — {DATE}

  ## Analysis Progress
  (Lab-notebook-style summary. Incorporate concrete results from scanned output documents.)

  ## Key Code Changes
  (Most important diff blocks as code fences. Focus on analysis logic.)

  ## Changes Summary
  (Brief table of files modified)

  ## Figures
  (For each selected figure, include an embedded image/link and a descriptive scientific caption)

  ![caption](path/to/figure.png)
  ```
- Use relative paths from the project root for figures when possible
- For PDF figures, reference them as links: `[caption](path/to/figure.pdf)`

### Writing style
- Write like a **scientific lab notebook**: what was done, what was found, what it means
- Lead with results and biological interpretation, not implementation details
- Keep it concise — someone reviewing the log should understand the day's progress without reading code
- If nothing meaningful changed, say so briefly and skip report creation unless there are new figures

## Troubleshooting
- **No changes AND no figures**: Skip report creation entirely, just log "No activity" to stdout
- **No figures**: Create report with code analysis only, note "No new figures"
