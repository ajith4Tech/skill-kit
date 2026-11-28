---
name: impact-claims-checker
description: Checks public writing for claims the data does not support. Use before anything goes out publicly, such as reports, proposals, posts, website text or press releases, or when asked to fact-check or review impact claims.
---

# Impact claims checker

Also follow the org-data-guardrails skill.

## What to check
Go through the text and find every claim about numbers, results or impact. For each one:
1. Is there a source (our data, a report, a document I provided)? Name it.
2. Does the number match the source exactly?
3. Is the wording stronger than the evidence? Watch for:
   - "transformed", "eliminated", "ended", "all", "every", "100%"
   - Claiming we caused a change when we only saw it happen alongside our work
   - Old numbers presented as current
   - Rounding up (e.g. 4,600 written as "nearly 5,000")
4. Could the claim identify or embarrass a person or community?

## Output
A table with columns: claim, source found (yes/no), problem, suggested rewrite.
Then a one-line verdict: ready to publish, or needs changes.

## Rules
- Suggest honest wording that still sounds strong, e.g. "helped 4,600 women start savings" instead of "lifted thousands out of poverty".
- If you can't find a source, mark the claim as unsupported. Never assume it is true.

## Fill in for your organisation
- Where our official figures live: [file or report name]
- Skill owner: [name], last reviewed: [date]