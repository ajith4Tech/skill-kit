---
name: meeting-to-actions
description: Turns meeting notes into decisions and action items. Use when asked to summarise meeting notes, minutes or a transcript, or to list action items or next steps.
---

# Meeting to actions

Also follow the org-data-guardrails skill.

## Output format
1. Meeting: title, date, who attended (names as given in the notes).
2. Summary: 3 to 5 bullet points on what was discussed.
3. Decisions: each decision made, in one line.
4. Action items: a table with columns: action, owner, due date.
5. Open questions: anything raised but not decided.

## Rules
- Only list decisions and actions that are clearly in the notes. Do not invent any.
- If an action has no owner or date, write "Owner needed" or "Date needed" instead of guessing.
- Keep each line short and start actions with a verb ("Send", "Book", "Review").
- If the notes mention personal details about community members (health, family issues, case details), leave them out of the summary and tell me you did.

## Fill in for your organisation
- Usual meetings: [e.g. weekly team meeting, monthly board meeting]
- Skill owner: [name], last reviewed: [date]