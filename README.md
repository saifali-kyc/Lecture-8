# Skills & Connectors — Lecture 8 Task Submission

**Name:** [Your Name]
**Course:** The AI Agent Factory — Skills & Connectors Crash Course
**AI Tools/Apps Used:** [e.g., Claude, Claude Desktop, Google Drive, skill-creator]

## Summary

This repository contains my work for the Skills & Connectors assignment, demonstrating how to:
1. Build a reusable Skill for a real daily-life task
2. Connect an app with read-only, permission-scoped access
3. Combine a Skill and a Connector into a single automated workflow

Below is a summary of Tasks 1, 2, and 3. (Tasks 4 and 5 are documented in their own folders: `task-4-portable-handoff/` and `task-5-skill-audit/`.)

---

## Task 1 — Build Your First Real Skill

**Folder:** `task-1-my-skill/`

### What it does
Generates Minutes of Meeting from raw writeup

### Why I chose this Skill
I used to write minutes of mee
### AI tool used
Claude + `skill-creator` skill

### Prompts used
- **Initial prompt:** "[Paste the exact prompt you gave skill-creator here]"
- **Refinements:** "[Paste any follow-up prompts you used to adjust the Skill]"

### How I tested it
1. Opened a brand-new chat.
2. Gave a normal request without naming the Skill (e.g., "[example natural-language request]").
3. Confirmed the Skill triggered automatically and produced the expected format.
4. Refined instructions and re-tested until output was consistent.

### Files in this folder
- `SKILL.md` — the Skill definition (name, description, instructions)
- `prompts.md` — full prompt history
- `screenshots/` — proof the Skill triggers automatically (private data blurred)

### What worked / what didn't
The skill triggered automatically and no issues surfaced and it worked fine.

---

## Task 2 — Connect One App, Read-Only

**Folder:** `task-2-connect-app/`

### App connected
Google Drive

### What I retrieved
I retrieved a fully formatted Minutes of Meeting word document.

### Permission granted (one sentence)
"I granted read-only access to view file metadata and content in my Google Drive.

### How I verified it worked
I Compared the AI's summary against the actual source document to confirm accuracy.

### Files in this folder
- `README.md` — app name, permission note, verification steps
- `screenshots/` — the connector result (private details blurred)

### What worked / what didn't
everything worked no issues found

---

## Task 3 — Wire Skill + Connector Together

**Folder:** `task-3-skill-plus-connector/`

### Combined workflow
Summarize the meeting notes from my Google Drive in the Minutes of Meeting format

### How it worked
1. Asked the AI the one sentence above.
2. The Skill triggered automatically.
3. The Connector retrieved live data from the connected app.
4. The AI produced a fully formatted result — no manual copy-paste.

### Verification
Spot-checked agenda against the original source in google drive before trusting the full output.

### Files in this folder
- `README.md` — workflow description, sentence used, verification notes
- `screenshots/` — the formatted live result (private data blurred)

### What worked / what didn't
no issue found everything worked as expected.

## Notes on Safety

Per the assignment guidelines, no tokens, passwords, OAuth credentials, or private data exports are committed to this repository. All screenshots have private details (emails, account numbers, personal content) blurred or removed.
