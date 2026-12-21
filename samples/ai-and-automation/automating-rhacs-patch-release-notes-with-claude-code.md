---
layout: default
title: "Automating RHACS patch release notes with Claude Code"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that drafts RHACS patch release notes from a Jira release version and how to save and run it from my ~/.claude/skills folder, so that I can produce the notes without classifying every issue and rewriting house style by hand."
contributed_to: "RHACS documentation"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that drafts RHACS patch release notes from a Jira release version and how to save and run it from my ~/.claude/skills folder, so that I can produce the notes without classifying every issue and rewriting house style by hand.

---

# Automating RHACS patch release notes with Claude Code

Use this Claude Code skill to produce patch release notes for Red Hat Advanced Cluster Security (RHACS) from a Jira release version. Claude gathers the inputs, syncs the branches, classifies every issue, drafts the notes in house style, lints them with Vale, and pushes a topic branch. You approve each step.

The work the skill removes is not the writing. It is the classification: deciding which of a hundred closed issues belong in a customer-facing release note and which are internal refactoring, then rendering each survivor in the same three-part sentence as every previous release.

The skill stops short of opening a pull request. It pushes a topic branch and leaves the rest to you, because the last review of release note wording should happen in a diff that a human opened deliberately.

## Prerequisites

Set these up once before you run the skill for the first time.

### Tools on your machine

- Claude Code, with the skill saved as described in the next section.
- The Atlassian MCP server, configured and authenticated, so the skill can list the issues attached to a Jira release version. See the companion guide in this section for the setup.
- `git`, with a clone of `openshift/openshift-docs` and an `upstream` remote. The skill rebases on `upstream` before it writes anything.
- `vale`, with the repository's styles synced. The skill runs `vale sync` and then lints only the files it changed.
- `gh`, the GitHub CLI, used to check whether a related patch release pull request is already open.

### Access and inputs

- The patch release version, for example `4.10.2`, and its GA date.
- A link to the Jira release board for that version, and a link to the documentation ticket.
- The list of supported documentation branches the release has to land on.
- Write access to your fork of `openshift/openshift-docs`, so the topic branch can be pushed.

### Before the first run

- Read two or three existing patch release note modules. The skill matches their tone, and the quickest way to judge its output is to know what it is imitating.
- Confirm the Jira board link points at the release version rather than a filter. The skill derives the issue list from the version ID in that URL.
- Decide the base branch. It is derived from the patch version — `4.10.2` implies `rhacs-docs-4.10` — and a wrong base produces a clean-looking branch cut from the wrong place.

## Save the skill

1. Create the skill folder:
   ```bash
   mkdir -p ~/.claude/skills/rhacs-patch-release-notes
   ```
2. Create a file named `SKILL.md` inside that folder. The file must be named `SKILL.md`.
3. Add the YAML frontmatter shown below as the first lines of the file.
4. Paste the workflow content from the **Skill** section of this document below the frontmatter.
5. Save the file and restart Claude Code so it picks up the new skill.
6. Verify that the skill loaded by starting Claude Code and typing `/rhacs-patch-release-notes`.

### Frontmatter

```yaml
name: rhacs-patch-release-notes
description: Create patch release notes for RHACS from a Jira release version. Use when the user asks to create or draft release notes for an RHACS patch or z-stream release.
```

### Where the skill lives

- **Folder name:** Becomes the skill name and the slash command. Use lowercase and hyphens only.
- **Description:** Claude reads this to decide when to invoke the skill. State both what it does and when to use it.
- **`~/.claude/skills`:** Makes the skill available in every project on your machine.
- **`<repo>/.claude/skills`:** Makes it available only in that repository. Commit it there to share the skill with your team.

## Run the skill

Start Claude Code in your clone of `openshift/openshift-docs` and type the slash command.

```text
/rhacs-patch-release-notes
```

