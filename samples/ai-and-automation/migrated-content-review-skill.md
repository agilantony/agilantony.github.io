---
layout: default
title: "Finding migration defects in DITA output with Claude Code"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that compares the AsciiDoc source of record against the published PDF of a migrated guide category and records every deviation in the review tracker, so that I can audit migrated DITA content without reading both versions side by side by hand."
contributed_to: "Customer Content Services (CCS) team"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **Customer Content Services (CCS) team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that compares the AsciiDoc source of record against the published PDF of a migrated guide category and records every deviation in the review tracker, so that I can audit migrated DITA content without reading both versions side by side by hand.

---

# Finding migration defects in DITA output with Claude Code

Use this Claude Code skill to review documentation that has been migrated from AsciiDoc into DITA in AEM Guides. You give Claude a guide category and the published PDF for that category. Claude reads the AsciiDoc source of record, extracts the PDF, compares the two, and records every deviation it finds in the review tracker spreadsheet.

This is the upstream half of a pair. This skill finds problems and writes them into the notes column. The companion `migrated-content-fix` skill reads that column and resolves them. Keeping the two apart means a finding is always reviewed by a human before anything is edited.

The skill is read-only on the documentation repository. It never edits an `.adoc` file, it never overwrites or deletes a spreadsheet row, and it asks for explicit approval before the first write to the tracker.

## Prerequisites

Set these up once before you run the skill for the first time.

### Tools on your machine

- Claude Code, with the skill saved as described in the next section.
- `gws`, the Google Workspace CLI, authenticated against the account that can read the content inventory and edit the findings tracker.
- `poppler-utils`, which provides `pdftotext` and `pdftoppm`. The skill uses `pdftotext` to read the published output and `pdftoppm` to render a page when it has to tell a content defect from a rendering defect by eye.
- `python3`, used to parse `gws` JSON output and build the spreadsheet payloads.
- `git`, with a local clone of the documentation repository.

### Access and inputs

- Edit access to the findings tracker spreadsheet, the same sheet the fix skill later reads.
- Read access to the content inventory spreadsheet, used to join a section name to a published DITA title and a source file path.
- The published PDF for the category you want to review, downloaded to a local path.
- The documentation repository checked out on the branch that holds the migrated structure. For RHACS that is `rhacs-jtbd`, not `main`.

### Before the first run

- Confirm the branch. The skill checks it before reading any `.adoc` file, because the migrated structure does not exist in the same form on the default branch and reading the wrong one produces confident findings about content nobody published.
- Open the tracker and look at the findings already recorded for another category. New rows are written in the same voice, so the existing ones are the style guide.
- Check that the PDF you have is current. Every finding is anchored to a page or heading in it, and a stale PDF produces findings that were fixed weeks ago.

## Save the skill

- Create the skill folder:

```bash
mkdir -p ~/.claude/skills/migrated-content-review
```

- Create a file named `SKILL.md` inside that folder. The file must be named `SKILL.md`.
- Add the YAML frontmatter shown below as the first lines of the file.
- Paste the workflow content from the **Skill** section of this document below the frontmatter.
- Save the file and restart Claude Code so it picks up the new skill.
- Verify that the skill loaded: start Claude Code and type `/migrated-content-review`.

### Frontmatter

```yaml
name: migrated-content-review
description: Review documentation migrated from AsciiDoc into DITA in AEM Guides by comparing the AsciiDoc source of record against the published PDF output of a guide category, then record every deviation in the review tracker spreadsheet. Use when asked to review, audit, or validate migrated content for a guide category such as Secure, Observe, or Administer. Read-only on the docs repo — never edits .adoc files.
argument-hint: "[category] [path-to-guide-pdf] (e.g. Observe <path-to-guide-pdfs>/rhacs-observe-<version>.pdf)"
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
```

### Where the skill lives

