# 🔐 Lab 28: Defender for Cloud Architecture
### Building Enterprise Cloud Security Posture Management (CSPM) and Cloud Workload Protection (CWPP) with Microsoft Defender for Cloud

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

As organizations accelerate cloud adoption, maintaining visibility into security risks, compliance gaps, misconfigurations, and workload vulnerabilities becomes increasingly challenging. Microsoft Defender for Cloud provides a unified cloud-native application protection platform (CNAPP) that combines Cloud Security Posture Management (CSPM) and Cloud Workload Protection Platform (CWPP) capabilities across hybrid and multi-cloud environments.

This hands-on lab focuses on designing and implementing an enterprise-grade **Defender for Cloud Architecture** using:

- Cloud Security Posture Management (CSPM)
- Cloud Workload Protection Platform (CWPP)
- Secure Score
- Security Recommendations
- Regulatory Compliance
- Risk Prioritization
- Attack Path Analysis
- Security Posture Management
- Hybrid and Multi-Cloud Security

By completing this lab, you will gain practical experience implementing proactive cloud security controls while aligning architecture with Microsoft Cybersecurity Architect Expert (SC-100) requirements.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Understand Defender for Cloud Architecture

✅ Implement Cloud Security Posture Management (CSPM)

✅ Implement Cloud Workload Protection (CWPP)

✅ Analyze Security Recommendations

✅ Improve Secure Score

✅ Monitor Security Posture

✅ Implement Regulatory Compliance Controls

✅ Investigate Attack Paths

✅ Protect Hybrid and Multi-Cloud Resources

✅ Integrate Defender for Cloud with Microsoft Sentinel

✅ Align cloud security architecture with SC-100 objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| CSPM | Cloud Security Posture Management |
| CWPP | Workload Protection |
| Cloud Security | Security Baselines |
| Risk Management | Recommendation Remediation |
| Governance | Compliance Management |
| Threat Protection | Attack Path Analysis |
| Monitoring | Security Visibility |
| Security Operations | Sentinel Integration |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Defender for Cloud | Central Security Platform |
| Secure Score | Security Measurement |
| CSPM | Cloud Security Governance |
| CWPP | Workload Protection |
| Regulatory Compliance | Compliance Monitoring |
| Defender for Servers | Server Protection |
| Defender for Storage | Storage Security |
| Defender for SQL | Database Protection |
| Azure Monitor | Visibility & Monitoring |
| Microsoft Sentinel | Security Analytics |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Access
- Security Administrator Access

## Required Services

- Microsoft Defender for Cloud
- Microsoft Defender Plans
- Azure Monitor
- Log Analytics Workspace
- Microsoft Sentinel

## Recommended Lab Environment

- Azure Virtual Machines
- Storage Accounts
- Azure SQL Database
- Key Vault
- Hybrid Servers (Optional)
- Azure Arc-enabled Resources

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Azure Administration Basics
- Security Operations Concepts
- Cloud Security Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation has adopted a hybrid cloud strategy consisting of:

- Azure Workloads
- Hybrid Servers
- Azure SQL Databases
- Storage Services
- Azure Key Vault
- Containerized Applications
- Multi-Cloud Resources

The organization requires:

- Continuous Security Posture Assessment
- Regulatory Compliance Monitoring
- Workload Protection
- Risk Prioritization
- Threat Detection
- Centralized Visibility

As a Microsoft Security Architect, your responsibility is to design and validate a robust Defender for Cloud architecture capable of protecting enterprise cloud environments.

---

# 🏛️ Defender for Cloud Enterprise Architecture

```text
                     Microsoft Defender for Cloud
                                      │
             ┌────────────────────────┼────────────────────────┐
             │                        │                        │

             ▼                        ▼                        ▼

          CSPM                     CWPP                 Compliance

             │                        │                        │

             ▼                        ▼                        ▼

     Secure Score           Workload Protection       Regulatory Controls

             │                        │                        │

     Recommendations       Threat Detection         Compliance Assessment

             │                        │                        │

             └──────────────┬─────────┴───────────────┘
                            │

                            ▼

                   Microsoft Sentinel

                            │

                            ▼

                      SOC Operations
```