Claude asks for the five inputs, echoes them back, and works through the run. There are two points where it stops. The first is after classification, when it shows a categorized table of every issue with a verdict and the count it intends to document — that is the cheapest place to overrule it, because nothing has been written yet. The second is the Vale review, where it presents each error and warning and waits rather than fixing silently.

After you approve, it writes the modules, updates the attributes and include directives, and pushes the topic branch. Opening the pull request stays manual.

## Dry run the workflow

To perform a dry run of the **Create the release notes for a patch release** workflow, use the following prompt:

> "I want to perform a DRY RUN of the 'Create the release notes for a patch release' workflow. Follow the CLAUDE.md steps, but:
> - Do not execute any git push or git rebase commands. Just list them.
> - Do not post the comment to the Jira Doc ticket. Just show me the text you would post.
> - Show me the file content you generated before saving it."

## Customize the skill for your team

The skill is wired to RHACS, the `openshift-docs` repository, and one branch-naming convention. Each of those is a value in `SKILL.md` rather than logic, so another product team can adopt it by editing the file.

### 1. Point the skill at your repository and branches

Change the repository, the `upstream` remote, and the base-branch derivation. The rule that turns `4.10.2` into `rhacs-docs-4.10` is the piece most likely to differ, and getting it wrong produces a branch cut from a plausible but wrong base.

### 2. Replace the issue source

The skill lists issues from a Jira release version through the Atlassian MCP server. If you track releases elsewhere, this is the section that changes most. Keep the requirement that the issue list is derived from a release version rather than a hand-assembled list, because that is what makes the run reproducible.

### 3. Rebuild the classification rules

The include and exclude lists are the heart of the skill. They encode what your team considers customer-facing: user-visible UI changes and customer-reported bugs in, internal refactoring and dependency bumps out. Replace the examples with ones taken verbatim from your own past release notes, and keep the instruction to ask rather than guess when a ticket is borderline.

### 4. Rewrite the house style

The three-part Problem–Solution–Result sentence and the inline CVE format are RHACS conventions. Replace them with your own, and keep the explicit list of what must never appear — internal architecture, memory figures, implementation detail — because that list is doing more work than the positive instruction.

### Checklist for a new team

- Repository, remote, and base-branch derivation updated.
- Issue source and release-version lookup replaced.
- Include and exclude classification lists rebuilt from your own release notes.
- House-style sentence pattern and CVE format replaced.
- File paths and attribute names updated for your repository layout.
- Approval gates after classification and after Vale left as they are.
- Dry run completed against a past release before the first real run.

## Skill

````markdown
# Claude Code: RHACS patch release notes workflow

This file guides Claude on how to generate patch release notes for Red Hat Advanced Cluster Security (RHACS).

### Build and lint commands

- **Linting (Vale only):**
  ```bash
  git diff --name-only --diff-filter=d HEAD | grep '\.adoc$' | xargs -r vale
  ```
- **General Build:** Documentation is written in AsciiDoc (`.adoc`).

### Release notes workflow: "Create the release notes for a patch release"

When this command is triggered, Claude must follow these steps in order:

1. **Gather Inputs:** Prompt the user for:
   - **Patch release version** (e.g., `4.10.2`)
   - **GA Date** (e.g., `8 April 2026`)
   - **Jira board link** (e.g., `https://redhat.atlassian.net/projects/ROX/versions/104472/tab/release-report-all-issues`)
   - **Supported doc version branches** (e.g., `rhacs-docs-4.8`, `rhacs-docs-4.9`, `rhacs-docs-4.10`)
   - **Doc ticket link** for the release (e.g., `https://redhat.atlassian.net/browse/ROX-33859`)

2. **Base Branch Preparation & Sync:**
   - **Identify Base Branch:** Calculate the base branch from the patch version (e.g., `4.10.2` -> `rhacs-docs-4.10`).
   - **Check Current Branch:** Run `git branch --show-current`. If it is not the calculated base branch, run `git checkout <base-branch>`.
   - **Sync with Upstream:**
     ```bash
     git fetch upstream <base-branch> && git rebase upstream/<base-branch> && git push origin <base-branch> -f
     ```

