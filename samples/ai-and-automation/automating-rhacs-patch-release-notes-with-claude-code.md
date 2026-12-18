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

# RHACS patch release notes skill

Use this Claude Code skill to produce patch release notes for Red Hat Advanced Cluster Security (RHACS) from a Jira release version. Claude gathers the inputs, syncs the branches, classifies every issue, drafts the notes in house style, lints them with Vale, and pushes a topic branch. You approve each step.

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

## Frontmatter

```yaml
name: rhacs-patch-release-notes
description: Create patch release notes for RHACS from a Jira release version. Use when the user asks to create or draft release notes for an RHACS patch or z-stream release.
```

### Where the skill lives

- **Folder name:** Becomes the skill name and the slash command. Use lowercase and hyphens only.
- **Description:** Claude reads this to decide when to invoke the skill. State both what it does and when to use it.
- **`~/.claude/skills`:** Makes the skill available in every project on your machine.
- **`<repo>/.claude/skills`:** Makes it available only in that repository. Commit it there to share the skill with your team.

## Dry run the workflow

To perform a dry run of the **Create the release notes for a patch release** workflow, use the following prompt:

> "I want to perform a DRY RUN of the 'Create the release notes for a patch release' workflow. Follow the CLAUDE.md steps, but:
> - Do not execute any git push or git rebase commands. Just list them.
> - Do not post the comment to the Jira Doc ticket. Just show me the text you would post.
> - Show me the file content you generated before saving it."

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


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
