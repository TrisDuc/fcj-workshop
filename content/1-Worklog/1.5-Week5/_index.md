---
title: "Week 5 Worklog"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

During Week 5 (12–17 October 2026), I studied cost management, security (WAF, Secrets, Cognito), backup, VPC Peering, and messaging (SQS/SNS). Study days run Monday to Saturday.

### Week 5 Objectives

- Review billing, service quotas, cost reporting, and developer tools.
- Explore web security, secrets management, Cognito, and S3 security best practices.
- Understand AWS Backup, VPC Peering, and SQS/SNS messaging patterns.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Review billing permissions, service quotas, and cost & usage reporting. | 12 October 2026 | 12 October 2026 | [Billing Console Delegation](https://000075.awsstudygroup.com/)<br>[Service Quotas](https://000063.awsstudygroup.com/)<br>[Cost and Usage Management](https://000064.awsstudygroup.com/) |
| Tuesday | Study EBS Data Lifecycle Manager, backup anomaly detection, and AWS Toolkit for VS Code. | 13 October 2026 | 13 October 2026 | [EBS Data Lifecycle Manager](https://000088.awsstudygroup.com/)<br>[EBS Backup Anomaly Detection](https://000089.awsstudygroup.com/)<br>[AWS Toolkit for VS Code](https://000087.awsstudygroup.com/) |
| Wednesday | Explore S3 VPC Endpoints, AWS WAF, and AWS Secrets Manager. | 14 October 2026 | 14 October 2026 | [S3 VPC Endpoints](https://000111.awsstudygroup.com/)<br>[AWS WAF](https://000026.awsstudygroup.com/)<br>[AWS Secrets Manager](https://000096.awsstudygroup.com/) |
| Thursday | Learn Amazon Cognito and S3 security best practices. | 15 October 2026 | 15 October 2026 | [Amazon Cognito](https://000141.awsstudygroup.com/)<br>[S3 Security Best Practices](https://000069.awsstudygroup.com/) |
| Friday | Study AWS Backup, VPC Peering, and SQS/SNS messaging. | 16 October 2026 | 16 October 2026 | [AWS Backup](https://000013.awsstudygroup.com/)<br>[VPC Peering](https://000019.awsstudygroup.com/)<br>[SQS and SNS](https://000077.awsstudygroup.com/) |
| Saturday | Review and practice: configure a budget + simple WAF rule + SQS queue, then clean up. | 17 October 2026 | 17 October 2026 | — |

### Achievements

- Understood why billing view/management permissions should be clearly separated from ordinary application permissions.
- Reviewed Service Quotas as account/Region limits that affect how many resources can be created and where to request increases.
- Explored cost and usage tools to view consumption by service, account, Region, or other available dimensions.
- Linked budgets, quotas, tags, and usage reports as complementary mechanisms to limit unexpected cost and plan capacity.
- Learned EBS Data Lifecycle Manager policies for automating EBS snapshots and supported image lifecycle tasks.
- Understood the purpose of backup anomaly detection for identifying unusual backup activity or patterns that need investigation.
- Explored the AWS Toolkit for VS Code for browsing AWS resources and working with supported services inside the editor.
- Understood VPC endpoints for private connectivity to supported AWS services.
- Reviewed AWS WAF as a layer that inspects/filters HTTP requests with managed or custom rules; it complements but does not replace secure application design.
- Learned Secrets Manager for securely storing and rotating secrets.
- Understood Cognito for authentication and user management in applications.
- Explored AWS Backup as a centralized way to configure backup plans, schedules, and retention.
- Understood VPC Peering as connecting two VPCs via private IP routing (non-transitive).
- Compared SQS queues (point-to-point) with SNS topics (pub/sub), including the SNS-to-SQS pattern and concepts such as retry, visibility timeout, and DLQ.

### Lessons Learned

- Security and cost must be designed from the start, not added later.
- Asynchronous messaging needs idempotency and monitoring to be reliable.

### Next Steps

Move on to containers, CI/CD, serverless patterns, and consolidation in Week 6.
