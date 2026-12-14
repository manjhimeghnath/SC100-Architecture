# 🔐 Lab 35: Auto-Labeling at Scale
### Designing Enterprise-Scale Automated Data Classification Using Sensitive Information Types (SITs), AI-Driven Classification, and Microsoft Purview Information Protection

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Manual data classification is no longer sufficient in modern enterprises where data is continuously created, shared, processed, and consumed across Microsoft 365, cloud applications, AI platforms, DevSecOps pipelines, and business ecosystems.

As organizations adopt Microsoft 365 Copilot, AI-powered applications, data lakes, collaboration platforms, and cloud-native development environments, the ability to automatically discover and classify sensitive information becomes a foundational security requirement.

Microsoft Purview Information Protection provides scalable auto-labeling capabilities that leverage Sensitive Information Types (SITs), trainable classifiers, machine learning, and policy automation to classify and protect data without relying solely on user actions.

This hands-on lab focuses on designing and implementing an enterprise-grade **Auto-Labeling at Scale Architecture** using:

- Microsoft Purview Information Protection
- Sensitive Information Types (SITs)
- Classification Accuracy Optimization
- Auto-Labeling Policies
- Trainable Classifiers
- DSPM for AI
- Microsoft 365 Copilot Protection
- DevSecOps Data Governance
- Data Lifecycle Controls
- Compliance Automation

By completing this lab, you will gain practical experience implementing large-scale data classification architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), enterprise data governance requirements, and AI-era security strategies.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise Auto-Labeling Architectures

✅ Create and Customize Sensitive Information Types (SITs)

✅ Improve Classification Accuracy

✅ Configure Auto-Labeling Policies

✅ Deploy Trainable Classifiers

✅ Protect Microsoft 365 Copilot Data Access

✅ Implement DSPM and DSPM for AI Controls

✅ Reduce Data Oversharing Risks

✅ Automate Regulatory Compliance Controls

✅ Support DevSecOps Data Governance Initiatives

✅ Align Data Protection Programs with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Data Protection | Auto-Labeling |
| Information Protection | Sensitivity Labels |
| Data Discovery | Sensitive Information Types |
| Compliance | Automated Classification |
| AI Security | DSPM for AI |
| Microsoft Purview | Information Protection |
| DevSecOps | Secure Data Governance |
| Security Architecture | Enterprise Data Classification |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview | Information Protection Platform |
| Sensitive Information Types (SITs) | Sensitive Data Detection |
| Auto-Labeling Policies | Automated Classification |
| Trainable Classifiers | AI-Based Classification |
| Sensitivity Labels | Data Protection |
| DSPM | Data Exposure Visibility |
| DSPM for AI | AI Data Governance |
| Microsoft 365 Copilot | AI Productivity Protection |
| Compliance Manager | Regulatory Mapping |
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
- Compliance Manager
- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft 365 Copilot

## Recommended Lab Environment

- Exchange Online
- SharePoint Online
- Microsoft Teams
- OneDrive for Business
- Azure Storage
- DevSecOps Repository (GitHub/Azure DevOps)

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Information Protection Concepts
- Sensitivity Label Concepts
- Data Governance Principles
- AI Security Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation manages data across:

### Microsoft 365

- Emails
- Teams Chats
- SharePoint Documents
- OneDrive Files

### Business Applications

- CRM Systems
- HR Platforms
- Financial Systems

### Cloud-Native Platforms

- DevSecOps Pipelines
- Azure Platforms
- AI Workloads

The organization requires:

- Automated Classification
- Consistent Labeling
- Reduced Human Error
- AI Data Governance
- Regulatory Compliance
- Copilot Readiness
- Large-Scale Data Protection

As a Microsoft Security Architect, your responsibility is to design and validate an Auto-Labeling Architecture capable of protecting enterprise data at scale.

---

# 🏛️ Auto-Labeling at Scale Architecture