3. **Intelligent Branching:**
   - **Calculate Topic Branch Name:** Extract the Jira ID from the Doc ticket (e.g., `ROX-34180` -> `ROX34180`) and combine with the base branch name (e.g., `ROX34180-rhacs-docs-4.10`).
   - **Execution:** Create the topic branch from the fresh upstream source:
     ```bash
     git checkout -b <calculated-topic-branch-name> upstream/<base-branch>
     ```

4. **Style Reference & Multi-Branch Sync:**
   For **each** branch listed in the **Supported doc version branches** input:
   1. `git checkout <branch-name>`
   2. `git fetch upstream <branch-name>`
   3. `git rebase upstream/<branch-name>`
   4. `git push origin <branch-name> -f`
   5. Scan existing release note files to analyze tone and structure.

   **Check for Related Patch Release PRs:**
   - Search for open PRs in `openshift/openshift-docs` authored by `kcarmichael08` or `jlprevatt` related to RHACS patch releases:
     ```bash
     gh pr list --repo openshift/openshift-docs --author kcarmichael08 --state open --search "RHACS" --json number,title,url
     gh pr list --repo openshift/openshift-docs --author jlprevatt --state open --search "RHACS" --json number,title,url
     ```
   - Report any found PRs (e.g., `4.8.11`, `4.9.5`) with links.

   **Check for Matching ROX Tickets:**
   - Fetch changed files and extract ROX ticket numbers (including `//ROX-XXXXX` comments):
     ```bash
     gh pr view <PR-NUMBER> --repo openshift/openshift-docs --json files --jq '.files[].patch'
     ```
   - Compare extracted ROX tickets with the current release and report matches (ticket ID, PR number, version).

   **Ensure Text Consistency for Matching Tickets:**
   - Compare descriptions across releases and reuse identical wording where possible (e.g., `ROX-34121` / `CVE-2026-35469`).

   **Return to Topic Branch:**
   ```bash
   git checkout <calculated-topic-branch-name>
   ```

5. **Analysis Phase (Persona: Release Engineer):**
   Use the Atlassian MCP to list issues for the version ID found in the Jira board link.

   - **A. Security Vulnerabilities:**
     - Rule: Issue type is `Vulnerability` OR summary starts with `CVE-`.
     - Action: Document all unique security vulnerabilities regardless of status (`New`, `In Progress`, `Closed`, etc.).
   - **B. Bug Fixes:**
     - Rule: Everything else that is not a security vulnerability.
     - **Include** if it involves user-visible UI changes, customer-reported bugs, noticeable user-facing performance gains, CLI/API/Operator behavior changes affecting deployments, documentation fixes clarifying confusion, fixes preventing user-visible errors, or restored user-facing features.
     - **Exclude** internal refactoring, memory/query optimizations without user-visible impact, internal architecture/reconciliation changes, dependency/RPM bumps, build/tooling changes, code cleanup, pruning/GC internals, or fixes lacking release note content.
     - **When in doubt:** Present the ticket to the user and ask before deciding.
   - **Output & Review:** Present a categorized analysis table and the summary `"Total issues to document: X out of Y"`.
   - **Jira Action:** After user confirmation, post the analysis comment to the Doc ticket using the `jira` CLI.

