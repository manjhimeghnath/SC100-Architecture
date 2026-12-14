# 🔐 Lab 41: DSPM for AI Architecture
### Designing Enterprise AI Data Security Using Sensitive Data Discovery, AI Exposure Analysis, Oversharing Detection, and Microsoft 365 Copilot Readiness

<p align="center">

1[.](https://img.shields.io/badge/Microsoft-Purview%20DSPM%20for%20AI-0078D4?style=for-the-badge&logo=microsoft)
1[.](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
1[.](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
1[.](https://img.shields.io/badge/AI%20Security-Data%20Governance%20%26%20Protection-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Artificial Intelligence is fundamentally changing how organizations access, process, summarize, and interact with enterprise data. As organizations deploy Microsoft 365 Copilot, AI assistants, intelligent search, knowledge mining, and AI-powered business applications, understanding data exposure becomes one of the most critical security challenges.

The risk is often not the AI model itself, but rather the vast amount of organizational data the model can potentially access through existing permissions, oversharing configurations, weak classification practices, and inadequate governance controls.

Microsoft Purview **Data Security Posture Management (DSPM) for AI** enables organizations to identify sensitive information, analyze AI-accessible content, detect oversharing risks, and evaluate organizational readiness before enabling AI-powered productivity solutions such as Microsoft 365 Copilot.

This hands-on lab focuses on designing and implementing an enterprise-grade **DSPM for AI Architecture** using:

- Sensitive Data Discovery
- AI Exposure Analysis
- Oversharing Detection
- Microsoft 365 Copilot Readiness
- Microsoft Purview
- Information Protection
- Sensitivity Labels
- Data Loss Prevention (DLP)
- Insider Risk Management
- AI Governance Controls

By completing this lab, you will gain practical experience implementing AI data security architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), Microsoft Purview, Microsoft 365 Copilot Security, and enterprise AI governance frameworks.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design DSPM for AI Architectures

✅ Discover Sensitive Organizational Data

✅ Identify AI Data Exposure Risks

✅ Detect Oversharing Across Microsoft 365

✅ Evaluate Microsoft 365 Copilot Readiness

✅ Analyze AI Accessible Content

✅ Implement AI Governance Controls

✅ Improve Data Classification Coverage

✅ Reduce Data Exposure Risks

✅ Support Secure AI Adoption Programs

✅ Align AI Security Architecture with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| AI Security | DSPM for AI |
| Data Security | Sensitive Data Discovery |
| Risk Management | Exposure Analysis |
| Information Protection | Classification Governance |
| Microsoft Purview | Data Security Posture Management |
| Microsoft 365 Copilot | Readiness & Governance |
| Compliance | Data Governance |
| Security Architecture | Enterprise AI Security |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview DSPM | Data Security Posture Management |
| DSPM for AI | AI Exposure Visibility |
| Microsoft 365 Copilot | AI Productivity Platform |
| Microsoft Graph | AI Data Access Layer |
| Sensitivity Labels | Data Classification |
| DLP Policies | Data Protection |
| Insider Risk Management | User Risk Monitoring |
| Microsoft Defender XDR | Security Visibility |
| Activity Explorer | Investigation Support |
| Microsoft Sentinel | Security Operations |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft Purview
- Microsoft 365 Copilot
- Microsoft Entra ID P2
- Security Administrator Role

## Required Services

- DSPM
- DSPM for AI
- Microsoft Purview Information Protection
- Microsoft Purview DLP
- Insider Risk Management
- Microsoft Defender XDR
- Microsoft Sentinel

## Recommended Lab Environment

- SharePoint Online
- OneDrive for Business
- Microsoft Teams
- Exchange Online
- Microsoft 365 Copilot
- Microsoft Purview Portal

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Information Protection Fundamentals
- AI Security Concepts
- Data Governance Principles
- Microsoft 365 Security Concepts

---

# 🏢 Enterprise Scenario

Contoso Corporation is planning an enterprise-wide deployment of Microsoft 365 Copilot.

The organization maintains:

### Microsoft 365 Data

- SharePoint Sites
- Teams Content
- Exchange Mailboxes
- OneDrive Files

### Business Data

- Financial Reports
- HR Information
- Legal Documents
- Intellectual Property

### AI Platforms

- Microsoft 365 Copilot
- Copilot Chat
- Custom AI Solutions

The organization requires:

- Sensitive Data Visibility
- Oversharing Detection
- AI Exposure Analysis
- Microsoft 365 Copilot Readiness
- Governance Controls
- Compliance Assurance
- Risk-Based Remediation

As a Microsoft Security Architect, your responsibility is to design and validate a DSPM for AI Architecture that enables secure AI adoption while protecting sensitive business information.

---

# 🏛️ DSPM for AI Enterprise Architecture

```text
                    Enterprise Data Sources
                               │

      ┌────────────────────────┼────────────────────────┐

      ▼                        ▼                        ▼

 SharePoint              OneDrive                Microsoft Teams

                               │

                               ▼

                    Microsoft Graph

                               ▼

                 Microsoft 365 Copilot

                               ▼

                Microsoft Purview DSPM

                               │

      ┌──────────────┬──────────────┬──────────────┐

      ▼              ▼              ▼

 Sensitive      Oversharing     Exposure
 Discovery       Detection      Analysis

                               │

                               ▼

                     DSPM for AI

                               │

                               ▼

                     Governance Controls

                               ▼

                  Security Operations
```

---

# 🔬 Lab Exercise 1: Discover Sensitive Data

## Objective

Identify organizational data that may require protection before AI deployment.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Open DSPM Dashboard

Review:

```text
Data Estate Overview
```

---

## Step 3: Analyze Sensitive Data Repositories

Identify:

- Financial Records
- Customer Information
- Employee Records
- Intellectual Property

---

## Step 4: Review Discovery Results

Validate:

```text
Sensitive Information Types

Label Coverage

Data Distribution
```

✅ Validation Check

Sensitive data successfully discovered.

---

# 🔬 Lab Exercise 2: Analyze AI Exposure Risks

## Objective

Understand which sensitive content is accessible through AI.

---

## Step 1: Open DSPM for AI

Navigate:

```text
Microsoft Purview → DSPM for AI
```

---

## Step 2: Review Exposure Insights

Analyze:

```text
Sensitive Data Accessible by AI
```

---

## Step 3: Identify High-Risk Repositories

Review:

- Open SharePoint Sites
- Broad Access Groups
- Shared Files

---

## Step 4: Prioritize Risks

Document:

- Critical Risks
- Medium Risks
- Low Risks

✅ Validation Check

AI exposure risks identified.

---

# 🔬 Lab Exercise 3: Detect Oversharing

## Objective

Find content that may be excessively exposed.

---

## Step 1: Review Oversharing Dashboard

Analyze:

```text
Overshared Files

Overshared Sites

Public Access Content
```

---

## Step 2: Review Sharing Patterns

Identify:

- Anonymous Links
- Open Access Content
- Excessive Permissions

---

## Step 3: Investigate High-Risk Assets

Review ownership and permissions.

---

## Step 4: Validate Findings

Document remediation priorities.

✅ Validation Check

Oversharing risks identified.

---

# 🔬 Lab Exercise 4: Assess Microsoft 365 Copilot Readiness

## Objective

Evaluate organizational readiness for Copilot deployment.

---

## Step 1: Open Copilot Readiness Assessment

Review:

```text
Copilot Readiness Dashboard
```

---

## Step 2: Review Governance Gaps

Analyze:

- Missing Labels
- Weak Permissions
- Excessive Sharing

---

## Step 3: Review Data Protection Coverage

Validate:

- DLP Coverage
- Classification Coverage
- Encryption Coverage

---

## Step 4: Assess Readiness

Document findings.

✅ Validation Check

Copilot readiness assessment completed.

---

# 🔬 Lab Exercise 5: Improve Data Classification Coverage

## Objective

Strengthen AI data governance.

---

## Step 1: Review Classification Gaps

Identify:

```text
Unclassified Data

Misclassified Data

High-Risk Repositories
```

---

## Step 2: Deploy Sensitivity Labels

Apply:

```text
Confidential

Highly Confidential

Restricted
```

---

## Step 3: Configure Auto-Labeling

Protect sensitive information automatically.

---

## Step 4: Validate Improvements

Review updated coverage.

✅ Validation Check

Classification posture improved.

---

# 🔬 Lab Exercise 6: Implement AI Governance Controls

## Objective

Reduce AI-related data exposure.

---

## Step 1: Review Access Controls

Validate:

- SharePoint Permissions
- OneDrive Permissions
- Teams Membership

---

## Step 2: Apply Least Privilege

Remove unnecessary access.

---

## Step 3: Configure DLP Policies

Protect:

- Intellectual Property
- Financial Information
- Personal Data

---

## Step 4: Validate Governance

Review security impact.

✅ Validation Check

AI governance controls operational.

---

# 🔬 Lab Exercise 7: Enable Security Monitoring

## Objective

Establish continuous AI risk visibility.

---

## Step 1: Integrate Microsoft Sentinel

Connect:

- Microsoft Purview
- Defender XDR
- Audit Logs

---

## Step 2: Monitor AI Activities

Review:

- Copilot Interactions
- Sensitive Data Access
- User Activities

---

## Step 3: Configure Security Analytics

Detect:

- Excessive Access
- Exposure Risks
- Compliance Violations

---

## Step 4: Validate Monitoring

Review incidents and alerts.

✅ Validation Check

AI security monitoring operational.

---

# 🔬 Lab Exercise 8: Design Enterprise DSPM for AI Governance Framework

## Discovery Layer

Implement:

- Sensitive Data Discovery
- Classification Analytics
- Data Inventory

---

## Exposure Management Layer

Implement:

- Oversharing Analysis
- Exposure Detection
- Risk Prioritization

---

## Governance Layer

Implement:

- Labels
- DLP Policies
- Access Reviews

---

## AI Security Layer

Implement:

- DSPM for AI
- Copilot Readiness
- AI Risk Assessment

---

## Operations Layer

Implement:

- Sentinel
- Defender XDR
- Investigation Workflows

✅ Validation Check

Enterprise DSPM for AI Architecture operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## View Sensitivity Labels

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

## Retrieve Audit Activities

```powershell
Search-UnifiedAuditLog
```

---

## Review SharePoint Sites

```powershell
Get-SPOSite
```

---

## Review Users

```powershell
Get-MgUser
```

---

## View Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Export Compliance Reports

```powershell
Get-ComplianceCase
```

---

# 💰 Cost Optimization Best Practices

## DSPM Deployment

✅ Prioritize High-Risk Repositories

✅ Focus on Sensitive Business Data

✅ Remediate Critical Exposures First

✅ Use Built-In Classifiers

---

## AI Governance Optimization

✅ Validate Copilot Readiness Before Rollout

✅ Continuously Review Oversharing

✅ Minimize Excessive Permissions

✅ Maintain Classification Standards

---

## Security Operations Optimization

✅ Automate Monitoring

✅ Correlate AI Activities

✅ Reduce Manual Investigations

✅ Centralize Reporting

---

# 📸 Evidence Collection

## Screenshot 1

DSPM Dashboard

```text
/docs/screenshots/lab41-dspm-dashboard.png
```

---

## Screenshot 2

Sensitive Data Discovery Report

```text
/docs/screenshots/lab41-data-discovery.png
```

---

## Screenshot 3

AI Exposure Analysis

```text
/docs/screenshots/lab41-ai-exposure-analysis.png
```

---

## Screenshot 4

Oversharing Detection Dashboard

```text
/docs/screenshots/lab41-oversharing.png
```

---

## Screenshot 5

Copilot Readiness Assessment

```text
/docs/screenshots/lab41-copilot-readiness.png
```

---

## Screenshot 6

DSPM for AI Risk Assessment

```text
/docs/screenshots/lab41-dspm-ai-risk.png
```

---

## Screenshot 7

AI Governance Monitoring

```text
/docs/screenshots/lab41-ai-governance-monitoring.png
```

---

# 📊 Mermaid Diagram: DSPM for AI Architecture

```mermaid
flowchart TB

Data["Enterprise Data Sources"]

Graph["Microsoft Graph"]

Copilot["Microsoft 365 Copilot"]

Purview["Microsoft Purview DSPM"]

Discovery["Sensitive Data Discovery"]

Oversharing["Oversharing Detection"]

Exposure["AI Exposure Analysis"]

Governance["Governance Controls"]

Sentinel["Microsoft Sentinel"]

Data --> Graph

Graph --> Copilot

Copilot --> Purview

Purview --> Discovery
Purview --> Oversharing
Purview --> Exposure

Discovery --> Governance
Oversharing --> Governance
Exposure --> Governance

Governance --> Sentinel
```

---

# 📊 Mermaid Diagram: Sensitive Data Discovery Workflow

```mermaid
flowchart LR

Inventory["Data Inventory"]

Discovery["Data Discovery"]

Classification["Classification"]

Risk["Risk Identification"]

Protection["Protection Controls"]

Monitoring["Continuous Monitoring"]

Inventory --> Discovery

Discovery --> Classification

Classification --> Risk

Risk --> Protection

Protection --> Monitoring
```

---

# 📊 Mermaid Diagram: AI Exposure Assessment Process

```mermaid
sequenceDiagram

participant User
participant Copilot
participant Graph
participant DataSource
participant DSPM
participant SecurityTeam

User->>Copilot: Submit Query

Copilot->>Graph: Request Content

Graph->>DataSource: Retrieve Data

DataSource->>DSPM: Exposure Evaluation

DSPM-->>SecurityTeam: Exposure Findings

SecurityTeam->>DataSource: Apply Remediation
```

---

# 📊 Mermaid Diagram: Copilot Readiness Governance Framework

```mermaid
flowchart TB

Permissions["Permissions"]

Sharing["Sharing Controls"]

Classification["Data Classification"]

Protection["Protection Policies"]

DSPM["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Governance["Governance Readiness"]

Permissions --> Governance

Sharing --> Governance

Classification --> Governance

Protection --> Governance

Governance --> DSPM

DSPM --> Copilot
```

---

# 📚 Microsoft Learn Resources

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft Purview DSPM

https://learn.microsoft.com/purview/dspm-overview

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Microsoft Purview

https://learn.microsoft.com/purview/

## Sensitivity Labels

https://learn.microsoft.com/purview/sensitivity-labels

## Data Loss Prevention

https://learn.microsoft.com/purview/dlp-learn-about-dlp

## Insider Risk Management

https://learn.microsoft.com/purview/insider-risk-management

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ DSPM for AI Architecture

✅ Sensitive Data Discovery

✅ AI Exposure Analysis

✅ Oversharing Detection

✅ Microsoft 365 Copilot Readiness

✅ Microsoft Purview DSPM

✅ Information Protection Governance

✅ AI Security Risk Management

✅ Data Exposure Reduction

✅ Enterprise AI Governance

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design AI-ready security architectures using Microsoft Purview DSPM, DSPM for AI, Copilot readiness assessments, sensitive data discovery, and oversharing analysis. Effective AI security starts with understanding what data exists, who can access it, how it is shared, and how AI systems interact with it.

Key concepts reinforced include:

- DSPM for AI Architecture
- Sensitive Data Discovery
- AI Exposure Analysis
- Oversharing Detection
- Microsoft 365 Copilot Readiness
- Information Protection Governance
- AI Risk Assessment
- Data Exposure Reduction
- Microsoft Purview DSPM
- Enterprise AI Governance

Completing this lab provides practical experience with enterprise AI security architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, AI Security Architect, Data Security Architect, Microsoft Purview Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> The success of any AI initiative depends on the quality, governance, and security of the underlying data. AI systems amplify both good governance and poor governance. If sensitive content is overshared, misclassified, or poorly protected, AI assistants can expose those weaknesses at enterprise scale. DSPM for AI gives Security Architects a unique opportunity to identify and remediate exposure risks before AI adoption accelerates. The most successful organizations do not start with Copilot deployment; they start with discovering sensitive data, reducing oversharing, improving classification, strengthening permissions, and building a governance foundation that enables secure and trustworthy AI innovation.
