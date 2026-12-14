# 🔐 Lab 37: Endpoint DLP Architecture
### Designing Enterprise Endpoint Data Loss Prevention for USB, Browser, Printing, Microsoft 365 Copilot, and AI-Aware Data Protection

<p align="center">

![Azure](https://img.shields.io/badge/Microsoft-Purview%20Endpoint%20DLP-0078D4?style=for-the-badge&logo=Microsoft)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Zero%20Trust-Endpoint%20Data%20Protection-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

As organizations increasingly embrace hybrid work, cloud collaboration, AI-powered productivity tools, and Bring Your Own Device (BYOD) strategies, data protection can no longer be limited to cloud services alone. Sensitive business data now travels across user endpoints, browsers, removable storage devices, printers, and AI-assisted workflows.

Modern attackers frequently target endpoints because they represent the final control point before data leaves the organization. Insider threats, accidental disclosures, unmanaged transfers, unauthorized printing, browser uploads, and AI-assisted data misuse all pose substantial risks to enterprise security.

Microsoft Purview Endpoint Data Loss Prevention (Endpoint DLP) extends data protection directly to Windows endpoints, enabling organizations to monitor and control sensitive information regardless of where it is accessed or how it is used.

This hands-on lab focuses on designing and implementing an enterprise-grade **Endpoint DLP Architecture** using:

- Microsoft Purview Endpoint DLP
- USB Device Controls
- Browser-Based Data Protection
- Printing Restrictions
- Microsoft Defender for Endpoint
- Microsoft 365 Copilot Governance
- DSPM for AI
- Insider Risk Management
- Data Exfiltration Prevention
- Zero Trust Data Security

By completing this lab, you will gain practical experience implementing endpoint data protection architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), Microsoft Purview Data Security, AI Governance, and Zero Trust strategies.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise Endpoint DLP Architectures

✅ Configure USB Storage Controls

✅ Implement Browser-Based DLP Controls

✅ Configure Printing Restrictions

✅ Protect Sensitive Data on Endpoints

✅ Enable Endpoint DLP Monitoring

✅ Integrate Endpoint DLP with Microsoft Defender for Endpoint

✅ Implement DSPM and DSPM for AI Controls

✅ Protect Microsoft 365 Copilot Data Access

✅ Reduce Insider Risk and Data Exfiltration

✅ Align Endpoint Data Protection with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Endpoint Security | Endpoint DLP |
| Data Protection | USB Controls |
| Browser Security | Web Upload Protection |
| Information Protection | Purview DLP |
| Insider Risk | Data Exfiltration Prevention |
| AI Security | DSPM for AI |
| Microsoft 365 | Copilot Governance |
| Security Architecture | Endpoint Data Security |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Purview Endpoint DLP | Endpoint Data Protection |
| Microsoft Defender for Endpoint | Endpoint Security Platform |
| Microsoft Purview Information Protection | Classification & Labeling |
| Browser Controls | Upload & Sharing Protection |
| USB Controls | Removable Media Protection |
| Printing Restrictions | Physical Data Protection |
| DSPM | Sensitive Data Visibility |
| DSPM for AI | AI Exposure Identification |
| Microsoft 365 Copilot | AI Productivity Governance |
| Microsoft Sentinel | Security Monitoring |

---

# 📋 Prerequisites

## Microsoft Requirements

- Microsoft 365 E5
- Microsoft Purview
- Microsoft Defender for Endpoint
- Microsoft Entra ID P2

## Required Services

- Microsoft Purview Endpoint DLP
- Microsoft Defender for Endpoint
- DSPM
- DSPM for AI
- Microsoft Sentinel
- Microsoft 365 Copilot

## Recommended Lab Environment

- Windows 11 Enterprise Device
- Microsoft Edge
- SharePoint Online
- OneDrive for Business
- Microsoft Teams
- Microsoft 365 Copilot

## Knowledge Requirements

- Microsoft Purview Fundamentals
- Endpoint Security Basics
- Information Protection Concepts
- AI Governance Concepts
- Insider Risk Management

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a hybrid workforce where employees regularly use:

### Endpoints

- Corporate Laptops
- Managed Devices
- Remote Workstations

### Collaboration Platforms

- Microsoft Teams
- SharePoint Online
- OneDrive
- Exchange Online

### AI Platforms

