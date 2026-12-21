---
layout: default
title: "Preview link check skill"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that audits the Netlify deploy previews of openshift-docs pull requests for broken links and missing anchors and writes a Markdown report, so that I can check a batch of pull requests without opening every preview page myself."
contributed_to: "Customer Content Services (CCS) team"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **Customer Content Services (CCS) team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to build a Claude Code skill that audits the Netlify deploy previews of openshift-docs pull requests for broken links and missing anchors and writes a Markdown report, so that I can check a batch of pull requests without opening every preview page myself.

---

# Preview link check skill

Use this Claude Code skill to audit the Netlify deploy previews of a batch of `openshift/openshift-docs` pull requests. Claude pulls the preview URLs from the latest previewbot comment, crawls the main content column of each page, verifies that every link and fragment resolves, filters out known false positives against the local AsciiDoc source, and writes a Markdown report covering only the pull requests that are actually broken.

## Save the skill

1. Create the skill folder:
   ```bash
   mkdir -p ~/.claude/skills/preview-link-check
   ```
2. Create a file named `SKILL.md` inside that folder. The file must be named `SKILL.md`.
3. Add the YAML frontmatter shown below as the first lines of the file.
4. Paste the workflow content from the **Skill** section of this document below the frontmatter.
5. Save the file and restart Claude Code so it picks up the new skill.
6. Verify that the skill loaded by starting Claude Code and typing `/preview-link-check`.

## Frontmatter

```yaml
name: preview-link-check
description: Audit the Netlify deploy previews of openshift/openshift-docs pull requests for broken links and missing anchors, then write a Markdown report. Extracts preview URLs from the latest ocpdocs-previewbot comment, crawls only the main content column, verifies fragments, filters known false positives against the local AsciiDoc source, and reports only the PRs that are actually broken. Read-only — never edits, commits, or pushes.
argument-hint: "<pr-number>... (e.g. 112160 112161 112167)"
allowed-tools: Read, Write, Glob, Grep, Bash
```

### Where the skill lives

- **Folder name:** Becomes the skill name and the slash command. Use lowercase and hyphens only.
- **Description:** Claude reads this to decide when to invoke the skill. State both what it does and when to use it.
- **`~/.claude/skills`:** Makes the skill available in every project on your machine.
- **`<repo>/.claude/skills`:** Makes it available only in that repository. Commit it there to share the skill with your team.

## Helper scripts

The skill folder ships three scripts that the workflow calls:

- **`scripts/collect-previews.sh`** collects the preview URLs from the latest previewbot comment on each pull request.
- **`scripts/crawl.py`** crawls the main content column of each preview page and collects the links.
- **`scripts/verify-anchors.py`** checks that every fragment resolves to an anchor that exists on the target page.

## Skill

````text
# Preview link check

Audit the Netlify deploy previews for a set of `openshift/openshift-docs` pull
requests and write a Markdown report.

## Input

- **PR numbers** — passed as arguments, or pasted by the user as a list of
  numbers or PR URLs. If none were given, ask for them.
