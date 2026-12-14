# 🔐 Lab 36: Enterprise DLP Architecture
### Designing Enterprise-Wide Data Loss Prevention Across Exchange, OneDrive, Teams, SharePoint, Microsoft 365 Copilot, and AI-Powered Collaboration Platforms

<p align="center">

![Azure](https://img.shields.io/badge/Microsoft-Purview%20DLP-0078D4?style=for-the-badge&logo=microsoft)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Data%20Loss%20Prevention-Enterprise%20Protection-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Data has become the primary target of modern cyberattacks. Organizations must protect sensitive information from accidental exposure, insider threats, unauthorized sharing, AI-related data leakage, and regulatory compliance violations.

As enterprises adopt Microsoft 365, Microsoft Teams, SharePoint Online, OneDrive, Exchange Online, and Microsoft 365 Copilot, traditional perimeter security is no longer sufficient. Data protection must travel with the information itself regardless of where it is stored, shared, or consumed.

Microsoft Purview Data Loss Prevention (DLP) enables organizations to identify, monitor, and protect sensitive information across cloud services, collaboration platforms, AI workloads, applications, and business processes through centralized policy enforcement.

This hands-on lab focuses on designing and implementing an enterprise-grade **Data Loss Prevention (DLP) Architecture** using:

- Microsoft Purview DLP
- Exchange Online Protection
- SharePoint Online Protection
- OneDrive Protection
- Microsoft Teams Protection
- DSPM for AI
- Microsoft 365 Copilot Governance
- Sensitive Information Types (SITs)
- Regulatory Compliance Controls
- Insider Risk Mitigation

By completing this lab, you will gain practical experience implementing enterprise DLP architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), data governance strategies, and AI-ready security frameworks.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise DLP Architectures

✅ Protect Data in Exchange Online

✅ Protect Data in OneDrive for Business

✅ Protect Data in Microsoft Teams

✅ Protect Data in SharePoint Online

✅ Create DLP Policies Using SITs

✅ Implement Regulatory-Based DLP Controls

✅ Enable DSPM and DSPM for AI

✅ Protect Microsoft 365 Copilot Interactions

✅ Reduce Data Exfiltration Risks

✅ Align Enterprise DLP Programs with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Data Protection | Microsoft Purview DLP |
| Messaging Security | Exchange Online Protection |
| Collaboration Security | Teams Protection |
| Cloud Storage Security | OneDrive Security |
| Content Security | SharePoint Protection |
| AI Security | DSPM for AI |
| Compliance | Regulatory Controls |
| Security Architecture | Enterprise Data Protection |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview DLP | Centralized DLP Policy Engine |
| Exchange Online | Email Protection |
| OneDrive for Business | File Protection |
| SharePoint Online | Content Protection |
| Microsoft Teams | Collaboration Security |
| Sensitive Information Types | Data Identification |
| DSPM | Data Exposure Visibility |
| DSPM for AI | AI Data Security |
| Microsoft 365 Copilot | AI Productivity Governance |
| Microsoft Sentinel | Security Monitoring |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft Purview
- Compliance Administrator Role
- Security Administrator Role

## Required Services

- Microsoft Purview DLP
- Microsoft Purview Information Protection
- DSPM
- DSPM for AI
- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft 365 Copilot

## Recommended Lab Environment

- Exchange Online
- SharePoint Online
- Microsoft Teams
- OneDrive for Business
- Microsoft 365 Copilot
- Test Users

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Information Protection Concepts
- Compliance Concepts
- Microsoft 365 Administration
- AI Governance Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation manages sensitive information across:

### Exchange Online

- Executive Communications
- Customer Information

### OneDrive

- Employee Documents
- Project Files

### SharePoint

- Corporate Repositories
- Department Portals

### Microsoft Teams

- Internal Collaboration
- External Communications

### Microsoft 365 Copilot

- AI-Assisted Content Generation
- Enterprise Knowledge Retrieval

The organization requires:

- Data Exfiltration Prevention
- Regulatory Compliance
- AI Data Governance
- Real-Time Policy Enforcement
- Centralized Visibility
- Automated Protection

