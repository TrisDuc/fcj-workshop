---
title: "Worklog Tuần 10"
date: 2026-11-16
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

Trong Tuần 10 (16/11/2026–21/11/2026), tôi hoàn thiện orchestration của worker, xử lý các lỗi DLQ (báo "bận" trùng, sửa nhầm placeholder) và kiểm thử hạ tầng trên LocalStack / dev.

### Mục tiêu tuần 10

- Hoàn thiện luồng worker: đọc buffer, gọi AI, trả kết quả, ghi CHECK#.
- Sửa lỗi DlqHandler (báo bận hai lần, sửa "⏳" của job khác).
- Viết script kịch bản LocalStack và kiểm thử end-to-end cơ bản.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Hoàn thiện `AnalyzeProcessor` và `WorkerRunner`: xử lý job, ghi CHECK#, bỏ job sai contract. | 16/11/2026 | 16/11/2026 | BE-07, PR #148/#170 |
| 3 | Sửa `DlqHandler`: bỏ qua job đã có CHECK# hoặc seq cũ; chỉ job hiện tại mới sửa "⏳". | 17/11/2026 | 17/11/2026 | BE-07 |
| 4 | Thêm outcome `gave_up` / `superseded` để DLQ không báo trùng. | 18/11/2026 | 18/11/2026 | BE-07 |
| 5 | Viết `scripts/scenario.sh` và cập nhật `setup-localstack.sh` / `docker-compose` để tái hiện retry → DLQ. | 19/11/2026 | 19/11/2026 | — |
| 6 | Kiểm thử trên LocalStack và AWS dev: job lỗi 5 lần → một tin "bận", không đụng job khác. | 20/11/2026 | 20/11/2026 | — |
| 7 | Cập nhật CHANGELOG, tài liệu backend và chuẩn bị merge. | 21/11/2026 | 21/11/2026 | — |

### Kết quả đạt được

- Worker xử lý job ổn định; job sai contract bị bỏ thay vì retry vô hạn.
- DlqHandler không còn báo "bận" hai lần hay sửa nhầm "⏳" của cụm tin khác.
- Script kịch bản giúp tái hiện và so sánh hành vi trước/sau trên LocalStack.
- Kiểm thử thực tế trên dev xác nhận luồng retry → DLQ hoạt động đúng.

### Bài học rút ra

- Cần đánh dấu job đã xử lý (CHECK#) trước khi dọn buffer để DLQ biết bỏ qua.
- Test trên môi trường thật (hoặc LocalStack đầy đủ) phát hiện lỗi mà unit test khó bắt.

### Bước tiếp theo

Hoàn thiện guardian ack, gom tin debounce và các sửa lỗi cuối ở Tuần 11.
