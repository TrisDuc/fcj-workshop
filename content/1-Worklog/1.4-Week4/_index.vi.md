---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

Trong Tuần 4 (05/10/2026–10/10/2026), tôi học quản lý tag, Systems Manager, Infrastructure as Code (CloudFormation & CDK) và tối ưu tài nguyên. Mỗi ngày học từ Thứ 2 đến Thứ 7.

### Mục tiêu tuần 4

- Quản lý tag tài nguyên, phân quyền theo tag và vận hành với Systems Manager.
- Nắm CloudFormation, CDK và quy trình Infrastructure as Code.
- Hiểu tối ưu EC2, VPC Flow Logs và thực hành IaC cơ bản.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Quản lý tag tài nguyên, Resource Groups và phân quyền theo tag. | 05/10/2026 | 05/10/2026 | [Tags and Resource Groups](https://000027.awsstudygroup.com/)<br>[IAM and Resource Tags](https://000028.awsstudygroup.com/) |
| 3 | Tìm hiểu AWS Systems Manager (Run Command, Patch Manager) và Session Manager. | 06/10/2026 | 06/10/2026 | [AWS Systems Manager](https://000031.awsstudygroup.com/)<br>[Session Manager](https://000058.awsstudygroup.com/) |
| 4 | Tìm hiểu AWS CloudFormation (template, stack, drift). | 07/10/2026 | 07/10/2026 | [AWS CloudFormation](https://000037.awsstudygroup.com/) |
| 5 | Tìm hiểu AWS CDK (định nghĩa hạ tầng bằng code) và so sánh với CloudFormation. | 08/10/2026 | 08/10/2026 | [AWS CDK Advanced](https://000076.awsstudygroup.com/) |
| 6 | Tối ưu cấu hình EC2, VPC Flow Logs và workshop IaC. | 09/10/2026 | 09/10/2026 | [EC2 Resource Optimization](https://000032.awsstudygroup.com/)<br>[VPC Flow Logs](https://000074.awsstudygroup.com/)<br>[Infrastructure as Code Workshop Series](https://000102.awsstudygroup.com/) |
| 7 | Ôn tập và thực hành: viết template CloudFormation/CDK đơn giản, deploy & dọn dẹp. | 10/10/2026 | 10/10/2026 | — |

### Kết quả đạt được

- Tìm hiểu cách chuẩn hóa tag để xác định owner, môi trường, ứng dụng, phân bổ chi phí và nhóm tài nguyên liên quan.
- Ôn tập kiểm soát truy cập theo tag và các giới hạn: policy cần thiết kế cẩn thận vì không phải action nào cũng áp dụng resource tag giống nhau.
- Khám phá Systems Manager với các khả năng như Run Command và Patch Manager để vận hành, bảo trì managed instance.
- Hiểu yêu cầu về IAM permission, instance role và kết nối của managed node để Systems Manager hoạt động.
- Tìm hiểu Session Manager là cách truy cập instance được hỗ trợ một cách có kiểm soát mà không cần mở cổng SSH/RDP inbound ra Internet.
- Hiểu CloudFormation mô tả hạ tầng bằng template và quản lý tài nguyên triển khai theo stack, giúp lặp lại và theo dõi thay đổi.
- So sánh template khai báo với AWS CDK, cho phép định nghĩa hạ tầng bằng ngôn ngữ lập trình quen thuộc rồi tổng hợp thành CloudFormation.
- Nhận biết infrastructure code cần được review, tham số hóa, giới hạn quyền và dọn dẹp có chủ đích.
- Tổng hợp quy trình IaC: mô tả hạ tầng bằng file được quản lý phiên bản, review thay đổi, triển khai lặp lại và phát hiện drift.
- Hiểu tối ưu EC2 cần dựa trên CPU, bộ nhớ, network và đặc trưng workload thực tế thay vì mặc định chọn instance lớn nhất.
- Ôn tập VPC Flow Logs là bản ghi metadata lưu lượng mạng để điều tra kết nối và mẫu traffic; không ghi lại payload của gói tin.

### Bài học rút ra

- Tag và IaC giúp quản lý và tái tạo hạ tầng một cách nhất quán.
- Session Manager giảm bề mặt tấn công so với mở cổng SSH công khai.

### Bước tiếp theo

Chuyển sang billing, bảo mật, backup và messaging ở Tuần 5.
