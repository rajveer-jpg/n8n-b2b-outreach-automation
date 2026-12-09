# Google Sheets setup

Create a new spreadsheet and add these tabs with the exact names below. Put each header on row 1. Keep header spelling and capitalization consistent. The workflow expects a header row and uses the `key`/`value` columns in Settings and email-based matching for lead/queue records.

## Settings

Headers: `key`, `value`, `note`

Start with these optional control rows (one per row):

| key | value | note |
|---|---|---|
| daily_cap | 2 | Conservative test cap for new outreach; choose a low value for production ramp-up. |
| max_per_run | 2 | Maximum messages selected in one send run. |
| paused | yes | Keep paused during setup. Change only for a controlled send test. |

The workflow uses defaults if `daily_cap` or `max_per_run` is absent. The current workflow code defaults to 50 new messages per day and 60 per run, so set low values explicitly before any send test. Automatic pause logic writes `paused=yes` after its bounce threshold is reached.

## Leads

Headers: `email`, `name`, `role`, `industry`, `org`, `source_url`, `date`, `subject`, `status`, `step`, `sent_at`, `next_send_date`, `brevo_message_id`, `bounced`, `unsubscribed`, `replied`, `replied_at`, `reply_class`, `reply_snippet`

## Send Queue

Headers: `email`, `name`, `role`, `industry`, `org`, `source_url`, `subject`, `body`, `text_body`, `step`, `approved`, `status`, `queued_at`, `sent_at`, `error`, `brevo_message_id`

Use `approved=yes` only for the exact rows you intend to send. The send-selection node processes rows whose status is `queued`, approval is `yes`, and address is not suppressed.

## Suppression

Headers: `email`, `reason`, `date`

Include anyone who opted out, bounced, or must not be contacted. The workflow also adds records here when the reply or Brevo event branches identify a suppression event.

## Important

The spreadsheet is your workflow’s operational data store. Use an isolated copy for testing. Never publish a populated production sheet or real contact records in this public repository.
