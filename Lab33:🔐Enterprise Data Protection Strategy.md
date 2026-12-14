# 🔐 Lab 33: Enterprise Data Protection Strategy
### Designing Enterprise-Wide Data Discovery, Classification, Governance, and Regulatory Compliance Using Microsoft Purview, DSPM, and AI Security Controls

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Data has become the most valuable asset within modern organizations and simultaneously the most targeted by cybercriminals, insider threats, nation-state actors, and AI-powered attacks. As organizations adopt Microsoft 365, cloud-native applications, AI platforms, Microsoft 365 Copilot, and hybrid work models, understanding where sensitive data exists and how it is being used becomes a critical security requirement.

Microsoft Purview provides a unified data security and governance platform that enables organizations to discover, classify, protect, govern, and monitor sensitive information across Microsoft 365, Azure, multi-cloud environments, applications, and AI workloads.

This hands-on lab focuses on designing and implementing an enterprise-grade **Data Protection Strategy** using:

- Microsoft Purview
- Data Discovery
- Sensitivity Classification
- Data Governance
- Regulatory Compliance Controls
- Data Security Posture Management (DSPM)
- DSPM for AI
- Microsoft 365 Copilot Protection
- Insider Risk Management
- Data Lifecycle Management

By completing this lab, you will gain practical experience implementing enterprise data governance architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100) requirements and modern AI security frameworks.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise Data Protection Architectures

✅ Perform Data Discovery using Microsoft Purview

✅ Implement Data Classification Frameworks

✅ Configure Sensitivity Labels

✅ Implement Data Governance Controls

✅ Enable DSPM and DSPM for AI

✅ Protect Microsoft 365 Copilot Data Access

✅ Monitor Regulatory Compliance

✅ Align Data Security with DevSecOps Governance

✅ Build Enterprise Data Security Programs

✅ Align Data Protection initiatives with SC-100 objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Data Security | Microsoft Purview |
| Data Governance | Data Classification |
| Compliance | Regulatory Controls |
| DSPM | Data Security Posture Management |
| AI Security | DSPM for AI |
| Microsoft 365 | Copilot Data Protection |
| Insider Risk | Data Exposure Prevention |
| Security Architecture | Enterprise Data Protection |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview | Data Security & Governance |
| Information Protection | Classification & Labeling |
| DSPM | Data Risk Visibility |
| DSPM for AI | AI Data Security |
| Microsoft 365 Copilot | AI Productivity Security |
| Insider Risk Management | User Risk Monitoring |
| Data Lifecycle Management | Retention & Disposal |
| Compliance Manager | Regulatory Assessments |
| Microsoft Defender XDR | Threat Visibility |
| Microsoft Sentinel | Security Operations |

---

# 📋 Prerequisites

## Azure & Microsoft Requirements

- Microsoft 365 E5 Subscription
- Microsoft Purview Access
- Compliance Administrator Role
- Security Administrator Role

## Required Services

- Microsoft Purview
- Microsoft Defender XDR
- Microsoft Sentinel
- Microsoft Entra ID P2
- Compliance Manager
- DSPM for AI

## Recommended Lab Environment

- Microsoft 365 Tenant
- SharePoint Online
- OneDrive for Business
- Microsoft Teams
- Microsoft 365 Copilot
- Azure Storage Account

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Data Governance Concepts
- Information Protection Concepts
- Microsoft Purview Fundamentals
- AI Security Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a modern digital workplace containing:

- Microsoft 365
- Microsoft Teams
- SharePoint Online
- OneDrive
- Azure Data Platforms
- Custom Business Applications
- Microsoft 365 Copilot Deployments
- AI-Powered Business Workflows

The organization requires:

- Sensitive Data Discovery
- Information Classification
- Regulatory Compliance
- AI Data Governance
- Copilot Data Security
- Data Loss Prevention Controls
- Continuous Data Risk Monitoring

As a Microsoft Security Architect, your responsibility is to design and validate a comprehensive Enterprise Data Protection Strategy.

---

