# AI Lead Intake + Qualification Agent

An n8n workflow with dual triggers (Gmail and webhook) that normalizes inbound leads, uses GPT-4o-mini to score and classify each one, routes them to hot/warm/cold/review queues with personalized email replies, and logs every result to Google Sheets.

## What It Does

- Monitors a Gmail label (`LEADS`) for new unread emails and also accepts leads via a POST webhook
- Normalizes lead data from both sources into a consistent structure (name, email, company, role, message)
- Drops messages shorter than 20 characters to filter obvious noise
- Uses GPT-4o-mini to score each lead 0–100 and classify intent, urgency, budget range, company size, and decision-maker status
- Routes leads to one of four queues: Hot (≥70 or urgent + decision-maker), Warm (40–69), Cold (<40), or Manual Review
- Sends a tailored Gmail reply for each route — Hot gets a discovery call invite, Warm gets qualification questions, Cold gets free resources, Review gets an acknowledgement
- Logs every lead with full qualification data to Google Sheets

## How It Works

1. **Gmail Trigger - LEADS** polls for unread emails tagged with the `LEADS` label (every minute)
2. **Webhook - Lead Intake** accepts POST submissions from web forms
3. **Code - Normalize Lead** parses either source into a unified lead object: decodes Gmail base64 body or reads webhook fields, strips email signatures, generates a stable `lead_id`
4. **IF - Message Too Short** filters out leads where the cleaned message is under 20 characters, sending them to Manual Review
5. **OpenAI - Qualify Lead** sends the lead to `gpt-4o-mini` with a structured scoring prompt, returning JSON with intent, urgency, budget range, decision-maker flag, company size, lead score, recommended route, and follow-up questions
6. **Code - Parse OpenAI** extracts and validates the AI output; applies an override rule (high urgency + decision-maker always routes to Hot)
7. **Switch - Route Lead** branches on `recommended_route` to HOT, WARM, COLD, or falls through to Manual Review
8. **Gmail reply nodes** send route-appropriate responses — Hot includes a Calendly booking link, Warm includes the top 3 qualification questions, Cold includes educational resources
9. **Sheets - Log [route]** appends the full qualification record to Google Sheets with 20+ fields including lead score, route, raw message, and status

## Tools Connected

- **OpenAI (GPT-4o-mini)** — Lead scoring, intent classification, and qualification question generation
- **Gmail** — Inbound lead trigger (label-based polling) and outbound reply emails
- **Google Sheets** — Lead log with qualification data for all four routes
- **Webhook** — Alternative trigger for web form submissions

## Prerequisites / Credentials Required

| Credential | Where to configure |
|---|---|
| OpenAI API key | In the `OpenAI - Qualify Lead` HTTP Request node header — replace `YOUR_OPENAI_API_KEY` |
| Gmail OAuth2 | n8n credential store → Gmail OAuth2 (used by trigger and all 4 reply nodes) |
| Google Sheets OAuth2 | n8n credential store → Google Sheets OAuth2 |

## Setup Instructions

1. **Import** `ai-lead-intake-qualification-agent.json` into n8n via **Workflows → Import from file**
2. **OpenAI key**: Open the `OpenAI - Qualify Lead` HTTP Request node, go to Headers, and set the `Authorization` header to `Bearer YOUR_OPENAI_API_KEY`
3. **Gmail**: Connect a Gmail OAuth2 credential in the `Gmail Trigger - LEADS` node and all four Gmail reply nodes. Create a `LEADS` label in Gmail and apply it to leads you want the workflow to process
4. **Google Sheets**: Create a spreadsheet with these columns: `lead_id`, `received_at`, `source`, `name`, `email`, `company`, `role`, `industry`, `intent`, `use_case_summary`, `urgency`, `budget_range`, `decision_maker`, `company_size`, `lead_score`, `route`, `questions_needed_json`, `raw_message_truncated`, `status`, `last_contacted_at`, `clickup_task_id`. Update the `documentId` value in all four Sheets nodes to your spreadsheet ID
5. **Reply templates**: Open the four Gmail nodes (Hot, Warm, Cold, Review) and update the message body to match your business name, voice, and Calendly link
6. **Activate** the workflow — the Gmail trigger will begin polling immediately
