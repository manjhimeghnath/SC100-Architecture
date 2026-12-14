# 🔐 Lab 39: Audit & Investigation Architecture
### Designing Enterprise Audit, Investigation, Compliance Monitoring, and AI-Aware Forensics Using Microsoft Purview, Audit Premium, DSPM, and Microsoft 365 Copilot

<p align="center">

![Microsoft-Purview](https://img.shields.io/badge/Microsoft-Purview%20Audit-0078D4?style=for-the-badge&logo=microsoft)
![SC--100-Security](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Architecture-Expert](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![Forensics-Audit](https://img.shields.io/badge/Digital%20Forensics-Audit%20%26%20Investigation-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Modern organizations generate billions of security, compliance, application, user, AI, and operational events every day. When security incidents, insider threats, regulatory inquiries, legal investigations, or compliance audits occur, organizations require accurate and searchable audit trails to reconstruct events and determine impact.

As enterprises adopt Microsoft 365, Microsoft Purview, Microsoft 365 Copilot, AI-powered applications, cloud-native architectures, and DevSecOps workflows, the need for centralized audit and investigation capabilities becomes increasingly critical.

Microsoft Purview Audit provides audit logging, forensic visibility, investigation support, and compliance tracking across Microsoft 365 services, cloud applications, user activities, AI interactions, and collaboration platforms.

This hands-on lab focuses on designing and implementing an enterprise-grade **Audit & Investigation Architecture** using:

- Microsoft Purview Audit Standard
- Microsoft Purview Audit Premium
- Investigation Workflows
- Microsoft 365 Activity Monitoring
- Microsoft 365 Copilot Audit Visibility
- DSPM for AI
- Insider Risk Investigations
- Security Operations Integration
- Compliance Auditing
- Digital Forensics Readiness

By completing this lab, you will gain practical experience implementing audit, monitoring, and forensic investigation architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), data governance programs, and AI security frameworks.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise Audit Architectures

✅ Configure Microsoft Purview Audit Standard

✅ Configure Microsoft Purview Audit Premium

✅ Build Investigation Workflows

✅ Investigate User Activities

✅ Investigate Insider Risk Events

✅ Monitor Microsoft 365 Copilot Activities

✅ Enable DSPM and DSPM for AI Visibility

✅ Support Compliance and Regulatory Audits

✅ Create Forensics-Ready Audit Architectures

✅ Align Audit Programs with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Audit Management | Audit Standard |
| Compliance Monitoring | Audit Premium |
| Investigation | Digital Forensics |
| Microsoft Purview | Audit Solutions |
| AI Security | Copilot Auditing |
| DSPM | Data Activity Monitoring |
| Insider Risk | Investigation Support |
| Security Architecture | Enterprise Audit Design |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview Audit Standard | Basic Audit Collection |
| Microsoft Purview Audit Premium | Advanced Audit & Forensics |
| Audit Search | Investigation Support |
| Activity Explorer | User Activity Investigations |
| Microsoft 365 Copilot Audit Logs | AI Activity Visibility |
| DSPM | Data Risk Visibility |
| DSPM for AI | AI Data Security Monitoring |
| Insider Risk Management | User Risk Investigation |
| Microsoft Sentinel | Security Operations |
| Microsoft Defender XDR | Security Event Correlation |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft Purview
- Compliance Administrator Role
- Audit Reader Role

## Required Services

- Microsoft Purview Audit
- Audit Premium
- Insider Risk Management
- DSPM
- DSPM for AI
- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft 365 Copilot

## Recommended Lab Environment

- Exchange Online
- SharePoint Online
- OneDrive for Business
- Microsoft Teams
- Microsoft 365 Copilot
- Microsoft Purview Portal

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Information Protection Concepts
- Compliance Concepts
- Security Operations Concepts
- AI Governance Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a highly regulated digital workplace containing:

### Business Applications

- Microsoft 365
- Internal Applications
- Customer Portals

### Collaboration Platforms

- Teams
- SharePoint
- OneDrive
- Exchange

### AI Services

- Microsoft 365 Copilot
- AI Assistants
- Knowledge Discovery Platforms

The organization requires:

- Centralized Audit Logging
- Investigation Readiness
- Compliance Visibility
- Insider Risk Investigations
- AI Activity Auditing
- Regulatory Audit Support
- Security Event Correlation

As a Microsoft Security Architect, your responsibility is to design and validate an enterprise-grade Audit & Investigation Architecture.

---

# 🏛️ Enterprise Audit & Investigation Architecture

```text
                     Enterprise Activities
                                │

      ┌───────────────┬───────────────┬───────────────┐

      ▼               ▼               ▼

  Exchange       SharePoint       Microsoft Teams

                                │

                                ▼

                    Microsoft 365 Copilot

                                │

                                ▼

                  Microsoft Purview Audit

                                │

        ┌──────────────┬──────────────┐

        ▼              ▼              ▼

 Audit Standard   Audit Premium   Activity Explorer

        │              │              │

        └──────────────┼──────────────┘

                       ▼

                Investigation Layer

                       ▼

                    DSPM for AI

                       ▼

                 Microsoft Sentinel

                       ▼

              Security Operations Center
```

---

# 🔬 Lab Exercise 1: Design Enterprise Audit Strategy

## Objective

Establish a centralized auditing and investigation framework.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Audit Requirements

Identify:

```text
Compliance Requirements

Investigation Requirements

AI Governance Requirements

Regulatory Obligations
```

---

## Step 3: Define Audit Scope

Include:

- Exchange Online
- Teams
- SharePoint
- OneDrive
- Copilot Activities

---

## Step 4: Define Retention Strategy

Document:

- Audit Retention
- Investigation Requirements
- Regulatory Needs

✅ Validation Check

Audit strategy established.

---

# 🔬 Lab Exercise 2: Configure Audit Standard

## Objective

Enable baseline audit visibility.

---

## Step 1: Open Audit Portal

Navigate:

```text
Microsoft Purview → Audit
```

---

## Step 2: Verify Audit Collection

Review:

- User Activities
- File Access
- Administrative Actions

---

## Step 3: Run Audit Search

Search:

```text
File Access Events
```

---

## Step 4: Validate Results

Review audit records.

✅ Validation Check

Audit Standard operational.

---

# 🔬 Lab Exercise 3: Configure Audit Premium

## Objective

Enable advanced audit and forensic capabilities.

---

## Step 1: Enable Audit Premium

Review licensing prerequisites.

---

## Step 2: Review Premium Events

Analyze:

```text
Advanced File Activities

Mail Organization Changes

Investigation Metadata
```

---

## Step 3: Review Long-Term Retention

Validate:

```text
Extended Audit Retention
```

---

## Step 4: Confirm Availability

Search Premium audit activities.

✅ Validation Check

Audit Premium functioning correctly.

---

# 🔬 Lab Exercise 4: Implement Investigation Workflows

## Objective

Create structured investigation processes.

---

## Step 1: Define Investigation Scenarios

Examples:

```text
Data Theft

Insider Threat

Unauthorized Access

AI Data Exposure
```

---

## Step 2: Build Investigation Playbooks

Document:

- Evidence Collection
- Timeline Analysis
- Impact Assessment

---

## Step 3: Establish Escalation Paths

Include:

- SOC Teams
- Legal Teams
- Executive Teams

---

## Step 4: Validate Workflow

Conduct tabletop exercise.

✅ Validation Check

Investigation workflow operational.

---

# 🔬 Lab Exercise 5: Investigate User Activities

## Objective

Analyze user activity across Microsoft 365 services.

---

## Step 1: Open Audit Search

Review:

```text
File Downloads

File Uploads

Sharing Activities

Authentication Events
```

---

## Step 2: Filter Activities

Investigate:

- High-Risk Users
- Sensitive Files
- Unusual Access Patterns

---

## Step 3: Review Activity Timeline

Construct activity chronology.

---

## Step 4: Validate Evidence

Confirm audit integrity.

✅ Validation Check

User investigation capabilities operational.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI Monitoring

## Objective

Improve visibility into data and AI-related access patterns.

---

## Step 1: Open DSPM Dashboard

Review:

- Sensitive Data Assets
- Data Exposure Risks

---

## Step 2: Enable DSPM for AI

Analyze:

```text
Microsoft 365 Copilot Access

Sensitive Content Exposure

AI Interaction Risks
```

---

## Step 3: Correlate Findings

Compare:

- Audit Logs
- AI Exposure Reports
- User Activities

---

## Step 4: Validate Monitoring

Review recommendations.

✅ Validation Check

DSPM monitoring operational.

---

# 🔬 Lab Exercise 7: Audit Microsoft 365 Copilot Activities

## Objective

Improve AI transparency and governance.

---

## Step 1: Review Copilot Usage

Analyze:

- User Interactions
- Content Retrieval
- AI-Assisted Activities

---

## Step 2: Investigate Access Events

Review:

```text
Sensitive Data Access

Information Retrieval Events
```

---

## Step 3: Correlate Audit Logs

Combine:

- Copilot Activities
- Data Access Events
- User Activities

---

## Step 4: Validate Governance

Review AI activity reports.

✅ Validation Check

Copilot auditing operational.

---

# 🔬 Lab Exercise 8: Design Enterprise Investigation Architecture

## Audit Layer

Implement:

- Audit Standard
- Audit Premium
- Extended Retention

---

## Investigation Layer

Implement:

- Activity Explorer
- Audit Searches
- Timeline Analysis

---

## Governance Layer

Implement:

- Compliance Monitoring
- Regulatory Controls
- Legal Hold Processes

---

## AI Governance Layer

Implement:

- DSPM
- DSPM for AI
- Copilot Monitoring

---

## Security Operations Layer

Implement:

- Sentinel
- Defender XDR
- Investigation Playbooks

✅ Validation Check

Enterprise audit architecture operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Compliance Center

```powershell
Connect-IPPSSession
```

---

## Search Audit Logs

```powershell
Search-UnifiedAuditLog
```

---

## Retrieve Audit Configuration

```powershell
Get-AdminAuditLogConfig
```

---

## View Compliance Search Cases

```powershell
Get-ComplianceCase
```

---

## Retrieve Data Classification Activities

```powershell
Get-Label
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## View Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn
```

---

## Export Investigation Data

```powershell
Search-UnifiedAuditLog `
-StartDate (Get-Date).AddDays(-30) `
-EndDate (Get-Date)
```

---

# 💰 Cost Optimization Best Practices

## Audit Management

✅ Enable Audit Premium for High-Risk Workloads

✅ Define Appropriate Retention Policies

✅ Prioritize Critical Audit Sources

✅ Regularly Review Storage Usage

---

## Investigation Efficiency

✅ Create Standardized Investigation Playbooks

✅ Automate Data Collection

✅ Reduce Manual Audit Searches

✅ Integrate Security Workflows

---

## AI Governance Optimization

✅ Prioritize High-Risk AI Data Sources

✅ Review DSPM Findings Regularly

✅ Track Copilot Usage Trends

✅ Focus on Sensitive Data Access Events

---

# 📸 Evidence Collection

## Screenshot 1

Microsoft Purview Audit Dashboard

```text
/docs/screenshots/lab39-audit-dashboard.png
```

---

## Screenshot 2

Audit Standard Search Results

```text
/docs/screenshots/lab39-audit-standard.png
```

---

## Screenshot 3

Audit Premium Activities

```text
/docs/screenshots/lab39-audit-premium.png
```

---

## Screenshot 4

Investigation Workflow Dashboard

```text
/docs/screenshots/lab39-investigation-workflow.png
```

---

## Screenshot 5

User Activity Investigation

```text
/docs/screenshots/lab39-user-investigation.png
```

---

## Screenshot 6

DSPM for AI Dashboard

```text
/docs/screenshots/lab39-dspm-ai.png
```

---

## Screenshot 7

Microsoft 365 Copilot Audit Reporting

```text
/docs/screenshots/lab39-copilot-audit.png
```

---

# 📊 Mermaid Diagram: Enterprise Audit & Investigation Architecture

```mermaid
flowchart TB

Users["Enterprise Users"]

M365["Microsoft 365 Services"]

Copilot["Microsoft 365 Copilot"]

Purview["Microsoft Purview Audit"]

AuditStandard["Audit Standard"]

AuditPremium["Audit Premium"]

Investigation["Investigation Workflows"]

DSPM["DSPM for AI"]

Sentinel["Microsoft Sentinel"]

SOC["Security Operations Center"]

Users --> M365

M365 --> Copilot

Copilot --> Purview

Purview --> AuditStandard
Purview --> AuditPremium

AuditStandard --> Investigation
AuditPremium --> Investigation

Investigation --> DSPM

DSPM --> Sentinel

Sentinel --> SOC
```

---

# 📊 Mermaid Diagram: Investigation Workflow Process

```mermaid
flowchart LR

Event["Security Event"]

Collection["Audit Collection"]

Correlation["Event Correlation"]

Investigation["Investigation"]

Evidence["Evidence Gathering"]

Decision["Remediation Decision"]

Closure["Case Closure"]

Event --> Collection

Collection --> Correlation

Correlation --> Investigation

Investigation --> Evidence

Evidence --> Decision

Decision --> Closure
```

---

# 📊 Mermaid Diagram: Audit Search & Forensic Analysis Workflow

```mermaid
sequenceDiagram

participant User
participant AuditLogs
participant Investigator
participant Purview
participant SecurityTeam

User->>AuditLogs: Activity Generated

AuditLogs->>Purview: Log Collection

Investigator->>Purview: Audit Search

Purview->>Investigator: Search Results

Investigator->>SecurityTeam: Investigation Findings

SecurityTeam->>Purview: Case Documentation
```

---

# 📊 Mermaid Diagram: DSPM for AI & Copilot Investigation Flow

```mermaid
flowchart TB

Data["Sensitive Data"]

Audit["Audit Logs"]

DSPM["DSPM"]

AI["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Risk["AI Risk Assessment"]

Investigation["Investigation Team"]

Data --> Audit

Audit --> DSPM

DSPM --> AI

AI --> Copilot

Copilot --> Risk

Risk --> Investigation
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview Audit

https://learn.microsoft.com/purview/audit-solutions-overview

## Audit Standard

https://learn.microsoft.com/purview/audit-standard

## Audit Premium

https://learn.microsoft.com/purview/audit-premium

## Investigation & Audit Search

https://learn.microsoft.com/purview/audit-search

## Microsoft Purview

https://learn.microsoft.com/purview/

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Audit Architecture Design

✅ Microsoft Purview Audit Standard

✅ Microsoft Purview Audit Premium

✅ Investigation Workflow Design

✅ User Activity Investigation

✅ Digital Forensics Readiness

✅ DSPM

✅ DSPM for AI

✅ Microsoft 365 Copilot Auditing

✅ Security Operations Integration

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise audit and investigation programs using Microsoft Purview Audit Standard, Audit Premium, investigation workflows, DSPM for AI, and Microsoft 365 Copilot governance capabilities. Effective audit architectures provide visibility, accountability, forensic readiness, and compliance support across cloud platforms, collaboration environments, AI systems, and business applications.

Key concepts reinforced include:

- Audit Architecture Design
- Audit Standard Implementation
- Audit Premium Configuration
- Investigation Workflow Development
- User Activity Monitoring
- Digital Forensics Readiness
- DSPM
- DSPM for AI
- Microsoft 365 Copilot Governance
- Security Operations Integration

Completing this lab provides practical experience with enterprise audit and investigation architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Data Security Architect, Compliance Architect, Security Operations Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Every security control eventually relies on one question: "What actually happened?" Audit systems provide the factual foundation for answering that question. In the AI era, Security Architects must extend auditing beyond traditional user activities to include AI interactions, Copilot-assisted access patterns, sensitive data retrieval events, and DSPM-driven exposure analysis. Modern audit architectures are not merely compliance tools; they are strategic forensic platforms that enable organizations to reconstruct events, investigate incidents, validate governance, support regulatory obligations, and strengthen cyber resilience. Successful Security Architects design audit systems that make every critical action discoverable, traceable, and defensible.
