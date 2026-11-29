---
title: "Event 3 - Cloud Mastery"
date: 2026-10-14
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---
 
### Event Information
 
| Item | Details |
| --- | --- |
| **Event** | Cloud Mastery |
| **Date** | Wednesday, 14 October 2026 |
| **Program time** | 9:00 a.m.–5:00 p.m. (UTC+7) |
| **Location** | 26th floor, Bitexco Financial Tower, Ho Chi Minh City |
| **Role** | Attendee |
 
I attended Cloud Mastery in Ho Chi Minh City. The sessions focused on how to bring AI agent systems into production in a controlled, safe and secure way, covering Amazon Bedrock AgentCore, authorization at the gateway layer, context engineering, and controlled agent orchestration with Strands.
 
### Key Highlights
 
#### Core services in Amazon Bedrock AgentCore
 
The first part broke down the services needed to run agents at enterprise scale without building the infrastructure from scratch:
 
- **AgentCore Runtime:** a serverless execution environment with per-session isolation on microVMs, support for long-running tasks, auto-scaling and Agent-to-Agent (A2A) communication.
- **AgentCore Gateway:** turns existing APIs, AWS Lambda functions, OpenAPI/Smithy specs or MCP servers into standard tools for agents, with centralized access control and model routing/fallback.
- **AgentCore Memory:** manages short-term (in-session) and long-term memory (facts, preferences, summaries across sessions) so developers do not run a separate database for it.
- **AgentCore Identity:** handles identity, JWT/OAuth authentication and least-privilege delegation when an agent acts on behalf of a user.
- **AgentCore Observability:** captures traces, logs and metrics for each step of an agent run (reasoning latency, tool calls, cost, state) and integrates with OpenTelemetry, Amazon CloudWatch and AWS X-Ray.
#### Authorization in AgentCore Gateway
 
When an agent can call many tools through MCP or REST APIs, access control at the gateway matters. The session covered inbound authentication (JWT/OAuth) combined with outbound authorization through AgentCore Identity, so the agent only calls permitted tools and reaches only the data the current user is allowed to access.
 
#### Building context for agents
 
The quality of an agent's output depends on how accurate and well-structured the context is. The session covered combining the current session context, long-term memory from AgentCore Memory and external retrieval (Knowledge Bases), while pruning unnecessary context to reduce noise, latency and token cost.
 
#### Strands: controlled agent orchestration
 
Strands was introduced as a framework for orchestrating an agent's reasoning and tool-execution loop in a controlled way instead of leaving every decision to the model. The discussion covered structuring orchestration flows, guardrails on tool execution, exception handling and human oversight so agent behavior stays predictable.
 
### Lessons Learned
 
- Separate operational infrastructure (runtime, gateway, memory, observability) from agent logic, similar to how backend systems are split into services.
- Enforce agent security at the gateway and identity layer with JWT/OAuth and least privilege, not through prompt instructions.
- Select context deliberately: keep session state separate from summarized long-term memory instead of putting entire histories into the prompt.
- Combine the flexibility of an LLM with guardrails and human oversight written by engineers.
- Use traces (OpenTelemetry, AWS X-Ray) to debug multi-step agent runs the way a distributed API request is traced.
### Applying the Learning
 
In the FCAJ Hackathon System project, these ideas can inform how tool access is scoped to each user, how much context is passed to the model, and how each step of the AI workflow is traced. This is a proposed direction for application.
 
### Event Photos
 
#### Check-in
 
{{< event-photo src="images/events/AgentCore/check-in-1.jpg" alt="Check-in at the AgentCore event." caption="Check-in at the AgentCore event." >}}

{{< event-photo src="images/events/AgentCore/check-in-2.jpg" alt="Check-in at the AgentCore event." caption="Check-in at the AgentCore event." >}}

 
### References
 
- [Amazon Bedrock AgentCore Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Amazon Bedrock AgentCore Gateway](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway.html)
- [Amazon Bedrock AgentCore Memory](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/memory.html)
- [Amazon Bedrock AgentCore Observability](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/observability.html)
- [Strands Agents SDK Documentation](https://strandsagents.com/latest/)
 