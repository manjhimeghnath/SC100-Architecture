# 🔐 Lab 34: Global Sensitivity Label Architecture
### Designing Enterprise-Wide Sensitivity Labeling for GDPR, HIPAA, PCI-DSS, and Financial Services Data Protection Using Microsoft Purview and AI-Aware Governance

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Organizations operating across multiple regions and regulatory jurisdictions face significant challenges in protecting sensitive information while maintaining compliance with international regulations. A well-designed Sensitivity Label Architecture enables organizations to classify, protect, govern, and monitor data consistently across Microsoft 365, Microsoft Purview, Microsoft 365 Copilot, AI-powered applications, and enterprise business platforms.

As organizations adopt AI assistants, cloud-native applications, and distributed work models, sensitivity labels become a foundational security control for protecting data throughout its lifecycle.

This hands-on lab focuses on designing and implementing a **Global Sensitivity Label Architecture** using:

- Microsoft Purview Information Protection
- GDPR Data Classification
- HIPAA Data Protection Controls
- PCI-DSS Data Security Requirements
- Financial Services Data Controls
- Microsoft 365 Copilot Security
- DSPM for AI
- Auto-Labeling Policies
- Encryption Policies
- Information Governance Frameworks

By completing this lab, you will gain practical experience implementing enterprise-scale information protection strategies aligned with Microsoft Cybersecurity Architect Expert (SC-100), data governance programs, and AI security frameworks.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Global Sensitivity Label Architectures

✅ Create GDPR-Aligned Labels

✅ Create HIPAA-Aligned Labels

✅ Create PCI-DSS Protection Labels

✅ Implement Financial Services Data Controls

✅ Configure Auto-Labeling Policies

✅ Apply Encryption and Rights Management

✅ Enable DSPM for AI Governance

✅ Protect Microsoft 365 Copilot Data Access

✅ Align Labels with Regulatory Frameworks

✅ Build Enterprise Information Protection Strategies

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Information Protection | Sensitivity Labels |
| Data Governance | Classification Frameworks |
| Compliance | GDPR, HIPAA, PCI-DSS |
| Financial Services Security | Regulatory Controls |
| Microsoft Purview | Information Protection |
| AI Security | DSPM for AI |
| Microsoft 365 | Copilot Governance |
| Security Architecture | Enterprise Data Protection |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview | Information Protection |
| Sensitivity Labels | Data Classification |
| Auto-Labeling Policies | Automated Protection |
| Encryption Controls | Data Protection |
| Rights Management | Access Control |
| DSPM | Data Exposure Analysis |
| DSPM for AI | AI Data Security |
| Microsoft 365 Copilot | AI Productivity Governance |
| Compliance Manager | Regulatory Compliance |
| Microsoft Sentinel | Security Monitoring |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft Purview
- Compliance Administrator Role
- Security Administrator Role

## Required Services

- Microsoft Purview Information Protection
- DSPM
- DSPM for AI
- Microsoft Defender XDR
- Microsoft Sentinel
- Microsoft 365 Copilot

## Recommended Lab Environment

- Microsoft 365 Tenant
- SharePoint Online
- Exchange Online
- Microsoft Teams
- OneDrive for Business
- Microsoft 365 Copilot

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Compliance Frameworks
- Information Protection Concepts
- AI Governance Concepts
- Microsoft 365 Security Concepts

---

# 🏢 Enterprise Scenario

Contoso Corporation operates globally across:

### Europe

- GDPR-Regulated Data

### Healthcare Division

- HIPAA-Protected Health Information (PHI)

### Payment Processing Division

- PCI-DSS Cardholder Data

### Financial Services Division

- Banking Records
- Investment Data
- Regulatory Communications

The organization requires:

- Global Classification Standards
- Consistent Data Protection
- AI-Aware Data Security
- Microsoft 365 Copilot Governance
- Automated Labeling
- Compliance Enforcement
- Enterprise Monitoring

As a Microsoft Security Architect, your responsibility is to design and validate a scalable Global Sensitivity Label Architecture.