```text
                     Enterprise Data Sources
                                  │

      ┌───────────────────────────┼───────────────────────────┐

      ▼                           ▼                           ▼

 Microsoft 365            Business Applications       DevSecOps Platforms

                                  │

                                  ▼

                     Microsoft Purview

                                  │

             ┌────────────────────┼────────────────────┐

             ▼                    ▼                    ▼

            SITs        Trainable Classifiers    Exact Match Rules

             │                    │                    │

             └────────────┬───────┴────────────┬──────┘

                          ▼

                Auto-Labeling Policies

                          ▼

                 Sensitivity Labels

                          ▼

             Protection • DLP • Encryption

                          ▼

                    DSPM for AI

                          ▼

               Microsoft 365 Copilot
```

---

# 🔬 Lab Exercise 1: Design Sensitive Information Types (SITs)

## Objective

Implement accurate detection of sensitive business data.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Built-In SITs

Examples:

```text
Credit Card Numbers

National IDs

Passport Numbers

Bank Accounts
```

---

## Step 3: Create Custom SITs

Examples:

```text
Customer IDs

Employee IDs

Contract Numbers

Project Codes
```

---

## Step 4: Validate Detection

Test against sample documents.

✅ Validation Check

Sensitive Information Types successfully detect target data.

---

# 🔬 Lab Exercise 2: Optimize Classification Accuracy

## Objective

Improve precision and reduce false positives.

---

## Step 1: Review Detection Confidence Levels

Analyze:

```text
Low Confidence

Medium Confidence

High Confidence
```

---

## Step 2: Fine-Tune SIT Definitions

Adjust:

- Keywords
- Confidence Thresholds
- Supporting Evidence

---

## Step 3: Test Data Samples

Validate:

- True Positives
- False Positives
- False Negatives

---

## Step 4: Review Results

Document accuracy improvements.

✅ Validation Check

Classification accuracy optimized.

---

# 🔬 Lab Exercise 3: Deploy Trainable Classifiers

## Objective

Classify content based on meaning rather than patterns alone.

---

## Step 1: Review Built-In Classifiers

Examples:

```text
Contracts

Resumes

Financial Documents

Source Code
```

---

## Step 2: Enable Relevant Classifiers

Apply to organizational content.

---

## Step 3: Validate Classification

Review classification outcomes.

---

## Step 4: Compare Results

Assess:

```text
Classifier Accuracy vs SIT Accuracy
```

✅ Validation Check

Trainable classifiers operational.

---

# 🔬 Lab Exercise 4: Configure Auto-Labeling Policies

## Objective

Automatically apply sensitivity labels.

---

## Step 1: Create Labeling Policy

Create:

```text
Auto-Label Confidential Data
```

---

## Step 2: Define Conditions

Examples:

```text
Contains Credit Card Data

Contains Employee Data

Contains Customer Information
```

---

## Step 3: Select Actions

Apply:

```text
Confidential Label

Encryption

Content Marking
```

---

## Step 4: Validate Deployment

Review labeled content.

✅ Validation Check

Auto-labeling successfully deployed.

---

# 🔬 Lab Exercise 5: Secure Microsoft 365 Copilot

## Objective

Ensure AI systems consume properly classified content.

---

## Step 1: Review Copilot Data Sources

Analyze:

- SharePoint
- Teams
- OneDrive
- Exchange

---

## Step 2: Validate Label Inheritance

Confirm:

```text
Sensitivity Labels Flow into Copilot Workloads
```

---

## Step 3: Review Exposure Risks

Analyze:

- Overshared Files
- Unclassified Content
- Excessive Permissions

---

## Step 4: Remediate Risks

Apply classification and governance controls.

✅ Validation Check

Copilot data governance improved.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI

## Objective

Identify classification and exposure gaps.

---

## Step 1: Open DSPM Dashboard

Review:

- Sensitive Data Exposure
- Risky Sharing
- Access Risks

---

## Step 2: Enable DSPM for AI

Analyze:

```text
AI Data Access Patterns
```

---

## Step 3: Identify Classification Gaps

