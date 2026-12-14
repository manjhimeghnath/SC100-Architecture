# 🎤 Evangelist Session 1: Zero Trust in the Age of AI
### Why Zero Trust Has Become the Foundation of AI Security, Business Resilience, and Responsible Innovation

<p align="center">

![](https://img.shields.io/badge/Microsoft-Security%20Evangelist-0078D4?style=for-the-badge&logo=microsoft)
![](https://img.shields.io/badge/SC--100-Cybersecurity%20Architect%20Expert-green?style=for-the-badge)
![](https://img.shields.io/badge/Public%20Speaker-Zero%20Trust%20%26%20AI-red?style=for-the-badge)
![](https://img.shields.io/badge/AI%20Security-Enterprise%20Governance-blue?style=for-the-badge)

</p>

---

# 📖 Session Overview

Artificial Intelligence is changing the way organizations work, collaborate, develop software, analyze data, and make business decisions.

Technologies such as:

- Microsoft 365 Copilot
- Copilot Studio
- Agentic AI
- Large Language Models (LLMs)
- Generative AI
- AI Assistants
- AI Agents

are transforming the modern workplace.

However, many organizations mistakenly view AI as a technology project.

In reality:

> AI is a security, governance, identity, data protection, compliance, and business risk transformation initiative.

The same AI systems that increase productivity can also amplify existing security weaknesses if organizations fail to implement Zero Trust.

This session focuses on understanding:

- Why Zero Trust matters in the AI era
- Risks introduced by AI
- Security Architect perspectives
- Leadership strategies
- Governance approaches
- Practical recommendations for organizations

---

# 🎯 Session Objectives

After attending this session, participants will be able to:

✅ Understand the relationship between AI and Zero Trust

✅ Identify AI-related security risks

✅ Understand AI governance requirements

✅ Evaluate Copilot readiness

✅ Understand Agentic AI risks

✅ Build AI-aware security architectures

✅ Apply Zero Trust principles to AI systems

✅ Communicate AI security risks to leadership

✅ Design governance programs for AI adoption

---

# 🌍 Why Zero Trust Matters More Than Ever

Traditional security assumed:

```text
Trust Internal Users

Trust Corporate Networks

Trust Approved Devices

Trust Business Applications
```

The AI era breaks all these assumptions.

Because AI can access:

- Emails
- Documents
- Teams Conversations
- SharePoint Sites
- OneDrive Files
- Business Applications
- APIs
- Knowledge Bases

The new reality becomes:

```text
Never Trust

Always Verify

Assume Breach

Protect Data Everywhere
```

Which is exactly the Zero Trust mindset.

---

# 🏛️ Evolution of Security

```text
Perimeter Security Era
        │
        ▼
Identity Security Era
        │
        ▼
Cloud Security Era
        │
        ▼
Data Security Era
        │
        ▼
AI Security Era
```

The new security perimeter is no longer the network.

✅ The Identity

✅ The Data

✅ The AI Agent

---

# 🚨 AI Risk Landscape

## Category 1: Data Exposure Risks

### Problem

AI only knows what your users can access.

If users have excessive permissions:

AI inherits those permissions.

### Examples

- Overshared SharePoint Sites
- Open Teams Channels
- Anonymous Links
- Unrestricted OneDrive Content

### Impact

- Data Leakage
- Compliance Violations
- Intellectual Property Exposure

---

## Category 2: Identity Risks

### Problem

AI systems rely entirely on identities.

Compromised identities become amplified through AI.

### Examples

- Compromised User Accounts
- Privileged Access Abuse
- Weak Conditional Access Policies

### Impact

- Large-Scale Data Exposure
- Unauthorized Access
- AI Abuse

---

## Category 3: Agentic AI Risks

### Problem

Modern AI systems are becoming autonomous.

AI agents can:

- Read data
- Write data
- Trigger workflows
- Execute actions
- Call APIs

### Examples

- Unauthorized Actions
- Workflow Abuse
- Privilege Escalation

### Impact

- Business Disruption
- Financial Loss
- Compliance Failures

---

## Category 4: Prompt Risks

### Problem

Prompts create a new attack surface.

### Examples

- Prompt Injection
- Sensitive Information Requests
- Malicious Instructions

### Impact

- Information Disclosure
- Manipulated AI Outcomes
- Governance Violations

---

## Category 5: Data Governance Risks

### Problem

Many organizations do not understand:

- What data exists
- Who owns it
- Who can access it
- What AI can see

### Impact

- Uncontrolled AI Exposure
- Audit Failures
- Regulatory Violations

---

## Category 6: Regulatory Risks

### Regulations Impacted

- GDPR
- PCI-DSS
- HIPAA
- ISO 27001
- MAS TRM
- DORA
- NIST AI RMF

### Impact

- Fines
- Legal Liability
- Reputational Damage

---

# 🏗️ Security Architect Point of View

A Security Architect sees AI differently from most business users.

Most users see:

```text
Productivity
Automation
Efficiency
Innovation
```

The Security Architect sees:

```text
Trust Boundaries
Identity Flows
Permission Models
Data Exposure
Attack Paths
Risk Scenarios
Governance Requirements
```

---

# 🔎 Architect Perspective: Key Questions

Before enabling AI:

### Identity Questions

- Who is requesting information?
- How is identity verified?
- Is MFA enabled?
- Is Conditional Access enforced?

---

### Data Questions

- What data can AI access?
- Is content classified?
- Is DLP configured?
- Are labels applied?

---

### Governance Questions

- What policies exist?
- Is DSPM enabled?
- Who owns the data?
- Who approves AI usage?

---

### Monitoring Questions

- Are AI activities logged?
- Can incidents be investigated?
- Can exposure be detected?
- Is Copilot monitored?

---

# 📊 Zero Trust + AI Architecture

```mermaid
flowchart TB

User["User Identity"]

Entra["Microsoft Entra"]

Copilot["Microsoft 365 Copilot"]

Graph["Microsoft Graph"]

Purview["Microsoft Purview"]

DSPM["DSPM for AI"]

DLP["DLP & Labels"]

Sentinel["Microsoft Sentinel"]

SOAR["Automated Response"]

User --> Entra

Entra --> Copilot

Copilot --> Graph

Graph --> Purview

Purview --> DSPM

DSPM --> DLP

DLP --> Sentinel

Sentinel --> SOAR
```

---

# 🤖 AI Security Governance Model

```mermaid
flowchart LR

Identity["Identity"]

Access["Access"]

Data["Data"]

AI["AI Systems"]

Monitoring["Monitoring"]

Governance["Governance"]

Identity --> Access

Access --> Data

Data --> AI

AI --> Monitoring

Monitoring --> Governance
```

---

# 🔍 Copilot Readiness Assessment Process

```mermaid
flowchart TB

Discover["Discover Data"]

Classify["Classify Data"]

Analyze["Analyze Exposure"]

Review["Review Permissions"]

Protect["Apply Controls"]

Validate["Validate Readiness"]

Deploy["Deploy Copilot"]

Discover --> Classify

Classify --> Analyze

Analyze --> Review

Review --> Protect

Protect --> Validate

Validate --> Deploy
```

---

# ⚖️ Architect Trade-Offs

A Security Architect constantly balances:

| Business Goal | Security Concern |
|--------------|------------------|
| More Productivity | More Exposure |
| Faster Collaboration | Data Leakage |
| Open Information Sharing | Unauthorized Access |
| AI Innovation | Compliance Risk |
| Autonomous Agents | Governance Complexity |
| Rapid Deployment | Control Gaps |

Architects do not block innovation.

Architects enable innovation safely.

---

# 🎤 Evangelist Interpretation of the Issue

As a Security Evangelist, my message to organizations is simple:

### AI does not create security problems.

AI exposes the security problems that already exist.

Organizations often discover:

- Oversharing
- Weak permissions
- Poor governance
- Inconsistent classification
- Missing ownership

only when Copilot is introduced.

Copilot is not the cause.

Copilot is the flashlight.

---

# 💡 The Evangelist Story

Imagine giving every employee an incredibly intelligent assistant capable of reading:

- Emails
- Documents
- Teams Messages
- SharePoint Content
- Knowledge Bases

Would you first ask:

> "How productive can this assistant make us?"

Or would you first ask:

> "Are we comfortable with everything this assistant can already see?"

That is the real Zero Trust question.

---

# 🏦 Executive Business Message

Zero Trust is not about reducing productivity.

Zero Trust is about increasing trust.

The goal is:

```text
Enable AI Safely

Enable Innovation Responsibly

Protect Data Automatically

Verify Continuously

Monitor Transparently

Respond Rapidly
```

---

# 📊 AI Security Operating Model

```mermaid
flowchart TB

Business["Business Innovation"]

Identity["Identity Security"]

Data["Data Security"]

AI["AI Governance"]

Operations["Security Operations"]

Compliance["Compliance"]

Resilience["Cyber Resilience"]

Business --> Identity

Identity --> Data

Data --> AI

AI --> Operations

Operations --> Compliance

Compliance --> Resilience
```

---

# 🗣️ Executive Talking Points

### For CIOs

AI success depends on data quality and governance.

---

### For CISOs

AI adoption requires Zero Trust by design.

---

### For Security Leaders

The future perimeter is identity, data, and AI.

---

### For Executives

Organizations that govern AI effectively will innovate faster with less risk.

---

# 🎓 Lessons Learned from Labs 1–45 and Capstones A1–A3

✅ Identity is the new perimeter.

✅ Data is the new crown jewel.

✅ AI is the new workforce.

✅ Agentic AI is the next governance challenge.

✅ Zero Trust remains the foundation.

✅ DSPM for AI is becoming essential.

✅ Copilot security starts with data security.

✅ Governance must precede AI adoption.

✅ Security Operations must evolve into DSecOps.

✅ Security Architects become business transformation leaders.

---

# 📚 Recommended Learning Path for Evangelists

### Security Architecture

- Microsoft Entra
- Microsoft Defender XDR
- Microsoft Sentinel
- Microsoft Purview

### AI Governance

- DSPM for AI
- Copilot Security
- Agentic AI Governance

### Leadership

- Executive Communication
- Board-Level Reporting
- Security Strategy

### Public Speaking

- Storytelling
- Security Awareness
- Risk Communication

---

# 🏁 Key Takeaways

This evangelist session demonstrates how Zero Trust evolves in the age of AI. Modern Security Architects must extend Zero Trust principles beyond identities, devices, applications, and networks to include AI assistants, AI agents, AI-generated content, AI-driven workflows, and AI-accessible data.

Key concepts reinforced include:

- Zero Trust Architecture
- AI Security Risks
- Microsoft 365 Copilot Security
- DSPM for AI
- Agentic AI Governance
- Data Protection
- Identity Governance
- Risk-Based Security
- Executive Security Leadership
- Security Evangelism

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> The biggest misconception in the AI era is believing that AI introduces entirely new security problems. In reality, AI magnifies existing governance weaknesses at machine speed and enterprise scale. Every overshared file, excessive permission, unclassified document, unmanaged application, and weak identity control becomes more visible when AI enters the environment. The organizations that succeed will not be the ones with the most advanced AI. They will be the ones that combine AI innovation with Zero Trust discipline, strong governance, data protection, and continuous risk management. As Security Architects and Evangelists, our mission is not to slow AI adoption, but to ensure it is trusted, secure, compliant, and sustainable.
