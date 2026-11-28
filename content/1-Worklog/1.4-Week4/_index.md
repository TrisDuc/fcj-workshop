---
title: "Week 4 Worklog"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

During Week 4 (5–10 October 2026), I studied resource tagging, Systems Manager, Infrastructure as Code (CloudFormation & CDK), and resource optimization. Study days run Monday to Saturday.

### Week 4 Objectives

- Manage resource tags, tag-based permissions, and operations with Systems Manager.
- Understand CloudFormation, CDK, and the Infrastructure as Code process.
- Learn EC2 optimization, VPC Flow Logs, and practice basic IaC.

### Daily Worklog

| Day | Work | Start Date | Completion Date | References |
| --- | --- | --- | --- | --- |
| Monday | Manage resource tags, Resource Groups, and tag-based permissions. | 5 October 2026 | 5 October 2026 | [Tags and Resource Groups](https://000027.awsstudygroup.com/)<br>[IAM and Resource Tags](https://000028.awsstudygroup.com/) |
| Tuesday | Explore AWS Systems Manager (Run Command, Patch Manager) and Session Manager. | 6 October 2026 | 6 October 2026 | [AWS Systems Manager](https://000031.awsstudygroup.com/)<br>[Session Manager](https://000058.awsstudygroup.com/) |
| Wednesday | Study AWS CloudFormation (template, stack, drift). | 7 October 2026 | 7 October 2026 | [AWS CloudFormation](https://000037.awsstudygroup.com/) |
| Thursday | Explore AWS CDK (define infrastructure as code) and compare with CloudFormation. | 8 October 2026 | 8 October 2026 | [AWS CDK Advanced](https://000076.awsstudygroup.com/) |
| Friday | Optimize EC2 configuration, VPC Flow Logs, and IaC workshop. | 9 October 2026 | 9 October 2026 | [EC2 Resource Optimization](https://000032.awsstudygroup.com/)<br>[VPC Flow Logs](https://000074.awsstudygroup.com/)<br>[Infrastructure as Code Workshop Series](https://000102.awsstudygroup.com/) |
| Saturday | Review and practice: write a simple CloudFormation/CDK template, deploy & clean up. | 10 October 2026 | 10 October 2026 | — |

### Achievements

- Learned standardized tagging for owner, environment, application, cost allocation, and related resource groups.
- Reviewed tag-based access control and its limits: policies must be designed carefully because not every action supports resource tags the same way.
- Explored Systems Manager capabilities such as Run Command and Patch Manager for operating and maintaining managed instances.
- Understood the IAM permission, instance role, and connectivity requirements for managed nodes to work with Systems Manager.
- Learned Session Manager as a controlled way to access supported instances without opening inbound SSH/RDP ports to the Internet.
- Understood CloudFormation as describing infrastructure with templates and managing deployed resources as stacks for repeatability and change tracking.
- Compared declarative templates with AWS CDK, which lets you define infrastructure in a familiar programming language and synthesizes to CloudFormation.
- Recognized that infrastructure code needs review, parameterization, least privilege, and intentional cleanup.
- Summarized the IaC process: version-controlled descriptions, change review, repeatable deployment, and drift detection where supported.
- Understood that EC2 optimization should be based on real CPU, memory, network, and workload characteristics rather than defaulting to the largest instance.
- Reviewed VPC Flow Logs as network traffic metadata for investigating connectivity and patterns; they do not capture packet payloads.

### Lessons Learned

- Tags and IaC help manage and recreate infrastructure consistently.
- Session Manager reduces the attack surface compared with opening public SSH ports.

### Next Steps

Move on to billing, security, backup, and messaging in Week 5.