Review:

- Unlabeled Data
- Underclassified Data
- Over-Shared Data

---

## Step 4: Validate Improvements

Reassess risk posture.

✅ Validation Check

DSPM controls helping improve protection coverage.

---

# 🔬 Lab Exercise 7: Enable Regulatory Auto-Labeling

## Objective

Align classification with regulatory requirements.

---

## Step 1: Create GDPR Auto-Labeling Policy

Protect:

```text
Personal Data
```

---

## Step 2: Create HIPAA Auto-Labeling Policy

Protect:

```text
Protected Health Information
```

---

## Step 3: Create PCI Auto-Labeling Policy

Protect:

```text
Payment Card Information
```

---

## Step 4: Validate Classification

Review compliance reporting.

✅ Validation Check

Regulatory auto-labeling operational.

---

# 🔬 Lab Exercise 8: Design Enterprise Auto-Classification Strategy

## Discovery Layer

Implement:

- Data Discovery
- SITs
- Content Analysis

---

## Classification Layer

Implement:

- Sensitivity Labels
- Auto-Labeling
- Trainable Classifiers

---

## Governance Layer

Implement:

- Retention Policies
- Compliance Controls
- Regulatory Policies

---

## AI Security Layer

Implement:

- DSPM
- DSPM for AI
- Copilot Governance

---

## Security Operations Layer

Implement:

- Microsoft Sentinel
- Compliance Reporting
- Investigation Workflows

✅ Validation Check

Enterprise Auto-Classification Architecture fully operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Compliance Center

```powershell
Connect-IPPSSession
```

---

## View Existing Sensitivity Labels

```powershell
Get-Label
```

---

## View Label Policies

```powershell
Get-LabelPolicy
```

---

## View Auto-Labeling Policies

```powershell
Get-AutoSensitivityLabelPolicy
```

---

## Create Auto-Labeling Policy

```powershell
New-AutoSensitivityLabelPolicy `
-Name "Auto-Label Confidential Data"
```

---

## Retrieve SIT Definitions

```powershell
Get-DlpSensitiveInformationType
```

---

## View Compliance Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## Export Compliance Data

```powershell
Get-ComplianceCase
```

---

# 💰 Cost Optimization Best Practices

## Classification Strategy

✅ Start with High-Risk Data

✅ Reuse Built-In SITs

✅ Standardize Label Taxonomy

✅ Prioritize Critical Business Records

---

## AI Governance

✅ Focus on High-Exposure Areas

✅ Continuously Review DSPM Findings

✅ Eliminate Excessive Permissions

✅ Evaluate Copilot Readiness Regularly

---

## Operational Efficiency

✅ Automate Labeling Wherever Possible

✅ Minimize Manual Classification

✅ Reuse Existing Compliance Controls

✅ Centralize Information Protection Policies

---

# 📸 Evidence Collection

## Screenshot 1

Sensitive Information Types Dashboard

```text
/docs/screenshots/lab35-sit-dashboard.png
```

---

## Screenshot 2

Custom SIT Configuration

```text
/docs/screenshots/lab35-custom-sit.png
```

---

## Screenshot 3

Classification Accuracy Testing

```text
/docs/screenshots/lab35-classification-accuracy.png
```

---

## Screenshot 4

Trainable Classifiers

```text
/docs/screenshots/lab35-trainable-classifiers.png
```

---

## Screenshot 5

Auto-Labeling Policy

```text
/docs/screenshots/lab35-auto-labeling-policy.png
```

---

## Screenshot 6

DSPM for AI Dashboard

```text
/docs/screenshots/lab35-dspm-ai.png
```

---

## Screenshot 7

Microsoft 365 Copilot Governance

```text
/docs/screenshots/lab35-copilot-governance.png
```

---

# 📊 Mermaid Diagram: Auto-Labeling at Scale Architecture

```mermaid
flowchart TB

Data["Enterprise Data Sources"]

Purview["Microsoft Purview"]

SITs["Sensitive Information Types"]

