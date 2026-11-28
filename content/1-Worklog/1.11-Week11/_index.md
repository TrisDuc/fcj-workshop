---
title: "Week 11 Worklog"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

During Week 11 (23–28 November 2026), I finished the guardian “I have contacted” ack button, improved message debounce, prevented duplicate buffer writes on SQS failure, and applied the last fixes before stabilising on main.

### Week 11 Objectives

- Handle the `ack:` callback: only the correct guardian may mark the alert; change the button to “✅ Contacted”.
- Improve BufferStore: store `update_id` so a Telegram retry after an SQS error does not append a second time.
- End-to-end test on AWS dev and merge PR #170.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Handle `ack:<alert_id>` callback in WebhookHandler; only the matching guardianUid may markAcked. | 23 November 2026 | 23 November 2026 | BE-29, PR #170 |
| Tuesday | After ack, edit the alert message keyboard to “✅ Contacted”; add the `ack_done` branch. | 24 November 2026 | 24 November 2026 | BE-29 |
| Wednesday | BufferStore stores `update_id`; webhook does not append again when Telegram retries after an SQS error. | 25 November 2026 | 25 November 2026 | BE-23 |
| Thursday | Persist the elder’s `displayName` so guardian alerts use the correct name. | 26 November 2026 | 26 November 2026 | BE-29 |
| Friday | Test on AWS dev: message grouping, ack, DLQ without duplicate notices; CI green. | 27 November 2026 | 27 November 2026 | — |
| Saturday | Update CHANGELOG and docs, merge PR #170 and clean up the branch. | 28 November 2026 | 28 November 2026 | PR #170 |

### Achievements

- Guardian taps “I have contacted” → alert becomes `acked`, button changes to ✅, follow-up no longer reminds.
- Debounce grouping is stable; Telegram retries after SQS failure do not create duplicate buffer entries.
- Guardian alert messages use the elder’s real name when available.
- PR #170 merged; related BE-23 and BE-29 issues closed.
- Core backend path (webhook → buffer → SQS → worker → AI → reply + guardian alert) runs on the dev environment.

### Lessons Learned

- Every state change (ack, gave_up) should be reflected clearly in the UI (button change) so the user knows it was handled.
- Storing `update_id` on the buffer makes the flow idempotent when the transport layer (Telegram/SQS) redelivers.

### Next Steps

Continue remaining features (if any), stabilise, measure SnapStart cold start, and prepare the final demo / report.