As a Microsoft Security Architect, your responsibility is to design and validate a scalable Enterprise DLP Architecture.

---

# 🏛️ Enterprise DLP Architecture

```text
                    Enterprise Data Sources
                                  │

      ┌───────────────────────────┼───────────────────────────┐

      ▼                           ▼                           ▼

 Exchange Online           OneDrive            SharePoint Online

                                  │

                                  ▼

                         Microsoft Teams

                                  ▼

                       Microsoft Purview DLP

                                  │

          ┌───────────────┬───────────────┬───────────────┐

          ▼               ▼               ▼

        SITs        DLP Policies      Auto Actions

          │               │               │

          └───────────────┼───────────────┘

                          ▼

                    Protection Controls

                          ▼

                      DSPM for AI

                          ▼

                 Microsoft 365 Copilot

                          ▼

                Security Operations Center
```

---

# 🔬 Lab Exercise 1: Design Enterprise DLP Strategy

## Objective

Create a centralized DLP architecture for Microsoft 365 workloads.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Data Landscape

Analyze:

- Exchange Data
- SharePoint Data
- Teams Conversations
- OneDrive Files

---

## Step 3: Identify Protection Requirements

Examples:

```text
PCI Data

PII Data

Financial Records

Healthcare Information
```

---

## Step 4: Define Security Objectives

Document:

- Data Protection Goals
- Business Requirements
- Regulatory Obligations

✅ Validation Check

Enterprise DLP strategy established.

---

# 🔬 Lab Exercise 2: Protect Exchange Online

## Objective

Prevent sensitive data leakage through email.

---

## Step 1: Create Exchange DLP Policy

Create:

```text
Email Protection Policy
```

---

## Step 2: Configure Detection Rules

Identify:

```text
Credit Card Numbers

Bank Account Information

Personal Identifiers
```

---

## Step 3: Configure Actions

Apply:

- User Notifications
- Message Blocking
- Encryption

---

## Step 4: Validate Email Protection

Send test email.

✅ Validation Check

Exchange DLP enforcement operational.

---

# 🔬 Lab Exercise 3: Protect OneDrive for Business

## Objective

Secure sensitive files stored in OneDrive.

---

## Step 1: Configure OneDrive DLP Policies

Enable:

```text
Sensitive Data Detection
```

---

## Step 2: Restrict External Sharing

Implement:

```text
Block Sharing for Sensitive Files
```

---

## Step 3: Configure User Alerts

Notify users during policy violations.

---

## Step 4: Validate Controls

Upload sample sensitive document.

✅ Validation Check

OneDrive DLP protections operational.

---

# 🔬 Lab Exercise 4: Protect SharePoint Online

## Objective

Secure collaborative content repositories.

---

## Step 1: Create SharePoint DLP Policy

Protect:

```text
Internal Portals

Department Sites

Knowledge Repositories
```

---

## Step 2: Configure Sensitive Content Rules

Detect:

- Personal Data
- Financial Information
- Confidential Documents

---

## Step 3: Apply Protection Actions

Configure:

- Access Restrictions
- External Sharing Controls

---

## Step 4: Validate Enforcement

Review DLP reports.

✅ Validation Check

SharePoint DLP controls operational.

---

# 🔬 Lab Exercise 5: Protect Microsoft Teams

## Objective

Prevent sharing of sensitive data in communications.

---

## Step 1: Enable Teams DLP

Apply policies to:

```text
Chats

Channels

Attachments
```

---

## Step 2: Configure Detection Logic

Protect:

```text
Customer Data

Payment Information

Health Records
```

---

## Step 3: Configure User Notifications

Enable policy tips.

---

## Step 4: Validate Controls

Test Teams messages.

✅ Validation Check

Teams DLP operational.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI

## Objective

Improve visibility into data exposure risks.

---

## Step 1: Open DSPM Dashboard

Review:

- Sensitive Data Repositories
- Overshared Files
- Access Risks

---

## Step 2: Enable DSPM for AI

Analyze:

```text
Copilot Accessible Content

AI Exposure Risks
```

---

## Step 3: Review Exposure Paths

