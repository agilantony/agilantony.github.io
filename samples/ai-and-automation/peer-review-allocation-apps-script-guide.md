---
layout: default
title: "Peer review allocation apps script guide"
category: "AI and automation"
user_story: "As a Technical Writer at Red Hat, I want to know how to prompt Gemini to generate a Google Apps Script that randomly allocates peer reviewers and how to save and run it in Google sheets, so that I can automate the review rotation without writing JavaScript myself."
contributed_to: "CCS team"
---

*AI and automation* &nbsp;|&nbsp; Contributed to: **CCS team**

> **User story.** As a Technical Writer at Red Hat, I want to know how to prompt Gemini to generate a Google Apps Script that randomly allocates peer reviewers and how to save and run it in Google sheets, so that I can automate the review rotation without writing JavaScript myself.

---

# Peer review allocation apps script guide

Use this Google Apps Script to assign each writer a peer reviewer at random, ensuring no one reviews themselves. The script writes the result to a Google Sheet tab named `Peer Review Allocations`.

## Generate the script with Gemini

Use the following prompt to regenerate the script or adapt it for another team. Edit the names and tab name before running it:

> Write a Google Apps Script for a Google Sheet that assigns each writer a peer reviewer at random.
>
> Requirements:
> * Writers: Gaurav, Kerry, Agil. Keep the list in a constant I can edit.
> * No one reviews themselves.
> * Write the result to a tab named Peer Review Allocations. Create the tab if it does not exist, and clear it on every run.
> * Output two columns, Writer and Assigned Reviewer, with a bold header row.
> * Randomize the row order so the output does not hint at the pairing logic.
> * Add a generated-on timestamp two rows below the table.
> * Limit the authorization scope to the current spreadsheet.
> * Comment the code so a non-developer can follow it.
> * Explain any behaviour that looks like a bug but is mathematically expected.

## Refine the output

* Ask what happens if the last person in the list is matched with themselves after the swap (this produces the wrap-around check).
* Ask Gemini to explain each function and variable in plain language, and use that explanation to document the script.
* Ask whether the shuffle is uniformly random so Gemini names the Fisher-Yates algorithm.

Test the script across multiple runs before trusting it—every iteration can look plausible even when derangement constraints are edge-tested.

## Prerequisites

Set these up once before you run the script for the first time.

### Tools on your machine

* A browser signed in to the Google account that owns the sheet. Apps Script runs in Google's environment, so nothing is installed locally.

### Access and inputs

* Edit access to the Google Sheet that will hold the allocations. The script creates or overwrites a tab named `Peer Review Allocations`.

* The list of writers to allocate, which you paste into the `writers` array in the script.

### Before the first run

* Check that no existing tab is named `Peer Review Allocations`. The script writes to that name and will overwrite what is there.

* Confirm the writers list has at least three names. With two, the only derangement is a mutual swap, which is a valid allocation but not a useful one.

## Save the script

1. Open the Google Sheet that will hold the schedule.
2. Select **Extensions > Apps Script** to open the editor in a new tab.
3. Delete any placeholder code in `Code.gs`.
4. Paste the script from this document.
5. Edit the `writers` array to list your team.
6. Click **Save** (or press `Ctrl+S`).

## Run the script

1. Select `allocateSingleRandomReview` from the function selector at the top of the editor.
2. Click **Run**.
3. On the first run, authorize the script: click **Review permissions**, choose your Google account, select **Advanced**, click **Go to project**, and click **Allow**.
4. Return to the sheet and open the **Peer Review Allocations** tab.

> **Note:** Each run clears the tab and replaces the previous schedule. Copy any schedule you want to keep before running the script again.

## Script

