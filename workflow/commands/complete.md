---
description: Complete a task/ticket with proper CHANGELOG and README updates
argument-hint: [ticket-id or description of completed work]
allowed-tools: Read, Write, Edit, Bash, Glob, Grep, AskUserQuestion
---

Complete the task: $ARGUMENTS

## Process

### Step 1: Get Accurate Current Date
**CRITICAL**: Always get the current date from the system, never assume:
```bash
date +%Y-%m-%d
```
Use this date for all CHANGELOG entries.

### Step 2: Mark Ticket Complete (if applicable)

If the argument looks like a ticket ID (e.g., `TICKET-98`, `ABC-12`, or any `PREFIX-NUMBER` pattern):

1. Search for a ticket tracking file (e.g., `docs/V1_TICKETS.md`, `docs/TICKETS.md`, or similar):
   ```bash
   # Look for ticket tracking files
   ls docs/*TICKET* docs/*ticket* 2>/dev/null
   ```

2. **Smoke test gate.** If the ticket's section contains an E2E / Integration /
   smoke testing section with unchecked items:
   - Check `.claude-local/SMOKE_TESTS.md` for an entry for this ticket ID.
   - If a **PASS** entry exists (or the smoke test was run earlier in this session),
     proceed — and honor its BLOCKED annotations in the next step.
   - If a **FAIL** entry is the latest result, stop and tell the user to resolve the
     failures (or re-run `/smoke-test`) before completing.
   - If there is **no entry**, ask via AskUserQuestion:
     - **"Run /smoke-test first (Recommended)"** — stop here; the user runs
       `/smoke-test <ticket-id>` and re-invokes `/complete` after it passes
     - **"Complete anyway — check all boxes"** — user asserts the testing was done;
       proceed normally
     - **"Complete ACs only — leave testing boxes unchecked"** — mark acceptance
       criteria but leave the E2E/smoke checkboxes for a later QA pass

3. If the ticket file was found, mark the ticket's checkboxes complete per the gate outcome:
   - Find lines matching `- [ ]` under the ticket's section
   - Replace `- [ ]` with `- [x]` for that ticket's criteria
   - **Except items recorded as BLOCKED** in the smoke test results: leave those
     `- [ ]` and append ` — BLOCKED: <reason> (smoke test YYYY-MM-DD)` so the open
     box is self-explanatory
   - Do NOT modify checkboxes belonging to other tickets

4. If no ticket file is found, skip this step silently.

### Step 3: Gather Context
1. Read the current version from `package.json` or `pyproject.toml`:
   ```bash
   # For Node.js
   cat package.json | grep '"version"' | head -1
   
   # For Python
   cat pyproject.toml | grep 'version' | head -1
   ```

2. Read the current CHANGELOG.md to understand the format and latest entry

3. Summarize what was accomplished in this task

### Step 4: Evaluate Version Bump

**Analyze commits since the last version tag to determine if a version bump is warranted.**

1. Find the latest version tag and list commits since then:
   ```bash
   # Get latest version tag
   git tag --sort=-v:refname | head -1

   # List commits since that tag
   git log $(git tag --sort=-v:refname | head -1)..HEAD --oneline
   ```

2. Classify the changes by examining commit prefixes:
   - `feat(...)` → **minor** bump (new functionality)
   - `fix(...)` → **patch** bump (bug fix)
   - `refactor(...)`, `test(...)`, `docs(...)`, `chore(...)` → **no bump** (internal-only changes)

3. Determine the suggested bump level:
   - If ANY `feat` commits exist → suggest **minor** (0.0.X → 0.0.X+1 in pre-1.0, or 0.X.0 → 0.X+1.0 post-1.0)
   - Else if ANY `fix` commits exist → suggest **patch**
   - Else (only chore/test/docs/refactor) → suggest **no bump** (append to current version entry)

4. **Ask the user to confirm** using AskUserQuestion with these options:
   - **"Bump to [suggested version]"** — Apply the suggested bump
   - **"Bump [alternative]"** — e.g., if suggesting minor, offer patch as alternative
   - **"No bump (append to current entry)"** — Skip version bump, add to existing CHANGELOG entry

   Include the commit summary in the question description so the user can make an informed decision.