Identify:

- High-Risk Content
- Excessive Permissions

---

## Step 4: Validate Remediation

Implement recommendations.

✅ Validation Check

DSPM controls operational.

---

# 🔬 Lab Exercise 7: Secure Microsoft 365 Copilot

## Objective

Protect organizational information consumed by AI.

---

## Step 1: Assess Copilot Readiness

Review:

- SharePoint Permissions
- Teams Access
- OneDrive Access

---

## Step 2: Review Label Coverage

Validate:

```text
Protected Content is Appropriately Classified
```

---

## Step 3: Apply DLP Governance

Ensure:

- Sensitive Information Protection
- Policy Enforcement

---

## Step 4: Validate AI Protection

Review Copilot Governance Reports.

✅ Validation Check

Microsoft 365 Copilot governance operational.

---

# 🔬 Lab Exercise 8: Design Enterprise DLP Governance Framework

## Discovery Layer

Implement:

- Data Discovery
- Data Inventory
- Risk Visibility

---

## Protection Layer

Implement:

- Exchange Protection
- Teams Protection
- SharePoint Protection
- OneDrive Protection

---

## Governance Layer

Implement:

- DLP Policies
- Regulatory Controls
- Classification Standards

---

## AI Security Layer

Implement:

- DSPM
- DSPM for AI
- Copilot Protection

---

## Monitoring Layer

Implement:

- Sentinel
- Compliance Reporting
- DLP Incident Tracking

✅ Validation Check

Enterprise DLP Architecture fully operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Compliance Center

```powershell
Connect-IPPSSession
```

---

## View DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## View DLP Rules

```powershell
Get-DlpComplianceRule
```

---

## Create DLP Policy

```powershell
New-DlpCompliancePolicy `
-Name "Enterprise DLP Policy"
```

---

## Create DLP Rule

```powershell
New-DlpComplianceRule `
-Name "Protect Sensitive Data"
```

---

## Retrieve Sensitive Information Types

```powershell
Get-DlpSensitiveInformationType
```

---

## Review DLP Incidents

```powershell
Get-DLPCompliancePolicy
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## Export Compliance Reports

```powershell
Get-ComplianceCase
```

---

# 💰 Cost Optimization Best Practices

## DLP Strategy

✅ Start with High-Risk Data

✅ Focus on Critical Business Units

✅ Reuse Existing SITs

✅ Standardize Policy Templates

---

## Governance Optimization

✅ Centralize DLP Policy Management

✅ Reduce Duplicate Controls

✅ Automate Protection Actions

✅ Standardize Regulatory Policies

---

## AI Governance Optimization

✅ Review DSPM Findings Regularly

✅ Eliminate Excessive Permissions

✅ Validate Copilot Readiness

✅ Monitor AI Data Exposure

---

# 📸 Evidence Collection

## Screenshot 1

Enterprise DLP Dashboard

```text
/docs/screenshots/lab36-dlp-dashboard.png
```

---

## Screenshot 2

Exchange DLP Policy

```text
/docs/screenshots/lab36-exchange-dlp.png
```

---

## Screenshot 3

OneDrive DLP Controls

```text
/docs/screenshots/lab36-onedrive-dlp.png
```

---

## Screenshot 4

SharePoint DLP Configuration

```text
/docs/screenshots/lab36-sharepoint-dlp.png
```

---

## Screenshot 5

Teams DLP Protection

```text
/docs/screenshots/lab36-teams-dlp.png
```

---

## Screenshot 6

DSPM for AI Dashboard

```text
/docs/screenshots/lab36-dspm-ai.png
```

---

## Screenshot 7

Microsoft 365 Copilot Governance

```text
/docs/screenshots/lab36-copilot-governance.png
```

---

# 📊 Mermaid Diagram: Enterprise DLP Architecture

```mermaid
flowchart TB

Exchange["Exchange Online"]

OneDrive["OneDrive"]

SharePoint["SharePoint Online"]

Teams["Microsoft Teams"]

Purview["Microsoft Purview DLP"]

SITs["Sensitive Information Types"]

Policies["DLP Policies"]

