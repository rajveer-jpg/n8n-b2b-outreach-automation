# Security and privacy

- Never commit API keys, OAuth tokens, credential exports, populated spreadsheets, contact lists, execution logs, or webhook secrets.
- Configure credentials inside your own n8n instance. Do not paste secrets into workflow code or public issues.
- Use a separate test spreadsheet and controlled test inboxes; workflow executions may contain personal data and message contents.
- Keep the Brevo event webhook token private and rotate it if exposed.
- If a secret is committed, revoke/rotate it immediately. Deleting it in a later commit does not remove it from Git history.
- Review local privacy, marketing, email, and provider requirements before contacting leads. Honor opt-outs and maintain suppression records.

To report a security concern, contact the repository owner privately rather than posting secrets or personal data in a public issue.
