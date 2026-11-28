---
title: "Week 12 Worklog"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

During Week 12 (30 November–5 December 2026), I hardened the AskFirst system, ran end-to-end tests, cleaned up billable resources, and wrote the final retrospective for the full internship path.

### Week 12 Objectives

- Harden security and operations: least-privilege IAM, secrets in SSM, monitoring, alarms, and budgets.
- Run end-to-end tests of the full AskFirst path and clean up unused billable resources.
- Summarise the 12 weeks: outcomes, lessons, and preparation for the final presentation.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Review IAM: dedicated roles for webhook/worker/ai with least privilege; token and secret in SSM SecureString. | 30 November 2026 | 30 November 2026 | BE-03, ARCH §7 |
| Tuesday | Observability and cost: CloudWatch logs/metrics/alarms (DLQ, Lambda errors), SNS email, CloudTrail, AWS Budgets. | 1 December 2026 | 1 December 2026 | [Amazon CloudWatch](https://000008.awsstudygroup.com/)<br>[AWS Budgets](https://000007.awsstudygroup.com/) |
| Wednesday | End-to-end tests: scam text, screenshot, link, unsupported media, duplicate update, job landing in DLQ. | 2 December 2026 | 2 December 2026 | Test plan / Telegram scenarios |
| Thursday | Guardian-flow tests: alert, “I have contacted” button, 15-minute reminder; measure latency and cold start. | 3 December 2026 | 3 December 2026 | BE-29, ADR-008 |
| Friday | Clean up unused lab resources; update proposal, workshop, CHANGELOG and README docs. | 4 December 2026 | 4 December 2026 | — |
| Saturday | Write the 12-week retrospective: outcomes, difficulties, lessons and next improvements; prepare final presentation. | 5 December 2026 | 5 December 2026 | — |

### Achievements

- Each Lambda has its own role limited to the tables, queues and APIs it needs; secrets are no longer plaintext in environment variables.
- DLQ and function-error alarms notify via SNS; Budgets and CloudTrail are enabled for cost tracking and audit.
- The main path runs stably on dev: webhook → buffer → SQS → worker → AI → Telegram reply + guardian alert.
- Error scenarios (unsupported media, rate limit, DLQ, wrong-person ack) behave as specified.
- Documentation (proposal, workshop, ADRs, README) is sufficient for someone else to repeat the main steps.
- A short retrospective records what worked (single-table design, buffer debounce, fail-closed secret), what was costly (Java cold start, long VisibilityTimeout), and what to do next (measure SnapStart, optimise AI cost).

### Lessons Learned

- Alarms and budgets should exist before the first deploy, not after the first failure or bill.
- Measuring latency and cost per check shows where optimisation is worth the effort.
- Keeping the worklog and ADRs in parallel with the code makes review and hand-over much easier.

### Next Steps

Review the full report and prepare for the final FCAJ presentation.
