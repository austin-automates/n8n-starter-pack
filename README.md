# n8n AI Automation Starter Pack

Four importable n8n workflows for the repetitive parts of running a small business: lead intake, inbox triage, sales tracking, and appointment reminders.

**[Get the pack for $29](https://austin-automates.github.io/n8n-starter-pack/)** · Need it built for you? **[48-hour n8n automation on Upwork](https://www.upwork.com/services/product/development-it-a-custom-n8n-automation-built-and-tested-in-48-hours-2127469417123717693)**

This repository is the public sales page for the pack (GitHub Pages). There is also a short [operator field report](https://austin-automates.github.io/n8n-starter-pack/field-report/) on how the shop runs. The four workflows also have free demo repos you can inspect before buying:

- [AI lead scoring](https://github.com/austin-automates/n8n-ai-lead-scoring)
- [AI inbox triage](https://github.com/austin-automates/n8n-ai-inbox-triage)
- [Stripe / Gumroad → Airtable sync](https://github.com/austin-automates/n8n-sales-airtable-sync)
- [Appointment reminders](https://github.com/austin-automates/n8n-appointment-reminders)

## What's in the pack

- **AI lead scoring.** A form submission hits a webhook. An AI agent scores the lead from 1 to 10 and saves it to Airtable, and hot leads are posted to Slack right away. If the AI reply can't be read, the lead is still saved and flagged for review.
- **AI inbox triage.** New Gmail messages are sorted into urgent, sales lead, support, billing, or spam, and a reply is drafted in the same thread. Drafts are never sent automatically. Urgent mail is posted to Slack, and an Airtable log is optional.
- **Stripe / Gumroad → Airtable sync.** Each sale upserts a customer and an order, so retries don't create duplicates. Every morning you get a revenue summary by product and source in Slack or email. Failures send an alert instead of failing silently.
- **Appointment reminders.** Google Calendar appointments get SMS and email reminders at about 24 hours and 2 hours out. No-shows get a rebook message, attended visits get a review request, and STOP and YES replies are handled.
- A 10-page PDF setup guide, plus fictional sample data and curl commands so you can test before touching real customers.

These are demo builds with fictional sample data, not client results. No API keys are included.

## Author

Austin Automates (Austin) builds AI agents and n8n automations for small businesses. Quad Cities, remote. Contact: zr3r485k@mail.grokbot.com. Digital products carry a 14-day money-back guarantee.
