---
title: "Week 7 Worklog"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

During Week 7 (26–31 October 2026), I started the AskFirst project phase: set up the SAM dev infrastructure skeleton, spiked DynamoDB Local, and prepared the Telegram bot plus Lane B data foundation.

### Week 7 Objectives

- Build the AWS SAM infrastructure skeleton for the dev environment (DynamoDB, SQS, S3, SSM, webhook Lambda).
- Spike DynamoDB Enhanced Client + Testcontainers (ADR-007).
- Create the Telegram dev bot, set-webhook/commands scripts, and local long-polling mode.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Initialise SAM infrastructure (`infra/template.yaml`): DynamoDB single-table, SQS + DLQ, S3, SSM. | 26 October 2026 | 26 October 2026 | BE-03, PR #131 |
| Tuesday | Write `verify-dev` acceptance scripts and configure SSM SecureString for token/secret. | 27 October 2026 | 27 October 2026 | BE-03 |
| Wednesday | Spike DynamoDB Local with Enhanced Client, PK/SK keys, GSI1, TTL (ADR-007). | 28 October 2026 | 28 October 2026 | BE-14 |
| Thursday | Create Telegram dev/prod bots, `set_commands.py` and `set_webhook.py` scripts. | 29 October 2026 | 29 October 2026 | BE-20 |
| Friday | Write `LocalBotRunner` (long polling) so the bot can be tested locally without ngrok. | 30 October 2026 | 30 October 2026 | BE-20 |
| Saturday | Review, run tests, clean up lab resources, and update README/CHANGELOG. | 31 October 2026 | 31 October 2026 | — |

### Achievements

- SAM stack `askfirst-dev` with DynamoDB (PK/SK, GSI1, TTL, PITR), SQS jobs + DLQ, S3 data bucket, and SSM parameters.
- DynamoDB Local spike working via Testcontainers; documented in ADR-007 and `backend/README.md`.
- Telegram dev bot operational; command-menu and webhook scripts ready; local long-polling mode available.
- Foundation ready for Lane B repositories and the webhook handler.

### Lessons Learned

- Align DynamoDB key names `PK`/`SK` (uppercase) from the start so they match the SAM template.
- Secrets (token, webhook secret) should be read from SSM at runtime, not placed as plaintext in Lambda environment variables.

### Next Steps

Continue with the Telegram adapter, onboarding consent, and Lane B repositories in Week 8.
