---
name: skill-writer
description: Helps create new skills for our skill kit. Use when asked to create, write, make or improve a skill, or to turn a task we repeat into a skill.
---

# Skill writer

Also follow the org-data-guardrails skill.

## Step 1: Understand the task
Ask me these questions one at a time (skip any I've already answered):
1. What task do you want the agent to do the same way every time?
2. When should the agent use this skill? Give 2 or 3 example requests.
3. Who is the result for (board, donors, staff, community)?
4. What does a good result look like? Share an example if you have one.
5. What must the agent never do for this task?
6. Which other skills in our kit should it also follow? (For example brand-voice or impact-claims-checker.)

## Step 2: Write the skill
- Choose a short name: lowercase words joined by hyphens, e.g. `volunteer-thank-you`.
- Check `.agents/skills/` and make sure no skill with that name already exists.
- Create the file `.agents/skills/<skill-name>/SKILL.md` using the template below.
- Keep it under one page. One skill does one job.
- Use plain, direct instructions ("Do this", "Never do that"), not long explanations.

## Template
```
---
name: <skill-name>
description: <What it does in one sentence>. Use when <the kinds of requests that should trigger it>.
---

# <Skill title>

Also follow the org-data-guardrails skill.
<Add any other kit skills it should follow.>

## Before starting
- <What to check or ask before doing the task>

## How to do it
1. <Step>
2. <Step>

## Output
- <What the finished result looks like>

## Guardrails (always follow)
- <What the agent must never do>

## Fill in for your organisation
- <Details each organisation should add>
- Skill owner: [name], last reviewed: [date]
```

## Step 3: Check it with me
- Show me the finished skill before saving it.
- Point out anything unclear or any rule that seems to conflict with org-data-guardrails.
- Suggest one test request I can use to try the skill.

## Rules
- Every new skill must include the line "Also follow the org-data-guardrails skill."
- Never write a skill that weakens or switches off the privacy rules in org-data-guardrails.
- Never put real personal information, passwords or API keys in a skill file.
- Do not write skills that give legal, medical or financial advice as fact. Add "check with a qualified person" instead.
- Only create or change files inside `.agents/skills/`. Never edit another skill without asking me.

## Fill in for your organisation
- Who approves new skills: [name and role]
- Skill owner: [name], last reviewed: [date]