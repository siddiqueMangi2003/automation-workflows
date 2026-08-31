# Automation Workflows

A small collection of production-minded workflow templates built with Make and n8n. The exports are deliberately sanitized: credentials, webhook identifiers, connection settings, and instance-specific metadata have been removed before publication.

## Included workflows

### Daily Job Collector — Make

`workflows/daily-job-collector.make.blueprint.json`

Collects remote-job listings from an external API, checks existing Airtable records to avoid duplicates, uses Gemini-based processing, stores new opportunities, and sends a notification email. This is the fuller job-collector scenario; an earlier two-module prototype was intentionally not included.

**Tools:** Make, HTTP API, Airtable, Google Gemini, Gmail

### Payment Reconciliation Alerts — n8n

`workflows/payment-reconciliation.n8n.json`

Runs on a schedule, compares payment-provider records with internal data, identifies amount/currency/status mismatches, and sends finance alerts to Slack.

**Tools:** n8n, JavaScript, BigQuery-style internal data, Slack

### AI App Review Triage — n8n

`workflows/ai-app-review-triage.n8n.json`

Removes duplicate app reviews, classifies sentiment/category/severity with Gemini and a structured-output schema, routes reviews by priority, and sends the appropriate support alert to Slack.

**Tools:** n8n, Google Gemini, structured output, Slack

## Importing a template

1. Choose the workflow file for Make or n8n.
2. Import it into your own workspace.
3. Reconnect your services and configure environment-specific values.
4. Test with non-production data before activating schedules or notifications.

## Security note

Never commit API keys, OAuth tokens, webhook URLs, customer data, private Airtable bases, or production Slack channel identifiers. Use your platform's credential manager and environment variables instead.

## License

MIT