- **Output path** — default `<repo-parent>/preview-link-check-<YYYY-MM-DD>.md`.
  If a report already exists at that path, update it rather than overwriting
  from scratch. See [Updating an existing report](#updating-an-existing-report).
- **Local repo** — a clone of `openshift/openshift-docs`. Needed for the source
  cross-check in step 4. Default: the current working directory if it is that
  repo.

## Rules

These are absolute and override any instinct to be helpful:

- **Make no fixes.** Do not edit, commit, or push anything. This is read-only
  reconnaissance. If you spot a fix, name it in the report; do not apply it.
- **Report only PRs that have broken links.** Clean PRs belong in the appendix
  and nowhere else.
- **Never report a finding you have not verified.** Every failure class below
  has a known false-positive mode. A false positive costs the user more than a
  missed edge case, because it sends them chasing a link that works.
- **Write the report outside the git working tree.** A report inside the repo
  can be swept into a commit by a stray `git add .`.

## Procedure

### 1. Collect preview URLs and their status

```bash
scripts/collect-previews.sh <pr>... > /tmp/status.tsv
```

Output is `status<TAB>pr<TAB>url`.

The script reads the **most recent** `ocpdocs-previewbot` comment on each PR.
Only the latest one is valid — earlier comments hold paths from earlier commits
and produce spurious 404s.

### 2. Triage non-200 previews

For every preview URL that did not return 200, request the site root
`https://<pr>--ocpdocs-pr.netlify.app/`.

- Root also 404s → the whole Netlify deploy is gone. This is a **dead preview**,
  a build problem, not a content problem.
- Root serves but the page 404s → the page path is genuinely wrong.

For dead previews, record `mergeStateStatus`:

```bash
gh pr view <pr> --repo openshift/openshift-docs --json mergeStateStatus,updatedAt
```

Prow cannot build a `DIRTY` PR, so a conflicted PR never gets a fresh preview.
That is usually the whole explanation.

### 3. Crawl the live preview pages

```bash
python3 scripts/crawl.py            # reads /tmp/status.tsv, writes /tmp/linkcheck.json
```

What the crawler does, and why each part matters:

- Parses HTML with `html.parser`, not regex. In rendered preview pages,
  **internal hrefs use single quotes** (`href='...'`) and external ones use
  double quotes. A `grep 'href="'` silently misses every internal link and will
  tell you a link has vanished when it has not.
- Extracts links only from the main content column, the `div` whose class holds
  both `main` and `col-md-9`. Page chrome and nav contribute ~250 identical
  links per page and will bury the signal.
- Resolves to absolute URLs, deduplicates globally across all pages, and
  requests each unique target exactly once.
- For links with a fragment, parses the target page and checks the fragment
  against every `id` and `name` attribute.
- Sorts results into four buckets: `broken`, `anchor_misses`, `manual`,
  `stats`.

### 4. Cross-check every anchor miss against the source

**This step is mandatory.** `anchor_misses` is raw and mostly false positives.

```bash
python3 scripts/verify-anchors.py <path-to-openshift-docs-clone>
```

The reason: a link of the form `page#page-top-id` never matches an element,
because the rendered `<h1>` of an assembly carries no `id` attribute. The link
still lands exactly where intended, at the top of the target page. This is
typically ~90% of raw anchor misses.

The script resolves each URL path back to its `.adoc` source, reads the file's
first `[id="..."]`, and classifies:

- fragment == the assembly's top-level ID → **false positive**, discard
- fragment != it → **genuinely broken**, report

Do not shortcut this with a naming heuristic. "Module IDs contain `_{context}`,
assembly IDs don't" looks reliable and is not — it silently dismisses real
breakage where an assembly was renamed and the stale anchor also lacks a
suffix. On the 73-PR run, the source cross-check caught 3 of 6 real mismatches
that the heuristic would have thrown away.

Spot-check anything the script cannot resolve by reading the source file
directly.

### 5. Known false positives

Exclude these, but verify rather than assume.

**Hosts that block automated requests.** 403 to any request, including one with
full browser headers: `docs.redhat.com`, `access.redhat.com`,
`docs.openshift.com`, `www.redhat.com`, `catalog.redhat.com`,
`connect.redhat.com`, `www.ibm.com`. Even the bare `docs.redhat.com/en/` root
403s. Never report as broken — route to "needs manual verification".

**Hosts that render anchors client-side.** `github.com`, `kubernetes.io`,
`cloud.google.com`, `api.slack.com`. The HTTP status is meaningful; the anchor
result is not. Route anchor findings to "needs manual verification".

**Preview template placeholders.** URLs containing the literal string
`Branch Build`, with a space, appear in every preview page's header and footer.
They are build scaffolding, not authored content. Ignore.

### 6. Reconcile before writing

Confirm programmatically that flagged + clean equals the total PR count, with no
duplicates and no overlap between the lists. State the counts only after this
passes.

## Report format

```markdown
# Preview link check — <short scope description>

**Date:** <YYYY-MM-DD>
**Repository:** [openshift/openshift-docs](https://github.com/openshift/openshift-docs)
**Scope:** <N> pull requests

## Summary

| Metric | Count |
|---|---|
| PRs checked | |
| PRs with broken links | |
| PRs clean | |
| Preview URLs checked | |
| Preview URLs returning non-200 | |
| Content links crawled across live previews | |
| Unique link targets resolved | |

Preview URLs were taken from the most recent `ocpdocs-previewbot` comment on each PR.

## PRs with broken links

### Preview site is dead

<one line on what this means and when they were last built>

| PR | Preview URL | PR merge state |

### Broken links on the rendered page

| PR | Broken link | Appears on page |

<A short paragraph on user-visible impact: a broken anchor lands on the correct
page but at the top, silently skipping the intended section. Note where one bad
anchor in a shared module surfaces across several PRs. Where you know the
correct ID, give it inline.>

## Findings requiring manual verification

<State plainly that these are not counted as broken.>

| PR | Link | Reason |

## Excluded false positives

### Assembly top-level IDs — approximately <n> of <m> anchor misses

<Explain the rendering convention, and state that each case was confirmed
against the source `[id="..."]` rather than pattern-matched. Say how many real
mismatches that check caught which a naive heuristic would have dismissed.>

### Bot-blocked and JS-rendered hosts

<Bulleted list of the three classes above.>

## Method

<The numbered steps, enough for someone to reproduce the run.>

## Appendix: PRs checked

### Flagged (<n>)

### Clean (<n>)

No fixes were applied.
```

## Updating an existing report

When re-running against additional or overlapping PRs:

- Update the scope line and every summary count.
- Add the new PRs to the correct appendix list; remove them from the other one
  if their status changed.
- **Correct any prose the new data invalidates.** A recovered PR leaves stale
  sentences behind elsewhere in the report — for example, a note that some other
  PR "has the same failure mode as PR X" is wrong once X has been rebuilt. Reread
  the whole report against the new results, not just the tables you touched.
- If the run happened in batches, say so, and do not invent a combined
  unique-target figure where the batches overlap.

## Reporting back

In your reply to the user, list only the PRs with broken links, grouped by
failure type. Give the report path. Call out explicitly anything you could not
verify, rather than presenting it as confirmed.
````

## Summary reference

- **Inputs:** One or more `openshift/openshift-docs` pull request numbers.
- **Discovery:** Preview URLs taken from the latest previewbot comment on each pull request.
- **Crawl:** Only the main content column, so navigation and footer links are not reported.
- **Verification:** Every link followed and every fragment checked against the anchors on the target page.
- **Filtering:** Known false positives excluded by checking the local AsciiDoc source.
- **Output:** A Markdown report listing only the pull requests that are genuinely broken. Read-only: never edits, commits, or pushes.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
