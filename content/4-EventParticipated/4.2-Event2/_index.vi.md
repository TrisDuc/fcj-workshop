---
title: "Event 3 - Cloud Mastery"
date: 2026-10-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---
 
### Thông tin sự kiện
 
| Nội dung | Chi tiết |
| --- | --- |
| **Sự kiện** | Cloud Mastery |
| **Ngày** | Thứ Tư, 14/10/2026 |
| **Thời gian chương trình** | 09:00–17:00 (UTC+7) |
| **Địa điểm** | Tầng 26, Bitexco Financial Tower, TP.HCM |
| **Vai trò** | Người tham dự |
 
Tôi tham dự Cloud Mastery tại TP.HCM. Các phiên chia sẻ tập trung vào cách đưa hệ thống AI Agent lên môi trường production một cách có kiểm soát, an toàn và bảo mật, gồm Amazon Bedrock AgentCore, phân quyền tại tầng Gateway, xây dựng ngữ cảnh (context) và điều phối Agent có kiểm soát bằng Strands.
 
### Nội dung nổi bật
 
#### Các dịch vụ cốt lõi trong Amazon Bedrock AgentCore
 
Phần đầu hệ thống hóa các dịch vụ cần có để vận hành Agent ở quy mô doanh nghiệp mà không phải tự xây hạ tầng từ đầu:
 
- **AgentCore Runtime:** môi trường thực thi serverless, cách ly theo từng phiên trên microVM, hỗ trợ tác vụ chạy dài, tự động mở rộng và giao tiếp giữa các Agent (A2A).
- **AgentCore Gateway:** chuyển API sẵn có, AWS Lambda, đặc tả OpenAPI/Smithy hoặc MCP server thành các công cụ chuẩn cho Agent, kèm kiểm soát truy cập tập trung và định tuyến/fallback giữa các mô hình.
- **AgentCore Memory:** quản lý bộ nhớ ngắn hạn (trong phiên) và dài hạn (thông tin, sở thích, bản tóm tắt qua nhiều phiên), lập trình viên không cần tự vận hành cơ sở dữ liệu riêng.
- **AgentCore Identity:** quản lý định danh, xác thực JWT/OAuth và ủy quyền theo đặc quyền tối thiểu khi Agent thao tác thay mặt người dùng.
- **AgentCore Observability:** thu thập trace, log và metric cho từng bước chạy của Agent (độ trễ suy luận, lần gọi tool, chi phí, trạng thái), tích hợp với OpenTelemetry, Amazon CloudWatch và AWS X-Ray.
#### Phân quyền tại AgentCore Gateway
 
Khi Agent có thể gọi nhiều công cụ qua MCP hoặc REST API, việc kiểm soát truy cập ở tầng Gateway rất quan trọng. Phiên này nói về xác thực đầu vào (JWT/OAuth) kết hợp ủy quyền đầu ra qua AgentCore Identity, để Agent chỉ gọi đúng tool được phép và chỉ truy cập dữ liệu mà người dùng hiện tại có thẩm quyền.
 
#### Xây dựng ngữ cảnh cho Agent
 
Chất lượng đầu ra của Agent phụ thuộc vào độ chính xác và cách tổ chức của ngữ cảnh. Nội dung đề cập việc kết hợp ngữ cảnh của phiên hiện tại, bộ nhớ dài hạn từ AgentCore Memory và tri thức truy xuất ngoài (Knowledge Bases), đồng thời lược bớt phần không cần thiết để giảm nhiễu, độ trễ và chi phí token.
 
#### Strands: điều phối Agent có kiểm soát
 
Strands được giới thiệu như framework điều phối vòng lặp suy luận và thực thi công cụ của Agent theo hướng có kiểm soát, thay vì để mô hình tự quyết định mọi thứ. Phần thảo luận gồm cách thiết kế luồng điều phối, ràng buộc khi chạy tool, xử lý ngoại lệ và kết hợp sự giám sát của con người để hành vi của Agent dự đoán được.
 
### Bài học rút ra
 
- Tách hạ tầng vận hành (runtime, gateway, memory, observability) khỏi logic của Agent, tương tự cách chia dịch vụ trong hệ thống backend.
- Thực thi bảo mật cho Agent ở tầng Gateway và Identity bằng JWT/OAuth và đặc quyền tối thiểu, không dựa vào chỉ dẫn trong prompt.
- Chọn lọc ngữ cảnh có chủ đích: tách trạng thái phiên khỏi bộ nhớ dài hạn đã tóm tắt, thay vì đưa toàn bộ lịch sử vào prompt.
- Kết hợp sự linh hoạt của LLM với guardrail và sự giám sát của con người do kỹ sư thiết kế.
- Dùng trace (OpenTelemetry, AWS X-Ray) để debug luồng Agent nhiều bước giống như truy vết một request API phân tán.
### Định hướng áp dụng
 
Trong dự án FCAJ Hackathon System, những nội dung này có thể được áp dụng khi giới hạn quyền gọi tool theo từng người dùng, cân nhắc lượng ngữ cảnh đưa vào mô hình và truy vết từng bước của luồng AI. Đây là hướng áp dụng dự kiến.
 
### Hình ảnh sự kiện
 
#### Check-in
 
{{< event-photo src="images/events/AgentCore/check-in-1.jpg" alt="Check-in tại sự kiện AgentCore." caption="Check-in tại sự kiện AgentCore." >}}

{{< event-photo src="images/events/AgentCore/check-in-2.jpg" alt="Check-in tại sự kiện AgentCore." caption="Check-in tại sự kiện AgentCore." >}}
 
### Tài liệu tham khảo
 
- [Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Amazon Bedrock AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation](https://strandsagents.com/latest/)
 