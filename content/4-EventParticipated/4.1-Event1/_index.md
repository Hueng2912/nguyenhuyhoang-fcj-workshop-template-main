---
title: "Event 1"
date: 2026-10-24
weight: 1
chapter: false
pre: " <b> 4.1. </b> "
---


# Event 1: First Cloud AI Journey (24/10/2026)

### Event Objectives

- Bridge theory and enterprise practice: Help students and community members access real-world challenges and system architectures (Voice AI, resource sharing, security, AI Agents) currently deployed in businesses through insights from Tech Leads, engineers, and community representatives.
- Update in-depth knowledge on Cloud & AI Agents on AWS: Cover practical topics ranging from cost optimization, permission governance, and automated security (shift-left pentesting/code review) to deploying and operating AI Agents 24/7 safely and efficiently in production (memory management, context window, guardrails).
- Foster a learning and networking space: Build an open tech community where attendees can engage in direct technical Q&A, expand their professional network, and gain motivation for their cloud learning and career journey.

### Speakers

- Session 1: Hear, Think, Speak - Building a Vietnamese voice-AI contact center on AWS (Kiệt Trần - Revve AI):
Explored Voice AI architecture and the challenge of reducing latency to ~1.8s for smooth conversations. The live demo featuring an AI calling directly to conduct a preliminary screening interview for a Cloud Engineer position in Vietnamese was extremely impressive and natural.

- Session 2: AWS Resource Access Manager (Long Huỳnh - Styl Solution):
Learned how to securely share resources across accounts within an AWS Organization. This solution helps save costs, centralizes network management, and tightly combines IAM policies with SCPs to ensure no one exceeds their maximum permission boundary.

- Session 3: AWS Pentest with AWS Continuum / Security Agent (Thịnh Nguyễn - Styl Solution):
A suite of solutions for early infrastructure security assessment: reviewing Terraform code, integrating directly into GitLab/GitHub PRs to catch errors, and having a Security Agent act as a real user to run automated pentesting on SIT/UAT environments before deploying to production.

- Session 4: Amazon Bedrock AgentCore (Xuân An - Leader, AWS Student Builder Group HCMUTE):
A comprehensive look at two platforms for bringing Agents to production: Agent Runtime (running MicroVMs on EC2 Spot for high cost-efficiency) and the Memory system (tiering synchronous Short-term and asynchronous Long-term memory so the Agent deeply understands user context).

- Session 5: Kiro Crew (Khoa Kiều - Tech Lead, ACB & Nghi Danh - AWS Community Builder):
My favorite session, focusing on running AI Agents 24/7 to support code reviews and system checks. The technical Q&A at the end was super engaging:

How Kiro Crew generates Artifacts: Automatically crawling real job market data and building visual statistical charts right inside the chat window.

Context Window management: The Auto Compact mechanism triggered when context reaches 70–90%, and the Break down context feature to inspect detailed token consumption for each component.

Memory & Guardrails management: Cleaning up old memories to prevent cost bloat, while setting up security guardrails to keep the AI from accidentally deleting infrastructure or exposing server secrets/credentials.

### Key Highlights

#### Voice-AI Contact Center on AWS (Hear, Think, Speak)

Building a Vietnamese-supporting AI contact center with low latency for natural, human-like interaction:

- Latency optimization: Reduced response time to ~1.8 seconds → ensuring smooth, uninterrupted conversations.
- Live demo: Demonstrated an AI placing a phone call to conduct a preliminary screening interview for a Cloud Engineer role entirely in Vietnamese. 

#### Secure Resource Management with AWS Resource Access Manager

A solution for sharing resources across multiple accounts within the same AWS Organization:

- Operational efficiency: Saves infrastructure costs and centralizes network administration.
- Access control: Strictly combines IAM policies and SCPs (Service Control Policies) → ensuring no account or user exceeds permitted privilege boundaries 

#### Proactive Infrastructure Security (AWS Continuum / Security Agent)

Applying an early infrastructure security assessment process before deploying systems to production:

- Automated code review: Reviews Terraform source code directly inside GitLab/GitHub Pull Requests to catch issues early.
- Automated pentesting: Uses Security Agents to act as real users and perform automated penetration testing on SIT/UAT environments prior to live deployment.

#### Deploying AI Agents to Production with Amazon Bedrock AgentCore