5. If bumping:
   - Update the `VERSION` file (if it exists)
   - Update `pyproject.toml` version field (if it exists)
   - These version file changes will be committed by the user later (or by `/commit`)

### Step 5: Determine CHANGELOG Action

**Based on the version decision from Step 3:**

- If **version was bumped** (new version > latest CHANGELOG version):
  → **CREATE** a new entry at the top with the new version

- If **no bump** (current version == latest CHANGELOG version):
  → **UPDATE** the existing entry (add to the appropriate section)

- If no CHANGELOG.md exists:
  → **CREATE** the file with proper format

### Step 6: Update CHANGELOG.md

Use this format (Keep a Changelog style):

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [X.Y.Z] - YYYY-MM-DD

### Added
- New feature description

### Changed
- Change description

### Fixed
- Bug fix description

### Removed
- Removed feature description

### Security
- Security fix description

### Deprecated
- Deprecated feature description
```

**Rules:**
- Use the ACTUAL current date from `date +%Y-%m-%d`
- Only include sections that have entries (don't add empty sections)
- Each entry should be a complete, understandable sentence
- Reference ticket/issue IDs if provided
- Be specific about what changed and why

### Step 7: Evaluate README Updates

Check if README.md needs updates for any of these:
- [ ] New features that users need to know about
- [ ] Changed API or CLI commands
- [ ] New dependencies or requirements
- [ ] Updated installation instructions
- [ ] New configuration options
- [ ] Changed environment variables

**Only update README if the changes are user-facing.**

### Step 8: Update STANDUP.md (if exists)

If `.claude-local/STANDUP.md` exists, add the completed task to the "Completed" section:

```bash
ls .claude-local/STANDUP.md 2>/dev/null
```

If found, add a line to the "## Completed" section:
```markdown
- [x] Complete: [ticket-id or task description]
```

Group intelligently with existing entries if they're related to the same ticket/feature.

### Step 9: Sweep Consumed Plan and Walkthrough Files (ticket IDs only)

`/implement` deletes its plan only after every phase succeeds, so plans from runs with a failed, skipped, manual, or multi-session phase — and plans executed without `/implement` — are left behind. `/walkthrough` writes its explanation of the branch to `~/.claude/walkthroughs/` and leaves it for the developer to read. The ticket is complete now, so both are consumed. Skip this step when no ticket ID was given.

Both directories are shared by every project, so match on the ticket ID in the file's title line (`/blueprint` writes `# <TICKET-ID>: <Title>`; `/walkthrough` writes `# Walkthrough: <branch> → <base> — <TICKET-ID>`), never on age or recency:

```bash
ID="<TICKET-ID>"
for f in ~/.claude/plans/*.md ~/.claude/walkthroughs/*.md; do
  [ -e "$f" ] || continue
  head -1 "$f" | grep -qE "^# (.*[^A-Za-z0-9-])?${ID}([^A-Za-z0-9-]|$)" || continue
  case "$f" in */walkthroughs/*) kind=WALKTHROUGH;; *) kind=PLAN;; esac
  echo "$kind $f | $(head -1 "$f")"
  ls -d "${f%.md}"-* "$f".tmp.* 2>/dev/null | sed 's/^/  SIBLING /'
done
```

The token match keeps `PROJ-1` from matching `PROJ-12`. Siblings are the plan's companion files and directories (`<name>-audit/`, `<name>.md.tmp.*`).

- **No matches** → say so in the summary and move on.
- **Matches** → list each plan and walkthrough with its title and siblings, then ask via AskUserQuestion: **"Delete (Recommended)"** / **"Keep"**. On delete, `rm -r` exactly the listed paths. A walkthrough has no siblings and is deleted outright.
- **Shared plans** — if a title names other ticket IDs too (e.g. `# PROJ-13 ∥ PROJ-6 ∥ PROJ-7: ...`), the plan still serves the other tickets. Note which ones and default to **Keep** unless the user confirms they are all complete.

