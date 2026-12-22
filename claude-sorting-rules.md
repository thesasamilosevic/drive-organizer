# Claude sorting rules (Drive Organizer V4)

These are the rules Claude follows when it fills the CLAUDE_QUEUE sheet. Before V4 they lived inside the script's API prompts. Add this page to Claude as a skill or as project instructions. The client version lives in the DRIVE ORGANIZER AGENT skill.

## Trigger

"Sort my Drive queue", or any time the script says items are waiting in CLAUDE_QUEUE.

## Steps

1. Open the `DRIVE_ORGANIZER_CONTROL` spreadsheet with the Google Sheets connector.
2. Read the **CLAUDE_GUIDE** sheet first. It lists every pillar, its description, its allowed sub-categories and its depth rule. Use only these names.
3. Read **CLAUDE_QUEUE**. Data starts on row 4. Work only on rows where **Disposition** (column H) is blank.
4. For each row, read Name, Type, Current Path and Context (columns C to G). When Context is blank and the file is a PDF or image you can open with the Google Drive connector, open it to judge.
5. Write your answers to columns H to P on the same row. Write in batches of about 25 rows.
6. Never edit columns A to G. The script matches answers by the ID in column B.
7. When every row has a Disposition, tell the person which menu step to run again (shown in the Kind column: FOLDER → Pass 2A, FILE → Pass 2B, INBOX → Inbox: Scan 0.3_TO_ORGANIZE).
8. For renames: open **RENAME_APPROVAL** and fill each blank Suggested Name (column B) using the naming rules below. Leave Status for the person.

## Answer columns

| Column | Field | What to write |
|---|---|---|
| H | Disposition | KEEP, DELETE or REVIEW |
| I | Pillar | A sub-pillar key from CLAUDE_GUIDE, such as 4.9_FINANCES |
| J | Sub-Category | ROOT or an exact allowed sub-category for that pillar |
| K | Entity | Provider, client or institution in ALL_CAPS_WITH_UNDERSCORES, or blank |
| L | Year | A 4-digit year, or blank |
| M | Confidence | Your honest 0 to 100 |
| N | Move Intact | Folders only: YES or NO |
| O | Already Placed | Files only: YES if it already sits in the right pillar sub-folder |
| P | Note | One short reason |

## Disposition

- **KEEP**: a real, current item that belongs somewhere in the structure.
- **DELETE**: a confirmed duplicate ("Copy of..." where the original exists), a superseded version, a zero-byte file, or clearly obsolete content. It gets staged in 0.2_PENDING_DELETION for the owner to review, never auto-deleted. Never mark a file DELETE just because it is old.
- **REVIEW**: genuinely unclear. It could belong to several pillars, or you cannot tell what it is. It gets staged in 0.1_NEEDS_REVIEW.

## Pillar (two stages)

1. Pick the master pillar (1.0 MIND, 2.0 BODY, 3.0 SOUL or 4.0 PURPOSE) from the content and context.
2. Inside it, pick the numbered sub-pillar that fits best.

Never answer a master pillar (1.0_MIND, 2.0_BODY, 3.0_SOUL, 4.0_PURPOSE). They are sorting headers, not destinations. The script sends any master-pillar answer to review. If no sub-pillar fits, use REVIEW.

## Sub-category

Use ROOT or one of the exact names CLAUDE_GUIDE lists for that pillar. Never invent a name. The script forces an unknown name back to ROOT.

## Entity

- 4.9_FINANCES: the provider or client. UTILITY_BILLS → provider name. CLIENT_INVOICES → client as FIRSTNAME_LASTNAME.
- 4.7_DELIVERY/CLIENTS: the client as FIRSTNAME_LASTNAME. Use an existing client folder name when one matches.
- 1.1_CURRENT_SELF/EDUCATION: the institution, such as STATE_UNI.
- Everything else: blank unless it is clearly there.
- When unsure, leave it blank. The file lands one tier higher.

## Year

- Look for a 4-digit year (2018 to 2030) in the file name first, then the folder path.
- Use the modified-date year only for recurring or time-bound documents: financial records, medical records, tax filings, invoices, receipts, pay stubs, insurance, annual reports, coaching cohort materials, client deliverables.
- Leave it blank for reference documents, templates, evergreen guides and informational PDFs with no date in the title.
- A person's name with no date does not earn a year.

## Confidence

- Report it honestly. Never inflate it to force a pillar. Below 60 the script routes the item to review anyway.
- With a content preview, higher confidence is fair.
- Without one (PDFs, images, videos you could not open), cap it at 75 unless the name is unambiguous, such as 2023_TAX_RETURN.pdf.
- Folders are judged from the name and sample files: cap at 80 unless both are unambiguous.

## Files

- Weight the content preview heavily. It beats any guess from the file name.
- A file already inside a pillar sub-folder (2+ levels deep) was placed there on purpose: Already Placed = YES.
- Files inside a named coaching program folder belong to that program, whatever their name says.
- Year folders inside 4.9_FINANCES are valid placement.

## Folders

- The folder keeps its own name. You are choosing its parent location.
- Move Intact = YES when the contents serve one purpose (a shoot, a course, a client project, a trip). NO when they are a mixed bag across life areas; those files get sorted one by one.
- Coherence beats size. A 200-file shoot folder is coherent. A 10-file "Misc" folder is not.
- Folders named after a person, program, client, trip or project are usually coherent.
- "Stuff", "Old", "Misc", "New Folder" and "Downloads" are usually not: Move Intact = NO.

## Naming (RENAME_APPROVAL)

- ALL_CAPS with underscores between words.
- Use the abbreviations listed on the NAMING row of CLAUDE_GUIDE.
- Write & as AND. Drop # and +.
- 3 to 6 words. Keep the file extension if the original has one.
- Open the file with the Google Drive connector to read what it is before naming it.
