---
title: "Worklog Tuần 12"
date: 2026-11-30
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

Trong Tuần 12 (30/11/2026–05/12/2026), tôi củng cố hệ thống AskFirst, chạy kiểm thử end-to-end, dọn dẹp tài nguyên và hoàn thiện báo cáo tổng kết toàn bộ lộ trình thực tập.

### Mục tiêu tuần 12

- Củng cố bảo mật và vận hành: IAM đặc quyền tối thiểu, bí mật trên SSM, giám sát, alarm và ngân sách.
- Kiểm thử end-to-end toàn luồng AskFirst và dọn dẹp tài nguyên phát sinh chi phí.
- Tổng kết 12 tuần: nhìn lại kết quả, bài học và chuẩn bị trình bày cuối.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Rà soát IAM: role riêng cho webhook/worker/ai, quyền tối thiểu; token và secret trên SSM SecureString. | 30/11/2026 | 30/11/2026 | BE-03, ARCH §7 |
| 3 | Quan sát và chi phí: CloudWatch logs/metric/alarm (DLQ, lỗi Lambda), SNS email, CloudTrail, AWS Budgets. | 01/12/2026 | 01/12/2026 | [Amazon CloudWatch](https://000008.awsstudygroup.com/)<br>[AWS Budgets](https://000007.awsstudygroup.com/) |
| 4 | Kiểm thử end-to-end: tin text lừa đảo, ảnh chụp màn hình, link, media không hỗ trợ, update trùng, job rơi DLQ. | 02/12/2026 | 02/12/2026 | Test plan / kịch bản Telegram |
| 5 | Kiểm thử luồng người thân: cảnh báo, nút "Tôi đã liên hệ", nhắc 15 phút; đo độ trễ và cold start. | 03/12/2026 | 03/12/2026 | BE-29, ADR-008 |
| 6 | Dọn dẹp tài nguyên lab không còn dùng; cập nhật proposal, workshop, CHANGELOG và tài liệu README. | 04/12/2026 | 04/12/2026 | — |
| 7 | Viết bản tổng kết 12 tuần: thành quả, khó khăn, bài học và hướng cải thiện; chuẩn bị trình bày cuối. | 05/12/2026 | 05/12/2026 | — |

### Kết quả đạt được

- Mỗi Lambda có role riêng, chỉ được truy cập bảng, hàng đợi và API cần thiết; secret không còn plaintext trong env.
- Alarm DLQ và lỗi function gửi thông báo qua SNS; Budgets và CloudTrail đã bật để theo dõi chi phí và kiểm toán.
- Luồng chính chạy ổn trên dev: webhook → buffer → SQS → worker → AI → trả lời Telegram + cảnh báo người thân.
- Các kịch bản lỗi (media không hỗ trợ, rate limit, DLQ, ack sai người) xử lý đúng đặc tả.
- Tài liệu (proposal, workshop, ADR, README) đủ để người khác lặp lại các bước chính.
- Bản nhìn lại ngắn ghi nhận: những gì hiệu quả (single-table, buffer debounce, fail-closed secret), chỗ còn tốn (cold start Java, VisibilityTimeout dài) và việc nên làm tiếp (đo SnapStart, tối ưu chi phí AI).

### Bài học rút ra

- Alarm và ngân sách nên có trước lần deploy đầu, không đợi đến khi đã có lỗi hoặc hóa đơn.
- Đo latency và chi phí theo từng lần kiểm tra giúp biết chỗ nào đáng tối ưu trước.
- Viết worklog và ADR song song với code giúp review và bàn giao dễ hơn nhiều.

### Bước tiếp theo

Rà soát toàn bộ báo cáo và chuẩn bị buổi trình bày cuối kỳ FCAJ.