# 🏛️ Enterprise Data Protection Architecture

```text
                    Enterprise Data Sources
                               │

      ┌────────────────────────┼────────────────────────┐

      ▼                        ▼                        ▼

 Microsoft 365          Azure Resources          Business Apps

      │                        │                        │

      └────────────────────────┼────────────────────────┘

                               ▼

                     Microsoft Purview

                               │

      ┌──────────────┬──────────────┬──────────────┐

      ▼              ▼              ▼

 Data Discovery  Classification  Governance

      │              │              │

      ▼              ▼              ▼

 Sensitivity     Protection      Compliance
 Labels          Controls        Management

      │              │              │

      └──────────────┼──────────────┘

                     ▼

                DSPM for AI

                     ▼

          Microsoft 365 Copilot

                     ▼

               Security Operations
```

---

# 🔬 Lab Exercise 1: Perform Enterprise Data Discovery

## Objective

Identify and inventory organizational data assets.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Data Estate

Analyze:

- Microsoft 365 Data
- SharePoint Sites
- OneDrive Repositories
- Exchange Online
- Azure Data Sources

---

## Step 3: Run Data Discovery Scan

Review findings:

```text
Sensitive Information Types

Business-Critical Data

Regulated Data
```

---

## Step 4: Validate Results

Verify discovered assets.

✅ Validation Check

Enterprise data inventory successfully established.

---

# 🔬 Lab Exercise 2: Implement Data Classification

## Objective

Classify sensitive information across the organization.

---

## Step 1: Create Sensitivity Labels

Examples:

```text
Public

Internal

Confidential

Highly Confidential
```

---

## Step 2: Configure Auto-Labeling

Identify:

- Credit Card Numbers
- National IDs
- Financial Data
- Intellectual Property

---

## Step 3: Apply Labels

Deploy labels to:

- SharePoint
- Teams
- OneDrive
- Exchange

---

## Step 4: Validate Classification

Review classification reports.

✅ Validation Check

Sensitive data successfully classified.

---

# 🔬 Lab Exercise 3: Implement Data Governance Controls

## Objective

Establish governance policies for data protection.

---

## Step 1: Configure Data Lifecycle Policies

Create policies for:

```text
Creation

Retention

Archival

Deletion
```

---

## Step 2: Configure Retention Labels

Apply:

```text
7 Year Retention

Legal Hold

Permanent Retention
```

---

## Step 3: Create Governance Policies

Implement:

- Access Reviews
- Ownership Standards
- Data Stewardship

---

## Step 4: Validate Governance

Review policy enforcement.

✅ Validation Check

Governance framework operational.

---

# 🔬 Lab Exercise 4: Enable DSPM and DSPM for AI

## Objective

Identify data risks across AI-enabled environments.

---

## Step 1: Open DSPM Dashboard

Navigate:

```text
Microsoft Purview
```

---

## Step 2: Review Data Exposure Risks

Analyze:

- Overshared Files
- Excessive Permissions
- Publicly Accessible Data

---

## Step 3: Enable DSPM for AI

Review:

```text
AI Data Exposure Risks
```

---

## Step 4: Validate Findings

Analyze AI-accessible content.

✅ Validation Check

DSPM and DSPM for AI operational.

---

# 🔬 Lab Exercise 5: Secure Microsoft 365 Copilot

## Objective

Protect organizational data used by AI systems.

---

## Step 1: Review Copilot Readiness

Analyze:

- SharePoint Permissions
- Teams Permissions
- OneDrive Access

---

## Step 2: Identify Oversharing

Review:

```text
Open Access Sites

Anonymous Links

Over-Privileged Content
```

---

## Step 3: Implement Remediation

Apply:

- Least Privilege
- Permission Cleanup
- Governance Controls

---

## Step 4: Validate Security

Review Copilot exposure reports.

✅ Validation Check

Copilot data protection controls operational.

---

# 🔬 Lab Exercise 6: Implement Regulatory Compliance Controls

## Objective

Align data security with industry regulations.

---

