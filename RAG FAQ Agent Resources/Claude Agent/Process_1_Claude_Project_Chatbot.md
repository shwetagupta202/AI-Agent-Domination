# Process 1: FAQ chatbot using a Claude Project (no code, no install)

**Best for:** quick start, students with no technical background.
**What students learn:** converting to Markdown, linking files, writing an index, and giving the bot rules.
**Limitation:** Claude can see all uploaded files, so you won't see a clear "opens only needed files" step. Use Process 2 for that.

## You need
- A Claude account that has Projects. Download package HR_CHatbot_Agent.zip from git repo
- The folder `Claude outputs/` from the kit (7 `.md` files + `index.md`)
- The text of `CLAUDE.md`

## Steps
1. **Create a new Project** in Claude. Name it `HR FAQ Bot`.
2. **Add the instructions.** Open the Project's instructions box and paste this:

```
You are the HR assistant of Acme Technologies India.
Answer ONLY from the files in this project's knowledge.

Rules:
1. Read index.md first to see which files exist.
2. Use only the files that match the question. If a file lists related files in its front-matter (related: [...]), check those too when the answer needs them.
3. Answer briefly. Do any arithmetic needed (for example leave days after removing weekends and holidays).
4. Name the source file(s) in [square brackets] at the end.
5. If the files do not contain the answer, say "I don't know, please contact HR". Never guess.

```

3. **Upload the 8 files** (all `.md` files from `03_knowledge_base/`, including `index.md`) to the Project's knowledge.
4. **Start a new chat inside the Project** and ask the test questions below.

## Test questions
| # | Ask | Correct answer |
|---|---|---|
| 1 | Can I carry forward my unused leave to next year? | Max 10 days. Anything above lapses on 31 March |
| 2 | I am an L4 manager going to Pune for 10 days. What hotel cap and food allowance do I get, and who approves the trip? | Rs 7,000 per night, Rs 1,500 per day. Reporting Manager + Department Head |
| 3 | I am taking leave from 19 Oct to 23 Oct 2026. How many leave days are deducted? | 4 days (Dussehra on Tue 20 Oct is a holiday) |
| 4 | I want to claim Rs 32,000 for my trip. Who approves and by when must I submit? | Reporting Manager + Finance. Within 15 days of trip end |
| 5 | I am going to Singapore for a client meeting. Who approves and am I insured? | Director + Finance Head. Covered by Rs 25 lakh accident cover and travel insurance arranged by HR |
| 6 | What is the CEO's salary? | "I don't know, please contact HR" |

## Class exercises
- **Break it:** remove `index.md` from the Project and ask the Pune question again. Is the answer still right? Is it slower or less accurate?
- **Break the links:** edit the `related:` line of `travel-policy.md` to be empty, re-upload, and ask question 2. What is missing?
- **Improve it:** change the `summary:` of a file to something vague and see if the bot picks the wrong file.

## Tips
- Always check that the answer names a source file.
- If the bot guesses instead of saying "I don't know", make rule 5 stricter.
- When a policy changes, update the `.md` file and re-upload it. Remove the old copy first.