- **Folder name** — becomes the skill name and the slash command. Use lowercase and hyphens only.
- **`description`** — Claude reads this to decide when to invoke the skill. Name the verbs writers actually use — review, audit, validate — because the skill is usually asked for in those words rather than by name.
- **`argument-hint`** — shown in the slash command menu. Optional, but it tells the writer what to type.
- **`allowed-tools`** — the tools the skill may use. This skill needs Bash for `gws` and the PDF tools, Read and Grep for the AsciiDoc source, and `AskUserQuestion` for the approval gate before the first spreadsheet write. It is deliberately not given Edit: the skill must not be able to change `.adoc` files even by accident.
- **`~/.claude/skills`** — makes the skill available in every project on your machine.
- **`<repo>/.claude/skills`** — makes it available only in that repository. Commit it there to share the skill with your team.

## Run the skill

Start Claude Code in your documentation repository and type the slash command. You can pass the category and PDF path as arguments, or let Claude ask for them.

```text
/migrated-content-review Observe <path-to-guide-pdfs>/rhacs-observe-<version>.pdf
```

Claude echoes back the category, the PDF path, the repository root, and the branch, then works through the comparison. It stops once, before the first write to the spreadsheet, and shows you the findings it intends to insert. That is the moment to cut the ones you disagree with, because every row it writes becomes input to the fix skill later.

## Dry run the workflow

To see what the skill would find without touching the tracker, run it with this instruction:

```text
I want to perform a DRY RUN of the migrated-content-review skill for the <category> guide.
Do the full comparison and show me the findings table with page references.
Do not write anything to the findings spreadsheet.
Show me the exact gws commands you would run instead.
```

A dry run is the cheapest way to check that your source branch and your PDF agree before you add rows that somebody else will have to triage.

## Customize the skill for your team

The skill is wired to the RHACS trackers, the `openshift-docs` repository, and one set of guide categories. Each of those is a value in `SKILL.md` rather than logic, so another team can adopt the skill by editing the file.

### 1. Point the skill at your repository and branch

In the **Input** section, change the repo root and branch defaults. Keep the branch confirmation step: reading the wrong branch is the failure that produces the most convincing wrong output.

### 2. Replace the trackers

Change the spreadsheet IDs and tab names in the **Fixed resources** table, then update the column mapping. The skill needs a category column it can use to find where a block starts and ends, a section column, and a notes column to write into. Keep the rule that it only ever inserts rows and never overwrites one.

### 3. Adjust the category list

The **Input** section lists the fourteen RHACS job-based categories. Replace them with your own, or with whatever unit your tracker is grouped by — one publication, one map, one release.

### 4. Rewrite the findings style

The skill writes findings in the voice already used in the sheet. Replace the examples with ones taken verbatim from your own rows. Concrete examples carry far more than an abstract instruction about tone.

### Checklist for a new team

- Repository root and branch updated in the **Input** section.
- Tracker and inventory spreadsheet IDs, tab names, and column mapping updated.
- Category list replaced.
- Findings-style examples replaced with rows from your own sheet.
- Insert-only rule and the approval gate left as they are.
- Dry run completed against one small category before the first real write.

## Skill

The full contents of `SKILL.md` follow, below the frontmatter shown above.

````text
# Migrated content review

Compare the AsciiDoc source of record against the published PDF output of a migrated
guide category, find every deviation and quality problem, and record the findings in
the review tracker spreadsheet.

Work slowly and exhaustively. This is a line-by-line audit, not a spot check. A finding
that names the exact topic, the exact sentence, and the exact difference is worth more
than ten vague observations.

## Rules

These are absolute and override any instinct to be helpful:

- **Do not edit any `.adoc` file.** This is a review, not a fix pass.
- **Never invent a finding.** Every finding must cite a real location: a PDF page or
  heading, a source file path, or both.