### Step 10: Archive the Ticket (ticket IDs, in projects that archive)

Run this step only when a ticket ID was given, Step 2 found the ticket in the tracking
file, and `docs/ARCHIVED_TICKETS.md` exists (the project keeps finished specs out of the
active backlog). Otherwise skip it silently: no archive file means the project does not
archive, and this command never creates one.

```bash
ls docs/ARCHIVED_TICKETS.md 2>/dev/null
```

When it applies, archive the ticket now, so the move lands in the same commit as the
CHANGELOG update. Follow the `/archive` procedure (`~/.claude/commands/archive.md`)
for the same ticket ID, Steps 2 to 9, with these differences:

- **Skip its Step 4** (the "is it complete?" question). Step 2 of this command has just
  marked the ticket complete; boxes left open as `BLOCKED` are allowed.
- **Its Step 8 is report-only here.** Check the issue's state and report it, but do not
  ask to close it and do not close it: at this point the branch has no PR yet, so an
  open issue is expected. Report "left open; close it after the merge (or the PR closes
  it)".
- **Its Step 9 report** goes into this command's summary (the "Ticket Archived" block)
  instead of being printed on its own.

If the archive procedure stops (ticket found more than once, a section with no clear
end), report why under "Ticket Archived", leave both files as they were, and finish the
remaining steps: the ticket is still complete, and `/archive <ticket-id>` can be run by
hand once the file is fixed.

### Step 11: Output Summary

```markdown
## Task Completed ✓

### Summary
[What was accomplished]

### Ticket Updated
- [Yes (ticket ID, file path) / No / N/A — no ticket ID provided]

### Version Bump
- Previous: [X.Y.Z]
- New: [X.Y.Z+1] (or "No bump — appended to existing entry")
- Files updated: [VERSION, pyproject.toml, etc.]

### CHANGELOG Updated
- Version: [X.Y.Z]
- Date: [YYYY-MM-DD]
- Sections modified: [Added/Changed/Fixed/etc.]

### README Updated
- [Yes/No]
- Changes: [What was updated, if any]

### STANDUP.md Updated
- [Yes/No - depending on if .claude-local exists]

### Plan and Walkthrough Files
- [Deleted: paths / Kept: paths (reason) / None found for TICKET-ID / N/A — no ticket ID]

### Ticket Archived
- [Yes: TICKETS.md lines N-M → docs/ARCHIVED_TICKETS.md; X active / Y archived; issue #N <state> / Not archived: <reason> / N/A — project has no docs/ARCHIVED_TICKETS.md / N/A — no ticket ID]

### Files Changed
- [List of files modified during this task]

### Next Steps
- `/commit` (the archive move, when one was made, is unstaged alongside the CHANGELOG update)
- Close the linked issue after the merge if no PR closes it
- [Any follow-up tasks or considerations]
```

## Examples

### Example 1: Feature ticket (bump suggested)
```
Current version: 0.0.8
Latest CHANGELOG entry: ## [0.0.8] - 2026-02-26
Commits since v0.0.8 tag: feat(PROJ-9): Add Lambda handler stubs...

Analysis: feat commits found → suggest bump to 0.0.9
User confirms → bump VERSION + pyproject.toml → create new ## [0.0.9] entry
```

### Example 2: Bug fix only (patch bump)
```
Current version: 1.2.3
Latest CHANGELOG entry: ## [1.2.3] - 2026-01-05
Commits since v1.2.3 tag: fix(BUG-42): Resolve auth timeout...

Analysis: fix commits only → suggest bump to 1.2.4
User confirms → bump → create new ## [1.2.4] entry
```

### Example 3: Internal-only changes (no bump)
```
Current version: 0.0.8
Latest CHANGELOG entry: ## [0.0.8] - 2026-02-26
Commits since v0.0.8 tag: test(PROJ-9): Add tests, chore: Fix typo

Analysis: only test/chore commits → suggest no bump
User confirms → append to existing ## [0.0.8] entry
```

### Example 4: No CHANGELOG
```
Action: Create CHANGELOG.md with header and first entry
```
