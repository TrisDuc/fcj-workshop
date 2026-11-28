---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

Trong Tuần 8 (02/11/2026–07/11/2026), tôi hoàn thiện Telegram adapter, luồng onboarding có đồng ý (NĐ 356), rate limit và các repository Lane B (User, Guardian, Invite, Audit, RateLimit).

### Mục tiêu tuần 8

- Viết `TelegramAdapter` parse update thật (text, ảnh, album, forward, callback) và bộ test fixture.
- Xây dựng các repository Lane B trên DynamoDB single-table.
- Luồng onboarding `/start` với nút Đồng ý/Từ chối, ghi audit; rate limit 30 tin/giờ, 100 tin/ngày.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Viết `TelegramAdapter.parseUpdate` + `parseCallbackQuery`, test với 14 file JSON payload thật. | 02/11/2026 | 02/11/2026 | BE-21, PR #131 |
| 3 | Xây `UserRepo`, `GuardianRepo`, `InviteRepo` (CRUD, conditional write, GSI1). | 03/11/2026 | 03/11/2026 | BE-24 |
| 4 | Xây `AuditRepo` (ghi không ghi đè) và `RateLimitRepo` (atomic counter + TTL). | 04/11/2026 | 04/11/2026 | BE-24, BE-26 |
| 5 | Luồng onboarding `/start`: nút Đồng ý/Từ chối, ghi consent + audit theo NĐ 356. | 05/11/2026 | 05/11/2026 | BE-25 |
| 6 | Tích hợp rate limit vào webhook; dedup `update_id`; fail-closed webhook secret. | 06/11/2026 | 06/11/2026 | BE-22, BE-26 |
| 7 | Chạy test đầy đủ, sửa key PK/SK, cập nhật tài liệu và merge PR #131. | 07/11/2026 | 07/11/2026 | PR #131 |

### Kết quả đạt được

- `TelegramAdapter` parse đúng các loại tin phổ biến; 14 fixture JSON pass.
- 5 repository Lane B hoạt động với conditional write và TTL.
- Onboarding yêu cầu đồng ý chủ động trước khi xử lý tin; audit trail không bị ghi đè.
- Rate limit chặn đúng tin thứ 31 trong giờ / 101 trong ngày; webhook secret fail-closed.
- PR #131 merged sau nhiều vòng review (sửa key case, env var, testcontainers, CI).

### Bài học rút ra

- Conditional write và optimistic update rất quan trọng khi nhiều request song song.
- Test DynamoDB phải chạy thật (Testcontainers), không catch-all rồi cho pass.

### Bước tiếp theo

Xây đường ống SQS → worker, DLQ và các store Lane A ở Tuần 9.
