---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

Trong Tuần 5 (12/10/2026–17/10/2026), tôi học quản lý chi phí, bảo mật (WAF, Secrets, Cognito), backup, VPC Peering và messaging (SQS/SNS). Mỗi ngày học từ Thứ 2 đến Thứ 7.

### Mục tiêu tuần 5

- Ôn tập billing, service quota, báo cáo chi phí và công cụ phát triển.
- Tìm hiểu bảo mật web, quản lý secrets, Cognito và best practice S3.
- Nắm AWS Backup, VPC Peering và mô hình messaging SQS/SNS.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Ôn tập phân quyền billing, service quota và báo cáo chi phí sử dụng. | 12/10/2026 | 12/10/2026 | [Billing Console Delegation](https://000075.awsstudygroup.com/)<br>[Service Quotas](https://000063.awsstudygroup.com/)<br>[Cost and Usage Management](https://000064.awsstudygroup.com/) |
| 3 | Tìm hiểu EBS Data Lifecycle Manager, phát hiện bất thường backup và AWS Toolkit for VS Code. | 13/10/2026 | 13/10/2026 | [EBS Data Lifecycle Manager](https://000088.awsstudygroup.com/)<br>[EBS Backup Anomaly Detection](https://000089.awsstudygroup.com/)<br>[AWS Toolkit for VS Code](https://000087.awsstudygroup.com/) |
| 4 | Tìm hiểu S3 VPC Endpoints, AWS WAF và AWS Secrets Manager. | 14/10/2026 | 14/10/2026 | [S3 VPC Endpoints](https://000111.awsstudygroup.com/)<br>[AWS WAF](https://000026.awsstudygroup.com/)<br>[AWS Secrets Manager](https://000096.awsstudygroup.com/) |
| 5 | Tìm hiểu Amazon Cognito và best practice bảo mật S3. | 15/10/2026 | 15/10/2026 | [Amazon Cognito](https://000141.awsstudygroup.com/)<br>[S3 Security Best Practices](https://000069.awsstudygroup.com/) |
| 6 | Tìm hiểu AWS Backup, VPC Peering và messaging SQS/SNS. | 16/10/2026 | 16/10/2026 | [AWS Backup](https://000013.awsstudygroup.com/)<br>[VPC Peering](https://000019.awsstudygroup.com/)<br>[SQS and SNS](https://000077.awsstudygroup.com/) |
| 7 | Ôn tập và thực hành: cấu hình budget + WAF rule đơn giản + SQS queue, dọn dẹp. | 17/10/2026 | 17/10/2026 | — |

### Kết quả đạt được

- Hiểu vì sao quyền xem/quản lý billing cần được phân quyền rõ ràng, tách khỏi quyền ứng dụng thông thường.
- Ôn tập Service Quotas là giới hạn theo account/Region ảnh hưởng đến lượng tài nguyên có thể tạo và nơi gửi yêu cầu tăng quota.
- Tìm hiểu công cụ chi phí và usage để xem mức sử dụng theo service, account, Region hoặc các chiều dữ liệu có sẵn.
- Liên hệ budgets, quotas, tags và báo cáo usage như các cơ chế bổ trợ để hạn chế chi phí bất ngờ và lập kế hoạch capacity.
- Tìm hiểu policy của EBS Data Lifecycle Manager để tự động hóa snapshot EBS và các tác vụ vòng đời image.
- Hiểu mục đích của phát hiện bất thường backup là nhận diện hoạt động hoặc mẫu backup khác thường để điều tra.
- Khám phá AWS Toolkit for VS Code giúp duyệt tài nguyên AWS và làm việc với dịch vụ được hỗ trợ ngay trong editor.
- Hiểu VPC endpoint giúp kết nối riêng tư đến các AWS service được hỗ trợ.
- Ôn tập AWS WAF là lớp kiểm tra/lọc HTTP request bằng managed rule hoặc custom rule; nó bổ sung chứ không thay thế thiết kế ứng dụng an toàn.
- Tìm hiểu Secrets Manager để lưu trữ và luân chuyển secret an toàn.
- Hiểu Cognito hỗ trợ xác thực và quản lý người dùng cho ứng dụng.
- Tìm hiểu AWS Backup như cách tập trung cấu hình backup plan, lịch chạy và thời gian lưu giữ.
- Hiểu VPC Peering kết nối hai VPC qua định tuyến IP riêng nhưng không có tính transitive.
- So sánh SQS queue (point-to-point) với SNS topic (pub/sub), bao gồm pattern SNS-to-SQS và các khái niệm retry, visibility timeout, DLQ.

### Bài học rút ra

- Bảo mật và chi phí phải được thiết kế từ đầu, không phải thêm sau.
- Messaging bất đồng bộ cần idempotency và monitoring để tin cậy.

### Bước tiếp theo

Chuyển sang container, CI/CD, serverless patterns và tổng kết ở Tuần 6.