- Microsoft 365 Copilot
- AI-Assisted Knowledge Systems

The organization requires:

- USB Data Transfer Controls
- Browser Upload Protection
- Printing Restrictions
- Endpoint Monitoring
- Insider Risk Mitigation
- AI Governance Controls
- Data Exfiltration Prevention

As a Microsoft Security Architect, your responsibility is to design and validate a robust Endpoint DLP Architecture that protects business-critical information at the point of use.

---

# 🏛️ Enterprise Endpoint DLP Architecture

```text
                     Enterprise Users
                              │

                              ▼

              Microsoft Purview Information Protection

                              │

                              ▼

                  Sensitivity Labels & SITs

                              │

                              ▼

                  Microsoft Purview Endpoint DLP

                              │

      ┌──────────────┬──────────────┬──────────────┐

      ▼              ▼              ▼

 USB Controls   Browser Controls   Print Controls

      │              │              │

      └──────────────┼──────────────┘

                     ▼

         Microsoft Defender for Endpoint

                     ▼

                 DSPM for AI

                     ▼

            Microsoft 365 Copilot

                     ▼

             Microsoft Sentinel
```

---

# 🔬 Lab Exercise 1: Design Endpoint DLP Strategy

## Objective

Create a Zero Trust endpoint data protection framework.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Data Protection Requirements

Identify:

- Sensitive Data
- Regulated Content
- Intellectual Property
- AI Accessible Content

---

## Step 3: Define Protection Scope

Include:

```text
Endpoints

USB Devices

Browsers

Printers

AI Services
```

---

## Step 4: Define Security Objectives

Document:

- Data Protection Goals
- Compliance Requirements
- Insider Risk Controls

✅ Validation Check

Endpoint DLP strategy established.

---

# 🔬 Lab Exercise 2: Configure USB Controls

## Objective

Prevent unauthorized transfer of sensitive information.

---

## Step 1: Create Endpoint DLP Policy

Create:

```text
USB Device Protection Policy
```

---

## Step 2: Configure Detection Rules

Protect:

```text
Confidential Data

Financial Records

Personal Information
```

---

## Step 3: Configure Actions

Apply:

- Audit
- Block
- User Justification
- User Override (Optional)

---

## Step 4: Validate USB Restrictions

Attempt file transfer to USB storage.

✅ Validation Check

USB exfiltration controls operational.

---

# 🔬 Lab Exercise 3: Configure Browser Controls

## Objective

Prevent sensitive data uploads to unauthorized websites.

---

## Step 1: Integrate with Microsoft Edge

Validate:

```text
Microsoft Edge + Endpoint DLP Integration
```

---

## Step 2: Configure Browser Restrictions

Protect against uploads to:

```text
Personal Storage Sites

Unapproved SaaS Platforms

External Web Services
```

---

## Step 3: Create DLP Rules

Monitor:

- Upload Attempts
- Copy/Paste Actions
- Data Sharing Events

---

## Step 4: Validate Controls

Attempt file upload.

✅ Validation Check

Browser protection controls operational.

---

# 🔬 Lab Exercise 4: Configure Printing Restrictions

## Objective

Prevent unauthorized printing of sensitive information.

---

## Step 1: Create Print Control Policy

Create:

```text
Restricted Printing Policy
```

---

## Step 2: Protect Sensitive Data

Block printing of:

```text
Highly Confidential Documents

Financial Records

PII
```

---

## Step 3: Configure User Notifications

Enable:

```text
Policy Tips
```

---

## Step 4: Validate Policy

Attempt to print protected documents.

✅ Validation Check

Printing controls operational.

---

# 🔬 Lab Exercise 5: Enable Endpoint Monitoring

## Objective

Gain visibility into user activities involving sensitive information.

---

## Step 1: Open Activity Explorer

Navigate:

```text
Microsoft Purview
```

---

## Step 2: Review Activities

Monitor:

- USB Transfers
- Printing Attempts
- Browser Uploads
- File Access

---

## Step 3: Review DLP Alerts

Analyze activity reports.

---

## Step 4: Validate Monitoring

Confirm activity visibility.

✅ Validation Check

Endpoint DLP monitoring operational.

---

# 🔬 Lab Exercise 6: Enable DSPM and DSPM for AI

## Objective

Identify endpoint-related data exposure risks.

---

## Step 1: Review DSPM Dashboard

Analyze:

