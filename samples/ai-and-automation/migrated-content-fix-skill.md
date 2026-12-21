---
layout: default
title: "Applying migrated content review findings with Claude Code"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that triages the recorded review findings for a guide category, fixes the corresponding DITA topics in AEM Guides, and writes the outcome back to the tracker, so that I can apply review feedback without judging every finding and editing every topic by hand."
contributed_to: "Customer Content Services (CCS) team"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **Customer Content Services (CCS) team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that triages the recorded review findings for a guide category, fixes the corresponding DITA topics in AEM Guides, and writes the outcome back to the tracker, so that I can apply review feedback without judging every finding and editing every topic by hand.

---

# Applying migrated content review findings with Claude Code

Use this Claude Code skill to apply the review findings already recorded in the preview-site tracker to the migrated DITA topics in AEM Guides. You give Claude a guide category and the published PDF for that category. Claude reads the findings recorded for that category, decides which ones are worth acting on, resolves each one to the DITA topics it affects, drafts and validates the fixes, uploads them to AEM after you approve the diffs, and writes the outcome back to the tracker.

This is the downstream companion to the migrated-content-review skill. That skill finds problems and writes them into the notes column. This one resolves them. It does not re-review the guide and it does not invent findings - its input is the notes column and nothing else.

The skill is read-only on the documentation repository. It never edits an .adoc file; it reads the source only to determine what the content should say. It never uploads to AEM without explicit approval, and every upload creates a version so the change can be rolled back.

## Prerequisites

Set these up once before you run the skill for the first time.

### Tools on your machine

- Claude Code, with the skill saved as described in the next section.
- The AEM Guides MCP server, configured and authenticated. The skill uses it to browse the DAM, list ditamap contents, download topics, validate DITA, upload files, and check asset status. Run a browse_dam call against your base path once to confirm the connection works.
- gws, the Google Workspace CLI, authenticated against the account that can read the content inventory and edit the findings tracker.
- poppler-utils, which provides pdftotext and pdftoppm. The skill uses pdftotext to locate the content a terse finding refers to, and pdftoppm to render a page when it needs to tell a content defect from a rendering defect by eye.
- python3, used to parse gws JSON output, build the spreadsheet payloads, and apply scripted edits to staged files.
- git, with a local clone of the documentation repository.
- diff and xmllint, for reviewing staged changes before they are uploaded.

### Access and inputs

- Edit access to the findings tracker spreadsheet, the same sheet the review skill writes into.
- Read access to the content inventory spreadsheet, used to join a finding's section name to a published DITA title and a source file path.
- Write access to the AEM Guides DAM path that holds the migrated topics. Read-only credentials will carry the skill through the approval gate and then fail at the upload.
- The published PDF for the category you want to fix, downloaded to a local path.
- The documentation repository checked out on the branch that holds the migrated structure. For RHACS that is rhacs-jtbd, not main.

### Before the first run

- Open the findings tracker and read the rows that already have a disposition in the Fixed? column. Those are the human triage decisions the skill learns from. If the sheet has none yet, triage ten or fifteen rows by hand first - the skill is much weaker without precedents.
- Confirm the category you want is present in column A of the tracker and that the findings below it are the ones you expect.
- Confirm nobody has the topics checked out in AEM. An upload against a locked asset fails, and the skill is told not to work around it.
- Decide whether you have a Jira ID for the change. It lands in the version label and comment, and it is much easier to supply up front than to add afterwards.

## Save the skill

- Create the skill folder:

```bash
mkdir -p ~/.claude/skills/migrated-content-fix
```

- Create a file named SKILL.md inside that folder. The file must be named SKILL.md.
- Add the YAML frontmatter shown below as the first lines of the file.
- Paste the workflow content from the Skill section of this document below the frontmatter.
- Save the file and restart Claude Code so it picks up the new skill.
- Verify that the skill loaded: start Claude Code and type /migrated-content-fix

### Frontmatter

```yaml
name: migrated-content-fix
description: Apply the review findings recorded in the ACS preview-site tracker spreadsheet to the migrated DITA topics in AEM Guides. Triages each finding for a guide category as relevant or not against the human triage precedents already in the sheet, identifies the .dita files to change, drafts and validates the fixes, uploads them to AEM after approval, and records what changed back in the tracker. Use when asked to action, apply, incorporate, or fix the suggested changes or review notes for a guide category such as Reference, Secure, or Observe.
argument-hint: "[category] [path-to-guide-pdf] (e.g. Reference <path-to-guide-pdfs>/rhacs-reference-<version>.pdf)"
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, AskUserQuestion, mcp__aem-guides__browse_dam, mcp__aem-guides__search_dam, mcp__aem-guides__download_file, mcp__aem-guides__map_topic_list, mcp__aem-guides__map_metadata, mcp__aem-guides__validate_dita, mcp__aem-guides__upload_content, mcp__aem-guides__check_status
```

### Where the skill lives

