# Process 2: FAQ agent on a folder (Claude Code or the Claude desktop app)

**Best for:** showing real agent behaviour. Students can watch the agent read the index, open only the right files, and follow the links between them.
**What students learn:** why an index and `related` links make an agent efficient, and how an instruction file (`CLAUDE.md`) controls an agent.
**No Python needed.** You only talk to the agent.

## You need
- Claude Code installed (terminal or desktop app), or the Claude desktop app with a folder connected. Downloaded HR_CHatbot_Agent.zip from repo
- The folder `Claude outputs/` from the kit
- The file `CLAUDE.md`

## Steps
1. **Make a working folder** on your computer, for example `HR_Chatbot_Agent`.
2. **Copy into it:** all 8 `.md` files from `/Claude outputs/` and the `CLAUDE.md` file. The folder should look like this:

```
HR_Chatbot_Agent/
├── CLAUDE.md
	/Claude outputs/
	├── index.md
	├── leave-policy.md
	├── travel-policy.md
	├── travel-allowance-table.md
	├── expense-claims.md
	├── approval-matrix.md
	├── holiday-calendar.md
	└── insurance-benefits.md
```

3. **Open the folder with Claude.**
   - Claude Code: open a terminal in the folder and start Claude Code there.
   - Desktop app: connect the folder to the chat using the add-folder option.
4. **Ask a question.** Example: `I am an L4 manager going to Pune for 10 days. What hotel cap and food allowance do I get, and who approves the trip?`
5. **Watch the agent work.** It should:
   - read `index.md` first
   - open `travel-policy.md`
   - follow the links to `travel-allowance-table.md` and `approval-matrix.md`
   - answer with the source files named in brackets
6. **Check the answer** against the table below.

## What `CLAUDE.md` contains (students should read it)
```
# HR_Chatbot_Agent (agent version)
You answer employee questions for Acme Technologies India using ONLY the markdown files in this folder.
Rules:
1. Always read index.md first.
2. Open only the files that match the question. Then open the files listed in their related: front-matter if the answer needs them.
3. Answer briefly. Do any arithmetic (for example leave days after removing holidays and weekends).
4. Name the source file(s) you used in [square brackets].
5. If the files do not contain the answer, say "I don't know, please contact HR". Never guess.
```

## Test questions
| # | Ask | Files the agent should open | Correct answer |
|---|---|---|---|
| 1 | Can I carry forward my unused leave? | leave-policy | Max 10 days, rest lapses on 31 March |
| 2 | L4 manager, Pune, 10 days: hotel, food, approval? | travel-policy, travel-allowance-table, approval-matrix | Rs 7,000 per night, Rs 1,500 per day, Reporting Manager + Department Head |
| 3 | Leave from 19 to 23 Oct 2026: days deducted? | leave-policy, holiday-calendar | 4 days |
| 4 | Claim of Rs 32,000: who approves, deadline? | expense-claims, approval-matrix | Reporting Manager + Finance, 15 days after trip end |
| 5 | Singapore client trip: approval and insurance? | travel-policy, approval-matrix, insurance-benefits | Director + Finance Head, Rs 25 lakh accident cover and travel insurance |
| 6 | What is the CEO's salary? | none | "I don't know, please contact HR" |

## Class exercises
- **Count the files:** for each question, write down which files the agent opened. Did it open fewer than all 7?
- **Remove the instruction file:** rename `CLAUDE.md` and ask question 2 again. Does it still start with `index.md`? What changes?
- **Break a link:** empty the `related:` line in `travel-policy.md`. Which question now gives a weaker answer?
- **Update a policy:** change the Pune hotel cap in `travel-allowance-table.md` and ask again. The answer should change at once. Discuss why this is easier than re-uploading everything.

## Tips
- If the agent skips `index.md`, make rule 1 stronger in `CLAUDE.md`.
- Keep the files small and focused on one topic each.
- Never put confidential files (like individual salaries) in a folder an FAQ agent can read.
