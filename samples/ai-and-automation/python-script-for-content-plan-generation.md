---
layout: default
title: "Python script for content plan generation"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to prompt Gemini to generate a Python script that calculates release milestone dates in business days and how to save and run it from the command line, so that I can produce the ACS content plan without rebuilding the schedule by hand each release."
contributed_to: "RHACS documentation"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **RHACS documentation**

> **User story.** As a Technical Writer at Red Hat, I want to know how to prompt Gemini to generate a Python script that calculates release milestone dates in business days and how to save and run it from the command line, so that I can produce the ACS content plan without rebuilding the schedule by hand each release.

---

# Python script for content plan generation

Use this Python script to generate the ACS release content plan as an AsciiDoc file, with every milestone date calculated in business days from the GA date. The script also converts the plan to HTML and DOCX.

## Generate the script with Gemini

Use this prompt to regenerate the script or adapt it for another product. Edit the filename and the milestone list before you run it:

> Write a Python 3 command-line script that generates a release content plan in AsciiDoc for a documentation team.
>
> Requirements:
>
> * Prompt me for the current release version and its GA date, the next release version and its GA date, and a path to a holidays file.
>
> * Prompt me for the Kanban board, docs dashboard, doc issues, and global plan URLs, and for NA, Germany, Australia, and India holiday links.
>
> * Read the holidays file as one `mm/dd/yyyy` date per line and ignore blank lines.
>
> * Calculate every milestone date as a business-day offset from a GA date, skipping weekends and any date in the holidays file.
>
> * Write the plan to `content-plan-acs-<version>.adoc` with a three-column schedule table of milestones, start, and end.
>
> * Convert the AsciiDoc to HTML with `asciidoctor`, then to DOCX with `pandoc`. Skip conversion with a clear message if either tool is missing.
>
> * Support a `--dry-run` flag that prints the plan without writing or converting anything.
>
> * Use the standard library only.

## Refine the output

* Ask it to confirm that a negative offset walks backwards and still skips weekends and holidays. Direction handling is the easiest part to get wrong.

* Ask what happens when the holidays file is missing or contains a malformed date. The first draft usually raises an unhandled exception.

* Ask it to list every value it computes and confirm each one appears in the output template. This is how you catch a date that is calculated and then never used.

* Ask whether the dependency check works on Windows. A check built on `which` is Unix-only.

* Ask it to explain each function in plain language. Use the answer to document the script.

## Prerequisites

Set these up once before you run the script for the first time.

### Tools on your machine

* Python 3.6 or later. The script uses f-strings and will not parse on anything older.

* `asciidoctor` and `pandoc` on your `PATH`, only if you want HTML and DOCX output. The script still writes the AsciiDoc file without them.

### Access and inputs

* A holidays text file listing one date per line in `mm/dd/yyyy` format. Milestones are counted in business days, so a missing holiday silently shifts every date after it.

* The release GA date, which is the anchor every other milestone is derived from.

### Before the first run

* Check that the holidays file covers the whole release window rather than just the current quarter. The failure is quiet: the schedule still generates, it is simply wrong towards the end.

* Run it once against a release you have already planned by hand. Comparing the output against dates you know are right is the quickest way to confirm that your holiday list and milestone offsets match how your team actually schedules.

## Save the script

1. Copy the script from this document.

2. Save it as `content-plan-generator.py` in the directory where you want the plan written. The script writes to the current working directory.

3. Make it executable:

   ```bash
   chmod +x content-plan-generator.py
   ```

## Run the script

1. Preview the plan:

   ```bash
   python3 content-plan-generator.py --dry-run
   ```

2. Answer each prompt. Enter dates as `mm/dd/yyyy` and versions as `x.y`.

3. Check the printed plan, then run it again without `--dry-run` to write the files.

4. Open `content-plan-acs-<version>.adoc`, and the matching `.html` and `.docx` files if conversion ran.

## Script

