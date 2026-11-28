---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

Trong Tuần 7 (26/10/2026–31/10/2026), tôi bắt đầu giai đoạn dự án AskFirst: dựng khung hạ tầng SAM dev, spike DynamoDB Local và chuẩn bị bot Telegram cùng nền tảng dữ liệu Lane B.

### Mục tiêu tuần 7

- Dựng khung hạ tầng AWS SAM cho môi trường dev (DynamoDB, SQS, S3, SSM, Lambda webhook).
- Spike DynamoDB Enhanced Client + Testcontainers (ADR-007).
- Tạo bot Telegram dev, script set webhook/commands và chế độ long polling local.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Khởi tạo khung hạ tầng SAM (`infra/template.yaml`): DynamoDB single-table, SQS + DLQ, S3, SSM. | 26/10/2026 | 26/10/2026 | BE-03, PR #131 |
| 3 | Viết script nghiệm thu `verify-dev` và cấu hình SSM SecureString cho token/secret. | 27/10/2026 | 27/10/2026 | BE-03 |
| 4 | Spike DynamoDB Local với Enhanced Client, khóa PK/SK, GSI1, TTL (ADR-007). | 28/10/2026 | 28/10/2026 | BE-14 |
| 5 | Tạo bot Telegram dev/prod, script `set_commands.py` và `set_webhook.py`. | 29/10/2026 | 29/10/2026 | BE-20 |
| 6 | Viết `LocalBotRunner` (long polling) để test bot trên máy local không cần ngrok. | 30/10/2026 | 30/10/2026 | BE-20 |
| 7 | Ôn tập, chạy test, dọn dẹp tài nguyên lab và cập nhật README/CHANGELOG. | 31/10/2026 | 31/10/2026 | — |

### Kết quả đạt được

- Có stack SAM `askfirst-dev` với DynamoDB (PK/SK, GSI1, TTL, PITR), SQS jobs + DLQ, S3 data bucket, SSM parameters.
- Spike DynamoDB Local chạy được qua Testcontainers; tài liệu hoá trong ADR-007 và `backend/README.md`.
- Bot Telegram dev hoạt động; script cài menu lệnh và webhook; chế độ long polling local sẵn sàng.
- Cơ sở để tiếp tục xây repository Lane B và webhook handler.

### Bài học rút ra

- Thống nhất khóa DynamoDB `PK`/`SK` (hoa) ngay từ đầu để khớp template SAM.
- Secret (token, webhook secret) nên đọc từ SSM lúc runtime, không đưa plaintext vào env Lambda.

### Bước tiếp theo

Tiếp tục Telegram adapter, onboarding consent và các repository Lane B ở Tuần 8.