Classifiers["Trainable Classifiers"]

AutoLabel["Auto-Labeling Policies"]

Labels["Sensitivity Labels"]

Protection["Encryption & DLP"]

DSPM["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Sentinel["Microsoft Sentinel"]

Data --> Purview

Purview --> SITs
Purview --> Classifiers

SITs --> AutoLabel
Classifiers --> AutoLabel

AutoLabel --> Labels

Labels --> Protection

Protection --> DSPM

DSPM --> Copilot

Copilot --> Sentinel
```

---

# 📊 Mermaid Diagram: Classification Lifecycle Process Flow

```mermaid
flowchart LR

Discover["Discovery"]

Identify["Sensitive Data Identification"]

Analyze["Classification Analysis"]

Label["Apply Labels"]

Protect["Protection Controls"]

Govern["Governance & Compliance"]

Monitor["Continuous Monitoring"]

Discover --> Identify

Identify --> Analyze

Analyze --> Label

Label --> Protect

Protect --> Govern

Govern --> Monitor
```

---

# 📊 Mermaid Diagram: Auto-Labeling Decision Workflow

```mermaid
sequenceDiagram

participant Data
participant SIT
participant Classifier
participant Policy
participant Label
participant User

Data->>SIT: Pattern Evaluation

SIT->>Classifier: Content Analysis

Classifier->>Policy: Classification Match

Policy->>Label: Apply Label

Label-->>User: Protected Content Available
```

---

# 📊 Mermaid Diagram: DSPM for AI & Copilot Protection Flow

```mermaid
flowchart TB

Data["Enterprise Data"]

Purview["Purview Classification"]

DSPM["DSPM"]

AI["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Risk["Exposure Assessment"]

Remediation["Access Remediation"]

Data --> Purview

Purview --> DSPM

DSPM --> AI

AI --> Copilot

Copilot --> Risk

Risk --> Remediation
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview Information Protection

https://learn.microsoft.com/purview/information-protection

## Auto-Labeling Policies

https://learn.microsoft.com/purview/apply-sensitivity-label-automatically

## Sensitive Information Types

https://learn.microsoft.com/purview/sit-sensitive-information-type-learn-about

## Trainable Classifiers

https://learn.microsoft.com/purview/trainable-classifiers-learn-about

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Compliance Manager

https://learn.microsoft.com/purview/compliance-manager

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Auto-Labeling Architecture

✅ Sensitive Information Types (SITs)

✅ Classification Accuracy Optimization

✅ Trainable Classifiers

✅ Sensitivity Labels

✅ Data Protection Automation

✅ DSPM Implementation

✅ DSPM for AI

✅ Microsoft 365 Copilot Governance

✅ Enterprise Information Protection

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design scalable automated data protection programs using Sensitive Information Types, trainable classifiers, auto-labeling policies, Microsoft Purview Information Protection, DSPM for AI, and Microsoft 365 Copilot governance controls. Effective classification at enterprise scale requires a balance between automation, accuracy, governance, and AI-aware protection.

Key concepts reinforced include:

- Auto-Labeling Architecture
- SIT Design
- Classification Accuracy
- Trainable Classifiers
- Sensitivity Labels
- Microsoft Purview Information Protection
- DSPM
- DSPM for AI
- Microsoft 365 Copilot Security
- Enterprise Data Governance

Completing this lab provides practical experience with enterprise-scale automated classification architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Information Protection Architect, Data Security Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Manual classification cannot scale to modern data estates, AI ecosystems, and cloud-native collaboration platforms. The future of information protection lies in intelligent automation where Sensitive Information Types, trainable classifiers, AI-powered analysis, and governance controls work together to classify content consistently and accurately. As Microsoft 365 Copilot and AI-powered applications continue to expand, Security Architects must ensure classification happens automatically, continuously, and contextually. Organizations that successfully automate classification gain stronger compliance, reduced data exposure, better AI governance, and significantly higher confidence in their enterprise data protection strategy.
