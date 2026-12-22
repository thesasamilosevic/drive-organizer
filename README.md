# Drive Organizer V4

Google Drive organization built on Google Apps Script. Claude makes the sorting calls in a normal Claude chat. The script does the scanning and the moving. It runs inside a Google Sheets spreadsheet: no servers, no installs, no API key.

## How it works

Think of a mailroom. The script is the clerk who empties every bag onto the table and later carries each letter to its shelf. Claude is the person who reads each letter and writes the shelf name on it. The clerk never guesses, and Claude never carries anything.

1. The script scans your Drive and lists every file and folder.
2. A sorting step (folders, files or the inbox) writes the items to the **CLAUDE_QUEUE** sheet, with a content preview for each, and stops.
3. You open Claude and say "sort my Drive queue". Claude reads the **CLAUDE_GUIDE** sheet (your pillars, allowed sub-folders and depth rules) and fills the answer columns through the Google Sheets connector.
4. You run the same step again. The script reads Claude's answers, checks each one, and builds the plan.
5. You review the plan. Nothing moves until you run the execute step.

## What it does

Scans your entire Drive, has Claude classify folders and files, and proposes a complete organization plan you review before anything moves. Every executed change is logged and reversible with one click.

- **Folders first.** Coherent folders (a shoot, a course, a client project) move intact as whole units, so your existing structure survives.
- **Content-aware classification.** The queue carries the first ~300 characters of Google Docs, Sheets and Slides, so Claude reads instead of guessing from file names.
- **Triage before filing.** Every file is sorted KEEP, DELETE-candidate or REVIEW. Deletion candidates are staged for your review, never auto-deleted.
- **Checked answers.** The script blocks master pillars, forces invented sub-folder names back to the pillar root, and routes anything below 60% confidence to a review folder.
- **Graduated confidence.** 85%+ proposals default to approved, 60 to 84% wait for your opt-in.
- **Undo Last Run.** Every move and rename is logged with a run ID. One menu click reverses the most recent execution.
- **Two rename modes.** Mechanical formatting fixes apply automatically. Vague names get listed for Claude to name, then go through an approval queue.
- **Duplicate detector.** Finds exact name and size matches plus "Copy of" patterns. Approved duplicates are staged for review, never deleted.
- **Post-run summary.** A branded handoff report showing what moved where, per-pillar counts, and the review-folder homework.
- **Inbox workflow.** Drop new files into a 0.3_TO_ORGANIZE folder. A weekly scan queues them for Claude and routes them once sorted.

## Setup

1. Create a Google Sheets spreadsheet named `DRIVE_ORGANIZER_CONTROL`.
2. Extensions → Apps Script → delete the placeholder → paste `drive-organizer-apps-script.gs`.
3. Save, reload the spreadsheet, and authorize when prompted.
4. Set your root folder from the menu: **Setup: Set Root Folder**. It is stored in user properties, so it survives script updates.
5. In Claude, turn on the Google Drive and Google Sheets connectors, and add the sorting rules in [`claude-sorting-rules.md`](claude-sorting-rules.md) as a skill or project instructions.
6. Run the passes in order from the **Drive Organizer** menu.

The script keeps three system folders at the top of your root: `0.1_NEEDS_REVIEW`, `0.2_PENDING_DELETION` and `0.3_TO_ORGANIZE`. Upgrading from an older version that used `0_NEEDS_REVIEW`, `00_PENDING_DELETION` and `TO_ORGANIZE`? Rename those three folders in Drive to the new names before your next run, or the script makes fresh ones beside them.

Full setup and client workflow instructions live in the deployment guide.

## Pass sequence

| Pass | What it does | Who decides |
|------|--------------|-------------|
| 1 | Full inventory scan | Script |
| 2A | Classify folders as intact units | Claude, through CLAUDE_QUEUE |
| 2B | Classify files (content-aware, triaged) | Claude, through CLAUDE_QUEUE |
| 2C | Build the organization plan | Script checks Claude's answers |
| 3 | Execute approved changes (logged for undo) | You approve, script moves |
| 4 | Rename: mechanical, plus names Claude suggests with approval | Script (Mode A), Claude (Mode B) |

Each Claude step runs twice: the first run fills the queue, the second run reads the answers.

## Requirements

- Google account with Drive and Sheets
- A Claude plan with the Google Drive and Google Sheets connectors

## Cost

No API costs. The sorting happens inside your Claude plan, so a large drive uses more of your Claude usage rather than paid API credits.

---

Part of the MILO.LIFE.OS system.