- **Never overwrite or delete a spreadsheet row.** Only insert.
- **Get explicit approval before the first write to the spreadsheet.**
- **Verify rendering defects visually before reporting them.** See
  [Verify before reporting](#verify-before-reporting).

## Input

Ask for these two and wait for the answers. Do not guess, and do not start with only one:

1. **Guide category** — one of `What's new`, `Discover`, `Get started`, `Plan`,
   `Install`, `Upgrade`, `Migrate`, `Administer`, `Configure`, `Secure`, `Observe`,
   `Integrate`, `Troubleshoot`, `Reference`.
2. **Path to the guide PDF** — absolute path to the published PDF for that category.

Confirm these, defaulting silently if the user does not object:

- **Repo root** — `<path-to-docs-repo>`
- **Branch** — `rhacs-jtbd`. Confirm this branch before reading any `.adoc` file; the
  content does not exist in the same form on `main`.

Echo the three resolved values back, then proceed without further confirmation.

## Fixed resources

| Resource | Value |
| --- | --- |
| Content inventory spreadsheet | `<inventory-spreadsheet-id>` |
| Inventory tab | `Copy of JTBD - 12 Oct - Gerund titles` (`sheetId` 1907485559) |
| Findings spreadsheet | `<tracker-spreadsheet-id>` |
| Findings tab | `Sheet1` (`sheetId` 0) |
| Migration guidance | `<path-to-guide-pdfs>/aem-guides-quick-start-v1.pdf` |

Use the `gws` CLI for all Google Sheets access. `gws` prints a
`Using keyring backend: keyring` line before the JSON, so strip everything before the
first `{` when you parse output:

```bash
gws sheets spreadsheets values get \
  --params '{"spreadsheetId":"<ID>","range":"<Tab>!A1:H10"}' --format json

gws sheets spreadsheets values update \
  --params '{"spreadsheetId":"<ID>","range":"Sheet1!B48:C57","valueInputOption":"RAW"}' \
  --json '{"values":[["...","..."]]}'

gws sheets spreadsheets batchUpdate \
  --params '{"spreadsheetId":"<ID>"}' --json '{"requests":[...]}'
```

## Step 1 — Find the category's file list

1. Read column A of the inventory tab (`A1:A1357`). The non-empty cells are the category
   headers. **Re-derive these at run time — never trust a cached table.** At the last
   check: `Discover` A5, `Get started` A22, `Plan` A189, `Install` A257, `Upgrade` A449,
   `Migrate` A503, `Administer` A506, `Configure` A900, `Secure` A1028, `Observe` A1089,
   `Integrate` A1130, `Troubleshoot` A1278, `Reference` A1302.
2. The category's content rows run from the header row + 1 to the row before the next
   non-empty column A cell. Example: `Secure` at A1028 means rows 1029–1088 and paths
   G1029:G1088.
3. Read `A<start>:H<end>`. Columns are:

   | Col | Meaning |
   | --- | --- |
   | A | Category (L1) |
   | B | Level 2 (Jobs) — left-hand nav |
   | C | Level 3 (Jobs or Topics) — left-hand nav |
   | D | Level 4 (Jobs or Topics) — left-hand nav |
   | E | Topic (H2) — right-hand (in-page) nav |
   | F | H3 — right-hand (in-page) nav |
   | G | Full `.adoc` file path, relative to the repo root |
   | H | `Is a job?` (`TRUE`/`FALSE`) |

4. Build an ordered expected-structure model: for each row record its nesting level
   (B/C/D = TOC node, E/F = in-page heading inside the nearest preceding TOC node), its
   title, and its source file.

## Step 2 — Read the AsciiDoc source

For every path in column G:

- Read the file from the repo root on the working branch.
- Resolve `include::` directives one level deeper where an assembly pulls in modules, so
  you see what the reader actually gets.
- Note `:_mod-docs-content-type:`, the `[id="..."]` anchor, the title, the
  `[role="_abstract"]` short description, and every block: paragraphs, ordered and
  unordered lists, definition lists, `[source]` blocks, tables, images, admonitions,
  callouts, `xref:` and `link:` targets, attributes such as `{product-title}`,
  conditionals, and `.Prerequisites` / `.Procedure` / `.Verification` /
  `Additional resources` sections.
- Flag any column G path that does not exist on the branch.
- Flag any `.adoc` included by a listed assembly but absent from the inventory — **but
  check first whether the include is commented out** with `//` or a `////` block. A
  commented-out include is correctly absent from the PDF; that is a content-gap question,
  not a map error.

Concatenating the files with a marker line per file makes the read efficient:

```bash
: > /tmp/src.txt
while read -r p; do
  [ -z "$p" ] && continue
  printf '\n\n########## FILE: %s ##########\n' "$p" >> /tmp/src.txt
  cat -- "$p" >> /tmp/src.txt
done < /tmp/paths.txt
```

Make sure the paths file ends with a newline, or `while read` silently drops the last
file.

## Step 3 — Extract and read the PDF

```bash
pdfinfo <pdf-path>
pdftotext -layout <pdf-path> /tmp/<category>.txt
```

Read the extracted text **in full, sequentially, first page to last** — cover, contents
list, body, and back matter. Do not sample. Read in successive chunks until you reach the
end, and state in your report which page ranges each pass covered.

Keep a running map of PDF heading → page number so every finding can cite a location. To
map a string to its page:

```bash
pdftotext -layout <pdf-path> /tmp/ff.txt   # form feeds separate pages
python3 -I -c "
pages=open('/tmp/ff.txt').read().split('\x0c')
print([i+1 for i,p in enumerate(pages) if 'SEARCH STRING' in p])
"
```

## Verify before reporting

`pdftotext` is lossy in ways that manufacture false findings. Before reporting any
**visual or layout** defect, render the page and look at it:

```bash
pdftoppm -png -r 110 -f <page> -l <page> <pdf-path> /tmp/pg
```

Then read the PNG. Two traps confirmed in past runs:

- **Nested list markers.** Second-level bullets look missing in extracted text. They
  render correctly. Not a finding.
- **Code block indentation.** YAML nesting looks corrupted in extracted text. It is
  usually correct. Verify before claiming a published manifest is invalid.

Textual defects — wrong words, missing links, mislabelled sections — can be reported
from the extracted text and confirmed with `grep`.

## Step 4 — Comparison and quality checks

Re-read `<path-to-guide-pdfs>/aem-guides-quick-start-v1.pdf` at the start of the run
and treat its checklists as authoritative. Run all of these groups.

### A. Map and navigation integrity

- Every PDF contents entry maps to an inventory row, and every row with a value in
  column B, C, or D appears in the contents list in the same order and at the same depth.
- Rows whose title sits in column E or F are **in-page headings only**: they must appear
  in the body under the correct parent and must **not** appear in the contents list.
- No missing, duplicated, orphaned, or out-of-order topics.
- Heading hierarchy is consistent. Where the PDF numbers sections, state the number you
  see and the number you expect, for example "currently 4.4.1 — should be 4.4.1.1".
- Titles match the source and the map exactly, and follow sentence-case capitalization.
- Topics sit in the category that matches the content — moving one after publication
  changes the URL and needs a redirect.

### B. Content completeness

- Every paragraph, step, substep, note, table, code block, image, and list item present.
- Abstracts survived; the first paragraph is not truncated or duplicated.
- `Additional resources` survived at **both** module and assembly level. Missing
  additional resources is a known migration defect — check every topic explicitly, and
  count the links: a list that converted with one link missing is easy to miss.
- `.Prerequisites`, `.Procedure`, `.Verification`, and `Next steps` survived with their
  labels intact.
- No content silently added that is not in the source.
- Conditionals resolved: no `ifdef`, `ifeval`, `endif`, or unresolved `{attribute}`
  leaking into the PDF.

### C. Structural integrity

- Lists: correct type, correct nesting, no items flattened into paragraphs, no broken
  continuations.
- Tables: all rows and columns present, header rows marked, captions present, no
  collapsed cells, no identifiers wrapped mid-token so the reader cannot tell where the
  name breaks.
- Code blocks: complete, correct language, indentation intact, no stray `----`, callouts
  converted, no long line wrapping outside the block's padding.
- Admonitions: render as admonitions, attached to the right content, not swallowed into
  a preceding list item. Check that `TIP` survives as `TIP` rather than becoming `NOTE`.
- Images: present, correctly placed, with alt text.

### D. Links and cross-references

- `xref:` targets resolve to a topic that exists.
- Hard-coded URLs that should be cross-references.
- Link text intact — code spans inside link text are sometimes dropped, which can leave
  a link reading "Google Workspace parameter" with the parameter name gone.
- External links current; flag retired pages and old product versions.
- In-text references in quotation marks that are not links at all.

### E. Conversion artifacts

- Odd spacing, doubled spaces, broken bold/italic/monospace, stray AsciiDoc syntax as
  literal text, literal backticks where constrained formatting failed to resolve.
- Lost spaces where two adjacent formatted spans were concatenated.
- Smart quotes, mojibake, HTML entities.
- Line breaks inside sentences; hyphenation artifacts.

### F. Topic type and modular structure

- Assigned topic type matches the content.
- Content not fused into one long topic, nor split so finely it carries nothing useful.

### G. Editorial and technical accuracy

- Technical statements correct for the current release. Challenge claims the product
  cannot actually do, and stale version references in a newer guide.
- Wrong or imprecise verbs and nouns, especially where meaning changes.
- Titles that mislead or bury the point, or redundantly repeat the parent title.
- Duplicated material and merge candidates.
- Inconsistent product naming, menu-path separators, and capitalization between sibling
  topics.
- Content in the wrong place for its audience.

### H. Content gaps

- Missing counterparts: a procedure for one platform or install method but not its
  sibling.
- Sections referenced in the text that do not exist.
- Modules commented out of an assembly with a note from an older release.
- Pending upstream changes not merged before migration — cite the PR if you find one.

### I. PDF front matter and back matter

- Legal notices and copyright present.
- Cover title, product name, and version correct.
- Contents list complete, page numbers plausible.
- No placeholder or draft text.

### Known systemic defects

These recurred in every category reviewed so far. Check for them, report them, and say
they look systemic rather than per-topic:

- Job (L2) titles renamed away from the map, usually losing the leading verb.
- Job headings rendering in a smaller font than their own children, inverting the
  visible hierarchy.
- `.Verification` sections relabelled `Result`, making them indistinguishable from a
  genuine `.Result`.
- `.Procedure` heading dropped when the steps are a bulleted list rather than numbered
  steps. Count source `.Procedure` blocks against PDF `Procedure` labels to find them.
- Multi-line code blocks rendered double-spaced.
- No legal notice, copyright, or feedback section anywhere in the PDF.

## Step 5 — Write findings in the established style

Study rows 7–38 of the findings sheet before writing anything and match that voice.

**Column B (`Sub-chapter/section`)** — where the problem is. Use one of:

- the exact topic or section title as it appears in the guide;
- the full content-preview URL with anchor when a specific rendering is at issue;
- `CONTENT GAP: <short description>` when the problem is missing content;
- empty, when the row continues the previous row's section or the note applies to the
  whole chapter.

**Column C (`Notes`)** — the finding, in reviewer voice:

- One to three sentences. Plain prose. No AsciiDoc markup, no bullets, no headings.
- Quote the offending text verbatim in double quotes, then say what is wrong:
  `"Understanding the compliance feature to run automated checks..." Shouldn't this be "using the compliance feature"?`
- Join observation and recommendation with a spaced hyphen:
  `This topic title repeats the section topic - do we want that?`
- State migration defects as observations with examples:
  `Looks like the "Additional resource" sections (module level AND assembly level) did not get converted and are missing. Example: File Activity Monitoring`
- Give reasoning and a contrasting correct instance for rendering problems:
  `Note under NVD is not aligned correctly. Looks like it is because these are list items. For contrast, the other NVD with note on this page is a definition list.`
- Add a priority judgement when the fix may not be worth it:
  `Not sure if worth fixing since StackRox scanner is deleted in 5.0.`
- Phrase IA concerns as questions, then recommend:
  `This seems to repeat what's later discussed in "Architecture" section - why do we need this? Suggest to make sure info is in other architecture section and remove this one.`
- Be precise about placement and numbering, argue content gaps from symmetry, cite
  evidence inline as a bare URL, and challenge technical claims directly.

**Column A** — empty on finding rows. **Column D** — empty; the writer fills it in later.

Order findings as the content appears in the guide: chapter-wide notes first, then
page order. When several findings concern one section, name it in column B on the first
row and leave B empty on the continuation rows.

## Step 6 — Write to the tracker

Layout: title A1, checklist link A3, header row 5, then one shaded category header row
per category with its findings beneath. **Re-derive the category header row at run time**
by reading `Sheet1!A1:D80` — row numbers shift every time another category is written.

To insert N findings under a category header at row `R`:

1. Insert N rows below the header. `inheritFromBefore: false` makes the new rows inherit
   plain data-row formatting rather than the header shading. `startIndex` is zero-based,
   so it equals `R`:

   ```bash
   gws sheets spreadsheets batchUpdate \
     --params '{"spreadsheetId":"<tracker-spreadsheet-id>"}' \
     --json '{"requests":[{"insertDimension":{"range":{"sheetId":0,"dimension":"ROWS","startIndex":R,"endIndex":R_PLUS_N},"inheritFromBefore":false}}]}'
   ```

2. Write findings into columns B and C of rows `R+1` to `R+N` with
   `valueInputOption: "RAW"`.

3. Shade the category header row A:D to `#EAD1DC` to mark it reviewed, matching the
   already-reviewed categories:

   ```bash
   gws sheets spreadsheets batchUpdate \
     --params '{"spreadsheetId":"<tracker-spreadsheet-id>"}' \
     --json '{"requests":[{"repeatCell":{"range":{"sheetId":0,"startRowIndex":R_MINUS_1,"endRowIndex":R,"startColumnIndex":0,"endColumnIndex":4},"cell":{"userEnteredFormat":{"backgroundColor":{"red":0.91764706,"green":0.81960785,"blue":0.8627451},"verticalAlignment":"TOP"}},"fields":"userEnteredFormat.backgroundColor,userEnteredFormat.verticalAlignment"}}]}'
   ```

Build the payloads with a Python heredoc and write them to files rather than inlining
JSON in the shell — the findings contain quotes and apostrophes that break shell
quoting. Then pass them with `--json "$(cat /tmp/payload.json)"`.

After writing, read the affected range back and confirm the rows landed where you
intended, the neighbouring categories are untouched, and the header is shaded.

## Step 7 — Report

- Category, PDF path and page count, inventory rows and `.adoc` files examined, and the
  PDF page ranges you read.
- Findings count grouped by the check groups in Step 4.
- The spreadsheet rows you wrote.
- Any suspicion you dropped after visual verification, and why.
- What you could **not** verify from the PDF and source alone — breadcrumbs, left and
  right navigation persistence, Next/Previous buttons, branding and CSS, TOC
  persistence, and hub page accuracy all need the preview site. List these explicitly as
  not covered.
- Any defect that also appeared in a previously reviewed category, flagged as systemic
  and worth raising with the conversion team as a batch rather than fixed topic by topic.
````

## Prompt elements

What each part of the skill is doing, and why it is written that way.

### Inputs you supply

The category and the PDF path. Everything else is derived. The skill refuses to start with only one of the two, because a review of the wrong category looks exactly like a review of the right one until somebody reads it.

### Read-only on the source

The skill is never given the Edit tool. Review and repair are separate skills on purpose: a reviewer that can also fix will quietly fix, and the human triage step that the fix skill depends on never happens.

### Never invent a finding

Every finding has to cite a real location — a PDF page, a heading, a source path, or both. The constraint exists because the failure mode of a comparison task is plausible invention, and an invented finding costs a reviewer more than a missed one.

### Verify rendering defects by eye

Some defects exist only in the render and not in the content. The skill renders the page with `pdftoppm` and looks before reporting, because a finding that turns out to be a stylesheet artefact sends the fix skill hunting for a topic edit that cannot exist.

### Insert, never overwrite

The tracker is shared and usually open in somebody else's browser. The skill only inserts rows and asks before the first write, so a run can never destroy triage work somebody has already done.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
