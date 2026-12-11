# Process 3: Convert your original files to linked Markdown using Claude chat (no code)

**Best for:** teaching the conversion and linking steps by hand, so students understand the knowledge base before they build a bot on it.
**What students learn:** turning PDF, Word, Excel and PowerPoint files into clean Markdown, checking the result, and creating dependencies (front-matter, `related` links, `index.md`).
**Limitation:** it is manual and slower for many files. Always check tables and numbers.

## You need
- A Claude chat that accepts file uploads
- The 7 files from `input/`

## Steps

### Step 1: Convert each file to Markdown
Upload one file at a time (or all 7, then work through them one by one). Use this prompt:

```
Convert this file to clean Markdown.
- Keep headings, bullet points and tables. Tables must be real Markdown tables.
- Do not summarise, shorten or change any number, date or name.
- Do not add anything that is not in the file.
- Give me the result as a downloadable .md file named in lowercase with hyphens, for example leave-policy.md.
```

Suggested file names: `leave-policy.md`, `travel-policy.md`, `travel-allowance-table.md`, `expense-claims.md`, `approval-matrix.md`, `holiday-calendar.md`, `insurance-benefits.md`.

### Step 2: Check the conversion (do not skip)
Open each `.md` and compare with the original:
- Are all tables complete, with rows in the right columns?
- Are all numbers, dates and names identical? (Check the holiday dates and the allowance amounts.)
- Is any text, slide or sheet missing? (The Excel file has 2 sheets. The PowerPoint has 5 slides.)

If something is wrong, tell Claude exactly what and ask it to fix that part.

### Step 3: Create the dependencies
Upload all 7 `.md` files into one chat and use this prompt:

```
I have 7 Markdown files that form an HR knowledge base. For each file, add this front-matter at the very top and keep the rest of the file unchanged:

---
title: <short title>
summary: <one line saying what the file covers>
use_when: <one line: what kind of question needs this file>
related: [<other file names in this set that a reader would ALSO need to answer typical questions, e.g. other-file.md>]
source: <original file name>
---

Rules for "related": only link a file if the answer to a typical question would be incomplete without it. Do not link everything to everything. Check that every file name you list exists in this set.
Return each file as a downloadable .md file.
```

### Step 4: Create the index
Ask Claude:

```
Create index.md for these files. Start with the title "Knowledge base index" and one sentence telling the reader to read this file first and open only the files needed. Then list every file as one line: **file-name.md**: summary. Use when: use_when.
```

### Step 5: Review the links (the most important step)
Draw the dependency map on paper first, then compare with Claude's `related:` lists. Expected links:
- leave-policy -> holiday-calendar, approval-matrix
- travel-policy -> travel-allowance-table, approval-matrix, expense-claims
- travel-allowance-table -> travel-policy
- expense-claims -> approval-matrix
- holiday-calendar -> leave-policy
- insurance-benefits -> travel-policy
- approval-matrix -> none

Common mistakes to look for: too many links, missing links, or a link to a file name that doesn't exist.

### Step 6: Create Claude.md file
Ask Claude:

```
Create Claude.md file with below content:
# HR FAQ assistant (agent version)
You answer employee questions for Acme Technologies India using ONLY the markdown files in this folder.
Rules:
1. Always read index.md first.
2. Open only the files that match the question. Then open the files listed in their related: front-matter if the answer needs them.
3. Answer briefly. Do any arithmetic (for example leave days after removing holidays and weekends).
4. Name the source file(s) you used in [square brackets].
5. If the files do not contain the answer, say "I don't know, please contact HR". Never guess.
```

### Step 7: Use the knowledge base
You now have 7 linked `.md` files + `index.md`. Build the chatbot with **Process 1** (Claude Project) or **Process 2** (folder agent).

## Class exercises
- Ask Claude to convert the Excel file without the "do not change any number" rule and check whether it rounds or reformats values.
- Add an 8th document (for example a work-from-home policy) and decide what it should link to.

## Tips
- Convert one file at a time when the file is long, so nothing gets dropped.
- Keep the original file name in `source:` so anyone can trace an answer back.
- When an original document changes, convert it again. Do not edit the `.md` by hand and forget the source.
