---
layout: post
title: 'Securing the Agentic Era: Formal''s $35M Series A and Network-Layer Runtime
  Governance for AI Agents'
date: 2026-12-08 23:28:20 +0530
categories: Tech
excerpt: As autonomous AI agents transform software development, cybersecurity startup
  Formal has secured a $35M Series A to tackle agentic runtime governance.
cover_image: /assets/images/posts/formal-35m-series-a-ai-agent-security-cover.png
cover_caption: Visual representation of network-layer runtime governance securing
  autonomous AI agent workflows.
---

{% raw %}
The software industry is undergoing a massive architectural pivot. We have officially moved past the era of static Large Language Model (LLM) wrappers—those simple chat interfaces that required a human to manually copy-paste code or trigger a database query. Today, engineering teams are deploying autonomous, multi-step AI agents. These agents can spin up container instances, query production databases, refactor sprawling codebases, and interact with third-party APIs autonomously. 

While this unlocks unprecedented developer velocity, it also introduces a terrifying security reality. When an AI agent can execute thousands of high-speed actions per minute, a single security flaw ceases to be a localized bug and instantly becomes a systemic enterprise crisis.

This exact vulnerability window is what prompted cybersecurity startup Formal to secure a $35 million Series A funding round led by Andreessen Horowitz (a16z), bringing its total funding to approximately $40 million. Founded in 2023 by CEO Mokhtar Bacha, Formal is tackling the core bottleneck of the agentic era: how do you give AI agents enough autonomy to be useful without handing them the digital keys to the entire corporate kingdom?

To understand why this funding matters, we need to look closely at why traditional security models crumble under the weight of autonomous workflows, and how network-layer runtime governance is emerging as the definitive solution.

## Why Traditional Security Fails Autonomous AI

To appreciate the security challenges of agentic systems, it helps to review how modern machine learning models operate under the hood. As explored in our deep dive on the [Anthropic Claude architecture and constitutional AI guide](/tech/2026/07/24/anthropic-claude-architecture-constitutional-ai-guide.html), modern agents rely on complex reasoning loops to plan, execute, and verify tasks across multiple tool calls. 

Unfortunately, the security paradigms we built for human developers—and even for traditional microservices—collapse when applied to these autonomous loops.

### The Speed and Volume Disconnect
Human developers operate at human speed. A tired engineer running a migration script might make a catastrophic error once a quarter, and traditional monitoring tools have plenty of time to catch it. An AI agent, by contrast, can execute hundreds of API calls, database writes, and file deletions in seconds. If an agent goes rogue or falls victim to an exploit, the blast radius expands exponentially before any human can react.

### The Breakdown of Static IAM and OAuth
For years, organizations have relied on static Identity and Access Management (IAM), OAuth tokens, long-lived API keys, and Role-Based Access Control (RBAC). In a human workflow, a developer might be granted access to the staging database because they need it for their daily tasks. 

If you grant that same broad access to an AI agent, you create an unmitigated disaster waiting to happen. An AI agent does not have human judgment; it blindly follows its prompt and its tool definitions. If an agent's context window is poisoned via prompt injection, malicious instructions can trick the model into exfiltrating database credentials or dropping production tables using permissions that were meant to be temporary or restricted.

| Security Mechanism | Human-Centric Systems | Autonomous AI Agent Workflows |
| :--- | :--- | :--- |
| **Execution Speed** | Slow, deliberate, human-paced | High-speed, automated, continuous |
| **Credential Lifespan** | Hours to days (Session tokens) | Persistent across multi-step execution loops |
| **Context Awareness** | High (Human understands intent) | Low (Dependent on prompt integrity) |
| **Failure Blast Radius** | Contained by human intervention | Multiplicative, expanding in milliseconds |

This fundamental mismatch is driving a broader macroeconomic shift across tech. As organizations transition toward lean, automated operations—similar to the trends analyzed in our report on the [AI deflationary spiral and IT outsourcing](/geopolitics/2026/07/25/ai-deflationary-spiral-it-outsourcing.html)—infrastructure security can no longer rely on manual audits and static permission lists.

## Anatomy of Formal: The Client-Proxy Hybrid Architecture

To solve the problem of over-permissioned AI workflows, Formal bypasses the application layer entirely. Instead of trusting the AI agent or the application code to police itself, Formal intercepts traffic at the network layer using a client-proxy hybrid model.

```
+------------------+       +-------------------+       +-------------------+
|                  |       |                   |       |                   |
|  AI Agent Host   | ----> | Programmable Proxy| ----> |  Target Systems   |
|  (Formal Client) |       | (Runtime Control) |       |  (DBs / APIs)     |
|                  |       |                   |       |                   |
+------------------+       +-------------------+       +-------------------+
```

Let's break down how the components interact during a live session:

### 1. The Device and Agent Client
An ultra-lightweight client is installed directly on the protected device or the host environment where the AI agent runs. This client acts as the initial enforcement anchor, ensuring that no process can initiate outbound network requests to internal or external systems without passing through the governance boundary.

### 2. The Programmable Proxy
Sitting directly between the AI agents and the target systems (such as internal databases, SaaS platforms, and cloud APIs) is Formal’s programmable proxy. Unlike static API gateways that simply check if a token is valid, this proxy is context-aware and programmable. It inspects traffic on the fly, evaluates the intent and parameters of every request, and enforces security policies in real time.

If an AI agent attempts to run a destructive database query (`DROP TABLE users;`) or access an unauthorized customer record, the proxy doesn't just log the error—it intercepts and drops the packet before it ever hits the target infrastructure.

## Enforcing Dynamic Least Privilege at the Network Layer

The core philosophy behind Formal's architecture is **dynamic least privilege**. In a static infrastructure, least privilege means giving a user or service the minimum set of permissions required to do their job, and leaving those permissions active indefinitely. 

In an agentic workflow, permissions must be temporal, contextual, and conditional.

### Context-Aware Request Evaluation
Imagine an AI agent built to help customer support resolve billing tickets. The agent needs access to the billing database, but only for the specific user account associated with the active support ticket. 

With Formal, the programmable proxy inspects the payload of the request at runtime. It evaluates:
- Which agent session is making the request?
- What is the current context (e.g., ticket ID #4891)?
- Does the intended action map strictly to the parameters of the active task?

If the agent suddenly attempts to query records outside of ticket #4891—perhaps manipulated by a prompt injection hidden inside a malicious customer support message—the proxy recognizes the anomaly. It dynamically strips the elevated permissions for that specific request, neutralizing the attack vector instantly.

This level of runtime governance is precisely why fast-growing AI-native companies and enterprise pillars alike—including Cursor, Notion, Decagon, Lovable, Granola, Asana, and Mercury—have integrated network-layer controls into their stacks. These organizations realize that relying on application-level guardrails is insufficient when dealing with models that can interpret and execute arbitrary code.

## Broader Impacts on the Enterprise AI Landscape

The rise of tools like Formal highlights a fascinating tension in modern engineering: the eternal tug-of-war between developer velocity and infrastructure security. 

For years, security was viewed as a bottleneck. Security teams deployed heavy-handed processes, VPNs, and lengthy approval chains that slowed down shipping cycles. Developers, in turn, bypassed these controls wherever possible to hit product deadlines.

The agentic era forces a different approach. Because AI agents operate autonomously and at scale, security *must* be automated and embedded directly into the infrastructure layer. 

### Moving Beyond Application-Layer Band-Aids
Many engineering teams initially try to solve agentic security inside the application layer. They write system prompts telling the LLM, *"Do not access production databases,"* or they implement custom middleware in Python or Node.js to check user permissions. 

These approaches fail because LLMs are inherently probabilistic. No amount of prompt engineering can guarantee that a sophisticated prompt injection will never trick a model into bypassing an application-layer check. 

Network-layer governance, by contrast, is deterministic. It treats the AI agent as an untrusted adversary, regardless of how polite or helpful its output looks. By enforcing security primitives at the network and proxy layer, organizations can decouple agent development from infrastructure risk. Developers can build faster, experiment with more autonomous agent loops, and let the programmable proxy handle the heavy lifting of compliance and threat prevention.

As the industry continues to optimize for efficiency—a theme we track closely in our analysis on [how the tech industry moves towards efficient AI deployment](/news/2026/07/23/tech-industry-moves-towards-efficient-ai.html)—infrastructure-level runtime governance is becoming a non-negotiable requirement for enterprise readiness.

## Future Outlook: The Rise of Agentic Infrastructure Security

The $35 million Series A secured by Formal is likely just the beginning of a massive wave of venture capital investment flowing into the intersection of autonomous agents and infrastructure cybersecurity. 

As we look toward the next few years, expect several key trends to define the landscape:

- **Real-Time Proxy Monitoring as a Standard Stack Component:** Just as reverse proxies and WAFs (Web Application Servers) became mandatory infrastructure for web applications, programmable network proxies will become standard deployment requirements for any environment hosting autonomous AI workers.
- **Automated Policy Generation via Machine Learning:** Future iterations of runtime governance tools will likely use machine learning to observe normal agent behavior and automatically generate least-privilege network policies, reducing the burden on security engineers.
- **Consolidation of Identity and Network Security:** The traditional boundaries between IAM (Identity and Access Management) and network security will continue to blur. Identity will no longer be about static credentials assigned to users, but about dynamic, context-aware tokens verified continuously at the proxy layer.

The transition from human-operated software to autonomous agentic workflows is irreversible. But as our systems gain more autonomy, our security architectures must evolve to match them. By shifting security closer to the traffic source and enforcing dynamic least privilege at the network layer, tools like Formal are providing the vital guardrails needed to secure the agentic era.
{% endraw %}
