# SKILLS are the New Superpower in Copilot Studio

![SKILLS are the new superpower](assets/banner.png)

This repository holds the materials for **AJ Ansari's** session at **Convergence 2026**, *SKILLS are the New Superpower in Copilot Studio*.

The session's example is new customer onboarding in Dynamics 365 Business Central: a written procedure on one side, and the same kind of work packaged as a skill an agent can follow on the other.

## Slide deck

The slide deck is here as a PDF: [AJ Ansari - Copilot Studio Skills - CONV26.pdf](AJ%20Ansari%20-%20Copilot%20Studio%20Skills%20-%20CONV26.pdf).

## What's in this repo

| Path | What it is |
|---|---|
| [AJ Ansari - Copilot Studio Skills - CONV26.pdf](AJ%20Ansari%20-%20Copilot%20Studio%20Skills%20-%20CONV26.pdf) | The session's slide deck, as a PDF. |
| [Contoso Customer Onboarding Guide - SOP.md](Contoso%20Customer%20Onboarding%20Guide%20-%20SOP.md) | The plain-Markdown standard operating procedure for onboarding a new Contoso USA customer: salesperson assignment, credit limits, payment terms, posting groups, and the notification email with its Adaptive Card. |
| [bc-customer-onboarding.zip](bc-customer-onboarding.zip) | The skill we created in the session, as a ready-to-upload ZIP file. It onboards customers into Business Central from an email or a chat prompt. |
| [bc-customer-onboarding/](bc-customer-onboarding/) | The same skill, unzipped, so you can review each item from the ZIP file easily. |
| [skills-timeline.html](skills-timeline.html) | A one-page timeline of Agent Skills. It is best viewed by downloading the file and opening it in a browser. |
| [skills-timeline.pdf](skills-timeline.pdf) | The same timeline as a PDF: one landscape page, with the timeline in two rows. |

## The skill

The skill we created in the session is here in two forms:

- **[bc-customer-onboarding.zip](bc-customer-onboarding.zip)** is the ready-to-upload skill ZIP file.
- **[bc-customer-onboarding/](bc-customer-onboarding/)** is the same skill as an unzipped folder, so each item from the ZIP file is easy to review.

The folder shows how a skill is laid out:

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

## The agent's connections and trigger

The skill on its own is not enough: the agent also needs a way to reach Business Central and to send email. For our agent, we created:

- a **Business Central MCP** connection, so the agent can read and create records in Business Central;
- an **Office 365 Outlook > Send an email (V2)** connection, so the agent can send the confirmation email.

If you want the agent to handle incoming emails, also create a trigger for **When an email arrives**, either in the agent itself or as a workflow. Without it, the agent only responds to chat prompts.

## About

Presented by AJ Ansari at Convergence 2026.
