# B2B Outreach Automation (n8n)

An n8n workflow that researches target companies, finds likely decision-makers, drafts personalized outreach emails, queues them for review, sends approved queue entries through Brevo, follows up on eligible leads, and processes replies, unsubscribes, and bounce events.

> **Live email warning:** This workflow can send real email. Keep it inactive while configuring and testing. Use a separate test Google Sheet and controlled test inboxes. Do not enable the schedules until you have reviewed every setting and tested the complete flow.

## What it does

1. **Lead research:** Scheduled or manual runs use Tavily to find company sites, fetch relevant pages, extract candidate contacts, deduplicate them, and check mail-domain MX records.
2. **Draft and queue:** OpenAI generates outreach copy. The workflow writes lead records and email drafts to Google Sheets.
3. **Send approved queue items:** A scheduled/manual run applies the pause flag, suppression list, approval flag, and send limits, then sends through the Brevo transactional email API.
4. **Follow-ups:** On weekdays, eligible leads are checked for due follow-ups; AI drafts follow-up messages into the queue.
5. **Reply and delivery events:** Gmail replies are classified, recorded, and surfaced to the configured owner. Brevo webhook events record bounces and unsubscribes and can pause the campaign.
6. **Manual control:** A form trigger offers “Find leads”, “Send queued emails”, and “Follow-ups”. The send option is live sending.

## Project files

- `workflows/b2b-outreach-lead-research-and-follow-up.json` — portable n8n workflow export. Credential bindings and instance metadata were removed; configure credentials in your own n8n instance after import.
- `docs/TESTING.md` — safe import and preview instructions.
- `docs/GOOGLE_SHEETS.md` — required spreadsheet tabs, headers, and initial settings.
- `SECURITY.md` — credential and data handling notes.
- `LICENSE` — MIT license.

## Requirements

- An n8n instance with the core Google Sheets, Gmail, HTTP Request, Schedule Trigger, Form Trigger, Webhook, and Code nodes, plus n8n’s LangChain nodes (`@n8n/n8n-nodes-langchain`).
- Google account and a spreadsheet; configure Google Sheets and Gmail credentials in n8n.
- OpenAI API access for the four model nodes.
- Tavily API key for search.
- Brevo account/API key for transactional sending and contact actions.
- A public HTTPS URL for the n8n instance if you want Brevo to call the event webhook. Gmail polling and schedules also require the workflow to be active.

The workflow JSON does not contain API keys. n8n credentials are instance-specific and must be recreated or selected after import.

## Quick start

1. In GitHub, create a **public** repository named `n8n-b2b-outreach-automation` (or a name you prefer). Add a short description such as: `n8n workflow for AI-assisted B2B lead research, approved email outreach, follow-ups, and reply handling.`
2. Upload this project’s files, preserving the folder structure. Add topics such as `n8n`, `workflow-automation`, `lead-generation`, `sales-automation`, and `ai-automation`.
3. In n8n, use **Workflows → Import from File** and select the JSON in `workflows/`.
4. Keep the imported workflow **inactive**. Create a fresh test Google Sheet from `docs/GOOGLE_SHEETS.md`, then fill in the `Set Workflow Configurations` node using test-only values.
5. Create and select credentials for Google Sheets, Gmail, OpenAI, Tavily HTTP Header Auth, and Brevo. See the setup docs.
6. Follow `docs/TESTING.md`. Do not run the “Send queued emails” path until you intentionally want to test real delivery to controlled addresses.

## GitHub preview

GitHub can display the README and the JSON source as text. It does **not** execute or render the n8n canvas from the JSON. A person who wants to inspect the actual workflow should download the JSON and import it into their own n8n instance. They can inspect the canvas without activating it or connecting credentials. For a visual preview on GitHub, add a screenshot of the n8n canvas to `docs/` and embed it here; redact email addresses, IDs, and other private data first.

## Suggested repository metadata

- **Repository name:** `n8n-b2b-outreach-automation`
- **Description:** `AI-assisted B2B lead research, email drafting, approval queue, follow-ups, and reply suppression workflow for n8n.`
- **Visibility:** Public, if you want anyone to view/download it; private if you prefer portfolio access by invitation.
- **Website:** Your portfolio or LinkedIn URL, optional.
- **Topics:** `n8n`, `workflow-automation`, `lead-generation`, `sales-automation`, `ai-automation`, `brevo`, `tavily`
- **License:** MIT is included. Keep it only if you are comfortable allowing reuse under its terms.

## Limitations

- The JSON is a workflow export, not a hosted demo. Visitors need their own n8n instance and third-party accounts to run it.
- This repository documents the workflow and its setup. Check it in your own n8n version and environment before relying on it; node availability and external API behavior can vary.
- It automates outbound communication. Configure lawful targeting, accurate sender identity, a working unsubscribe process, suppression handling, and conservative sending limits for your jurisdiction and providers.
