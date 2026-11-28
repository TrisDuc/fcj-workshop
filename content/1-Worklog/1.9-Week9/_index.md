---
title: "Week 9 Worklog"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

During Week 9 (9–14 November 2026), I built the SQS → worker pipeline, Dead-Letter Queue, BufferStore (message grouping), and the Lane A stores (Check, Alert, AlertLock, Flags).

### Week 9 Objectives

- Configure the SQS → Worker Lambda event source mapping, DLQ and alarm.
- Build BufferStore to group messages per chat (debounce) before the worker processes them.
- Build CheckStore, AlertStore, AlertLockStore and FlagsStore on the single-table design.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Add `WorkerFunction` and `WorkerDlqFunction` to the SAM template (timeout, concurrency, SnapStart param). | 9 November 2026 | 9 November 2026 | BE-07, PR #148 |
| Tuesday | Configure SQS event source (batch 1, ReportBatchItemFailures), DLQ maxReceiveCount=5, VisibilityTimeout. | 10 November 2026 | 10 November 2026 | BE-07 |
| Wednesday | Implement `BufferStore` / `DynamoBufferStore`: atomic seq append, "⏳" placeholder, conditional finish. | 11 November 2026 | 11 November 2026 | BE-23, BE-24b |
| Thursday | Implement `CheckStore`, `AlertStore`, `AlertLockStore`, `FlagsStore` and Testcontainers tests. | 12 November 2026 | 12 November 2026 | BE-24b |
| Friday | Implement `DlqHandler` to notify the user when a job lands in the DLQ; ADR-008 (SnapStart, not yet measured). | 13 November 2026 | 13 November 2026 | BE-07 |
| Saturday | Run WorkerStores tests, update docs, prepare merge of PR #148. | 14 November 2026 | 14 November 2026 | PR #148 |

### Achievements

- Worker Lambda receives jobs from SQS with limited concurrency; DLQ and alarm are in place.
- BufferStore groups multiple messages from the same chat into one cluster with a single "⏳".
- Lane A stores support idempotent checks, alert lifecycle and a 30-minute alert lock.
- Foundation ready for the worker to call AI and return results to Telegram.

### Lessons Learned

- Batch size 1 + ReportBatchItemFailures ensures only the failed message is retried.
- VisibilityTimeout must be large enough relative to the worker timeout to avoid premature redelivery.

### Next Steps

Finish worker orchestration, DLQ error handling and testing on dev in Week 10.
