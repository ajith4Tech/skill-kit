# Non-profit AI Skill Kit

12 skills for Google Antigravity that help your organisation use AI agents safely and consistently.

## Folder layout

Each skill is a folder with one file inside called `SKILL.md`. The folder name is the skill's name.

```
.agents/
└── skills/
    ├── org-data-guardrails/
    │   └── SKILL.md
    ├── brand-voice/
    │   └── SKILL.md
    ├── impact-dashboard/
    │   └── SKILL.md
    ├── data-cleaner/
    │   └── SKILL.md
    ├── feedback-analyser/
    │   └── SKILL.md
    ├── donor-report/
    │   └── SKILL.md
    ├── grant-proposal-helper/
    │   └── SKILL.md
    ├── social-post-writer/
    │   └── SKILL.md
    ├── translator/
    │   └── SKILL.md
    ├── meeting-to-actions/
    │   └── SKILL.md
    ├── impact-claims-checker/
    │   └── SKILL.md
    └── skill-writer/
        └── SKILL.md
```

## Where to put the `.agents/skills/` folder

- **One project only:** inside the project folder, at `<your-project-folder>/.agents/skills/`
- **All your projects on this computer:** `~/.gemini/config/skills/` (on Windows: `C:\Users\<your-name>\.gemini\config\skills\`)

## What each skill does

### Foundation (install these first)

| Folder path | Skill | What it does | Needs these skills too |
| --- | --- | --- | --- |
| `.agents/skills/org-data-guardrails/SKILL.md` | Org data guardrails | Data safety rules: checks for personal information, protects original files, shows only safe totals, checks numbers | None (this is the base) |
| `.agents/skills/brand-voice/SKILL.md` | Brand voice | Your colours, fonts, tone and the words you use for the people you serve | org-data-guardrails |

### Data

| Folder path | Skill | What it does | Needs these skills too |
| --- | --- | --- | --- |
| `.agents/skills/impact-dashboard/SKILL.md` | Impact dashboard | Builds a simple dashboard (one HTML file) for the board, donors or staff | org-data-guardrails, brand-voice |
| `.agents/skills/data-cleaner/SKILL.md` | Data cleaner | Removes duplicates, fixes spellings and dates, flags personal data; saves a new cleaned file | org-data-guardrails |
| `.agents/skills/feedback-analyser/SKILL.md` | Feedback analyser | Groups survey and feedback answers into themes with counts and example quotes | org-data-guardrails |

### Communication

| Folder path | Skill | What it does | Needs these skills too |
| --- | --- | --- | --- |
| `.agents/skills/donor-report/SKILL.md` | Donor report | Writes donor and funder updates in a standard structure | org-data-guardrails, brand-voice, impact-claims-checker |
| `.agents/skills/grant-proposal-helper/SKILL.md` | Grant proposal helper | Checks a proposal against the funder's guidelines and helps draft sections | org-data-guardrails, brand-voice, impact-claims-checker |
| `.agents/skills/social-post-writer/SKILL.md` | Social post writer | Drafts posts for each platform in your voice, with a clear call to action | org-data-guardrails, brand-voice, impact-claims-checker |
| `.agents/skills/translator/SKILL.md` | Translator | Translates content into regional languages in simple, natural words | org-data-guardrails, brand-voice |

### Operations

| Folder path | Skill | What it does | Needs these skills too |
| --- | --- | --- | --- |
| `.agents/skills/meeting-to-actions/SKILL.md` | Meeting to actions | Turns meeting notes into decisions and an action table with owners and dates | org-data-guardrails |
| `.agents/skills/impact-claims-checker/SKILL.md` | Impact claims checker | Checks public writing for claims the data doesn't support and suggests honest rewrites | org-data-guardrails |

### Build your own

| Folder path | Skill | What it does | Needs these skills too |
| --- | --- | --- | --- |
| `.agents/skills/skill-writer/SKILL.md` | Skill writer | Asks you a few questions and writes a new skill in the kit's format, so you can add your own | org-data-guardrails |

Try it: *"Use the skill-writer skill to help me make a skill for writing volunteer thank-you messages."*

## Setting up

1. Create the folders exactly as shown above.
2. Put each skill file in its folder and make sure it is named `SKILL.md`.
3. Open each file and fill in the **"Fill in for your organisation"** section. Replace everything in [square brackets].
4. In Antigravity, open the **Customizations** menu in the agent side panel to check the skills appear.
5. Test: ask the agent to build a dashboard from a sample file with a fake name column. It should stop and flag the name column.

## Keeping it up to date

- Every skill has an owner and a "last reviewed" date. Review every 6 months, or when you start a new programme or sign a new funder agreement.
- To change the privacy rules for every skill, edit only `org-data-guardrails`. All other skills follow it.