## Step 1: Open Compliance Manager

Review:

- Compliance Score
- Assessments
- Recommendations

---

## Step 2: Analyze Frameworks

Examples:

```text
ISO 27001

NIST

GDPR

PCI DSS

HIPAA
```

---

## Step 3: Review Control Coverage

Identify:

- Passed Controls
- Failed Controls
- Risks

---

## Step 4: Validate Compliance

Review improvement progress.

✅ Validation Check

Compliance visibility established.

---

# 🔬 Lab Exercise 7: Enable Data Security Monitoring

## Step 1: Connect Microsoft Sentinel

Integrate:

- Microsoft Purview
- Microsoft Defender XDR
- Microsoft 365 Logs

---

## Step 2: Review Data Security Events

Monitor:

- Data Access
- Data Exfiltration Attempts
- Compliance Violations

---

## Step 3: Implement Analytics Rules

Detect:

- Sensitive Data Access
- Unusual File Sharing
- Risky User Activity

---

## Step 4: Validate Monitoring

Confirm security event visibility.

✅ Validation Check

Data security monitoring operational.

---

# 🔬 Lab Exercise 8: Design Enterprise Data Protection Architecture

## Discovery Layer

Implement:

- Data Discovery
- Data Inventory
- Risk Visibility

---

## Governance Layer

Implement:

- Retention Policies
- Sensitivity Labels
- Data Ownership

---

## Protection Layer

Implement:

- DSPM
- DLP
- Encryption
- Access Controls

---

## AI Security Layer

Implement:

- DSPM for AI
- Copilot Governance
- AI Exposure Reduction

---

## Security Operations Layer

Implement:

- Sentinel
- Defender XDR
- Compliance Monitoring

✅ Validation Check

Enterprise Data Protection Architecture fully operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes "InformationProtectionPolicy.Read.All"
```

---

## Retrieve Sensitivity Labels

```powershell
Get-Label
```

---

## View Retention Policies

```powershell
Get-RetentionCompliancePolicy
```

---

## Retrieve Compliance Policies

```powershell
Get-ComplianceTag
```

---

## Review Risky Sign-Ins

```powershell
Get-MgRiskDetection
```

---

## Retrieve SharePoint Sites

```powershell
Get-SPOSite
```

---

## Connect to Security & Compliance Center

```powershell
Connect-IPPSSession
```

---

## Review Compliance Status

```powershell
Get-ComplianceCase
```

---

## Export Audit Activities

```powershell
Search-UnifiedAuditLog
```

---

# 💰 Cost Optimization Best Practices

## Governance Optimization

✅ Prioritize High-Risk Data Assets

✅ Classify Business-Critical Information First

✅ Use Built-In Sensitive Information Types

✅ Standardize Labeling Frameworks

---

## Compliance Optimization

✅ Reuse Regulatory Templates

✅ Automate Compliance Assessments

✅ Reduce Manual Reviews

✅ Centralize Governance Controls

---

## Security Monitoring Optimization

✅ Collect High-Value Security Events

✅ Optimize Log Retention

✅ Reduce Duplicate Monitoring Solutions

✅ Leverage Existing Microsoft Security Integrations

---

# 📸 Evidence Collection

## Screenshot 1

Microsoft Purview Dashboard

```text
/docs/screenshots/lab33-purview-dashboard.png
```

---

## Screenshot 2

Data Discovery Results

```text
/docs/screenshots/lab33-data-discovery.png
```

---

## Screenshot 3

Sensitivity Labels

```text
/docs/screenshots/lab33-classification-labels.png
```

---

## Screenshot 4

DSPM Dashboard

```text
/docs/screenshots/lab33-dspm-dashboard.png
```

---

## Screenshot 5

DSPM for AI Findings

```text
/docs/screenshots/lab33-dspm-ai.png
```

---

## Screenshot 6

Compliance Manager Assessment

```text
/docs/screenshots/lab33-compliance-manager.png
```

---

## Screenshot 7

Microsoft Sentinel Data Security Analytics

```text
/docs/screenshots/lab33-sentinel-data-security.png
```

---

# 📊 Mermaid Diagram: Enterprise Data Protection Architecture

```mermaid
flowchart TB