---

# 🏛️ Global Sensitivity Label Architecture

```text
                    Enterprise Data Sources
                               │

      ┌────────────────────────┼───────────────────────┐

      ▼                        ▼                       ▼

  Microsoft 365           Business Apps         Cloud Data

                               │

                               ▼

                    Microsoft Purview

                               │

      ┌──────────────┬──────────────┬──────────────┐

      ▼              ▼              ▼

     GDPR          HIPAA           PCI-DSS

                               │

                               ▼

                    Financial Services

                               │

                               ▼

                     Sensitivity Labels

                               │

                               ▼

       Encryption • Rights Management • DLP

                               │

                               ▼

                        DSPM for AI

                               │

                               ▼

                    Microsoft 365 Copilot
```

---

# 🔬 Lab Exercise 1: Design Global Label Taxonomy

## Objective

Create a standardized enterprise-wide labeling hierarchy.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Define Label Hierarchy

Create:

```text
Public

Internal

Confidential

Highly Confidential

Restricted
```

---

## Step 3: Define Regulatory Sub-Labels

Examples:

```text
Confidential-GDPR

Confidential-HIPAA

Confidential-PCI

Restricted-Financial
```

---

## Step 4: Validate Architecture

Review hierarchy structure.

✅ Validation Check

Global taxonomy established successfully.

---

# 🔬 Lab Exercise 2: Implement GDPR Sensitivity Labels

## Objective

Protect personal data governed by GDPR.

---

## Step 1: Create GDPR Label

Create:

```text
Confidential-GDPR
```

---

## Step 2: Configure Protection Settings

Apply:

- Encryption
- Restricted Sharing
- Access Auditing

---

## Step 3: Configure Auto-Labeling

Identify:

```text
EU Personal Data

Passport Numbers

National IDs

Personal Information
```

---

## Step 4: Validate Protection

Review labeled content.

✅ Validation Check

GDPR-sensitive data protected successfully.

---

# 🔬 Lab Exercise 3: Implement HIPAA Labels

## Objective

Protect healthcare and patient information.

---

## Step 1: Create HIPAA Label

Deploy:

```text
Confidential-HIPAA
```

---

## Step 2: Configure PHI Protection

Protect:

- Medical Records
- Health Data
- Insurance Information

---

## Step 3: Configure Auto-Classification

Detect:

```text
Protected Health Information
```

---

## Step 4: Validate Classification

Review classification reports.

✅ Validation Check

HIPAA controls successfully applied.

---

# 🔬 Lab Exercise 4: Implement PCI-DSS Labels

## Objective

Protect payment card information.

---

## Step 1: Create PCI Label

Create:

```text
Restricted-PCI
```

---

## Step 2: Configure Protection Controls

Apply:

- Encryption
- DLP Policies
- Restricted Sharing

---

## Step 3: Configure Detection Rules

Detect:

```text
Credit Card Numbers

Cardholder Data

Payment Information
```

---

## Step 4: Validate Controls

Confirm policy application.

✅ Validation Check

PCI-protected information secured.

---

# 🔬 Lab Exercise 5: Implement Financial Services Controls

## Objective

Protect regulated financial information.

---

## Step 1: Create Financial Services Label

Deploy:

```text
Restricted-Financial
```

---

## Step 2: Apply Protection

Configure:

- Limited External Sharing
- Rights Management
- Data Retention

---

## Step 3: Define Access Controls

Restrict:

```text
Investment Records

Market Analysis

Customer Financial Data
```

---

## Step 4: Validate Enforcement

Review protection reports.

✅ Validation Check

Financial services controls operational.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI

## Objective

Assess and reduce data exposure risks.

---

## Step 1: Open DSPM Dashboard

Navigate:

```text
Microsoft Purview
```

---

## Step 2: Review Data Risks

Identify:

- Overshared Files
- Excessive Permissions
- Publicly Exposed Data

---

## Step 3: Enable DSPM for AI

Review:

```text
Copilot Accessible Content

AI Exposure Risks

Sensitive AI Data Access
```