```python
#!/usr/bin/env python3
from datetime import datetime, timedelta
import os
import shutil
import subprocess
import sys


def read_holidays(file_path):
    with open(file_path) as f:
        return {
            datetime.strptime(line.strip(), "%m/%d/%Y").date()
            for line in f
            if line.strip()
        }


def is_business_day(date, holidays):
    return date.weekday() < 5 and date not in holidays


def offset_biz_days(start_date, offset, holidays):
    direction = 1 if offset >= 0 else -1
    current_date = start_date
    days_moved = 0
    while days_moved < abs(offset):
        current_date += timedelta(days=direction)
        if is_business_day(current_date, holidays):
            days_moved += 1
    return current_date


def fmt(date):
    return date.strftime("%m/%d/%Y")


def check_command_exists(command):
    return shutil.which(command) is not None


def convert_files(adoc_file):
    html_file = adoc_file.replace(".adoc", ".html")
    docx_file = adoc_file.replace(".adoc", ".docx")
    print("\n--- Starting Conversion ---")

    if not check_command_exists("asciidoctor"):
        print("X asciidoctor is not installed. Skipping conversion.")
        return
    if not check_command_exists("pandoc"):
        print("X pandoc is not installed. Skipping conversion.")
        return

    print(f"Converting {adoc_file} -> HTML...")
    subprocess.run(["asciidoctor", "-o", html_file, adoc_file], check=False)
    if not os.path.isfile(html_file):
        print("X Failed to create HTML file.")
        return

    print(f"Converting {html_file} -> DOCX...")
    subprocess.run(["pandoc", "--standalone", html_file, "-o", docx_file], check=False)
    if os.path.isfile(docx_file):
        print(f"✓ DOCX created: {docx_file}")
    else:
        print("X DOCX conversion failed.")


def main():
    dry_run = "--dry-run" in sys.argv
    print("\n--- ACS Content Plan Generator ---\n")
    current_version = input("Enter current release version (e.g., 4.8): ").strip()
    current_ga_str = input("Enter GA date of current release (mm/dd/yyyy): ").strip()
    next_version = input("Enter next release version (e.g., 4.9): ").strip()
    next_ga_str = input("Enter GA date of next release (mm/dd/yyyy): ").strip()
    holidays_file = input("Enter path to the holidays text file: ").strip()
    kanban_url = input("Enter Kanban board URL: ").strip()
    dashboard_url = input("Enter RHACS Docs Dashboard URL: ").strip()
    doc_issues_url = input("Enter Doc issues URL: ").strip()
    global_plan_url = input("Enter ACS Global Plan URL: ").strip()

    print("\n--- Holiday Links ---")
    na_holidays = input("Enter NA holidays link: ").strip()
    germany_holidays = input("Enter Germany holidays link: ").strip()
    australia_holidays = input("Enter Australia holidays link: ").strip()
    india_holidays = input("Enter India holidays link: ").strip()

    current_ga_date = datetime.strptime(current_ga_str, "%m/%d/%Y").date()
    next_ga_date = datetime.strptime(next_ga_str, "%m/%d/%Y").date()
    holidays = read_holidays(holidays_file)

    dates = {
        "release": next_ga_date,
        "publish": next_ga_date,
        "freeze": offset_biz_days(next_ga_date, -5, holidays),
        "portal_setup": offset_biz_days(next_ga_date, -3, holidays),
        "final_ready": offset_biz_days(next_ga_date, -16, holidays),
        "review_start": offset_biz_days(next_ga_date, -21, holidays),
        "review_end": offset_biz_days(next_ga_date, -16, holidays),
        "feature_start": offset_biz_days(next_ga_date, -30, holidays),
        "feature_end": offset_biz_days(next_ga_date, -21, holidays),
        "backlog_start": offset_biz_days(current_ga_date, 1, holidays),
        "backlog_end": offset_biz_days(next_ga_date, -30, holidays),
        "prep_start": current_ga_date,
        "prep_end": offset_biz_days(current_ga_date, 11, holidays),
        "prev_release_end": current_ga_date,
    }

    output_filename = f"content-plan-acs-{next_version}.adoc"
    content = f"""== {next_version} Content Plan
This content plan summarizes documentation plans for the ACS {next_version} release.

=== Schedule
The following schedule outlines the documentation team's milestones.
For engineering milestones, see link:{global_plan_url}[Global plan].

=== Holidays
* NA:
** link:{na_holidays}[]
* Germany:
** link:{germany_holidays}[]
* Australia:
** link:{australia_holidays}[]
* India:
** link:{india_holidays}[]

Estimates
[width="99%", cols="58%,20%,22%", options="header",]
|===
|Milestone |Start |End
|{current_version} Release | |{fmt(dates['prev_release_end'])}
|Prep for {next_version} |{fmt(dates['prep_start'])} |{fmt(dates['prep_end'])}
|Backlog work |{fmt(dates['backlog_start'])} |{fmt(dates['backlog_end'])}
|Feature development |{fmt(dates['feature_start'])} |{fmt(dates['feature_end'])}
|Engineering review |{fmt(dates['review_start'])} |{fmt(dates['review_end'])}
|Final docs ready | |{fmt(dates['final_ready'])}
|Docs freeze | |{fmt(dates['freeze'])}
|Release | |{fmt(dates['release'])}
|Publish docs | |{fmt(dates['publish'])}
|===

=== Work planned for {next_version}
* link:{kanban_url}[Kanban board]
* link:{dashboard_url}[RHACS Docs Dashboard]
* link:{doc_issues_url}[Doc issues]

=== Engineering/PM Planning board for {next_version}
link:{global_plan_url}[Global plan]
"""

    if dry_run:
        print("\n--- DRY RUN (no file created, no conversion) ---\n")
        print(content)
        return

    with open(output_filename, "w") as f:
        f.write(content)
    print(f"\n✓ Content plan saved to: {output_filename}")
    convert_files(output_filename)


if __name__ == "__main__":
    main()
```