- Overshared Files
- Sensitive Content Access
- High-Risk Repositories

---

## Step 2: Enable DSPM for AI

Review:

```text
Copilot Exposure Analysis
```

---

## Step 3: Assess Endpoint Risks

Identify:

- Unprotected Content
- Misclassified Data
- Excessive Access

---

## Step 4: Validate Findings

Review recommendations.

✅ Validation Check

DSPM controls operational.

---

# 🔬 Lab Exercise 7: Secure Microsoft 365 Copilot Endpoints

## Objective

Ensure Copilot respects endpoint and information protection policies.

---

## Step 1: Review Copilot Data Sources

Analyze:

- SharePoint
- OneDrive
- Teams
- Exchange

---

## Step 2: Review Label Coverage

Verify:

```text
Sensitive Information is Appropriately Protected
```

---

## Step 3: Validate Data Accessibility

Ensure Copilot inherits access controls.

---

## Step 4: Review AI Exposure Risks

Analyze:

- Oversharing
- Data Exposure
- Risk Findings

✅ Validation Check

Copilot endpoint governance operational.

---

# 🔬 Lab Exercise 8: Design Enterprise Endpoint DLP Governance

## Discovery Layer

Implement:

- Data Discovery
- Data Identification
- Exposure Visibility

---

## Protection Layer

Implement:

- USB Controls
- Browser Controls
- Printing Restrictions

---

## Security Layer

Implement:

- Defender for Endpoint
- Endpoint DLP
- Sensitivity Labels

---

## AI Governance Layer

Implement:

- DSPM
- DSPM for AI
- Copilot Protection

---

## Monitoring Layer

Implement:

- Activity Explorer
- Sentinel
- Incident Reporting

✅ Validation Check

Enterprise Endpoint DLP Architecture fully operational.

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

## Retrieve Endpoint DLP Policies

```powershell
Get-DlpCompliancePolicy | Format-Table Name,Mode
```

---

## Retrieve Sensitive Information Types

```powershell
Get-DlpSensitiveInformationType
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## Retrieve Device Information

```powershell
Get-MgDevice
```

---

## Export Compliance Reports

```powershell
Get-ComplianceCase
```

---

## Review Audit Activities

```powershell
Search-UnifiedAuditLog
```

---

# 💰 Cost Optimization Best Practices

## Endpoint DLP Deployment

✅ Pilot Policies Before Production Rollout

✅ Focus on High-Risk User Groups

✅ Prioritize Critical Data Types

✅ Use Built-In SITs Where Possible

---

## Security Operations

✅ Reduce Excessive Alerting

✅ Tune DLP Policies Regularly

✅ Review User Overrides

✅ Optimize Monitoring Scope

---

## AI Governance Optimization

✅ Validate Copilot Readiness

✅ Continuously Review DSPM Findings

✅ Reduce Oversharing Risks

✅ Apply Least Privilege Access

---

# 📸 Evidence Collection

## Screenshot 1

Endpoint DLP Dashboard

```text
/docs/screenshots/lab37-endpoint-dlp-dashboard.png
```

---

## Screenshot 2

USB Device Control Policy

```text
/docs/screenshots/lab37-usb-controls.png
```

---

## Screenshot 3

Browser Protection Policy

```text
/docs/screenshots/lab37-browser-controls.png
```

---

## Screenshot 4

Printing Restriction Policy

```text
/docs/screenshots/lab37-print-controls.png
```

---

## Screenshot 5

Activity Explorer Events

```text
/docs/screenshots/lab37-activity-explorer.png
```

---

## Screenshot 6

DSPM for AI Dashboard

```text
/docs/screenshots/lab37-dspm-ai.png
```

---

## Screenshot 7

Microsoft 365 Copilot Governance

```text
/docs/screenshots/lab37-copilot-endpoint-governance.png
```

---

# 📊 Mermaid Diagram: Enterprise Endpoint DLP Architecture

```mermaid
flowchart TB

User["Enterprise User"]

Purview["Microsoft Purview"]

Labels["Sensitivity Labels"]

EndpointDLP["Endpoint DLP"]

USB["USB Controls"]

Browser["Browser Controls"]

Print["Printing Restrictions"]

MDE["Microsoft Defender for Endpoint"]

