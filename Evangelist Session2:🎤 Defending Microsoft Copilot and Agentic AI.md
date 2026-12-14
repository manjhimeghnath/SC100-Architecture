# 🎤 Evangelist Session 2: Defending Microsoft Copilot and Agentic AI
### Securing AI Assistants, AI Agents, Enterprise Data, and Autonomous Workflows in the Modern AI-Driven Enterprise

<p align="center">

![](https://img.shields.io/badge/Microsoft-365%20Copilot-0078D4?style=for-the-badge&logo=microsoft)
![](https://img.shields.io/badge/AI-Security%20Architecture-green?style=for-the-badge)
![](https://img.shields.io/badge/Public%20Speaker-Microsoft%20Security%20Evangelist-red?style=for-the-badge)
![](https://img.shields.io/badge/Agentic%20AI-Zero%20Trust%20Governance-blue?style=for-the-badge)

</p>

---

# 📖 Session Overview

Artificial Intelligence has evolved far beyond chatbots.

Organizations are rapidly deploying:

- Microsoft 365 Copilot
- Microsoft Copilot Chat
- Copilot Studio
- AI Agents
- Agentic AI Platforms
- AI-Enhanced Enterprise Applications
- Autonomous Workflow Systems

These technologies are transforming business productivity, automation, decision-making, software development, customer engagement, and operational efficiency.

However, every powerful technology introduces corresponding risks.

The challenge is no longer:

```text
Should we deploy AI?
```

The challenge is:

```text
How do we deploy AI securely?
```

This session focuses on understanding:

- Microsoft Copilot Security
- Agentic AI Security
- AI Risks
- AI Governance
- Architect-Level Security Controls
- Executive Decision Frameworks
- Evangelist Strategies for AI Trust

---

# 🎯 Session Objectives

After attending this session, participants will be able to:

✅ Understand Microsoft Copilot Security Risks

✅ Understand Agentic AI Security Risks

✅ Identify AI Attack Surfaces

✅ Build AI Governance Models

✅ Implement AI Security Controls

✅ Apply Zero Trust to AI Systems

✅ Protect Enterprise Data

✅ Secure AI Agents

✅ Reduce AI Exposure Risks

✅ Communicate AI Risks to Business Leaders

---

# 🤖 What Is Agentic AI?

Traditional AI:

```text
Responds

Reacts

Answers Questions
```

Agentic AI:

```text
Plans

Reasons

Makes Decisions

Executes Actions

Triggers Workflows

Uses Tools

Calls APIs
```

Traditional AI assists people.

Agentic AI can act on behalf of people.

That is why security becomes exponentially more important.

---

# 🏛️ Why Defending AI Is Different

Traditional Applications:

```text
Static Behavior

Predictable Logic

Fixed Workflows
```

AI Systems:

```text
Dynamic Decisions

Adaptive Behavior

Data-Driven Reasoning

Autonomous Actions
```

The security model must evolve accordingly.

---

# 🚨 Critical Risk Category #1: Excessive Data Exposure

## Risk

Microsoft Copilot accesses information through Microsoft Graph using existing user permissions.

AI does not create new permissions.

AI amplifies existing permissions.

---

## Examples

- Overshared SharePoint Sites
- Excessive Teams Access
- Anonymous Links
- Open OneDrive Sharing

---

## Business Impact

```text
Sensitive Data Exposure

Financial Loss

Regulatory Violations

Data Leakage
```

---

## Security Remedy

Implement:

✅ Microsoft Purview

✅ DSPM for AI

✅ Sensitivity Labels

✅ DLP Policies

✅ Permission Reviews

✅ Access Reviews

---

# 🚨 Critical Risk Category #2: Identity Compromise

## Risk

AI systems inherit user identity privileges.

Compromised identities can become significantly more powerful when combined with AI.

---

## Examples

```text
Compromised Executive Account

Privileged Administrator Account

Service Account Abuse
```

---

## Business Impact

- Unauthorized AI Access
- Large-scale Information Theft
- Insider Threat Amplification

---

## Security Remedy

Implement:

✅ Microsoft Entra ID

✅ Conditional Access

✅ MFA

✅ Identity Protection

✅ Privileged Identity Management (PIM)

✅ Risk-Based Authentication

---

# 🚨 Critical Risk Category #3: Agentic AI Autonomy

## Risk

AI agents can:

- Read Data
- Modify Content
- Execute Workflows
- Call APIs
- Trigger Actions

---

## Examples

```text
Unauthorized Approvals

Sensitive Data Movement

Excessive Workflow Execution

Privilege Escalation
```

---

## Business Impact

- Financial Risk
- Operational Disruption
- Regulatory Exposure

---

## Security Remedy

Implement:

✅ Agent Identity Controls

✅ Human-In-The-Loop Reviews

✅ Agent Approval Workflows

✅ Least Privilege Access

✅ Action Logging

✅ Monitoring Controls

---

# 🚨 Critical Risk Category #4: Prompt Injection Attacks

## Risk

Attackers attempt to manipulate AI behavior through crafted prompts.

---

## Examples

```text
Override Security Rules

Reveal Sensitive Information

Manipulate AI Decisions
```

---

## Business Impact

- Data Disclosure
- Manipulated Responses
- Trust Erosion

---

## Security Remedy

Implement:

✅ Prompt Governance

✅ Data Classification

✅ AI Risk Reviews

✅ Prompt Security Standards

✅ User Awareness Programs

---

# 🚨 Critical Risk Category #5: Data Poisoning

## Risk

AI models consume corrupted or manipulated information.

---

## Examples

- False Documents
- Tampered Records
- Malicious Knowledge Articles

---

## Business Impact

```text
Incorrect Decisions

Business Disruption

Fraud Risks
```

---

## Security Remedy

Implement:

✅ Data Governance

✅ Data Ownership

✅ Quality Assurance

✅ Content Validation

✅ Information Lifecycle Management

---

# 🚨 Critical Risk Category #6: AI Oversharing

## Risk

Copilot surfaces information users technically have access to but rarely use.

---

## Examples

- Legacy Permissions
- Forgotten Content
- Excessive Group Membership

---

## Business Impact

```text
Unexpected Exposure

Compliance Issues

Intellectual Property Leakage
```

---

## Security Remedy

Implement:

✅ DSPM for AI

✅ Copilot Readiness Assessments

✅ Permission Cleanup

✅ SharePoint Governance

✅ OneDrive Governance

---

# 🚨 Critical Risk Category #7: Agent Identity Risks

## Risk

AI Agents become digital employees.

Many organizations fail to govern them properly.

---

## Business Impact

- Unknown Permissions
- Excessive Privileges
- Invisible Access Paths

---

## Security Remedy

Implement:

✅ Agent Lifecycle Management

✅ Agent Authentication

✅ Agent Authorization

✅ Agent Access Reviews

✅ Agent Governance Policies

---

# 🚨 Critical Risk Category #8: Compliance Violations

## Regulatory Risks

- GDPR
- PCI-DSS
- HIPAA
- ISO 27001
- DORA
- MAS TRM
- SOC 2

---

## Problem

AI may expose regulated information.

---

## Security Remedy

Implement:

✅ Purview DLP

✅ Sensitivity Labels

✅ Retention Policies

✅ Compliance Monitoring

✅ Audit Logging

---

# 🏗️ Secure Copilot & Agentic AI Reference Architecture

```mermaid
flowchart TB

User["Enterprise User"]

Entra["Microsoft Entra ID"]

Copilot["Microsoft 365 Copilot"]

Agent["AI Agent"]

Graph["Microsoft Graph"]

Purview["Microsoft Purview"]

DSPM["DSPM for AI"]

Labels["Sensitivity Labels"]

DLP["DLP Policies"]

Sentinel["Microsoft Sentinel"]

SOAR["SOAR Response"]

User --> Entra

Entra --> Copilot

Entra --> Agent

Copilot --> Graph

Agent --> Graph

Graph --> Purview

Purview --> DSPM

DSPM --> Labels

Labels --> DLP

DLP --> Sentinel

Sentinel --> SOAR
```

---

# 🔍 AI Attack Surface Model

```mermaid
flowchart LR

Identity["Identity"]

Permissions["Permissions"]

Data["Data"]

Prompts["Prompts"]

Agents["AI Agents"]

Applications["Applications"]

APIs["APIs"]

Identity --> Permissions

Permissions --> Data

Data --> Prompts

Prompts --> Agents

Agents --> Applications

Applications --> APIs
```

---

# 📊 Secure Agent Lifecycle

```mermaid
flowchart TB

Create["Create Agent"]

Approve["Risk Review"]

Authorize["Assign Permissions"]

Deploy["Deploy"]

Monitor["Monitor Activities"]

Audit["Audit Actions"]

Review["Access Review"]

Retire["Retire Agent"]

Create --> Approve

Approve --> Authorize

Authorize --> Deploy

Deploy --> Monitor

Monitor --> Audit

Audit --> Review

Review --> Retire
```

---

# 🧠 Security Architect Point of View

A Security Architect sees Copilot differently from end users.

End users see:

```text
Productivity

Automation

Speed

Efficiency
```

The Security Architect sees:

```text
Data Paths

Exposure Risks

Permission Boundaries

Identity Flows

Trust Boundaries

Regulatory Risks

Business Impact
```

---

# 🔍 Questions Every Architect Must Ask

Before AI deployment:

### Identity

- Who is accessing AI?
- Is identity verified?
- Is MFA enforced?

---

### Data

- What data can AI access?
- Is data classified?
- Is data protected?

---

### Governance

- Is DSPM enabled?
- Is AI governed?
- Are Agents reviewed?

---

### Monitoring

- Are AI activities logged?
- Can incidents be investigated?
- Can risks be measured?

---

# 🎯 Architect Decision Framework

```mermaid
flowchart TB

BusinessValue["Business Value"]

Risk["AI Risk"]

Governance["Governance"]

Security["Security Controls"]

Compliance["Compliance"]

Deployment["AI Deployment"]

BusinessValue --> Governance

Risk --> Governance

Governance --> Security

Security --> Compliance

Compliance --> Deployment
```

---

# 🎤 Evangelist Interpretation of the Issue

As a Security Evangelist, I believe the industry's biggest mistake is focusing only on AI capabilities.

Most conversations are about:

- Better models
- Faster responses
- More automation
- Smarter agents

Very few conversations are about:

- Data security
- Identity governance
- Permission boundaries
- Regulatory accountability

The real challenge is not:

```text
Can AI do this?
```

The real question is:

```text
Should AI be allowed to do this?
```

---

# 💡 The Evangelist Story

Imagine hiring 10,000 incredibly intelligent digital employees tomorrow.

These employees:

- Never sleep
- Read instantly
- Search everything
- Learn continuously
- Execute tasks automatically

Would you:

```text
Give them unrestricted access?
```

Of course not.

Yet many organizations effectively do this when deploying AI without governance.

AI agents must be treated exactly like powerful employees:

✅ Identified

✅ Authenticated

✅ Authorized

✅ Governed

✅ Audited

✅ Monitored

---

# 🏦 Executive Business Message

Successful AI programs focus on:

```text
Trust Before Automation

Governance Before Scale

Security Before Autonomy

Visibility Before Adoption
```

Organizations that skip governance often discover risk later.

Organizations that establish governance first accelerate AI adoption safely.

---

# 📊 AI Security Operating Model

```mermaid
flowchart TB

Identity["Identity Security"]

Data["Data Security"]

Governance["AI Governance"]

Monitoring["Security Operations"]

Compliance["Compliance"]

Business["Business Outcomes"]

Identity --> Data

Data --> Governance

Governance --> Monitoring

Monitoring --> Compliance

Compliance --> Business
```

---

# 🗣️ Executive Talking Points

### For CIOs

AI depends on trustworthy data.

---

### For CISOs

Identity and data controls remain the most important AI security controls.

---

### For Security Leaders

DSPM for AI is becoming a foundational security capability.

---

### For Executives

AI without governance creates business risk faster than any previous technology shift.

---

### For Architects

Secure AI is not built with one tool.

It is built with:

- Entra
- Defender
- Purview
- Sentinel
- DSPM for AI
- Zero Trust

working together.

---

# 🎓 Lessons Learned From Labs 1–45 and Capstones

✅ AI magnifies existing governance weaknesses.

✅ Identity remains the primary trust anchor.

✅ Data classification becomes mission-critical.

✅ Agentic AI introduces a new security boundary.

✅ DSPM for AI is essential for visibility.

✅ Copilot security starts with permissions.

✅ Oversharing is the most common AI risk.

✅ Governance must evolve faster than AI.

✅ Security Architects become AI risk leaders.

✅ Security Evangelists help organizations adopt AI responsibly.

---

# 🏁 Key Takeaways

This evangelist session demonstrates how organizations can defend Microsoft 365 Copilot, Copilot Studio, and Agentic AI systems using Zero Trust principles, Microsoft Security technologies, AI governance frameworks, and data protection controls.

Key concepts reinforced include:

- Microsoft 365 Copilot Security
- Agentic AI Security
- AI Risk Management
- DSPM for AI
- Identity Governance
- Data Protection
- Prompt Security
- Agent Governance
- Zero Trust AI
- Executive AI Governance

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> The future of cybersecurity will not be defined by how well organizations defend against AI. It will be defined by how securely organizations use AI. Microsoft Copilot and Agentic AI do not replace Zero Trust; they make Zero Trust more important than ever. Every AI interaction depends on identity, data, permissions, governance, and monitoring. The organizations that succeed will treat AI agents as privileged digital workers, secure data as their most valuable asset, and embed governance into every stage of AI adoption. Security is no longer an obstacle to AI innovation. Security is what makes trusted AI possible.