---

# 🔬 Lab Exercise 1: Enable Microsoft Defender for Cloud

## Objective

Deploy Defender for Cloud and establish security posture visibility.

---

## Step 1: Open Defender for Cloud

Navigate:

```text
Azure Portal
```

Open:

```text
Microsoft Defender for Cloud
```

---

## Step 2: Review Initial Secure Score

Navigate:

```text
Secure Score
```

Review:

- Current Score
- Improvement Opportunities
- Security Controls

---

## Step 3: Enable Defender Plans

Enable:

- Defender for Servers
- Defender for Storage
- Defender for SQL
- Defender for Containers
- Defender for Key Vault

---

## Step 4: Validate Deployment

Verify:

```text
Environment Coverage
```

✅ Validation Check

Defender for Cloud is operational.

---

# 🔬 Lab Exercise 2: Implement Cloud Security Posture Management (CSPM)

## Objective

Continuously evaluate cloud security posture.

---

## Step 1: Review Security Recommendations

Navigate:

```text
Recommendations
```

Review:

- Critical
- High
- Medium
- Low

Severity findings.

---

## Step 2: Analyze Misconfigurations

Identify:

- Open Management Ports
- Missing MFA
- Weak Encryption
- Public Exposure

---

## Step 3: Prioritize Risk Reduction

Focus on:

```text
High Impact Recommendations
```

---

## Step 4: Review Security Controls

Evaluate:

- Identity Controls
- Network Controls
- Data Controls

✅ Validation Check

CSPM recommendations identified and prioritized.

---

# 🔬 Lab Exercise 3: Configure Cloud Workload Protection (CWPP)

## Objective

Protect workloads against threats.

---

## Step 1: Enable Defender for Servers

Review:

```text
Endpoint Protection
```

---

## Step 2: Enable Vulnerability Assessment

Configure:

```text
Integrated Vulnerability Scanner
```

---

## Step 3: Review Vulnerabilities

Identify:

- Missing Patches
- Unsupported Software
- Security Weaknesses

---

## Step 4: Validate Protection

Review:

```text
Workload Protection Dashboard
```

✅ Validation Check

CWPP capabilities actively protect workloads.

---

# 🔬 Lab Exercise 4: Improve Secure Score

## Objective

Increase overall security posture.

---

## Step 1: Open Secure Score

Review:

```text
Security Control Categories
```

---

## Step 2: Implement Recommendations

Examples:

- Enable MFA
- Restrict Network Access
- Turn on Encryption
- Enable Defender Plans

---

## Step 3: Measure Improvement

Compare:

```text
Before Score

↓

After Score
```

---

## Step 4: Document Findings

Record:

- Improvements
- Risks Mitigated
- Remaining Actions

✅ Validation Check

Secure Score increases successfully.

---

# 🔬 Lab Exercise 5: Analyze Attack Paths

## Objective

Identify potential paths attackers may exploit.

---

## Step 1: Open Attack Path Analysis

Navigate:

```text
Attack Paths
```

---

## Step 2: Review Findings

Identify:

- Exposure Paths
- Privilege Escalation Risks
- Resource Relationships

---

## Step 3: Prioritize Remediation

Address:

```text
Critical Attack Paths
```

---

## Step 4: Validate Risk Reduction

Re-run analysis after remediation.

✅ Validation Check

Attack paths reduced successfully.

---

# 🔬 Lab Exercise 6: Implement Regulatory Compliance Monitoring

## Objective

Evaluate compliance posture.

---

## Step 1: Open Regulatory Compliance

Review frameworks:

- ISO 27001
- NIST
- CIS
- PCI-DSS

---

## Step 2: Evaluate Controls

Review:

- Passed Controls
- Failed Controls
- Improvement Areas

---

## Step 3: Investigate Non-Compliance

Identify:

- Missing Controls
- Misconfigurations
- Weak Security Settings

---

## Step 4: Validate Compliance Progress

Review compliance score.

✅ Validation Check

Compliance visibility established.

---

# 🔬 Lab Exercise 7: Enable Security Monitoring

