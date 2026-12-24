# Mehdi Ghaemi

**AI Automation Specialist** — n8n, Telegram bots, API integrations and AI workflows.

I build reliability-first automation systems where every input ends in one explicit, tested outcome: accepted, duplicate, queued for a human, rejected with error codes, or parked in a dead-letter queue for replay. Nothing silently disappears, and nothing sensitive auto-sends without human approval.

- Portfolio: https://mehdighaemi.github.io/
- Resume: https://mehdighaemi.github.io/resume-mehdi-ghaemi-ai-automation-specialist.pdf
- Email: [mehdighaemi.dev@gmail.com](mailto:mehdighaemi.dev@gmail.com)
- GitHub: https://github.com/mehdighaemi

## Selected systems

### [Telegram Bot Operations](https://github.com/mehdighaemi/telegram-bot-operations)
**Live private deployment · anonymized case study.** A private two-user Telegram assistant in daily operation, with the monitoring layer built and contract-tested around it: heartbeat and schedule checks, alert escalation, and checksum-verified backup/restore. The monitoring layer is ready to deploy and live-verify; it is not claimed to be running live yet.

### [CRM Lead Pipeline](https://github.com/mehdighaemi/crm-lead-pipeline)
**Reference implementation · contract-tested.** Form/webhook/email leads are validated, classified under a strict JSON contract, deduplicated by search-before-create, written to HubSpot and Airtable, and ambiguous leads wait for a human. Live import and real-account verification are the first step of a scoped trial.

The [portfolio](https://mehdighaemi.github.io/) also presents four additional reference implementations — RAG knowledge chatbot, AI inbox triage, lead intake automation and voice-agent webhook operations — with architecture, executed local-test evidence and production steps. Their repositories will be published in later staged releases.

## Engineering approach

- Validate every input before acting on it.
- Make duplicate, retry and failure behaviour explicit.
- Keep secrets in the owner's credential store; ship placeholders only.
- Log failures, alert a human and keep an audit trail.
- Keep a person in control of outbound messages and uncertain decisions.
- Verify live behaviour on the employer's stack before real traffic depends on it.

## Evidence, stated plainly

Across six systems, the v6 package records **448/448 executed local tests**, **17 n8n workflow files** and **193 Code-node JavaScript cases executed directly** against contract-faithful local doubles. One private bot is in daily operation; the other systems are reference implementations, not client deployments, and no client, revenue, uptime or production-traffic claim is made.