6. **Execution Phase (Writing & Attributes):**
   - **Version Formatting:** Remove dots (e.g., `4.10.2` -> `4102`).
   - **Update Attributes:** In `modules/common-attributes.adoc`, add or update `:ga-date-<clean-version>:` and `:rhacs-version:`.
   - **For Version 4.10 and above:**
     1. Create or update `modules/bug-fixes-in-version-<clean-version>.adoc`.
     2. Update `modules/release-dates-<major-minor>.adoc` (e.g., `modules/release-dates-410.adoc`) in version order.
     3. Add the include directive to `release_notes/<major-minor>-release-notes.adoc`:
        ```asciidoc
        include::modules/bug-fixes-in-version-<clean-version>.adoc[leveloffset=+1]
        ```
   - **For Versions below 4.10:** Follow the legacy file structure.

   #### Bug Fix Writing Style Guidelines
   - **DO:** Keep entries to 1–2 sentences using the Problem–Solution–Result structure (`Before this update, ... With this release, Red{nbsp}Hat ... As a result, ...`), focusing strictly on user-visible symptoms and benefits.
   - **DO NOT:** Expose internal architecture, query patterns, memory figures, protobuf/deserialization internals, reconciliation logic, or implementation details.

   #### CVE Documentation Format (Inline Style)
   - Do **not** create a separate `== Security Vulnerabilities` heading.
   - After bug fixes, add: `This release also addresses the following security vulnerabilities:`
   - Precede each entry with `//ROX-XXXXX` and format as:
     ```asciidoc
     //ROX-34121
     * Kubelet, CRI-O, kube-apiserver: Denial of service via SPDY streaming code (link:https://access.redhat.com/security/cve/CVE-2026-35469[CVE-2026-35469])
     ```
   - Escape special characters with AsciiDoc passthroughs (`+++...+++`) and combine duplicate vendor entries where appropriate.

7. **Validation Phase (Interactive):**
   - Run `vale sync`, stage changes with `git add`, and lint modified `.adoc` files with `vale`.
   - Present all errors, warnings, and suggestions for user approval before fixing or ignoring.
   - Known potentially acceptable exceptions: quoted error text, component casing, readability above grade 9, known acronyms (`RHACS`, `SPDY`, `JOSE`), and AsciiDoc attribute references.
   - Rerun Vale after approval/fixes to confirm the final state.

8. **Deployment Phase:**
   Commit and push the topic branch:
   ```bash
   git push -u origin <calculated-topic-branch-name>
   ```
````

## Summary reference

- **Inputs:** Patch release version, GA date, Jira board link, supported doc version branches, Doc ticket link.
- **Branch handling:** Base branch sync, upstream-cut topic branch, multi-branch sync, related PR check.
- **Classification:** Security vulnerabilities, filtered bug fixes, uncertain tickets, approval-gated analysis table.
- **Writing rules:** Three-part structure, 1–2 sentences, no internals, inline CVE entries, targeted AsciiDoc files.
- **Validation & delivery:** Interactive Vale review, accepted exceptions, push topic branch (PR creation remains manual).

## Prompt elements

What each part of the skill is doing, and why it is written that way.

### Inputs gathered up front

All five inputs are collected before any branch is touched. Gathering them first means the expensive part of the run — branch syncing and issue classification — never starts against a half-specified release.

### Sync before branching

The base branch is rebased on `upstream` and the topic branch is cut from the fresh upstream source rather than from whatever was checked out locally. A stale local base is the failure that produces a clean diff against the wrong content.

### Classification is approval-gated

The skill presents a categorized table and a count, then stops. It is gated because the include and exclude rules are judgment encoded as examples, and judgment encoded as examples is right most of the time rather than all of the time. Reviewing a table costs a minute; reviewing a finished release note for an issue that should never have been in it costs more.

### When in doubt, ask

A ticket that fits neither list is brought to the user rather than decided. The alternative is a confident guess, and a confident guess in a release note reaches customers.

### No internals in the prose

The explicit list of things that must never appear — architecture, query patterns, memory figures, deserialization detail — does more work than the positive style rule. Release note drafts fail by explaining the implementation, and naming the failure directly is what prevents it.

### Vale review is interactive

Errors and warnings are presented for approval rather than auto-fixed, with a short list of exceptions that are usually acceptable. Auto-fixing a style warning inside quoted error text changes the quoted text, which is a defect the linter cannot see.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