## Step 1: Configure Log Analytics

Deploy:

```text
Security-LAW
```

---

## Step 2: Connect Defender for Cloud

Enable data collection.

---

## Step 3: Integrate Microsoft Sentinel

Connect:

- Defender for Cloud
- Azure Activity Logs
- Defender Alerts

---

## Step 4: Review Security Events

Monitor:

- Alerts
- Recommendations
- Incidents
- Threat Detections

✅ Validation Check

SOC visibility established.

---

# 🔬 Lab Exercise 8: Design Enterprise Security Posture Architecture

## CSPM Layer

Implement:

- Secure Score
- Recommendations
- Compliance Monitoring

---

## CWPP Layer

Implement:

- Defender for Servers
- Defender for SQL
- Defender for Storage

---

## Governance Layer

Implement:

- Azure Policies
- Security Standards
- Compliance Controls

---

## Monitoring Layer

Implement:

- Sentinel
- Azure Monitor
- Log Analytics

✅ Validation Check

Enterprise Defender for Cloud architecture successfully deployed.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## View Secure Score

```powershell
Get-AzSecuritySecureScore
```

---

## View Secure Score Controls

```powershell
Get-AzSecuritySecureScoreControl
```

---

## Enable Defender for Servers

```powershell
Set-AzSecurityPricing `
-Name VirtualMachines `
-PricingTier Standard
```

---

## Enable Defender for SQL

```powershell
Set-AzSecurityPricing `
-Name SqlServers `
-PricingTier Standard
```

---

## Enable Defender for Storage

```powershell
Set-AzSecurityPricing `
-Name StorageAccounts `
-PricingTier Standard
```

---

## Retrieve Security Recommendations

```powershell
Get-AzSecurityTask
```

---

## Retrieve Regulatory Compliance Status

```powershell
Get-AzSecurityRegulatoryComplianceStandard
```

---

## Create Log Analytics Workspace

```powershell
New-AzOperationalInsightsWorkspace `
-ResourceGroupName Security-RG `
-Name Security-LAW `
-Location SoutheastAsia `
-Sku PerGB2018
```

---

# 💰 Cost Optimization Best Practices

## Defender Plans

✅ Enable plans only where required

✅ Continuously review protected resources

✅ Remove unused workloads

✅ Right-size security coverage

---

## Monitoring Optimization

✅ Configure retention policies

✅ Use Data Collection Rules

✅ Archive historical logs

✅ Monitor ingestion costs

---

## Governance

✅ Prioritize high-impact recommendations

✅ Focus remediation on critical findings

✅ Regularly review Secure Score trends

---

# 📸 Evidence Collection

## Screenshot 1

Defender for Cloud Dashboard

```text
/docs/screenshots/lab28-defender-dashboard.png
```

---

## Screenshot 2

Secure Score Overview

```text
/docs/screenshots/lab28-secure-score.png
```

---

## Screenshot 3

Security Recommendations

```text
/docs/screenshots/lab28-recommendations.png
```

---

## Screenshot 4

Cloud Workload Protection

```text
/docs/screenshots/lab28-cwpp.png
```

---

## Screenshot 5

Attack Path Analysis

```text
/docs/screenshots/lab28-attack-path.png
```

---

## Screenshot 6

Regulatory Compliance Dashboard

```text
/docs/screenshots/lab28-compliance.png
```

---

## Screenshot 7

Microsoft Sentinel Integration

```text
/docs/screenshots/lab28-sentinel-integration.png
```

---

# 📊 Mermaid Diagram: Defender for Cloud Enterprise Architecture

```mermaid
flowchart TB

Resources[Azure & Hybrid Resources]

CSPM[CSPM]

CWPP[CWPP]

SecureScore[Secure Score]

Recommendations[Recommendations]

Compliance[Regulatory Compliance]

AttackPaths[Attack Path Analysis]

Sentinel[Microsoft Sentinel]

SOC[Security Operations Center]

Resources --> CSPM
Resources --> CWPP

CSPM --> SecureScore
CSPM --> Recommendations
CSPM --> Compliance

CWPP --> AttackPaths

SecureScore --> Sentinel
Recommendations --> Sentinel
Compliance --> Sentinel
AttackPaths --> Sentinel

Sentinel --> SOC
```

