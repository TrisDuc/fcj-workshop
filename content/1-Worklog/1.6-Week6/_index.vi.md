---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

Trong Tuần 6 (19/10/2026–24/10/2026), tôi hoàn thiện bức tranh với Docker/ECS, CI/CD, các mẫu serverless (Lambda + DynamoDB + API Gateway + SAM), tracing, EKS và tổng kết lộ trình học. Mỗi ngày học từ Thứ 2 đến Thứ 7.

### Mục tiêu tuần 6

- Nắm Docker, ECS (kể cả Fargate) và triển khai bằng CDK.
- Hiểu CI/CD (CodePipeline), phân tích chi phí dài hạn và các mẫu serverless CRUD.
- Làm quen API Gateway, SAM, X-Ray, EKS và tổng kết 6 tuần học trước khi vào dự án.

### Nhật ký công việc theo ngày

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --- | --- | --- | --- |
| 2 | Tìm hiểu Docker, Amazon ECS và triển khai hạ tầng ECS bằng CDK. | 19/10/2026 | 19/10/2026 | [Docker](https://000015.awsstudygroup.com/)<br>[Amazon ECS](https://000016.awsstudygroup.com/)<br>[ECS with CDK](https://000118.awsstudygroup.com/) |
| 3 | Tìm hiểu ECS/Fargate, CI/CD cho ECS và Savings Plans / Reserved Instances. | 20/10/2026 | 20/10/2026 | [ECS and AWS Fargate](https://000067.awsstudygroup.com/)<br>[CI/CD for ECS Applications](https://000152.awsstudygroup.com/)<br>[Savings Plans and Reserved Instances](https://000042.awsstudygroup.com/) |
| 4 | Tìm hiểu CodePipeline, Cost Visualization, Glue & Athena. | 21/10/2026 | 21/10/2026 | [CodePipeline CI/CD](https://000017.awsstudygroup.com/)<br>[Cost Visualization and Analytics](https://000034.awsstudygroup.com/)<br>[AWS Glue and Amazon Athena](https://000040.awsstudygroup.com/) |
| 5 | Xây dựng nền tảng CRUD serverless với Lambda + DynamoDB, API Gateway và AWS SAM. | 22/10/2026 | 22/10/2026 | [Serverless CRUD with Lambda and DynamoDB](https://000133.awsstudygroup.com/)<br>[API Gateway Integration](https://000135.awsstudygroup.com/)<br>[AWS SAM Deployment](https://000136.awsstudygroup.com/) |
| 6 | Tìm hiểu X-Ray/tracing, CloudFront nâng cao, tìm kiếm và Amazon EKS. | 23/10/2026 | 23/10/2026 | [X-Ray and CloudWatch tracing](https://000140.awsstudygroup.com/)<br>[CloudFront content delivery](https://000137.awsstudygroup.com/)<br>[Amazon EKS](https://000126.awsstudygroup.com/) |
| 7 | Tổng kết 6 tuần học, rà soát kiến trúc, dọn dẹp tài nguyên và chuẩn bị vào giai đoạn dự án. | 24/10/2026 | 24/10/2026 | — |

### Kết quả đạt được

- Ôn tập container image, Dockerfile, registry và lợi ích của đóng gói nhất quán giữa các môi trường.
- Hiểu khái niệm cốt lõi của ECS: cluster, task definition, task, service và mối quan hệ với image.
- So sánh triển khai hạ tầng ECS thủ công với việc định nghĩa bằng CDK; hiểu Fargate cho phép chạy container không quản lý EC2 nền tảng.
- Hiểu mục đích của CI/CD pipeline: tự động hóa source → build → test → deploy.
- Tìm hiểu Savings Plans và Reserved Instances là lựa chọn giá dựa trên cam kết, cần đánh giá theo độ ổn định workload.
- Ôn tập trực quan hóa chi phí và vai trò Glue/Athena trong catalog + truy vấn dữ liệu trên S3.
- Ôn tập kiến trúc serverless CRUD: ánh xạ thao tác thành Lambda handler + DynamoDB, validation, phân quyền và response lỗi.
- Hiểu API Gateway và AWS SAM giúp định nghĩa, đóng gói và triển khai ứng dụng serverless nhất quán.
- Tìm hiểu distributed tracing với X-Ray để theo dõi request qua nhiều thành phần.
- Ôn tập Amazon EKS là dịch vụ quản lý control plane Kubernetes và phân biệt với ECS.
- Tổng hợp lộ trình học sáu tuần: dịch vụ AWS nền tảng, vận hành, bảo mật, độ tin cậy, quản lý chi phí, serverless, observability và container.
- Xác định nội dung cần thực hành tiếp: tự làm lại lab, ghi tài liệu kiến trúc, rà quyền IAM và dọn dẹp tài nguyên tính phí.

### Bài học rút ra

- Distributed tracing là cần thiết khi một request đi qua nhiều dịch vụ.
- Chọn giữa Lambda và container phụ thuộc hình dạng workload và công sức vận hành.
- IaC + CI/CD + observability là nền tảng để triển khai an toàn và lặp lại được.

### Bước tiếp theo

Bắt đầu dự án AskFirst từ Tuần 7 (nội dung chi tiết sẽ được bổ sung).
