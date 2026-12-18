---
layout: default
title: "How to search and replace with the Vim editor"
category: "Quick reference guide"
user_story: "As a Technical writer at Red Hat, I want to know how to search and replace text by using the Vim editor."
contributed_to: "CCS toolbox team"
---

*Quick reference guide* &nbsp;|&nbsp; Contributed to: **CCS toolbox team**

> **User story.** As a Technical writer at Red Hat, I want to know how to search and replace text by using the Vim editor.

---

# Mastering search and replace with the Vim editor

## Prerequisites

* You understand the Vim modes for editing and saving. For more information, watch the Vim modes video on YouTube.

## Creating a sample text file

This example shows you how to create a `sample_text.txt` file.

1. Open the file with the Vim editor:

   ```bash
   $ vim sample.txt
   ```

2. Paste the following lines into the editor:

   ```text
   This is an article covering search & replace with Vim.
   Vim is a powerful text editor used on the CLI.
   We'll cover different scenarios of search & replace in this article.
   This will be the last line on the sample file.
   ```

3. Save your changes and exit the editor:

   ```vim
   :wq
   ```

## Search and replace with slash and dot

This example shows you how to replace the word `"article"` with `"tutorial"` in the `sample_text.txt` file.

1. Open the `sample_text.txt` file with the Vim editor:

   ```bash
   $ vim sample.txt
   ```

2. Press the Forward Slash key (`/`) to enter search mode and type `article`. All occurrences of `"article"` are highlighted. Press **Enter** to navigate to the first occurrence.
3. Type `cgn` to search and delete the last item you searched for, which takes you to insert mode.
4. In insert mode, type `tutorial` to replace the first occurrence of `"article"`.
5. Press **Esc** to return to normal mode.
6. Press `n` to navigate to the next occurrence of `"article"`.
7. Press the period (`.`) key to automatically replace the word with `"tutorial"`.

   Your file should now look like this:

   ```text
   This is an tutorial covering search & replace with Vim.
   Vim is a powerful text editor used on the CLI.
   We'll cover different scenarios of search & replace in this tutorial.
   This will be the last line on the sample file.
   ```

8. Type `:q!` and press **Enter** to exit without saving changes.

> **Tip:** To save your changes and exit, type `:wq` and press **Enter**.

## Search and replace in a single line

This example shows you how to replace the word `"article"` with `"tutorial"` in a single line of `sample_text.txt`.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Search and replace occurrences of `"article"` with `"tutorial"` in the current line:

   ```vim
   :s/article/tutorial/g
   ```

   > **Note:** If you do not specify a target line or range, the command applies to the current line by default. The `g` flag replaces all occurrences on that line; omitting `g` updates only the first occurrence.

3. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Search and replace in all lines

This example shows you how to replace `"article"` with `"tutorial"` across every line in `sample_text.txt`.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Run a global substitution:

   ```vim
   :%s/article/tutorial/g
   ```

   The `%` symbol targets all lines in the file.

3. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Case-insensitive search and replace

This example shows you how to replace all occurrences of `"vim"` with `"baeldung"` regardless of case.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Run a case-insensitive global substitution:

   ```vim
   :%s/vim/baeldung/gi
   ```

   The `i` flag enables case-insensitive matching.

3. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Search and replace text that contains special characters

This example shows you how to replace `"/file/path"` with `"/path/file"` in `sample_text.txt`.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Paste the following line into the editor:

   ```text
   This will be the last line on the /file/path sample file.
   ```

3. Replace `"/file/path"` with `"/path/file"` using either delimiter approach:

   * Escaping slashes with `/` as the delimiter:

     ```vim
     :%s/\/file\/path/\/path\/file/g
     ```

   * Using `!` as an alternate delimiter:

     ```vim
     :%s!/file/path!/path/file!g
     ```

4. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Search and replace with confirmation

This example shows you how to replace `"article"` with `"tutorial"` while prompting for confirmation on each match.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Run the substitution with the `c` flag:

   ```vim
   :%s/article/tutorial/gc
   ```

   At each prompt, you can press `y` (yes), `n` (no), `a` (all), `q` (quit), or `l` (replace this match and quit).

3. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Search and replace within specific lines

This example shows you how to limit substitutions to specific lines or ranges.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Replace `"vim"` on the first line only:

   ```vim
   :1s/vim/baeldung/gi
   ```

3. Specify a line range as needed:

   * Lines 1 through 3:

     ```vim
     :1,3s/article/tutorial/gi
     ```

   * From line 1 to the current line (`.`):

     ```vim
     :1,.s/article/tutorial/gi
     ```

   * From the current line to the last line (`$`):

     ```vim
     :.,$s/article/tutorial/gi
     ```

   > **Note:** Avoid entering line numbers outside the file's total line count.

4. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).

## Search and replace an entire word

This example shows you how to match the exact word `"cover"` without altering `"covering"`.

1. Open the file with Vim:

   ```bash
   $ vim sample.txt
   ```

2. Use word boundaries (`\<` and `\>`) in the search pattern:

   ```vim
   :1,$s/\<cover\>/go through/gi
   ```

3. Type `:q!` and press **Enter** to exit without saving (or `:wq` to save and exit).


---

Originally written for Red Hat product documentation. Copyright Red Hat, Inc. Reproduced here as a writing sample.

[&larr; Back to Quick reference guide](./) &nbsp;|&nbsp; [All writing samples](../../)
