---
title: "Worklog Tuần 11"
date: 2026-11-23
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

Trong Tuần 11 (23/11/2026–28/11/2026), tôi hoàn thiện nút "Tôi đã liên hệ" của người thân (guardian ack), cải thiện gom tin debounce, chống ghi trùng khi SQS lỗi và các sửa lỗi cuối trước khi ổn định trên main.

### Mục tiêu tuần 11

- Callback `ack:`: chỉ đúng người thân mới ghi nhận; đổi nút thành "✅ Đã liên hệ".
- Cải thiện BufferStore: lưu `update_id`, không ghi trùng khi Telegram gửi lại sau lỗi SQS.
- Kiểm thử end-to-end trên AWS dev và merge PR #170.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Xử lý callback `ack:<alert_id>` trong WebhookHandler; chỉ đúng guardianUid mới markAcked. | 23/11/2026 | 23/11/2026 | BE-29, PR #170 |
| 3 | Sau khi ack, sửa bàn phím tin cảnh báo thành nút "✅ Đã liên hệ"; thêm nhánh `ack_done`. | 24/11/2026 | 24/11/2026 | BE-29 |
| 4 | BufferStore lưu `update_id`; webhook không ghi buffer lần hai khi SQS lỗi rồi Telegram retry. | 25/11/2026 | 25/11/2026 | BE-23 |
| 5 | Lưu `displayName` người cao tuổi để tin gửi người thân gọi đúng tên. | 26/11/2026 | 26/11/2026 | BE-29 |
| 6 | Kiểm thử trên AWS dev: gom tin, ack, DLQ không báo trùng; CI xanh. | 27/11/2026 | 27/11/2026 | — |
| 7 | Cập nhật CHANGELOG, tài liệu, merge PR #170 và dọn nhánh. | 28/11/2026 | 28/11/2026 | PR #170 |

### Kết quả đạt được

- Người thân bấm "Tôi đã liên hệ" → alert chuyển `acked`, nút đổi thành ✅, follow-up không nhắc nữa.
- Gom tin debounce ổn định; Telegram retry sau lỗi SQS không tạo tin trùng trong buffer.
- Tin cảnh báo gửi người thân dùng đúng tên người cao tuổi khi có.
- PR #170 merged; các issue BE-23, BE-29 liên quan được đóng.
- Hệ thống backend cốt lõi (webhook → buffer → SQS → worker → AI → trả lời + cảnh báo người thân) đã chạy được trên dev.

### Bài học rút ra

- Mọi thay đổi trạng thái (ack, gave_up) cần phản ánh rõ trên giao diện (đổi nút) để người dùng biết đã xử lý.
- Lưu `update_id` trên buffer giúp idempotent khi kênh giao vận (Telegram/SQS) gửi lại.

### Bước tiếp theo

Tiếp tục các tính năng còn lại (nếu có) hoặc ổn định, đo cold start SnapStart, và chuẩn bị demo / báo cáo cuối kỳ.