- Folder name - becomes the skill name and the slash command. Use lowercase and hyphens only.
- description - Claude reads this to decide when to invoke the skill. Name the verbs writers actually use - action, apply, incorporate, fix - because this skill is usually asked for in those words rather than by name.
- argument-hint - shown in the slash command menu. Optional, but it tells the writer what to type.
- allowed-tools - the tools the skill may use. This skill needs Bash for gws, git, and the PDF tools, Edit and Write for staging files locally, and the AEM Guides MCP tools for everything that touches the DAM. Listing the MCP tools explicitly is what keeps the skill from falling back to manual browser steps.
- ~/.claude/skills - makes the skill available in every project on your machine.
- `<repo>`/.claude/skills - makes it available only in that repository. Commit it there to share the skill with your team.

## Run the skill

Start Claude Code in your documentation repository and type the slash command. You can pass the category and PDF path as arguments, or let Claude ask for them.
```text
/migrated-content-fix Reference <path-to-guide-pdfs>/rhacs-reference-<version>.pdf
```

Claude echoes back the category, the PDF path, the repository root, the branch, and the staging directory, then works through the run. There are two points where it comes back to you. The first is after triage, when it reports how many findings it judged relevant and why - that is the cheapest moment to overrule a verdict, because no topic has been opened yet. The second is the approval gate, where it shows you every file it wants to change and the full unified diff for each, and stops. Nothing reaches AEM until you say so.

After uploading it confirms each asset's status, re-downloads a changed file to check that what landed is what it sent, and writes the outcome of every row back to the tracker.

## Dry run the workflow

To see what the skill would do without touching AEM or the tracker, run it with this instruction:
```text
I want to perform a DRY RUN of the migrated-content-fix skill for the <category> guide.
Do the full triage and show me the table of verdicts with your reasoning.
Resolve the DITA files and show me the staged diffs.
Do not write anything to the tracker spreadsheet.
Do not upload anything to AEM.
Show me the exact gws commands and upload_content calls you would run instead.
```

A dry run is the quickest way to check that your triage precedents are producing sensible verdicts and that your topic resolution is finding the right files, before you version a single asset. It is worth doing in a small category the first time.

## Customize the skill for your team

The skill as written is wired to the RHACS findings tracker, the RHACS content inventory, the openshift-docs repository, and one AEM DAM path. Every one of those is a value in the SKILL.md file, not logic, so another writing team can adopt the skill by editing the file. Work through the sections below in order. The first four are required for any team; the rest are tuning.

### 1. Point the skill at your repository and branch

In the Input section of SKILL.md, change the two defaults:
- **Repo root** - /path/to/your/docs/repo
- **Branch** - your-migration-branch

The branch confirmation step exists because the migrated structure usually does not exist on the default branch. Reading the wrong branch produces a confident fix based on wording that was never published.

### 2. Replace the findings tracker

Change the tracker spreadsheet ID and tab name in the Fixed resources table, then update the column table to match your sheet. The skill needs five things from the tracker, and the division between them matters more than the letters:

- A way to find where a category starts and ends. The skill uses non-empty cells in column A as category headers and treats everything until the next non-empty cell as that category's findings.
- A section column and a notes column. The notes column is the skill's only input.
- A human disposition column. This is the hard stop - any row with a value here is skipped entirely. Keep a column that means this even if you rename it.
- Three columns the skill may write: whether the finding is relevant, which DAM paths it resolved to, and what was actually done.
- A final human sign-off column the skill must not touch.

Keep the instruction that the skill only ever writes to its own three columns and never inserts or deletes rows. The tracker is shared and usually open in somebody else's browser while the skill runs.

### 3. Point the skill at your DITA repository

Change the AEM base path and navigation map in the Fixed resources table. If you use a different CCMS, this is the section that changes most: replace the MCP tool names in Step 4, Step 7, and Step 8 with your system's equivalents for listing a map, downloading a topic, validating, and uploading with a version.

Whatever system you use, keep three properties. Uploads must create a version, because that is what makes the run reversible. Validation must happen before upload, not after. And a locked or checked-out asset must stop the skill for that file rather than trigger a workaround.

### 4. Replace the content inventory

The inventory is how the skill turns a section name in the tracker into a file path in the CCMS. Replace the spreadsheet ID and tab name, then update the column list in the Fixed resources section. The join the skill relies on is the published topic title: it matches the tracker's section against the inventory's title column, then derives the topic filename from the source path in the same row.

If your team keeps no inventory, delete route 1 in Step 4 and let the skill fall back to listing the ditamap and matching on title. That works, it is just slower and more prone to the duplicate-title trap described in the same step.

### 5. Adjust the category list

The Input section lists the fourteen RHACS job-based categories. Replace them with your own. If your guide set is not organized by category, replace the category input with whatever unit of work matches how your tracker is grouped - one publication, one ditamap, one release.

### 6. Rebuild the triage precedents

Step 2 is the heart of this skill and the part that will not transfer. It teaches Claude what your team means by a finding being worth fixing, for example, from the rows a human has already disposed of in your own sheet.

The organizing idea is worth keeping whatever your content: the discriminator is whether the fix lives inside a topic's content. Two migration defects can look identical in a PDF and land on opposite sides of that line. A missing table caption is content you can add to the topic, so it is actionable. An all-caps label that the conversion stylesheet emits above every step note is not, however wrong it looks, because no edit to the topic will change it. Navigation placement, parent and child title repetition, and missing legal front matter fall the same way - real problems, but not problems this skill can solve.