---

# 📊 Mermaid Diagram: CSPM Remediation Process Flow

```mermaid
flowchart LR

Resource[Cloud Resource]

Assessment[Security Assessment]

Recommendation[Recommendation Generated]

Remediation[Remediation Action]

Rescan[Continuous Reassessment]

SecureScore[Improved Secure Score]

Resource --> Assessment

Assessment --> Recommendation

Recommendation --> Remediation

Remediation --> Rescan

Rescan --> SecureScore
```

---

# 📊 Mermaid Diagram: CWPP Threat Protection Workflow

```mermaid
sequenceDiagram

participant Workload
participant Defender
participant VulnerabilityAssessment
participant ThreatDetection
participant Sentinel
participant Analyst

Workload->>Defender: Resource Monitoring

Defender->>VulnerabilityAssessment: Assess Vulnerabilities

VulnerabilityAssessment-->>Defender: Risk Findings

Defender->>ThreatDetection: Continuous Threat Analysis

ThreatDetection-->>Sentinel: Generate Alert

Sentinel-->>Analyst: Security Incident

Analyst->>Workload: Investigate & Respond
```

---

# 📊 Mermaid Diagram: Security Posture Improvement Lifecycle

```mermaid
flowchart TB

Assess[Assess]

Identify[Identify Risks]

Prioritize[Prioritize Recommendations]

Remediate[Implement Fixes]

Validate[Validate Results]

Monitor[Continuous Monitoring]

Assess --> Identify
Identify --> Prioritize
Prioritize --> Remediate
Remediate --> Validate
Validate --> Monitor
Monitor --> Assess
```

---

# 📚 Microsoft Learn Resources

## Microsoft Defender for Cloud

https://learn.microsoft.com/azure/defender-for-cloud/

## Cloud Security Posture Management

https://learn.microsoft.com/azure/defender-for-cloud/concept-cloud-security-posture-management

## Cloud Workload Protection

https://learn.microsoft.com/azure/defender-for-cloud/concept-defender-for-cloud-workload-protections

## Secure Score

https://learn.microsoft.com/azure/defender-for-cloud/secure-score-security-controls

## Regulatory Compliance

https://learn.microsoft.com/azure/defender-for-cloud/regulatory-compliance-dashboard

## Attack Path Analysis

https://learn.microsoft.com/azure/defender-for-cloud/concept-attack-path

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Zero Trust Architecture

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Defender for Cloud Architecture

✅ Cloud Security Posture Management (CSPM)

✅ Cloud Workload Protection Platform (CWPP)

✅ Secure Score Optimization

✅ Security Recommendation Management

✅ Regulatory Compliance Monitoring

✅ Attack Path Analysis

✅ Hybrid & Multi-Cloud Security

✅ Security Operations Integration

✅ Enterprise Security Posture Management

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects use Microsoft Defender for Cloud to continuously assess, protect, govern, and improve enterprise cloud security. By combining CSPM and CWPP capabilities, organizations can proactively identify risks, strengthen security posture, improve compliance, protect workloads, and provide Security Operations teams with actionable visibility.

Key concepts reinforced include:

- Cloud Security Posture Management (CSPM)
- Cloud Workload Protection (CWPP)
- Secure Score Improvement
- Recommendation-Driven Remediation
- Regulatory Compliance Monitoring
- Attack Path Analysis
- Threat Protection
- Security Monitoring & Analytics

Completing this lab provides practical experience with one of the most important cloud security governance and protection platforms expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and enterprise cloud security consultant.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Traditional security programs often focus on reacting to incidents after they occur. Modern Security Architects shift left by continuously assessing posture, identifying misconfigurations before attackers exploit them, and reducing risk proactively. Microsoft Defender for Cloud enables architects to move beyond simple monitoring and adopt a risk-driven security strategy where posture management, workload protection, compliance, and threat detection work together as a unified cloud security architecture. Secure environments are not achieved through a single control, but through continuous assessment, remediation, validation, and improvement.