---

## Step 4: Validate Findings

Analyze recommendations.

✅ Validation Check

DSPM and AI governance operational.

---

# 🔬 Lab Exercise 7: Secure Microsoft 365 Copilot

## Objective

Reduce AI-driven data exposure risks.

---

## Step 1: Review Copilot Readiness

Analyze:

- SharePoint Permissions
- Teams Permissions
- OneDrive Sharing

---

## Step 2: Review Label Inheritance

Validate:

```text
Copilot Honors Sensitivity Labels
```

---

## Step 3: Test User Access

Verify:

- Authorized Access
- Restricted Content Protection

---

## Step 4: Validate Governance

Review exposure reduction.

✅ Validation Check

Copilot data governance operational.

---

# 🔬 Lab Exercise 8: Monitor Regulatory Compliance

## Objective

Validate compliance effectiveness.

---

## Step 1: Open Compliance Manager

Review:

- Compliance Score
- Assessments
- Improvement Actions

---

## Step 2: Analyze Frameworks

Review:

```text
GDPR

HIPAA

PCI-DSS

ISO 27001
```

---

## Step 3: Review Label Coverage

Validate:

- Classification Coverage
- Protection Coverage
- Compliance Mapping

---

## Step 4: Confirm Compliance Status

Review assessment results.

✅ Validation Check

Compliance management operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Compliance Center

```powershell
Connect-IPPSSession
```

---

## Retrieve Existing Labels

```powershell
Get-Label
```

---

## Create New Label

```powershell
New-Label `
-Name "Confidential-GDPR"
```

---

## View Label Policies

```powershell
Get-LabelPolicy
```

---

## Review Auto-Labeling Policies

```powershell
Get-AutoSensitivityLabelPolicy
```

---

## Retrieve DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Review Retention Policies

```powershell
Get-RetentionCompliancePolicy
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

## Information Protection

✅ Standardize Global Label Structures

✅ Reuse Regulatory Templates

✅ Automate Classification

✅ Minimize Manual Labeling Efforts

---

## Compliance Management

✅ Centralize Compliance Controls

✅ Use Built-In Sensitive Information Types

✅ Automate Assessments

✅ Consolidate Regulatory Reporting

---

## AI Governance Optimization

✅ Prioritize High-Risk Data

✅ Review DSPM Findings Regularly

✅ Remove Excessive Access Rights

✅ Continuously Monitor Copilot Exposure

---

# 📸 Evidence Collection

## Screenshot 1

Sensitivity Label Taxonomy

```text
/docs/screenshots/lab34-label-taxonomy.png
```

---

## Screenshot 2

GDPR Labels

```text
/docs/screenshots/lab34-gdpr-labels.png
```

---

## Screenshot 3

HIPAA Labels

```text
/docs/screenshots/lab34-hipaa-labels.png
```

---

## Screenshot 4

PCI-DSS Labels

```text
/docs/screenshots/lab34-pci-labels.png
```

---

## Screenshot 5

Financial Services Controls

```text
/docs/screenshots/lab34-financial-controls.png
```

---

## Screenshot 6

DSPM for AI Dashboard

```text
/docs/screenshots/lab34-dspm-ai.png
```

---

## Screenshot 7

Compliance Manager Dashboard

```text
/docs/screenshots/lab34-compliance-dashboard.png
```

---

# 📊 Mermaid Diagram: Global Sensitivity Label Architecture

```mermaid
flowchart TB

Data["Enterprise Data Sources"]

Purview["Microsoft Purview"]

GDPR["GDPR Labels"]

HIPAA["HIPAA Labels"]

PCI["PCI Labels"]

Financial["Financial Services Labels"]

Protection["Encryption & Rights Management"]

DSPM["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Sentinel["Security Operations"]

Data --> Purview

Purview --> GDPR
Purview --> HIPAA
Purview --> PCI
Purview --> Financial

GDPR --> Protection
HIPAA --> Protection
PCI --> Protection
Financial --> Protection

Protection --> DSPM

DSPM --> Copilot

Copilot --> Sentinel
```