To adapt the section, read every dispositioned row in your tracker and sort the notes into the three lists the skill uses: fixable in topic content, not fixable in topic content, and blocked or undecidable. Replace the examples with ones taken verbatim from your sheet. Claude follows concrete examples far more closely than an abstract rule, and a borderline note is resolved by naming the closest precedent rather than by reasoning from first principles.

Keep the instruction that the relevance column is binary. Human triage columns tend to accumulate values like N/A, deferred, and long explanatory sentences. The skill has to collapse all of those to a yes or a no, and saying so explicitly prevents it from inventing a third state.

### 7. Tune the topic-resolution order

Step 4 resolves a finding to the files it affects, and the warning at the top of it is the one most worth keeping: do not assume the topics live in the folder named after the category. On the RHACS Reference guide a single ditamap pulled forty topics from seven different folders. Folder is a weak signal; the map is authoritative.

The two traps named in the step are both worth keeping in some form. Duplicate titles are common after a migration that flattened a nesting level, so the instruction to disambiguate on body content rather than title saves a wrong-file edit. Stub topics - a title and a short description over an empty body - produce findings that are accurate but not actionable, because filling them is authoring rather than fixing.

### 8. Rewrite the outcome-note style

Step 9 writes what actually happened back to the tracker, in the same voice as the findings the reviewers wrote. Replace the example lines with ones in your own house style. The six cases the step distinguishes are worth keeping whatever the wording: applied, already correct, verdict revised once the live content was in view, not relevant, blocked, and attempted and failed.

The already correct case earns its place. On the RHACS Reference run, two findings described defects that had been fixed since the PDF was generated. Recording that explicitly tells the next person that the PDF is stale, which is more useful than a blank cell and stops the same finding being re-raised.

### 9. Keep the approval gate and the versioning

Do not delete the approval gate in Step 8, and do not let it soften into a summary. It exists because a skill that is right about ninety per cent of its edits is still a skill that will quietly change content nobody reviewed. The gate requires a table of every file, the tracker rows driving each change, and the full unified diff - and the diff is only readable because Step 7 forbids reformatting, reindenting, and drive-by improvements. The two rules work together; dropping either one makes the other useless.

Keep the line that approval for one batch does not carry to a later one, and keep createVersion set to true. Between them they mean the worst outcome of a bad run is a rollback rather than an incident.

### Checklist for a new team

- Repository root and branch updated in the Input section.
- Tracker spreadsheet ID, tab name, header row, and column mapping updated.
- The human disposition column and the sign-off column identified and marked read only.
- CCMS base path, navigation map, and tool names updated.
- Inventory spreadsheet ID, tab name, and join column updated, or route 1 of Step 4 removed.
- Category list replaced.
- Triage precedents rebuilt from your own dispositioned rows, with the three lists repopulated.
- Outcome-note examples in Step 9 replaced with your house wording.
- Approval gate, minimal-diff rule, and versioning left as they are.
- Dry run completed against one small category before the first real upload.

## Skill

The full contents of `SKILL.md` follow, below the frontmatter shown above.

````text
# Migrated content fix

Take the review findings already recorded for one guide category in the preview-site
tracker, decide which are worth acting on, fix the corresponding DITA topics in AEM
Guides, and write the outcome back to the tracker.

This is the downstream companion to `migrated-content-review`. That skill *finds*
problems and writes them into column C. This skill *resolves* them. Do not re-review the
guide and do not invent new findings — your input is column C and nothing else.

## Rules

These are absolute and override any instinct to be helpful:

