# SKILLS are the New Superpower in Copilot Studio

![SKILLS are the new superpower](assets/banner.png)

This repository holds the materials for **AJ Ansari's** session at **Convergence 2026**, *SKILLS are the New Superpower in Copilot Studio*.

The session's example is new customer onboarding in Dynamics 365 Business Central: a written procedure on one side, and the same kind of work packaged as a skill an agent can follow on the other.

## What's in this repo

| Path | What it is |
|---|---|
| [Contoso Customer Onboarding Guide - SOP.md](Contoso%20Customer%20Onboarding%20Guide%20-%20SOP.md) | The plain-Markdown standard operating procedure for onboarding a new Contoso USA customer: salesperson assignment, credit limits, payment terms, posting groups, and the notification email with its Adaptive Card. |
| [bc-customer-onboarding/](bc-customer-onboarding/) | A complete skill for onboarding customers into Business Central from an email or a chat prompt. |
| [bc-customer-onboarding.zip](bc-customer-onboarding.zip) | The same skill folder as a single zip file. |
| [skills-timeline.html](skills-timeline.html) | A one-page timeline of Agent Skills. Open it in a browser. |

## The skill

The `bc-customer-onboarding` folder shows how a skill is laid out:

```
bc-customer-onboarding/
├── SKILL.md                    # name, description, business rules, step-by-step workflow
├── reference/
│   └── bc-actions.md           # the Business Central actions and their field mapping
└── templates/
    └── welcome-email.html      # the branded confirmation email
```

- **`SKILL.md`** is the skill itself. Its frontmatter (`name` and `description`) tells the agent when to use the skill; the body tells it what to do, in order.
- **`reference/`** holds detail the agent reads only when it needs it.
- **`templates/`** holds files the agent uses as-is in its output.

## About

Presented by AJ Ansari at Convergence 2026.