DataSources["Enterprise Data Sources"]

Purview["Microsoft Purview"]

Discovery["Data Discovery"]

Classification["Classification"]

Governance["Governance"]

DSPM["DSPM"]

AI["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Protection["Data Protection Controls"]

Sentinel["Microsoft Sentinel"]

DataSources --> Purview

Purview --> Discovery
Purview --> Classification
Purview --> Governance

Discovery --> DSPM

Classification --> Protection

Governance --> Protection

DSPM --> AI

AI --> Copilot

Protection --> Sentinel
```

---

# 📊 Mermaid Diagram: Data Discovery & Classification Process Flow

```mermaid
flowchart LR

Discover["Data Discovery"]

Identify["Sensitive Data Identification"]

Classify["Classification"]

Label["Sensitivity Labeling"]

Protect["Protection Controls"]

Monitor["Continuous Monitoring"]

Discover --> Identify

Identify --> Classify

Classify --> Label

Label --> Protect

Protect --> Monitor
```

---

# 📊 Mermaid Diagram: DSPM for AI Risk Assessment Workflow

```mermaid
sequenceDiagram

participant DataSource
participant Purview
participant DSPM
participant Copilot
participant SecurityTeam

DataSource->>Purview: Data Inventory

Purview->>DSPM: Exposure Assessment

DSPM->>Copilot: AI Risk Evaluation

Copilot-->>DSPM: Access Paths

DSPM-->>SecurityTeam: Risk Findings

SecurityTeam->>Purview: Remediation Controls
```

---

# 📊 Mermaid Diagram: Enterprise Data Governance Lifecycle

```mermaid
flowchart TB

DataCreation["Data Creation"]

Classification["Data Classification"]

Governance["Governance Controls"]

Protection["Protection Policies"]

Compliance["Compliance Monitoring"]

Retention["Retention & Archival"]

Disposal["Secure Disposal"]

DataCreation --> Classification

Classification --> Governance

Governance --> Protection

Protection --> Compliance

Compliance --> Retention

Retention --> Disposal
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview

https://learn.microsoft.com/purview/

## Microsoft Purview Information Protection

https://learn.microsoft.com/purview/information-protection

## Data Security Posture Management

https://learn.microsoft.com/purview/dspm-overview

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Compliance Manager

https://learn.microsoft.com/purview/compliance-manager

## Insider Risk Management

https://learn.microsoft.com/purview/insider-risk-management

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Enterprise Data Protection Architecture

✅ Microsoft Purview Administration

✅ Data Discovery

✅ Data Classification

✅ Sensitivity Labeling

✅ Data Governance

✅ DSPM Implementation

✅ DSPM for AI

✅ Microsoft 365 Copilot Data Protection

✅ Regulatory Compliance Management

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise-scale data protection programs using Microsoft Purview, DSPM, Compliance Manager, Microsoft 365 Copilot security controls, and AI governance capabilities. Effective data security begins with understanding where data exists, classifying its business value, governing its lifecycle, protecting its usage, and continuously monitoring risks.

Key concepts reinforced include:

- Data Discovery
- Information Classification
- Data Governance
- Regulatory Compliance
- DSPM
- DSPM for AI
- Microsoft Purview
- Microsoft 365 Copilot Security
- AI Data Protection
- Enterprise Data Security Architecture

Completing this lab provides practical experience with modern data security and governance architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Data Security Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> In the era of AI, protecting infrastructure alone is no longer sufficient. The true security boundary is increasingly the data itself. Microsoft Purview, DSPM, and Microsoft 365 Copilot governance allow Security Architects to move from reactive protection to proactive data risk management. The most effective organizations first discover their data, classify its value, understand who can access it, identify how AI can interact with it, and continuously govern its lifecycle. Successful Security Architects design systems where data remains protected regardless of where it resides, who accesses it, or which AI system consumes it.