```javascript
/**
 * @OnlyCurrentDoc
 * This file contains functions to generate a single, fully randomized peer
 * review schedule.
 */

/**
 * Creates a single, randomized allocation map where no one reviews
 * themselves.
 * This is a helper function.
 * @param {string[]} writers An array of writer names.
 * @returns {Map<string, string>} A map of writers to their assigned reviewer.
 */
function createSingleAllocation(writers) {
  // NOTE: With 3 writers, there are only 2 possible outcomes (derangements)
  // where no one reviews themselves. It is mathematically expected to see
  // repeats if you run the script multiple times.
  const reviewers = [...writers];

  // 1. Fisher-Yates shuffle to create a uniformly random list of reviewers.
  for (let i = reviewers.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [reviewers[i], reviewers[j]] = [reviewers[j], reviewers[i]];
  }

  // 2. Swap pass to prevent self-reviews.
  for (let i = 0; i < writers.length; i++) {
    if (writers[i] === reviewers[i]) {
      const nextIndex = (i + 1) % writers.length;
      [reviewers[i], reviewers[nextIndex]] = [reviewers[nextIndex], reviewers[i]];
    }
  }

  // 3. Wrap-around check if the last entry still matches itself after swaps.
  const lastIdx = writers.length - 1;
  if (writers[lastIdx] === reviewers[lastIdx]) {
    [reviewers[lastIdx], reviewers[0]] = [reviewers[0], reviewers[lastIdx]];
  }

  // 4. Build the final map after all swaps complete.
  const allocationMap = new Map();
  for (let i = 0; i < writers.length; i++) {
    allocationMap.set(writers[i], reviewers[i]);
  }

  return allocationMap;
}

/**
 * Main function to run.
 * Generates and displays one random peer review schedule.
 */
function allocateSingleRandomReview() {
  // Configuration
  const writers = ['Gaurav', 'Kerry', 'Agil'];
  const sheetName = 'Peer Review Allocations';

  const ss = SpreadsheetApp.getActiveSpreadsheet();
  let sheet = ss.getSheetByName(sheetName);
  if (!sheet) {
    sheet = ss.insertSheet(sheetName);
  }
  sheet.clear();

  const allocationMap = createSingleAllocation(writers);
  const results = [['Writer', 'Assigned Reviewer']];

  // Shuffle display order so row sequence does not hint at pairing logic.
  const shuffledOutputOrder = Array.from(allocationMap.keys());
  for (let k = shuffledOutputOrder.length - 1; k > 0; k--) {
    const l = Math.floor(Math.random() * (k + 1));
    [shuffledOutputOrder[k], shuffledOutputOrder[l]] = [
      shuffledOutputOrder[l],
      shuffledOutputOrder[k],
    ];
  }

  for (const writer of shuffledOutputOrder) {
    results.push([writer, allocationMap.get(writer)]);
  }

  if (results.length > 1) {
    sheet.getRange(1, 1, results.length, 2).setValues(results);
    sheet.getRange(1, 1, 1, 2).setFontWeight('bold');
  }

  const lastRow = sheet.getLastRow();
  sheet.getRange(lastRow + 2, 1).setValue(`Generated on: ${new Date().toLocaleString()}`);
}
```

## Script elements

### Configuration

* `writers`: The list of writer names to allocate. Add or remove names here.
* `sheetName`: The tab name written to by the script (created if missing).

### Allocation logic

* `@OnlyCurrentDoc`: Restricts OAuth authorization scope to the bound spreadsheet.
* `createSingleAllocation(writers)`: Helper returning a `Map` pairing each writer with a reviewer.
* **Shuffle loop**: Reorders a copy of `writers` using Fisher-Yates so every permutation is equally likely.
* **Swap pass**: Swaps any self-matched reviewer with the next position (modulo list length).
* **Wrap-around check**: Handles the edge case where the final entry still self-matches by swapping with index `0`.
* `allocationMap`: Constructed only after swaps finish so pairings do not shift underneath it.

### Writing to the sheet

* `allocateSingleRandomReview()`: Entry-point function executed from Apps Script.
* `SpreadsheetApp.getActiveSpreadsheet()`: References the active bound spreadsheet.
* `getSheetByName()` / `insertSheet()`: Reuses or creates the target tab.
* `sheet.clear()`: Clears previous output before writing the new schedule.
* `results`: Two-column array holding the header row and randomized assignments.
* **Output shuffle**: Randomizes displayed row order.
* `setValues()`: Writes the full range in a single batch call.
* `setFontWeight('bold')`: Formats the header row.
* `getLastRow()`: Positions the timestamp two rows below the table.

## Things to know

* With three writers, only two valid derangements exist, so repeats across runs are mathematically expected.
* To add or remove writers, update the `writers` array.


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to AI and automation](./) &nbsp;|&nbsp; [All writing samples](../../)
