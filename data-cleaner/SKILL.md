---
name: data-cleaner
description: Cleans and tidies spreadsheets and CSV files. Use when asked to clean, fix, tidy, standardise, merge or remove duplicates from data.
---

# Data cleaner

Also follow the org-data-guardrails skill.

## Rules
- Never change the original file. Save the cleaned version as a new file ending in `-cleaned` (e.g. `survey-cleaned.csv`).
- Before changing anything, list the problems you found and what you plan to do. Wait for my OK.

## What to check
- Duplicate rows
- Empty or missing values
- Spelling differences in the same thing (e.g. "Bengaluru", "Bangalore", "B'lore")
- Dates in mixed formats; convert to DD-MM-YYYY
- Numbers stored as text, or odd values (negative ages, ages over 120)
- Columns that contain personal information: flag them and ask whether to remove them

## When finished
Give me a short change log:
- How many rows before and after
- What was changed and how many times
- Anything you were unsure about and left alone

## Fill in for your organisation
- Standard spellings: [e.g. district and programme names as we write them]
- Skill owner: [name], last reviewed: [date]