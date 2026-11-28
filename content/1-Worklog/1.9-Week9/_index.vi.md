---
title: "Worklog Tuần 9"
date: 2026-11-09
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

Trong Tuần 9 (09/11/2026–14/11/2026), tôi dựng đường ống SQS → worker, Dead-Letter Queue, BufferStore (gom tin) và các store Lane A (Check, Alert, AlertLock, Flags).

### Mục tiêu tuần 9

- Cấu hình Event Source Mapping SQS → Worker Lambda, DLQ và alarm.
- Xây BufferStore để gom tin theo chat (debounce) trước khi worker xử lý.
- Xây CheckStore, AlertStore, AlertLockStore, FlagsStore trên single-table.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Thêm `WorkerFunction` và `WorkerDlqFunction` vào SAM template (timeout, concurrency, SnapStart param). | 09/11/2026 | 09/11/2026 | BE-07, PR #148 |
| 3 | Cấu hình SQS event source (batch 1, ReportBatchItemFailures), DLQ maxReceiveCount=5, VisibilityTimeout. | 10/11/2026 | 10/11/2026 | BE-07 |
| 4 | Viết `BufferStore` / `DynamoBufferStore`: append seq nguyên tử, placeholder "⏳", finish có điều kiện. | 11/11/2026 | 11/11/2026 | BE-23, BE-24b |
| 5 | Viết `CheckStore`, `AlertStore`, `AlertLockStore`, `FlagsStore` và test Testcontainers. | 12/11/2026 | 12/11/2026 | BE-24b |
| 6 | Viết `DlqHandler` báo "bận" cho người dùng khi job rơi DLQ; ADR-008 (SnapStart, chưa đo). | 13/11/2026 | 13/11/2026 | BE-07 |
| 7 | Chạy test WorkerStores, cập nhật tài liệu, chuẩn bị merge PR #148. | 14/11/2026 | 14/11/2026 | PR #148 |

### Kết quả đạt được

- Worker Lambda nhận job từ SQS, concurrency giới hạn, DLQ + alarm sẵn sàng.
- BufferStore gom nhiều tin của cùng chat thành một cụm, chỉ một tin "⏳".
- Các store Lane A hỗ trợ idempotent check, alert lifecycle và khoá cảnh báo 30 phút.
- Nền tảng để worker gọi AI và trả kết quả về Telegram.

### Bài học rút ra

- Batch size 1 + ReportBatchItemFailures giúp chỉ retry đúng tin lỗi.
- VisibilityTimeout cần đủ lớn so với timeout worker để tránh giao lại sớm.

### Bước tiếp theo

Hoàn thiện worker orchestration, xử lý lỗi DLQ và kiểm thử trên dev ở Tuần 10.