## Script elements

### What you are asked for

* `current_version` and `current_ga_str`: The release you are closing and its GA date. Prep and backlog windows are anchored to this.

* `next_version` and `next_ga_str`: The release you are planning. Milestones are offset from this GA date.

* `holidays_file`: Path to the holidays list. Dates here are skipped in every business-day calculation.

* `kanban_url`, `dashboard_url`, `doc_issues_url`: Links listed under Work planned.

* `global_plan_url`: The engineering plan, linked in the schedule and planning sections.

* **Holiday links:** Four regional links rendered as a nested list.

### Helper functions

* `read_holidays()`: Loads the holidays file into a set of dates and ignores blank lines.

* `is_business_day()`: Returns `True` when a date is Monday–Friday and not in the holidays set.

* `offset_biz_days()`: Steps one day at a time from a start date, forwards or backwards, counting only business days.

* `fmt()`: Formats a date as `mm/dd/yyyy` for the schedule table.

* `check_command_exists()`: Checks whether `asciidoctor` or `pandoc` is available on `PATH`.

* `convert_files()`: Runs `asciidoctor` to produce HTML, then `pandoc` to produce DOCX, verifying each output file.

* `main()`: Collects inputs, computes dates, renders the template, writes the file, and runs conversion.

### Milestone date math

* **Release and Publish docs:** The next GA date itself.

* **Docs freeze:** 5 business days before GA.

* **Final docs ready and Engineering review end:** 16 business days before GA.

* **Engineering review start and Feature development end:** 21 business days before GA.

* **Feature development start and Backlog work end:** 30 business days before GA.

* **Prep for next release:** Current GA date through 11 business days after it.

* **Backlog work start:** 1 business day after the current GA date.

* **`portal_setup`:** 3 business days before GA. Computed in `dates`, though not currently included in the schedule table.

### Output and conversion

* `output_filename`: `content-plan-acs-<next_version>.adoc`.

* `content`: An f-string containing the AsciiDoc plan, schedule table, and link lists.

* `dry_run`: Controlled by `--dry-run`; prints the plan without writing or converting files.

* `convert_files()` call: Runs automatically after writing the `.adoc` file when not in dry-run mode.

## Things to know

* `portal_setup` is calculated in `dates` but omitted from the table; add a row or remove the key if you want to keep the dictionary tidy.

* The `Estimates` line in the template renders as plain text rather than a heading or table caption.

* A missing holidays file or malformed date raises an unhandled exception unless you add `try/except` validation.

* Business-day offsets count only weekdays, so a 30-day offset spans roughly six calendar weeks before holidays are subtracted.

* Re-running the script overwrites an existing plan for the same version without prompting.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
