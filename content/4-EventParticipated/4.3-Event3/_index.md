---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---


# FROM CODING AGENTS TOWARDS THE SOFTWARE FACTORY

### Event Purpose

- Explore the core question when AI writes almost all the code: *What is left for engineers to do?*
- Clarify the shift in software development from using Coding Agents to operating a **Software Factory**.
- Equip participants with systems thinking, engineering judgment, and the essential capabilities needed for the next generation of engineers in the AI era.

### Speakers

- Mr. Anurag (Anu) — CEO, DurrowJones
- Mr. Nguyễn Hoài Nhân — AI Engineering Lead

### Key Highlights

#### Part 1: Agents Write Code, Verification Is the Bottleneck

- The bottleneck has shifted from infrastructure (pre-2001) to humans (2001–2022), and now to **trust and governance**, as AI generates code faster than humans can review it.
- Engineers work on the *outer harness* around the agent: `CLAUDE.md`, Skills, MCP, Hooks, Governance (the two inner layers, the model and Claude Code, are built by Anthropic).
- Instead of writing individual prompts, design a loop (**Goal → Act → Observe → Adjust → Stop**) with clear objectives and deliver the right context at the right time; choose the right model accurately when using AI Agents.
- Key risks: *speed gap, security gap, compliance gap, cost gap, comprehension debt, intent debt*, and the biggest one—**"cognitive surrender"** (stopping critical thinking and trusting everything AI says).

#### Part 2: Five Trade-Offs

There is no universal answer; balance must be chosen based on project context:
- **Speed vs. Quality:** Fast code that is hard to maintain isn't truly fast.
- **Autonomy vs. Control:** The more autonomous AI becomes, the less humans see; who decides the boundary?
- **Generation vs. Verification:** Generating code is cheap, verifying it is expensive; the writer should not be the only reviewer.
- **Power vs. Safety:** PostHog once built 44 fixed tools, then shifted to letting the agent write its own code inside a sandbox.
- **Productivity vs. Learning:** If AI handles entry-level work, how do juniors build engineering judgment?

#### Part 3: The Software Factory

- A factory shifts most manual steps into safe infrastructure: work comes from a queue, each agent runs in an isolated environment, and verification runs before human review.
- Competitive advantage shifts from *the code already written* to *the factory that produces code* (an insight from Guillermo Rauch, Vercel).
- **StrongDM:** Humans write specs and scenarios, and agents iterate until it works under two laws: *"no human writes code, no human reviews code."* **DurrowJones** adds Law 3: *business must approve*.
- **DurrowJones's Factory** (rolled out to several European clients): interview → triage → plan → test-driven → build → review → UAT → release → production, with 5 human-approval gates (product owner, architect, developer, product owner, release manager).
- **Autonomy depends on the project:** Custom, rule-heavy, high-risk apps keep more gates; standard, low-risk apps allow more autonomy. Start with many gates, and only remove them once results are trusted.

#### Part 4: The Next Generation of Engineers

Three critical capabilities (illustrated by a single-item refund feature: $20 on a $60 order):
- **Systems Thinking:** See that a refund touches payments, inventory, ledger, and notifications; record decisions as an ADR (*"a refund is a new record, never mutate the old one"*).
- **Engineering Judgment:** 12 green tests don't mean it's done; validation revealed only 2 out of 4 ACs were proven (a 10% discounted order refunded $20 instead of $18). The verifier must not be the agent that wrote the code.
- **System Ownership:** Leave behind *as-built notes*, *decision logs*, and *runbooks* so a 2 AM incident doesn't require calling the original author.

### Key Takeaways

#### Systems Thinking & AI Governance
- Today's bottleneck is trust and governance; engineers must actively avoid *"cognitive surrender"* by questioning and verifying AI outputs.
- AI autonomy must align with project risk: start strict with multiple approval gates, and only loosen them once trust is earned.

#### Software Factory Architecture & Operations
- Focus on building the *outer harness* (`CLAUDE.md`, Skills, MCP, Hooks, Governance) and clear agent loops instead of just optimizing individual prompts.
- Understand the 5 core trade-offs to properly balance speed, quality, safety, learning, and verification cost.

#### Future Engineer Capabilities
- Shift focus from writing code directly to system design (ADR), independent technical judgment (validating against ACs), and operational ownership (runbooks, decision logs).

### Application to Work

- **Establish AI Agent workflows:** Standardize the *outer harness* (`CLAUDE.md`, Skills, Hooks, MCP) and apply goal-driven loops instead of ad-hoc prompting; pick the right model for each task.
- **Independent verification:** Never let the code-writing agent be the sole verifier; always cross-check tests against all Acceptance Criteria (ACs) and business rules.
- **Documentation & ownership:** Build the habit of maintaining ADRs, decision logs, as-built notes, and runbooks to keep systems maintainable and easy to troubleshoot.

### Event Experience

- **Learning from experienced speakers:** Gained practical insights from Mr. Anurag (CEO, DurrowJones) and Mr. Nguyễn Hoài Nhân (AI Engineering Lead) on Software Factories already deployed for real clients.
- **Hands-on thinking & real-world scenarios:** Debated two thought-provoking questions (*should humans stop writing code?* and *should humans stop reviewing code?*) alongside a concrete refund feature example.
- **Exposure to modern tools:** Learned how to combine modern components around Coding Agents such as `CLAUDE.md`, Skills, MCP, Hooks, Governance, and isolated sandboxes.
- **Networking and exchange:** Connected and discussed the evolving role of developers in the AI era with the engineering community.
- **Personal takeaway:** Tomorrow's engineers may write less code, but they must decide more about what to build, direct how it is built, and take full ownership of the delivered outcome.

#### Some event photos
![Event Photo 3](/nguyenhuyhoang-fcj-workshop-template-main/images/19-12.jpg)