Protection["Protection Actions"]

DSPM["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Sentinel["Microsoft Sentinel"]

Exchange --> Purview
OneDrive --> Purview
SharePoint --> Purview
Teams --> Purview

Purview --> SITs

SITs --> Policies

Policies --> Protection

Protection --> DSPM

DSPM --> Copilot

Copilot --> Sentinel
```

---

# 📊 Mermaid Diagram: DLP Evaluation Process Flow

```mermaid
flowchart LR

Content["Content Creation"]

Inspection["Content Inspection"]

Classification["Sensitive Data Detection"]

Policy["DLP Policy Evaluation"]

Decision["Allow / Block / Notify"]

Protection["Protection Action"]

Monitoring["Security Monitoring"]

Content --> Inspection

Inspection --> Classification

Classification --> Policy

Policy --> Decision

Decision --> Protection

Protection --> Monitoring
```

---

# 📊 Mermaid Diagram: Microsoft 365 Copilot Data Protection Workflow

```mermaid
sequenceDiagram

participant User
participant Copilot
participant Purview
participant DSPM
participant DLP
participant SecurityTeam

User->>Copilot: Request Information

Copilot->>Purview: Check Classification

Purview->>DSPM: Verify Exposure Risk

DSPM->>DLP: Evaluate Protection Policy

DLP-->>Copilot: Permit or Restrict Access

Copilot-->>User: Protected Response

DLP-->>SecurityTeam: Policy Event Logging
```

---

# 📊 Mermaid Diagram: Enterprise DLP Governance Lifecycle

```mermaid
flowchart TB

Discover["Discover Data"]

Classify["Classify Data"]

Protect["Apply DLP Controls"]

Monitor["Monitor Activity"]

Investigate["Investigate Violations"]

Remediate["Implement Fixes"]

Optimize["Continuously Improve"]

Discover --> Classify

Classify --> Protect

Protect --> Monitor

Monitor --> Investigate

Investigate --> Remediate

Remediate --> Optimize
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview DLP

https://learn.microsoft.com/purview/dlp-learn-about-dlp

## Data Loss Prevention Overview

https://learn.microsoft.com/purview/dlp-overview

## Exchange Online DLP

https://learn.microsoft.com/exchange/policy-and-compliance/data-loss-prevention/data-loss-prevention

## Teams DLP

https://learn.microsoft.com/purview/dlp-microsoft-teams

## SharePoint and OneDrive DLP

https://learn.microsoft.com/purview/dlp-learn-about-dlp

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Enterprise DLP Architecture

✅ Exchange Online Protection

✅ OneDrive Protection

✅ SharePoint Security

✅ Microsoft Teams Protection

✅ Microsoft Purview DLP

✅ DSPM

✅ DSPM for AI

✅ Microsoft 365 Copilot Governance

✅ Regulatory Compliance Protection

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise-scale Data Loss Prevention programs using Microsoft Purview DLP, Exchange Online protection, OneDrive governance, Teams security, SharePoint controls, DSPM for AI, and Microsoft 365 Copilot governance capabilities. Effective DLP extends beyond simple content inspection and becomes a strategic control that protects business data wherever it resides, moves, or is consumed.

Key concepts reinforced include:

- Enterprise DLP Architecture
- Exchange Online Data Protection
- OneDrive Security
- SharePoint Governance
- Microsoft Teams Protection
- DLP Policy Design
- DSPM
- DSPM for AI
- Microsoft 365 Copilot Security
- Data Governance Architecture

Completing this lab provides practical experience with enterprise data protection architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Information Protection Architect, Data Security Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Traditional security focused on protecting networks and devices. Modern security focuses on protecting data itself. Data Loss Prevention is no longer simply a compliance requirement; it is a core business resilience capability. As organizations embrace Microsoft 365 Copilot, AI-powered applications, cloud collaboration, and hybrid work, Security Architects must ensure sensitive information remains governed regardless of where it is stored, shared, generated, or consumed. The most effective DLP architectures combine classification, governance, DSPM, AI-aware controls, and continuous monitoring to transform data protection from a reactive control into a proactive security strategy.