A comprehensive overview of the two core pillars for operating real-world AI Agents:

- Agent Runtime: Runs MicroVMs on EC2 Spot → optimizing operational costs.
- Memory System: Clearly separates Short-term (synchronous) and Long-term (asynchronous) memory → enabling Agents to deeply understand user context.

#### Operating 24/7 AI Agents with Kiro Crew

Applying continuously running AI Agents to support code reviews and system monitoring with practical optimization techniques:

- Automated Artifacts creation: Automatically crawls real job market data and renders visual statistical charts right inside the chat window.
- Context Window management: Triggers an Auto Compact mechanism when context reaches 70–90%, paired with Break down context to inspect token consumption per component in detail.
- Memory & Guardrails management: Cleans up outdated memories to prevent cost inflation, while enforcing strict security guardrails to prevent AI from deleting infrastructure or leaking server secrets/credentials.  

### Key Takeaways

#### Design Thinking & AI Operations

- Latency-first mindset: Recognized the importance of optimizing latency (down to ~1.8 seconds) to deliver a natural, human-like Voice AI experience.

- Production-ready AI Agents: Learned how to transition from prototypes to real systems by optimizing infrastructure costs (MicroVMs on EC2 Spot) and designing tiered memory (synchronous Short-term and asynchronous Long-term).

- Controlled 24/7 automation: Leveraging AI Agents for continuous tasks (code review, system monitoring, visual reporting) backed by clear resource controls.

#### Technical Architecture & Governance

- Multi-account resource sharing: Sharing resources securely and centralizing network management in AWS Organizations using AWS Resource Access Manager.

- Context Window management: Applying techniques like Auto Compact (at 70–90% capacity) and Break down context to closely track token usage and avoid runaway costs.

- Memory lifecycle: Cleaning up obsolete memories to keep AI systems lightweight and cost-effective over time.

#### Security & Proactive Testing 

- Defense-in-depth: Tightly pairing IAM policies with SCPs to establish permission boundaries so no account or service exceeds its authorized scope.

- Shift-left Security: Moving infrastructure security checks earlier by reviewing Terraform code directly in GitLab/GitHub Pull Requests and running automated Security Agent pentests on SIT/UAT before going live.

- AI Guardrails: Setting up mandatory security barriers to stop AI Agents from deleting infrastructure or exposing server secrets/credentials.

### Applying to Work

- AI Development & Optimization: Implement tiered memory (Short-term/Long-term), apply Auto Compact, and clean up old memories to control token costs; prioritize latency reduction for real-time interactive features.

- Workflow Automation (DevSecOps): Integrate automated security checks (code/Terraform reviews) directly into GitLab/GitHub Pull Requests and leverage AI Agents to assist with code reviews and system monitoring.

- Infrastructure Governance & Security: Combine IAM policies, SCPs, and Guardrails to prevent AI from deleting resources or leaking secrets; utilize centralized resource sharing (AWS RAM) and EC2 Spot for test environments to save costs.

### Event Experience

Attending the **“GenAI-powered App-DB Modernization”** workshop was extremely valuable, giving me a comprehensive view of modernizing applications and databases using advanced methods and tools. Key experiences included:

#### Learning from highly skilled speakers
Gained practical insights from Tech Leads, enterprise engineers (Revve AI, Styl Solution, ACB), and AWS community leaders (HCMUTE, AWS Community Builder) on real-world Cloud and AI challenges.  

#### Hands-on technical exposure
Witnessed an impressive live demo of a Vietnamese Voice AI conducting a Cloud Engineer screening interview smoothly at ~1.8s latency, alongside real-world cases for bringing AI Agents to production. 

#### Leveraging modern tools
Directly explored new tools and solutions including AWS Resource Access Manager, AWS Continuum / Security Agent (automated pentesting), Amazon Bedrock AgentCore, and Kiro Crew (Artifact generation, Context Window/Memory management).

#### Networking and discussions
Participated in an engaging technical Q&A on token optimization, memory cleanup, and security guardrails; had the opportunity to connect and expand my network within the tech community.

#### Lessons learned
Realized the importance of not only building strong technical skills, but also proactively networking, asking questions confidently, and continuously updating knowledge—especially around early cost optimization and security—to stay sharp on the cloud journey.

#### Some event photos
![Event Photo 1](/nguyenhuyhoang-fcj-workshop-template-main/images/24-10.jpg)