DSPM["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Sentinel["Microsoft Sentinel"]

User --> Purview

Purview --> Labels

Labels --> EndpointDLP

EndpointDLP --> USB
EndpointDLP --> Browser
EndpointDLP --> Print

USB --> MDE
Browser --> MDE
Print --> MDE

MDE --> DSPM

DSPM --> Copilot

Copilot --> Sentinel
```

---

# 📊 Mermaid Diagram: Endpoint DLP Evaluation Workflow

```mermaid
flowchart LR

UserAction["User Action"]

Inspect["Content Inspection"]

Classify["Classification Evaluation"]

Policy["DLP Policy Evaluation"]

Decision["Allow / Warn / Block"]

Log["Event Logging"]

Monitor["Continuous Monitoring"]

UserAction --> Inspect

Inspect --> Classify

Classify --> Policy

Policy --> Decision

Decision --> Log

Log --> Monitor
```

---

# 📊 Mermaid Diagram: USB and Browser Data Exfiltration Protection Flow

```mermaid
sequenceDiagram

participant User
participant EndpointDLP
participant Label
participant PolicyEngine
participant SecurityTeam

User->>EndpointDLP: Copy to USB / Upload via Browser

EndpointDLP->>Label: Check Data Classification

Label->>PolicyEngine: Evaluate DLP Policy

PolicyEngine-->>EndpointDLP: Allow / Warn / Block

EndpointDLP-->>User: Enforcement Action

EndpointDLP-->>SecurityTeam: Alert & Activity Event
```

---

# 📊 Mermaid Diagram: DSPM for AI & Copilot Endpoint Governance

```mermaid
flowchart TB

Data["Sensitive Content"]

Labels["Sensitivity Labels"]

Endpoint["Protected Endpoint"]

DSPM["DSPM"]

AI["DSPM for AI"]

Copilot["Microsoft 365 Copilot"]

Risk["Risk Assessment"]

Remediation["Governance Remediation"]

Data --> Labels

Labels --> Endpoint

Endpoint --> DSPM

DSPM --> AI

AI --> Copilot

Copilot --> Risk

Risk --> Remediation
```

---

# 📚 Microsoft Learn Resources

## Microsoft Purview Endpoint DLP

https://learn.microsoft.com/purview/endpoint-dlp-learn-about

## Endpoint Data Loss Prevention

https://learn.microsoft.com/purview/endpoint-dlp-using

## Activity Explorer

https://learn.microsoft.com/purview/data-classification-activity-explorer

## Microsoft Defender for Endpoint

https://learn.microsoft.com/defender-endpoint/

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security

https://learn.microsoft.com/microsoft-365-copilot/

## Insider Risk Management

https://learn.microsoft.com/purview/insider-risk-management

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Endpoint DLP Architecture

✅ USB Device Controls

✅ Browser Data Protection

✅ Printing Restrictions

✅ Microsoft Purview Endpoint DLP

✅ Microsoft Defender for Endpoint Integration

✅ DSPM

✅ DSPM for AI

✅ Microsoft 365 Copilot Governance

✅ Enterprise Data Exfiltration Prevention

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise endpoint data protection architectures using Microsoft Purview Endpoint DLP, Microsoft Defender for Endpoint, Microsoft 365 Copilot governance, DSPM for AI, and Zero Trust data protection principles. Endpoint security has become a critical component of modern data governance because endpoints often represent the final enforcement point before sensitive information leaves organizational control.

Key concepts reinforced include:

- Endpoint DLP Architecture
- USB Security Controls
- Browser-Based Protection
- Printing Restrictions
- Microsoft Purview Endpoint DLP
- Microsoft Defender for Endpoint
- DSPM
- DSPM for AI
- Microsoft 365 Copilot Security
- Data Exfiltration Prevention

Completing this lab provides practical experience with enterprise endpoint data security architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Data Security Architect, Endpoint Security Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Data protection must extend to the point where users interact with data. Even the strongest cloud security controls can be bypassed if sensitive information can be copied to USB devices, uploaded through browsers, printed without restriction, or accessed through unmanaged workflows. Modern Security Architects must design endpoint protection strategies that combine Microsoft Purview Endpoint DLP, Microsoft Defender for Endpoint, sensitivity labels, DSPM for AI, and Microsoft 365 Copilot governance into a unified Zero Trust data security model. The future of endpoint security is not device-centric protection, but data-centric protection that follows the information wherever it travels and however it is used.
