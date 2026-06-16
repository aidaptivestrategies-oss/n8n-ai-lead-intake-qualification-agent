# n8n AI Lead Intake + Qualification Agent

An n8n workflow that automatically qualifies inbound leads from Gmail and web forms — using OpenAI to score and route each lead, then sending personalized reply emails and logging every result to Google Sheets.

## Workflows

| Workflow | Description |
|---|---|
| [AI Lead Intake + Qualification Agent](workflows/ai-lead-intake-qualification-agent/) | Dual-trigger lead qualifier: normalizes leads from Gmail or webhook, uses GPT-4o-mini to score and route them as hot/warm/cold, sends tailored replies, and logs to Sheets |

## Quick Start

1. Pick the workflow from the `workflows/` folder
2. Import the JSON into n8n via **Workflows → Import from file**
3. Configure credentials: OpenAI API key in the HTTP Request node, Gmail OAuth2, Google Sheets OAuth2
4. Update the Google Sheets document ID in all four Sheets nodes to point to your lead tracker
5. Customize the reply email templates in the four Gmail nodes to match your voice and Calendly link
6. Activate the workflow

## About

**Greg Wojt** is the founder of [AIdaptive Strategies](https://aidaptivestrategies.com), an AI consulting firm helping Canadian small businesses implement practical automation. He holds a PhD in Educational Technology and specializes in healthcare and professional services verticals.

---

## Work With Me

Visit [aidaptivestrategies.com](https://aidaptivestrategies.com) to learn more, or connect on [Upwork](https://www.upwork.com/freelancers/~01a9be945ff9510944) for custom automation projects tailored to your business.
