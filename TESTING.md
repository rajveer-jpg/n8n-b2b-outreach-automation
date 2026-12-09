# Import, preview, and test safely

## Preview the workflow without running it

1. Download `workflows/b2b-outreach-lead-research-and-follow-up.json` from GitHub.
2. In your n8n instance, choose **Workflows → Import from File**.
3. Open the imported workflow and inspect its nodes and connections. Do not activate it. You can inspect the canvas without credentials.

GitHub itself only shows the JSON text; it cannot run or render the n8n workflow canvas.

## Prepare an isolated test instance

1. Duplicate the workflow in n8n and name the copy `B2B Outreach - TEST`.
2. Leave both copies inactive while configuring. In the test copy, disable all three `Schedule Trigger` nodes and the `Gmail Trigger` until you deliberately test them. Do not activate the workflow during preview.
3. Create a new, empty Google Sheet for testing. Do not point the test copy at a production sheet.
4. Configure only test sender/reply addresses and a controlled recipient set that you own or have permission to use. Keep the Brevo credential restricted to a test account if possible.
5. Set a small `daily_cap` and `max_per_run` in the test `Settings` tab. Keep `paused` set to `yes` until you are ready for a controlled send test.
6. Create credentials in n8n for Google Sheets, Gmail, OpenAI, Tavily, and Brevo. Select the right credential on each imported node; credential IDs from another n8n instance are not portable.
7. In `Set Workflow Configurations`, set the Google Sheet ID and replace the example company/sender/offer values and webhook token. Keep the token private.

## Safe test sequence

1. **Configuration check:** Save the workflow and resolve all credential/node configuration warnings while it remains inactive.
2. **Research/draft check:** Use the manual form’s **Find leads** option only in the isolated copy. This can call Tavily/OpenAI and write to your test sheet, but it does not need to send email. Inspect `Leads` and `Send Queue`; drafts should remain unapproved unless you explicitly approve them.
3. **Follow-up check:** Use **Follow-ups** only after adding synthetic test lead rows with controlled addresses and dates to the test sheet. Confirm drafts are queued as expected.
4. **Reply check:** Test with a controlled Gmail inbox and a test lead address. Activate only when ready to receive Gmail events, and deactivate immediately after the check.
5. **Send check:** Sending is a real external side effect. Only proceed when you are intentionally testing delivery. In the test copy, use only addresses you control, inspect the final queued content, explicitly approve only those rows, set the lowest practical caps, and confirm Brevo sender/domain setup. This workflow’s send route posts to Brevo; importing or clicking “Send queued emails” can deliver real messages.
6. **Webhook check:** Configure the Brevo event callback only if you have a reachable HTTPS n8n URL. Keep the webhook token private. Test with controlled events and verify the expected rows in the test sheet.

## Before activating a production copy

- Confirm every node uses the intended account and sheet.
- Confirm the sender domain is authenticated and the reply-to address is monitored.
- Confirm the suppression and unsubscribe paths work for your intended use.
- Start with conservative caps and monitor n8n executions and provider logs.
- Activate schedules only after the manual paths have been reviewed and verified.

A GitHub visitor can safely inspect the JSON and n8n canvas without credentials or activation. Full live tests require their own n8n instance and credentials; do not ask them to use yours.