---

# 📊 Mermaid Diagram: Sensitivity Label Lifecycle

```mermaid
flowchart LR

Discover["Data Discovery"]

Classify["Classification"]

Label["Sensitivity Label Assignment"]

Protect["Protection Controls"]

Monitor["Monitoring"]

Govern["Governance"]

Discover --> Classify

Classify --> Label

Label --> Protect

Protect --> Monitor

Monitor --> Govern
```

---

# 📊 Mermaid Diagram: DSPM for AI & Copilot Governance Workflow

```mermaid
sequenceDiagram

participant Data
participant Purview
participant DSPM
participant Copilot
participant SecurityTeam

Data->>Purview: Classification Metadata

Purview->>DSPM: Exposure Analysis

DSPM->>Copilot: AI Risk Assessment

Copilot-->>DSPM: Data Access Evaluation

DSPM-->>SecurityTeam: AI Exposure Findings

SecurityTeam->>Purview: Governance Updates
```

---

# 📊 Mermaid Diagram: Global Regulatory Protection Framework

```mermaid
flowchart TB

Frameworks["Global Regulations"]

GDPR["GDPR"]

HIPAA["HIPAA"]

PCI["PCI-DSS"]

Financial["Financial Services"]

Labels["Sensitivity Labels"]

DLP["DLP Controls"]

Encryption["Encryption"]

Monitoring["Continuous Monitoring"]

Frameworks --> GDPR
Frameworks --> HIPAA
Frameworks --> PCI
Frameworks --> Financial

GDPR --> Labels
HIPAA --> Labels
PCI --> Labels
Financial --> Labels

Labels --> DLP

DLP --> Encryption

Encryption --> Monitoring
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview Information Protection

https://learn.microsoft.com/purview/information-protection

## Sensitivity Labels

https://learn.microsoft.com/purview/sensitivity-labels

## Auto-Labeling Policies

https://learn.microsoft.com/purview/apply-sensitivity-label-automatically

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Compliance Manager

https://learn.microsoft.com/purview/compliance-manager

## Data Loss Prevention

https://learn.microsoft.com/purview/dlp-learn-about-dlp

## Insider Risk Management

https://learn.microsoft.com/purview/insider-risk-management

---

# 🎓 Skills Validated

✅ Global Sensitivity Label Architecture

✅ Microsoft Purview Information Protection

✅ GDPR Data Protection

✅ HIPAA Data Protection

✅ PCI-DSS Data Security Controls

✅ Financial Services Governance

✅ Sensitivity Label Design

✅ DSPM for AI

✅ Microsoft 365 Copilot Governance

✅ Regulatory Compliance Architecture

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design global information protection architectures using Microsoft Purview Sensitivity Labels, encryption controls, DLP policies, DSPM for AI, and Microsoft 365 Copilot governance. A successful sensitivity labeling strategy ensures data remains classified, protected, monitored, and governed regardless of where it resides or how it is accessed.

Key concepts reinforced include:

- Sensitivity Label Architecture
- GDPR Protection Controls
- HIPAA Information Security
- PCI-DSS Data Protection
- Financial Services Data Governance
- Microsoft Purview Information Protection
- DSPM for AI
- Microsoft 365 Copilot Security
- Data Governance
- Regulatory Compliance

Completing this lab provides practical experience with enterprise information protection architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Data Security Architect, Compliance Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> In modern enterprises, classification is the foundation of every data protection strategy. Organizations cannot effectively govern, protect, or secure data they do not understand. Sensitivity labels transform raw information into security-aware assets that can automatically inherit encryption, retention, governance, compliance, and AI protection controls. As Microsoft 365 Copilot and AI-powered applications continue to evolve, Security Architects must ensure classification becomes the language through which security, compliance, governance, and AI systems understand the value and sensitivity of enterprise data. The future of data protection is not simply blocking access, but intelligently governing how data is discovered, classified, consumed, and protected throughout its lifecycle.
