# 🔐 Lab 40: Microsoft 365 Copilot Security Architecture
### Designing Secure, Governed, and AI-Ready Microsoft 365 Copilot Environments with Permission Boundaries, Graph Security, Prompt Controls, and Data Exposure Protection

<p align="center">

![](https://img.shields.io/badge/Microsoft-365%20Copilot-0078D4?style=for-the-badge&logo=microsoft)
![](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![](https://img.shields.io/badge/AI%20Security-Copilot%20Governance-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Microsoft 365 Copilot is transforming workplace productivity by combining Large Language Models (LLMs), Microsoft Graph, organizational data, and AI-powered assistance. However, Copilot introduces new security, governance, compliance, and data protection considerations that must be addressed before enterprise-wide deployment.

Unlike traditional applications, Copilot dynamically accesses organizational information through existing user permissions. As a result, oversharing, excessive permissions, weak data governance, and poor information classification can become significant security risks.

As a Microsoft Security Architect and Evangelist, designing a secure Microsoft 365 Copilot architecture requires balancing:

- Productivity
- Security
- Compliance
- AI Governance
- User Experience
- Operational Controls

This hands-on lab focuses on designing and implementing an enterprise-grade **Microsoft 365 Copilot Security Architecture** using:

- Permission Boundaries
- Microsoft Graph Security
- Prompt Security
- Data Exposure Controls
- Microsoft Purview
- DSPM for AI
- Information Protection
- Insider Risk Protection
- Zero Trust AI Governance
- Secure Application Architecture Principles

By completing this lab, you will gain practical experience implementing enterprise AI governance and security controls aligned with Microsoft Cybersecurity Architect Expert (SC-100), Microsoft 365 Copilot Security, and AI security architecture best practices.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Microsoft 365 Copilot Security Architectures

✅ Understand Permission Boundary Models

✅ Secure Microsoft Graph Data Access

✅ Implement Prompt Security Controls

✅ Reduce Data Exposure Risks

✅ Deploy DSPM for AI

✅ Protect Sensitive Organizational Information

✅ Govern AI-Assisted User Experiences

✅ Implement Information Protection Controls

✅ Balance Productivity and Security Requirements

✅ Align AI Security Programs with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| AI Security | Microsoft 365 Copilot Governance |
| Identity Security | Permission Boundaries |
| Data Protection | Exposure Controls |
| Information Protection | Sensitivity Labels |
| Microsoft Graph Security | Access Governance |
| AI Governance | Prompt Security |
| DSPM | AI Data Risk Assessment |
| Security Architecture | Enterprise AI Protection |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft 365 Copilot | AI Productivity Platform |
| Microsoft Graph | Data Access Layer |
| Microsoft Entra ID | Identity and Access Management |
| Microsoft Purview | Data Security & Governance |
| DSPM for AI | AI Exposure Visibility |
| Sensitivity Labels | Data Classification |
| DLP Policies | Data Loss Prevention |
| Insider Risk Management | User Risk Monitoring |
| Microsoft Defender XDR | Threat Visibility |
| Microsoft Sentinel | Security Operations |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft 365 Copilot License
- Microsoft Purview
- Microsoft Entra ID P2
- Security Administrator Role

## Required Services

- Microsoft 365 Copilot
- Microsoft Purview
- DSPM for AI
- Microsoft Defender XDR
- Insider Risk Management
- Microsoft Sentinel
- DLP
- Sensitivity Labels

## Recommended Lab Environment

- Microsoft 365 Tenant
- SharePoint Online
- OneDrive for Business
- Microsoft Teams
- Exchange Online
- Microsoft 365 Copilot Enabled Users

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Microsoft Entra ID Fundamentals
- AI Security Fundamentals
- Data Governance Concepts
- Zero Trust Architecture Principles

---

# 🏢 Enterprise Scenario

Contoso Corporation is preparing for a global rollout of Microsoft 365 Copilot.

The organization uses:

### Collaboration Platforms

- Microsoft Teams
- SharePoint Online
- OneDrive
- Exchange Online

### Data Platforms

- Financial Data Repositories
- HR Systems
- Executive Documents
- Intellectual Property Stores

### AI Platforms

- Microsoft 365 Copilot
- Copilot Chat
- AI-Assisted Productivity Workflows

The organization requires:

- AI Governance Controls
- Permission Management
- Data Exposure Reduction
- Prompt Security
- Regulatory Compliance
- Zero Trust AI Security
- Enterprise Monitoring

As a Microsoft Security Architect, your responsibility is to design and validate a Copilot Security Architecture that maximizes productivity while minimizing governance and data exposure risks.

---

# 🏛️ Microsoft 365 Copilot Security Architecture

```text
                     Enterprise Users
                                │

                                ▼

                    Microsoft Entra ID

                                │

                                ▼

                  Identity & Access Controls

                                │

                                ▼

                    Microsoft 365 Copilot

                                │

                     Microsoft Graph

                                │

      ┌───────────────┬───────────────┬───────────────┐

      ▼               ▼               ▼

 SharePoint       OneDrive         Exchange

      │               │               │

      └───────────────┼───────────────┘

                      ▼

              Microsoft Purview

                      │

      ┌───────────────┼───────────────┐

      ▼               ▼               ▼

 Labels           DLP Policies     DSPM for AI

                      │

                      ▼

             Data Exposure Controls

                      ▼

              Security Operations
```

---

# 🔬 Lab Exercise 1: Assess Copilot Security Readiness

## Objective

Evaluate organizational readiness for Copilot deployment.

---

## Step 1: Open Microsoft 365 Admin Center

Navigate:

```text
Microsoft 365 Admin Center
```

---

## Step 2: Review Data Sources

Analyze:

- SharePoint
- Teams
- OneDrive
- Exchange

---

## Step 3: Identify Risks

Review:

```text
Oversharing

Open Permissions

Unclassified Data

Anonymous Links
```

---

## Step 4: Document Findings

Record:

- Security Risks
- Governance Gaps
- AI Readiness Status

✅ Validation Check

Copilot readiness assessment completed.

---

# 🔬 Lab Exercise 2: Design Permission Boundaries

## Objective

Implement least-privilege access principles.

---

## Step 1: Review Existing Permissions

Evaluate:

```text
SharePoint Permissions

Teams Permissions

OneDrive Sharing
```

---

## Step 2: Identify Overexposure

Locate:

- Excessive Access
- Legacy Access Rights
- Unused Permissions

---

## Step 3: Implement Access Governance

Apply:

- Least Privilege
- Access Reviews
- Entitlement Management

---

## Step 4: Validate Access Controls

Verify user visibility boundaries.

✅ Validation Check

Permission boundaries operational.

---

# 🔬 Lab Exercise 3: Secure Microsoft Graph Access

## Objective

Protect organizational data accessed through Graph.

---

## Step 1: Understand Graph Data Flow

Review:

```text
User Request

Copilot Query

Graph Retrieval

Response Generation
```

---

## Step 2: Evaluate Data Sources

Assess:

- SharePoint Sites
- OneDrive Content
- Teams Messages
- Exchange Data

---

## Step 3: Review Authorization Controls

Confirm:

```text
Copilot Uses Existing User Permissions
```

---

## Step 4: Validate Data Visibility

Conduct user-based testing.

✅ Validation Check

Graph security model validated.

---

# 🔬 Lab Exercise 4: Implement Prompt Security

## Objective

Reduce risks related to AI prompts and information disclosure.

---

## Step 1: Define Prompt Security Standards

Consider:

```text
Sensitive Data Requests

Executive Information

Confidential Data
```

---

## Step 2: Review User Education Controls

Provide awareness regarding:

- Responsible AI Usage
- Data Handling Standards
- Prompting Best Practices

---

## Step 3: Review AI Governance Processes

Establish:

- Prompt Review Processes
- AI Usage Guidelines

---

## Step 4: Validate Governance

Review AI governance controls.

✅ Validation Check

Prompt security framework established.

---

# 🔬 Lab Exercise 5: Implement Data Exposure Controls

## Objective

Reduce sensitive information exposure.

---

## Step 1: Deploy Sensitivity Labels

Apply labels:

```text
Confidential

Highly Confidential

Restricted
```

---

## Step 2: Deploy DLP Policies

Protect:

- Customer Data
- Financial Data
- Intellectual Property

---

## Step 3: Review Sharing Settings

Restrict:

```text
Anonymous Sharing

External Access

Public Links
```

---

## Step 4: Validate Protection

Review protected resources.

✅ Validation Check

Data exposure controls operational.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI

## Objective

Identify AI-related data exposure risks.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
DSPM Dashboard
```

---

## Step 2: Review AI Risk Findings

Analyze:

- Overshared Files
- Unprotected Content
- Sensitive Information

---

## Step 3: Review Copilot Exposure Reports

Identify:

```text
AI Accessible Sensitive Content
```

---

## Step 4: Validate Findings

Document remediation actions.

✅ Validation Check

DSPM for AI operational.

---

# 🔬 Lab Exercise 7: Enable Monitoring and Compliance

## Objective

Establish visibility and governance oversight.

---

## Step 1: Connect Microsoft Sentinel

Integrate:

- Microsoft Purview
- Microsoft Defender XDR
- Audit Logs

---

## Step 2: Review AI Activities

Monitor:

- Copilot Activities
- Data Access Patterns
- Risk Events

---

## Step 3: Review Compliance Posture

Analyze:

- Classification Coverage
- DLP Effectiveness
- Exposure Trends

---

## Step 4: Validate Visibility

Confirm monitoring coverage.

✅ Validation Check

Monitoring and compliance operational.

---

# 🔬 Lab Exercise 8: Design Enterprise Copilot Governance Framework

## Identity Layer

Implement:

- Entra ID
- Access Reviews
- Least Privilege

---

## Data Layer

Implement:

- Sensitivity Labels
- DLP Policies
- Data Classification

---

## AI Governance Layer

Implement:

- DSPM
- DSPM for AI
- Prompt Governance

---

## Security Operations Layer

Implement:

- Sentinel
- Defender XDR
- Insider Risk Management

---

## Compliance Layer

Implement:

- Regulatory Controls
- Audit Monitoring
- Data Protection Policies

✅ Validation Check

Enterprise Copilot Security Architecture operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## Retrieve Users

```powershell
Get-MgUser
```

---

## Review Groups

```powershell
Get-MgGroup
```

---

## View Risk Detections

```powershell
Get-MgRiskDetection
```

---

## List Sensitivity Labels

```powershell
Get-Label
```

---

## Review DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Connect to Compliance Center

```powershell
Connect-IPPSSession
```

---

## Review Audit Activities

```powershell
Search-UnifiedAuditLog
```

---

## Export Compliance Reports

```powershell
Get-ComplianceCase
```

---

# 💰 Cost Optimization Best Practices

## Governance Optimization

✅ Prioritize High-Risk Workloads

✅ Remediate Oversharing Before Rollout

✅ Standardize Labeling Frameworks

✅ Implement Phased Deployment

---

## AI Governance Optimization

✅ Review DSPM Findings Frequently

✅ Focus on Sensitive Data First

✅ Minimize Excessive Permissions

✅ Conduct Regular Access Reviews

---

## Security Operations Optimization

✅ Automate Monitoring

✅ Correlate AI Activities with Risk Signals

✅ Centralize Reporting

✅ Reduce Investigation Time

---

# 📸 Evidence Collection

## Screenshot 1

Copilot Readiness Dashboard

```text
/docs/screenshots/lab40-copilot-readiness.png
```

---

## Screenshot 2

Permission Review Report

```text
/docs/screenshots/lab40-permission-boundaries.png
```

---

## Screenshot 3

Microsoft Graph Security Review

```text
/docs/screenshots/lab40-graph-security.png
```

---

## Screenshot 4

Sensitivity Label Configuration

```text
/docs/screenshots/lab40-label-protection.png
```

---

## Screenshot 5

DSPM for AI Dashboard

```text
/docs/screenshots/lab40-dspm-ai.png
```

---

## Screenshot 6

Copilot Exposure Analysis

```text
/docs/screenshots/lab40-copilot-exposure.png
```

---

## Screenshot 7

Copilot Governance Monitoring

```text
/docs/screenshots/lab40-copilot-monitoring.png
```

---

# 📊 Mermaid Diagram: Microsoft 365 Copilot Security Architecture

```mermaid
flowchart TB

User["Enterprise User"]

Entra["Microsoft Entra ID"]

Copilot["Microsoft 365 Copilot"]

Graph["Microsoft Graph"]

SharePoint["SharePoint Online"]

OneDrive["OneDrive"]

Exchange["Exchange Online"]

Purview["Microsoft Purview"]

DSPM["DSPM for AI"]

DLP["DLP Policies"]

Sentinel["Microsoft Sentinel"]

User --> Entra

Entra --> Copilot

Copilot --> Graph

Graph --> SharePoint
Graph --> OneDrive
Graph --> Exchange

SharePoint --> Purview
OneDrive --> Purview
Exchange --> Purview

Purview --> DSPM

DSPM --> DLP

DLP --> Sentinel
```

---

# 📊 Mermaid Diagram: Copilot Request Processing Workflow

```mermaid
sequenceDiagram

participant User
participant Copilot
participant Graph
participant DataSource
participant Purview
participant SecurityControls

User->>Copilot: Submit Prompt

Copilot->>Graph: Query User Context

Graph->>DataSource: Retrieve Authorized Content

DataSource->>Purview: Classification Validation

Purview->>SecurityControls: Apply Governance Rules

SecurityControls-->>Copilot: Approved Content

Copilot-->>User: AI Generated Response
```

---

# 📊 Mermaid Diagram: DSPM for AI Exposure Analysis Flow

```mermaid
flowchart LR

Discover["Discover Data"]

Analyze["Analyze Permissions"]

Identify["Identify Exposure"]

Classify["Classify Risks"]

Protect["Apply Controls"]

Monitor["Continuous Monitoring"]

Discover --> Analyze

Analyze --> Identify

Identify --> Classify

Classify --> Protect

Protect --> Monitor
```

---

# 📊 Mermaid Diagram: Productivity vs Governance Decision Framework

```mermaid
flowchart TB

Copilot["Microsoft 365 Copilot"]

Productivity["Productivity Benefits"]

Governance["Governance Controls"]

Security["Security Requirements"]

Compliance["Compliance Requirements"]

Business["Business Outcomes"]

Copilot --> Productivity

Copilot --> Governance

Governance --> Security

Governance --> Compliance

Productivity --> Business

Security --> Business

Compliance --> Business
```

---

# 📚 Microsoft Learn Resources

## Microsoft 365 Copilot

https://learn.microsoft.com/microsoft-365-copilot/

## Microsoft 365 Copilot Security and Compliance

https://learn.microsoft.com/microsoft-365-copilot/microsoft-365-copilot-privacy

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft Purview

https://learn.microsoft.com/purview/

## Microsoft Graph Security

https://learn.microsoft.com/graph/

## Data Loss Prevention

https://learn.microsoft.com/purview/dlp-learn-about-dlp

## Insider Risk Management

https://learn.microsoft.com/purview/insider-risk-management

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Microsoft 365 Copilot Security Architecture

✅ Permission Boundary Design

✅ Microsoft Graph Security

✅ Prompt Security Governance

✅ Data Exposure Controls

✅ DSPM for AI

✅ Microsoft Purview Governance

✅ Information Protection

✅ AI Security Architecture

✅ Enterprise AI Governance

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design secure Microsoft 365 Copilot environments using permission boundaries, Microsoft Graph governance, prompt security, DSPM for AI, Microsoft Purview controls, and Zero Trust data protection principles. Successful Copilot deployments require balancing productivity gains with strong governance, compliance, and security controls.

Key concepts reinforced include:

- Microsoft 365 Copilot Security Architecture
- Permission Boundaries
- Microsoft Graph Security
- Prompt Security
- Data Exposure Controls
- DSPM for AI
- Microsoft Purview Governance
- Information Protection
- AI Security Strategy
- Enterprise AI Governance

Completing this lab provides practical experience with enterprise AI governance architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, AI Security Architect, Data Security Architect, Modern Workplace Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> The most important security principle for Microsoft 365 Copilot is simple: Copilot only knows what your users are already permitted to access. The greatest risk is rarely the AI model itself, but the underlying data exposure created by excessive permissions, overshared content, inconsistent classification, and weak governance. Successful Security Architects focus first on identity, permissions, information protection, and data governance before enabling AI at scale. The true architectural challenge is balancing productivity and governance. Organizations that treat Copilot deployment as a data security transformation initiative rather than an AI rollout project achieve significantly stronger security outcomes, regulatory compliance, and long-term business value.