- **Never edit a topic that carries conditional markup.** Before you change any `.dita`
  file, check the downloaded content for DITA filtering attributes, `otherprops` above
  all. A file that has one is out of scope whatever category it sits in. Skip it, leave
  it untouched, and record why in the tracker. See
  [Publication freeze rules](#publication-freeze-rules).
- **Fix only true publication blockers.** Everything else is deferred until after
  publication, however plainly wrong it looks. See
  [Publication freeze rules](#publication-freeze-rules).
- **Never upload to AEM without explicit approval.** Stage every change locally, show the
  diffs, and wait. See [Step 8](#step-8--approval-gate).
- **Never edit any `.adoc` file.** The `rhacs-jtbd` branch is read-only source of record,
  used to determine what the content *should* say.
- **Respect column D.** A non-empty `Fixed? (Y/N)` cell is a human's final call. Skip the
  row entirely: do not assess it, do not write to E, F, or G, do not touch the topic.
- **The current AEM content decides, not the PDF.** Judge every finding against the DITA
  that is in AEM right now. If the note describes a problem that is present in the
  current topic, fix it — regardless of what the PDF shows. See
  [Step 5](#step-5--check-the-finding-against-the-current-aem-content).
- **Never invent a fix.** Every change must trace to a specific finding in column C and a
  verifiable correct value in the current DITA, the `.adoc` source, or the PDF.
- **Only write to columns E, F, and G.** Never overwrite A, B, C, D, or H, and never
  insert or delete rows. This sheet is shared.
- **One finding may touch several topics, and several findings may touch one topic.**
  Batch all edits to a topic into a single upload.

## Publication freeze rules

In force from 11 December 2026, set by Kerry and Nicole ahead of the publication
handover. **These override the triage precedents in
[Step 2](#step-2--learn-the-triage-precedents) wherever the two disagree.** Ask whether
they are still in force before each run. When they lift, the Step 2 precedents govern on
their own again.

### The conditionals embargo

Conditionals are a separate and more complex blocker with their own plan. An automated
edit to a conditionalized topic risks a breaking change in exactly the content that plan
has to reason about, so this skill does not touch those topics at all. A manual edit by a
person who has verified the conditionals is fine. That is not this skill.

**The embargo is per file, decided by what is in the file — not per category.** Every
category may be run. Any topic carrying conditional markup is skipped, wherever it lives.

#### Detecting a conditionalized topic

Download the topic, then look for DITA filtering attributes on any element:

```
otherprops   props   audience   platform   product   deliveryTarget   rev
```

`otherprops` is the one this content set actually uses. It appears on the element itself,
not on the root, and it is easy to miss because the surrounding topic looks ordinary:

```xml
<note type="important">
  <p>... is a Technology Preview feature only. ...</p>
  <p otherprops="file-monitoring">Policy criteria might change in future releases ...</p>
</note>
```

A single occurrence anywhere in the file puts the **whole file** out of scope, even when
the finding you are acting on is in a different section. Do not edit around the
conditional element. Do not strip it. Do not retag it.

When one finding resolves to several topics and only some carry conditional markup, fix
the clean ones, skip the conditionalized ones, and say in column G exactly which topics
were done and which were left.

#### Where to expect them

Conditional markup is not spread evenly, so use this to anticipate rather than to decide.
The decision is always the file check above.

| Expect conditionals | Expect none |
| --- | --- |
| `Get started`, `Install`, `Upgrade`, `Discover`, `Administer`, `Integrate` | `What's new`, `Plan`, `Configure`, `Secure`, `Observe`, `Troubleshoot`, `Reference`, `Migrate` |

Two cautions about that table:

- **It is organised by folder, and findings cross folders.** A `Reference` finding
  resolved into `get-started/`, `integrate/`, and `administer/` on the last run. Check
  every resolved file regardless of the category you were given.
- **It reflects a plan, not the live content.** The plan counts four conditional elements
  in `discover/acs-secured-cluster-services-overview.dita`, but that file currently
  carries no filtering attributes at all — its twinning is done with `conref` ids
  instead. So the file check can clear a topic the plan still considers in scope. If a
  topic is named in the ditaval plan, leave it alone even when it has no `otherprops`,
  and say so in column G.

### Blockers only

A finding is actionable only if it is a true publication blocker:

- A build error.
- Content that is **wrong**:
  - A version hardcoded in a section that should carry a different version.
  - A command that is wrong or garbled.
  - YAML missing chunks.
  - Content missing that the reader needs in order to understand or complete the task.
  - Extra content showing. This is usually a symptom of the conditionals problem, so
    establish whether the finding belongs to the conditionals blocker before you touch
    it. If it does, it is embargoed.

Everything else is deferred until after publication, however clearly it is a defect:
duplicate content, short descriptions, cross-reference and concept links, Schematron
validation errors, empty headings, link text that does not match its target, titles,
style, wording, and formatting.

This bar is much higher than the Step 2 precedents set, and it demotes findings those
precedents would have accepted. A missing table caption, a passage duplicated verbatim
across two topics, an empty `Related information` heading, a gerund link text against an
imperative title — all `Y` under the precedents, all `N` now. Write `Deferred until after
publication - not a publication blocker.` in column G so the finding survives for the
post-publication pass.

## Input

Ask for these two and wait for the answers. Do not guess, and do not start with only one:

1. **Guide category** — one of `What's new`, `Discover`, `Get started`, `Plan`,
   `Install`, `Upgrade`, `Migrate`, `Administer`, `Configure`, `Secure`, `Observe`,
   `Integrate`, `Troubleshoot`, `Reference`.
2. **Path to the guide PDF** — absolute path to the published PDF for that category.

Any category may be run. The conditionals embargo is applied per file at
[Step 4](#step-4--identify-the-dita-files), not by refusing a category. Expect to skip
more topics in `Get started`, `Install`, `Upgrade`, `Discover`, `Administer`, and
`Integrate`, and say so up front when the category is one of those.

Confirm these, defaulting silently if the user does not object:

- **Repo root** — `<path-to-docs-repo>`
- **Branch** — `rhacs-jtbd`. Verify with `git branch --show-current` before reading any
  `.adoc`; the content does not exist in this form on `main`.
- **Staging directory** — `/tmp/mcf-<category>/`

Echo the resolved values back, then proceed.

## Fixed resources

| Resource | Value |
| --- | --- |
| Tracker spreadsheet | `<tracker-spreadsheet-id>` |
| Tracker tab | `Sheet1` (`sheetId` 0) |
| Inventory spreadsheet | `<inventory-spreadsheet-id>` |
| Inventory tab | `Copy of JTBD - 12 Oct - Gerund titles` (`sheetId` 1907485559) |
| AEM base path | `/content/dam/ccs-docs/advanced-cluster-security/<version>` |
| AEM navigation map | `<base>/rhacs-<version>-navigation.ditamap` |

Tracker columns, header at row 5:

| Col | Meaning | Who writes it |
| --- | --- | --- |
| A | Chapter — non-empty only on category header rows | review skill |
| B | Sub-chapter/section | review skill |
| C | Notes — the finding | review skill |
| D | `Fixed? (Y/N)` | human — **read only** |
| E | `Relevant (Y/N)` | **this skill** |
| F | `Resolved DAM paths` | **this skill** |
| G | `Changes made` | **this skill** |
| H | `Check complete? (Y/N)` | human — **read only** |

Inventory columns: A category, B L2, C L3, D L4, E topic H2, F H3,
G `.adoc` path relative to repo root, H `Is a job?`, **I published DITA title**.
Column I is the join key to AEM — see [Step 4](#step-4--identify-the-dita-files).

Use `gws` for all Sheets access. It prints `Using keyring backend: keyring` before the
JSON, so strip everything before the first `{`:

```bash
gws sheets spreadsheets values get \
  --params '{"spreadsheetId":"<ID>","range":"Sheet1!A1:H10"}' --format json \
  2>&1 | tail -n +2 > /tmp/out.json
```

## Step 1 — Locate the category block

**Re-derive every row number at run time. Never trust a number cached in this file or in
a previous run — rows shift whenever another category is reviewed.**

1. Read `Sheet1!A1:A1264`. Non-empty cells below row 5 are category header rows.
2. The block runs from the header row + 1 to the row before the next non-empty column A
   cell, ignoring trailing blank rows.
3. Read `A<start>:H<end>` for the block.

At the last check `Reference` sat at A340 with findings in 341–364. Treat that as
illustrative only.

A row with an empty column B is **not** an empty finding. It is either a chapter-wide
note or a continuation of the nearest preceding row that does have a B value. Resolve
which by reading column C, and inherit the section from above when it continues.

## Step 2 — Learn the triage precedents

**While the publication freeze is in force, read this step as background rather than as
the rule.** The precedents tell you what the team considers a real defect and where a fix
can live. The freeze then decides which of those defects is worth acting on now, and it
is far more restrictive. Apply the blocker test from
[Publication freeze rules](#publication-freeze-rules) first; use the precedents below
only to settle whether a blocker is fixable inside a topic.

Read every already-triaged row in the sheet: all rows above your category block where
column D is non-empty. At the last check this was roughly `B8:D133`, spanning
`What's new`, `Discover`, `Get started`, `Plan`, and `Install` — but re-derive it, and
include any category triaged since.

These rows are the ground truth for what "relevant" means on this project. Read the
note in C together with the disposition in D, and reconstruct the reasoning.

The precedent, as it stood at the last check — 19 `Y`, 5 `N`, 9 `N/A`:

**The discriminator is whether the fix lives inside a DITA topic's content.** Two
migration defects can look identical and land differently. A missing table caption was
accepted as `Y` because a caption is content you can add to the topic. The literal
`ADDITIONAL INFORMATION:` label on step notes was `N` because it is emitted by the
conversion stylesheet and no edit to the topic will change it.

Note that column E is **binary**. Both the `N` and the `N/A` precedents map to `N`.

### Mark Y — fixable by editing topic content

- Wrong or imprecise wording, grammar, or articles: `"a OpenShift Platform Plus
  subscription"` should be `"an"`.
- Duplicated words: `"Use use --set imagePullSecrets.allowNone=true"`.
- Technically incorrect or stale claims, especially 4.11 content that is wrong for 5.0 —
  anything asserting StackRox Scanner still exists.
- Version values baked in at migration: `{rhacs-version}` frozen at `4.11.0` in download
  URLs and image tags.
- Missing table captions.
- `Additional resources` lost at module or assembly level, or a list that converted with
  one link missing. Count the links.
- Headings left with nothing under them, such as an empty `Related information`.
- Short descriptions that repeat a sibling verbatim or do not describe their own topic.
- Terminology or convention inconsistent between prose and table, such as
  `Disabled`/`Enabled` against `False`/`True` for one Boolean.
- Titles that mislead or bury the point, where the correct title is determinate — a
  Tech Preview topic titled to hide that it is Tech Preview.
- Cross-reference link text that does not match the target's actual title.
- Inline prose referring to a section by its pre-migration name.
- Content truncated in conversion: a table row missing its first sentence.
- Incomplete code or command examples.
- Passages duplicated verbatim across two topics.

### Mark N — not fixable in topic content

- Rendering and stylesheet defects from the conversion pipeline: the all-caps
  `ADDITIONAL INFORMATION:` / `PREREQUISITE` / `AFTER COMPLETING THE TASK` labels,
  heading font sizes that invert the visible hierarchy, double-spaced code blocks,
  table columns too narrow to read.
- Navigation and IA placement questions — "should Uninstall be under the Install nav?".
  These need a ditamap change and a human decision.
- Title drift framed as an open question rather than a determinate correction, and
  parent/child title repetition needing a naming call.
- Missing PDF front or back matter: legal notice, copyright, feedback section.

### Mark N — blocked or undecidable

- Blocked on an unmerged upstream PR. Cite the PR in column G.
- An open question to the team with no determinate right answer.
- Content slated for deletion in 5.0, where the fix is not worth it.
- Broken in the `.adoc` source and awaiting a source-side decision.
- Explicitly not reviewed.

When a note is genuinely borderline, name the closest precedent row and follow it. When
no precedent fits, mark `N` and say why in column G rather than guessing at a fix.

## Step 3 — Triage and write column E

For each row in the block where column D is **empty**, decide `Y` or `N` and write it to
column E. Skip rows where D is non-empty.

While the publication freeze is in force, run three tests in this order and stop at the
first `N`:

1. **Is it a publication blocker?** A build error, or content that is wrong in one of the
   ways listed in [Publication freeze rules](#publication-freeze-rules). If not, `N`,
   deferred.
2. **Do the topics it touches carry conditional markup?** You cannot know until you have
   downloaded them at Step 4, so leave this open here and revise the verdict there. If
   the category is one of the six that usually carry conditionals, say so when you report
   the split, so nobody reads the `Y` count as final.
3. **Does the fix live inside a DITA topic's content?** The Step 2 discriminator, applied
   last rather than first.

Expect this to produce far more `N` than the precedents alone would. On a category with
twenty findings, two or three blockers is a normal result, not a sign you have missed
something.

Write the whole column in one call rather than cell by cell:

```bash
gws sheets spreadsheets values update \
  --params '{"spreadsheetId":"<tracker-spreadsheet-id>","range":"Sheet1!E341:E364","valueInputOption":"RAW"}' \
  --json "$(cat /tmp/e.json)"
```

Build the payload with Python and pass it from a file — findings contain quotes and
apostrophes that break shell quoting. Use an empty string for skipped rows so the
positional alignment of the range holds.

Read the range back and confirm it landed before continuing.

Then report the split to the user: how many `Y`, how many `N`, how many skipped on D.
Break the `N` count down into deferred as a non-blocker, out of scope under the embargo,
and not fixable in topic content, so the deferred set is visible as work that still has
to happen later.
This is a natural checkpoint — if the user disagrees with a verdict, fix it now, before
any topic work.

These verdicts are provisional. They come from the note alone, with no topic open yet.
Step 5 may overturn one once the current AEM content is in view.

## Step 4 — Identify the .dita files

Start from the category folder, but **do not assume the topics live there.** Confirmed
counterexample: `reference/roxctl-cli-command-reference.ditamap` pulls 40 topics from
seven folders — `reference`, `configure`, `get-started`, `integrate`, `administer`,
`secure`, and `troubleshoot`. Folder is a weak signal; the map is authoritative.

Category to folder: `What's new` → `whats-new`, `Get started` → `get-started`, and
otherwise the lowercased category name.

Resolve each finding to a topic in this order, stopping at the first that succeeds:

1. **Inventory join.** Inventory column I is the published DITA title. Match the tracker's
   column B against column I, then take column G's basename — `modules/install-roxctl-cli-binary.adoc`
   becomes `install-roxctl-cli-binary.dita`. This is the most reliable route.
2. **Map listing.** `map_topic_list` on the category's ditamap returns every topic path
   with its title. Match the title.
3. **Search.** `search_dam` with `type: "dita"` scoped to the base path.

Verify the chosen file with `download_file` and confirm the title and content match the
finding before editing. A wrong-file edit is worse than no edit.

**Then check the downloaded content for conditional markup**, as described in
[Detecting a conditionalized topic](#detecting-a-conditionalized-topic). Search the file
for `otherprops`, `props`, `audience`, `platform`, `product`, `deliveryTarget`, and
`rev`. One hit anywhere puts the whole file out of scope:

- Do not stage an edit to it, and do not include it in any upload.
- Revise column E to `N` if that was the only topic the finding touched.
- Name the file, the attribute, and its value in column G, so whoever does the manual
  pass knows what they are looking at and does not have to find it again.
- Tell the user at the [Step 8](#step-8--approval-gate) gate which topics were skipped
  this way, listed separately from the ones you decided not to fix on the merits.

This check is cheap and it is the last thing standing between an automated run and the
blocker the team is trying to plan around. Run it on every file, every time, including
files in categories that are supposed to be clear.

Watch for two traps seen in this content set:

- **Duplicate titles.** `configuring-output-format-options.dita` and
  `configuring-output-format.dita` both carry the title "Output format options".
  Disambiguate on body content, not title.
- **Stub topics.** Some topics have a title and shortdesc with an empty `<conbody/>`.
  A finding of "this page has no content" is accurate, but filling it is authoring new
  content, not applying a fix — mark `N` and say so.

Write the resolved DAM paths to column F, one row per finding, comma-separated if a
finding touches several. Write `-` for rows marked `N`.

## Step 5 — Check the finding against the current AEM content

**The DITA that is in AEM right now is the authority.** Download each resolved topic with
`download_file` and read it against the note.

The question is only this: **does the problem the note describes exist in the current
topic?**

- **Yes — fix it.** It does not matter what the PDF shows, how old the note is, or
  whether the wording has drifted since the review. The note applies to live content, so
  it gets fixed.
- **No, and the content is correct.** Either someone fixed it after the PDF was
  generated, or the defect never lived in the topic source. Do not upload. Record which
  case it is in column G.

Never let the PDF overrule the current content in either direction. A finding is not
dismissed because the PDF looks fine, and not actioned because the PDF looks wrong.

### What the PDF is for

The PDF is a historical snapshot and a locator — never the deciding evidence. Use it for
two things only:

1. **Finding the content a terse note refers to.** Notes cite pages constantly
   ("Page 18 the example reads..."). Pull the page to see what the reviewer was looking
   at:

   ```bash
   pdftotext -layout <pdf-path> /tmp/ff.txt   # form feeds separate pages
   python3 -I -c "
   pages = open('/tmp/ff.txt').read().split('\x0c')
   print(pages[17])   # zero-based: page 18
   "
   ```

2. **Separating content defects from rendering defects**, which feeds straight back into
   the Step 2 rubric. If the note describes a visual problem and the DITA source is
   correct, the fault is in the conversion stylesheet and no topic edit will fix it.

### Revising a Y to an N

Step 3 triages from the note alone, before any topic is open. Step 5 is the first time
you see the real content, so a verdict can legitimately change here — most often when
what read like a content defect turns out to be correct in source and wrong only in the
render.

When that happens, rewrite the cell in column E, say so in column G, and tell the user in
the Step 10 report. Do not silently leave a `Y` on a row you then skip.

### Before trusting a visual defect

`pdftotext` manufactures false findings. Render the page and look at it:

```bash
pdftoppm -png -r 110 -f <page> -l <page> <pdf-path> /tmp/pg
```

Nested list markers and code block indentation both extract badly and render correctly.

## Step 6 — Resolve .adoc references

When a note names an `.adoc` file, or when the current DITA is wrong and you need the
source of record to know what it should say:

1. Find the category block in the inventory tab the same way as Step 1 — read column A,
   take the header row + 1 to the row before the next non-empty A cell. At the last check
   `Reference` sat at A1302 with rows 1303–1357.
2. Read `A<start>:I<end>`.
3. Match the note's filename against column G.
4. Read the file from the repo root on `rhacs-jtbd`. Resolve `include::` one level deeper
   where an assembly pulls in modules.

The `.adoc` gives you the correct *wording*. It does not decide whether a fix is needed —
the current AEM content already settled that in Step 5. Where the two have diverged
legitimately since migration, keep the AEM version and fix only what the note describes.

## Step 7 — Draft and validate the fixes

Save each topic you downloaded in Step 5 into the staging directory, edit a copy there,
and keep the original alongside for diffing:

```
/tmp/mcf-<category>/orig/<name>.dita
/tmp/mcf-<category>/new/<name>.dita
```

Editing rules:

- **Change only what the finding describes.** No reformatting, no reindentation, no
  reflowing, no drive-by improvements. A clean diff is what makes review possible.
- Preserve the XML declaration, DOCTYPE, and the root element's `id` exactly.
- Keep DITA element choice idiomatic: `<title>` on `<table>` for a caption, `<xref>` for
  cross-references, `<related-links>` for additional resources.
- Where the `.adoc` source gives the correct text, use it verbatim.
- Honour the project's documentation standards in CLAUDE.md for any prose you write:
  sentence case headings, no parentheticals, imperatives for procedure titles.

Validate every edited file before it goes anywhere near AEM:

```
validate_dita(content=<new file content>, filename=<name>.dita)
```

A file that fails validation does not get uploaded. Fix it or drop the fix and record
why in column G.

Then produce a unified diff per file for the approval step:

```bash
diff -u /tmp/mcf-<category>/orig/<n>.dita /tmp/mcf-<category>/new/<n>.dita
```

## Step 8 — Approval gate

**Stop here.** Present to the user:

- A table of every file to be changed: DAM path, the tracker rows driving it, and a
  one-line summary of the edit.
- The full unified diff for each file.
- Anything you decided not to fix after investigation, and why.

Wait for explicit approval. Approval for one batch does not carry to a later one.

Then upload, batching all edits to a topic into a single call, at most 10 files per call:

```
upload_content(
  aemPath="/content/dam/ccs-docs/advanced-cluster-security/<version>/<folder>",
  files=[{path: "<name>.dita", content: "<new content>"}],
  replace=true, createVersion=true, jiraId="<ticket if known>"
)
```

`createVersion: true` is what makes this reversible — never turn it off. Ask for a Jira
ID if the user has one; it lands in the version label and comment.

If an upload fails because the asset is checked out by someone else, do not retry or work
around it. Record the row as not applied, name the holder if the error gives one, and
move on.

After uploading, confirm with `check_status` on each path, and re-download one changed
file to verify the content that landed is the content you sent.

## Step 9 — Write column G

For every row in the block, write what actually happened. Match the reviewer voice of
columns B and C: plain prose, no markup, no bullets.

- Applied: name the change and the file —
  `Added the missing table caption "Release dates" to whats-new-release-dates.dita.`
- Already correct: `Already fixed in the current DITA - the PDF predates the fix.`
- Verdict revised at Step 5: say what the current content showed —
  `Source is correct in the current DITA, the defect is in the render only - reassessed as not relevant.`
- Not relevant: give the reason, in the vocabulary of the precedent —
  `Conversion stylesheet defect, not fixable in topic content.`
- Deferred under the publication freeze: name the defect so it is not lost, then say why
  it waits — `Duplicate passage across the two topics, confirmed in the current DITA.
  Deferred until after publication - not a publication blocker.`
- Out of scope under the conditionals embargo: name the file, the attribute, and the
  value, so the manual pass can go straight to it —
  `Not applied - scanning-virtual-machines.dita carries otherprops="file-monitoring" on
  a paragraph in the Technology Preview note. Conditionalized topics need a manual fix
  with the conditionals verified.`
- Partly applied because one of several topics was conditionalized: say which went and
  which stayed —
  `Fixed the link text in retrieving-the-collector-logs.dita. Left
  configuring-and-integrating-the-rhacs-plugin-with-red-hat-developer-hub.dita
  untouched - it carries otherprops="file-monitoring".`

Column F still records every DAM path the finding resolved to, including the
conditionalized ones that were skipped. The path is how somebody finds the topic later;
dropping it would hide the remaining work.
- Blocked: cite the blocker, including the PR URL where there is one.
- Attempted and failed: say so plainly, including validation failures and checkout locks.

Write the range in one call, same payload-from-file approach as Step 3, then read it back
and confirm. Leave rows skipped on column D untouched.

Do **not** write to column D or H. Marking the finding fixed and the check complete is
the human's call.

## Step 10 — Report

- Category, PDF path, tracker rows processed, and the row range of the block.
- Triage split: `Y`, `N`, and skipped on column D, with the reasoning for any verdict
  that went against an apparent precedent. Split the `N` count into deferred as a
  non-blocker, out of scope under the embargo, and not fixable in topic content.
- **The deferred list, in full.** These are real defects the team has chosen to postpone,
  not findings that were dismissed. Listing them is what makes the post-publication pass
  possible, and it is the part of the report most worth reading once the freeze lifts.
- **Every topic skipped for carrying conditional markup**, with its DAM path, the
  attribute, and the value found. This list is the handover to whoever does the manual
  conditionals pass, and it is also evidence that the embargo was applied rather than
  assumed. Report it even when it is empty, so the reader knows the check ran.
- Topics changed, with DAM paths and the version created for each.
- Findings marked `Y` that you could not apply, and what blocks each.
- Findings where the current DITA was already correct — useful signal that the PDF is
  stale and worth regenerating.
- Any column E verdict revised at Step 5 once the live content was in view, with the
  before and after.
- Any defect that looks systemic across categories rather than specific to this one, and
  is better raised with the conversion team as a batch than fixed topic by topic.
````

## Prompt elements

What each part of the skill is doing, and why it is written that way.

### Inputs you supply

The category and the PDF path. Everything else is derived. The skill refuses to start with only one of the two, and it verifies the git branch before reading any source file, because both mistakes produce work that looks right and is wrong.

### Column d as a hard stop

A finding a human has already disposed of is skipped completely - not re-assessed, not annotated, not touched. This is stated in the Rules block at the top rather than in the step where it applies, because it is the rule most likely to be eroded by a plausible-sounding reason to make an exception.

### Triage by precedent, not by rule

Step 2 reads the human verdicts already in the sheet and reconstructs the reasoning behind them, rather than applying a list of categories. The lists in the step are a summary of those precedents, not a replacement for them. When a note is borderline the instruction is to name the closest precedent row and follow it, and when nothing fits, to mark it not relevant and explain why rather than guess at a fix.

### The current content is the authority

Step 5 is the correction to the obvious but wrong way to build this skill, which is to trust the PDF the reviewer was looking at. The PDF is a historical snapshot. The only question that matters is whether the problem exists in the DITA that is in the CCMS right now. A finding is not dismissed because the PDF looks fine, and not actioned because the PDF looks wrong. The PDF is kept for two narrow jobs: locating the content a terse note refers to, and telling a content defect from a rendering defect.

This is also why Step 5 is allowed to overturn a Step 3 verdict. Triage happens before any topic is open, so the first look at real content is the first chance to find that what reads like a content defect is correct in source and wrong only in the render. The skill is required to rewrite the verdict and say so, rather than quietly skip the row.

### Staging and diffs

Every edit is made to a copy in a staging directory with the original kept alongside, so a unified diff is always available. The editing rules are deliberately restrictive - change only what the finding describes, preserve the declaration, DOCTYPE, and root id exactly, no reformatting - because the diff is the only thing the reviewer at the approval gate actually reads. A diff with incidental reindentation in it does not get reviewed; it gets waved through.

### The approval gate

Step 8 is a full stop, not a notification. It presents the file table, the diffs, and everything the skill decided not to fix after investigating, then waits. Uploads create a version and are batched per topic. A checked-out asset ends the attempt for that file and is recorded as not applied, rather than retried or worked around, because the lock usually means somebody else is editing it.

### Tracker writes

The skill writes three columns and reads each range back after writing it. Payloads are built in Python and passed from a file rather than inlined in the shell, because findings and outcome notes are full of quotes and apostrophes. Row numbers are re-derived at run time, never cached, because the review skill inserts rows into the same sheet and everything below a new category shifts down. Skipped rows are written as empty strings so the positional alignment of the range holds.

What the skill never writes is the disposition column or the sign-off column. Deciding that a finding is fixed, and that the check is complete, stays with a person.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
