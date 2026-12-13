# 🛡️ Lab 11: SOC Architecture Design using Defender XDR & Sentinel

### *Designing a Modern Security Operations Center (SOC) with Microsoft Defender XDR, Microsoft Sentinel, MITRE ATT&CK, and Detection Engineering*

---

# 📘 Executive Summary

Modern cyberattacks have become increasingly sophisticated, requiring organizations to move beyond traditional Security Information and Event Management (SIEM) platforms toward integrated Extended Detection and Response (XDR) and cloud-native Security Operations Centers (SOCs).

This lab focuses on designing an enterprise-scale SOC architecture using **Microsoft Defender XDR** and **Microsoft Sentinel**. You will explore the differences between XDR and SIEM, assess SOC maturity models, map detections to the MITRE ATT&CK framework, evaluate detection coverage, and build a security operations architecture aligned with Zero Trust and Microsoft's Security Operations best practices.

By completing this lab, you will gain Microsoft Cybersecurity Architect Expert-level knowledge for designing, assessing, and optimizing enterprise SOC environments using Microsoft Security technologies.

---

# 🎯 Lab Objectives

By the end of this lab, you will be able to:

✅ Understand SIEM and XDR architectural differences

✅ Design a modern SOC architecture

✅ Assess SOC maturity levels

✅ Integrate Microsoft Defender XDR with Microsoft Sentinel

✅ Implement MITRE ATT&CK-based detection strategies

✅ Evaluate Detection Coverage

✅ Create Detection Engineering Workflows

✅ Build Incident Investigation Processes

✅ Design Threat Hunting Capabilities

✅ Architect an enterprise-scale Microsoft Security Operations Platform

---

# 🏗️ SOC Reference Architecture

```mermaid
flowchart LR

A[Users]

B[Endpoints]
C[Identity]
D[Email]
E[Cloud Apps]

B --> F[Microsoft Defender XDR]
C --> F
D --> F
E --> F

F --> G[Unified Incidents]

G --> H[Microsoft Sentinel]

H --> I[Analytics Rules]
H --> J[Threat Hunting]
H --> K[Automation Rules]
H --> L[SOAR Playbooks]

I --> M[SOC Analysts]
J --> M
K --> M
L --> M

M --> N[Incident Response]
```

---

# 🔍 SOC Design Principles

| Security Function | Primary Platform |
|------------------|------------------|
| Detection | Defender XDR |
| Correlation | Sentinel |
| Investigation | Defender XDR |
| Threat Hunting | Sentinel |
| Automation | Sentinel SOAR |
| Identity Protection | Microsoft Entra |
| Endpoint Security | Defender for Endpoint |
| Email Security | Defender for Office 365 |
| Cloud Security | Defender for Cloud |

---

# 🧰 Prerequisites

## Azure Requirements

- Azure Subscription
- Security Administrator Role
- Sentinel Contributor Role
- Global Reader or Security Reader Role

---

## Microsoft Security Requirements

### Microsoft Sentinel

- Log Analytics Workspace
- Sentinel Enabled

### Microsoft Defender XDR

- Defender for Endpoint
- Defender for Identity
- Defender for Office 365
- Defender for Cloud Apps

### Microsoft Entra ID

- Identity Protection
- Conditional Access

---

## Recommended Knowledge

- SIEM Fundamentals
- Security Operations Concepts
- MITRE ATT&CK Framework
- KQL Basics
- Incident Response Concepts

---

# 🧪 Lab Scenario

Contoso Corporation is modernizing its Security Operations Center.

Current Challenges:

- Multiple monitoring tools
- Alert fatigue
- Lack of threat visibility
- Inconsistent incident response
- Limited automation

The organization wants to implement:

- Defender XDR
- Microsoft Sentinel
- MITRE ATT&CK Mapping
- Detection Coverage Analysis
- Automated Incident Response
- Threat Hunting Capabilities

As the Security Architect, your responsibility is to design and validate the new SOC architecture.

---

# 🚀 Lab Part 1: Understanding XDR vs SIEM

---

## What is SIEM?

Security Information and Event Management collects, stores, correlates, and analyzes logs from multiple data sources.

### SIEM Capabilities

- Log Collection
- Log Retention
- Correlation
- Reporting
- Compliance

---

## What is XDR?

Extended Detection and Response provides integrated threat detection, investigation, and response across security domains.

### XDR Capabilities

- Cross-Domain Correlation
- Automated Investigation
- Threat Response
- Incident Correlation
- Attack Chain Visibility

---

## XDR vs SIEM Comparison

| Capability | SIEM | XDR |
|------------|------|------|
| Log Collection | ✅ | ✅ |
| Threat Detection | ✅ | ✅ |
| Endpoint Visibility | Limited | Extensive |
| Automated Response | Limited | Advanced |
| Attack Correlation | Medium | High |
| Threat Investigation | Medium | Advanced |
| Threat Hunting | Advanced | Supported |
| SOAR Integration | Yes | Yes |

---

### Architecture Perspective

```mermaid
flowchart TB

A[Security Data Sources]

A --> B[SIEM]

A --> C[XDR]

B --> D[Correlation]

C --> E[Detection + Response]

D --> F[SOC]

E --> F
```

---

# 🚀 Lab Part 2: Design SOC Maturity Model

---

## SOC Maturity Levels

| Level | Description |
|---------|------------|
| Level 1 | Reactive Monitoring |
| Level 2 | Detection and Investigation |
| Level 3 | Threat Intelligence Integration |
| Level 4 | Automation and Orchestration |
| Level 5 | Predictive Security Operations |

---

## Current State Assessment

Evaluate:

- Incident Response Processes
- Detection Coverage
- Automation Capabilities
- Threat Intelligence Usage
- Staffing Model

---

## Target State Assessment

Define:

✅ Automated Incident Response

✅ Threat Intelligence Integration

✅ MITRE Mapping

✅ Automated Playbooks

✅ Continuous Threat Hunting

---

### SOC Maturity Journey

```mermaid
flowchart LR

A[Reactive SOC]

--> B[Managed SOC]

--> C[Intelligence Driven SOC]

--> D[Automated SOC]

--> E[Predictive SOC]
```

---

# 🚀 Lab Part 3: Integrate Defender XDR & Sentinel

---

## Step 1: Open Microsoft Sentinel

Navigate:

```text
Azure Portal
→ Microsoft Sentinel
```

---

## Step 2: Review Data Connectors

Navigate:

```text
Microsoft Sentinel
→ Content Hub
→ Data Connectors
```

Enable:

- Microsoft Defender XDR
- Entra ID
- Microsoft 365
- Defender for Cloud

---

## Step 3: Validate Data Ingestion

Verify:

```text
Sentinel
→ Logs
```

Review:

- Security Events
- Incidents
- Alerts
- User Activities

---

### Expected Outcome

✅ Defender XDR Connected

✅ Security Data Ingested

✅ Incidents Visible

---

# 🚀 Lab Part 4: MITRE ATT&CK Mapping

---

## Why MITRE ATT&CK?

Provides:

- Standardized Threat Modeling
- Detection Alignment
- Adversary Emulation
- Threat Analysis

---

## Common Tactics

| Tactic | Description |
|----------|------------|
| Initial Access | Entry Point |
| Execution | Code Execution |
| Persistence | Maintain Access |
| Privilege Escalation | Gain Privileges |
| Defense Evasion | Avoid Detection |
| Credential Access | Obtain Credentials |
| Discovery | Environment Enumeration |
| Lateral Movement | Spread in Environment |
| Exfiltration | Data Theft |

---

## Review Sentinel MITRE Coverage

Navigate:

```text
Microsoft Sentinel
→ Threat Management
→ MITRE ATT&CK
```

Review:

- Technique Coverage
- Analytics Mapping
- Detection Gaps

---

### MITRE Mapping Workflow

```mermaid
flowchart LR

A[Threat]

--> B[MITRE Tactic]

--> C[MITRE Technique]

--> D[Detection Rule]

--> E[Incident]
```

---

# 🚀 Lab Part 5: Detection Coverage Analysis

---

## Step 1: Inventory Existing Detections

Review:

- Analytics Rules
- Defender Alerts
- Hunting Queries

---

## Step 2: Map Detections to MITRE

Example:

| Detection | MITRE Technique |
|------------|----------------|
| Failed Sign-In | Credential Access |
| PowerShell Abuse | Execution |
| Account Lockout | Credential Access |
| Data Download | Exfiltration |

---

## Step 3: Identify Detection Gaps

Evaluate:

- Uncovered Tactics
- Missing Data Sources
- Weak Correlations

---

### Detection Coverage Model

```mermaid
flowchart TD

A[MITRE ATT&CK]

--> B[Mapped Detection]

--> C[Analytics Rule]

--> D[Incident Generation]

--> E[SOC Response]
```

---

# 🚀 Lab Part 6: Detection Engineering

---

## Create Custom Analytics Rules

Navigate:

```text
Microsoft Sentinel
→ Analytics
→ Create Rule
```

---

## Example Scenario

Detect:

- Multiple Failed Logins
- Privilege Escalation
- Impossible Travel
- Suspicious PowerShell

---

## Sample KQL Detection

```kusto
SigninLogs
| summarize FailedAttempts=count() by UserPrincipalName
| where FailedAttempts > 10
```

---

### Expected Outcome

✅ Detection Logic Created

✅ Alerts Generated

✅ Coverage Improved

---

# 🚀 Lab Part 7: Threat Hunting Architecture

---

## Sentinel Hunting Queries

Navigate:

```text
Microsoft Sentinel
→ Hunting
```

---

## Threat Hunting Areas

### Identity Threats

- Password Spray
- Impossible Travel
- Privilege Escalation

### Endpoint Threats

- Malware
- Ransomware
- Suspicious PowerShell

### Cloud Threats

- Unauthorized Access
- Data Exfiltration
- Excessive Permissions

---

### Threat Hunting Workflow

```mermaid
flowchart LR

A[Threat Intelligence]

--> B[Hypothesis]

--> C[Hunting Query]

--> D[Investigation]

--> E[Detection Creation]
```

---

# 🚀 Lab Part 8: SOC Automation & SOAR

---

## Automation Components

- Incidents
- Playbooks
- Logic Apps
- Automation Rules

---

## Sample Response Workflow

```mermaid
flowchart TD

A[Alert Generated]

--> B[Analytics Rule]

--> C[Incident Created]

--> D[Playbook]

--> E[Notify Analyst]

--> F[Contain Threat]
```

---

## Example Use Cases

### High-Risk User

Actions:

- Disable Account
- Notify Analyst
- Create Ticket

### Malware Detection

Actions:

- Isolate Device
- Trigger Investigation
- Create Incident

---

# 🚀 Lab Part 9: SOC Architecture Validation

---

## Validate SOC Components

### Detection

✅ Operational

### Investigation

✅ Operational

### Threat Hunting

✅ Operational

### Automation

✅ Operational

### Reporting

✅ Operational

### MITRE Coverage

✅ Assessed

---

## Security Architect Review

| Area | Status |
|---------|---------|
| XDR Integration | ✅ |
| Sentinel Deployment | ✅ |
| MITRE Coverage | ✅ |
| Automation | ✅ |
| Detection Engineering | ✅ |
| Threat Hunting | ✅ |

---

# 🤖 Automation Section (PowerShell)

---

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## List Sentinel Solutions

```powershell
Get-AzOperationalInsightsWorkspace
```

---

## Retrieve Security Incidents

```powershell
Get-AzSentinelIncident
```

---

## View Analytics Rules

```powershell
Get-AzSentinelAlertRule
```

---

## Review Data Connectors

```powershell
Get-AzSentinelDataConnector
```

---

## Export Incidents

```powershell
Get-AzSentinelIncident |
Export-Csv SentinelIncidents.csv -NoTypeInformation
```

---

## Retrieve Defender Recommendations

```powershell
Get-AzSecurityTask
```

---

## Export Security Findings

```powershell
Get-AzSecurityTask |
Export-Csv SecurityFindings.csv -NoTypeInformation
```

---

## Export Azure Security Inventory

```powershell
Get-AzResource |
Export-Csv SecurityInventory.csv -NoTypeInformation
```

---

## Retrieve Secure Score

```powershell
Get-AzSecuritySecureScore
```

---

# 💰 Cost Optimization Best Practices

✅ Use a Single Log Analytics Workspace

✅ Configure Data Retention Appropriately

✅ Use Basic Logs Where Applicable

✅ Ingest Only Required Data Sources

✅ Use Built-In Analytics Before Creating Custom Rules

✅ Reuse Existing Defender XDR Licensing

✅ Optimize Log Collection Policies

✅ Monitor Sentinel Data Ingestion Costs

✅ Remove Unused Connectors

✅ Use Scheduled Threat Hunting Queries

---

# 📸 Evidence Collection

Capture screenshots of:

## Screenshot 1

Defender XDR Portal Overview

---

## Screenshot 2

Microsoft Sentinel Dashboard

---

## Screenshot 3

Defender XDR Data Connector

---

## Screenshot 4

SOC Architecture Diagram

---

## Screenshot 5

MITRE ATT&CK Coverage

---

## Screenshot 6

Analytics Rules

---

## Screenshot 7

Threat Hunting Queries

---

## Screenshot 8

Sentinel Incidents

---

## Screenshot 9

Automation Rules

---

## Screenshot 10

SOC Maturity Assessment

---

# 📊 Success Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Defender XDR Integrated | ⬜ |
| Sentinel Configured | ⬜ |
| Analytics Rules Validated | ⬜ |
| MITRE Mapping Completed | ⬜ |
| Threat Hunting Operational | ⬜ |
| Detection Coverage Assessed | ⬜ |
| SOAR Playbooks Reviewed | ⬜ |
| Incident Workflow Validated | ⬜ |
| Automation Tested | ⬜ |
| SOC Architecture Approved | ⬜ |

---

# 🎓 Cybersecurity Architect Design Principles

## Assume Breach

Design detections assuming attackers are already present.

---

## Defense in Depth

Protect:

- Identity
- Endpoint
- Network
- Applications
- Data

---

## Visibility First

You cannot defend what you cannot detect.

---

## Detection as Code

Treat detections as continuously evolving security content.

---

## MITRE-Based Security Operations

Map detections and incidents to adversary techniques.

---

## Automate Where Possible

Reduce analyst fatigue through orchestration and automation.

---

# 📚 Further Learning Resources

## Microsoft Defender XDR

https://learn.microsoft.com/defender-xdr/

---

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

## MITRE ATT&CK Framework

https://attack.mitre.org/

---

## Defender for Endpoint

https://learn.microsoft.com/microsoft-365/security/defender-endpoint/

---

## Microsoft Security Operations Analyst

https://learn.microsoft.com/training/security/

---

## Kusto Query Language (KQL)

https://learn.microsoft.com/azure/data-explorer/kusto/query/

---

## Zero Trust Security Framework

https://learn.microsoft.com/security/zero-trust/

---

# 🏁 Take Away from this Lab

This lab demonstrated how a modern Security Operations Center can be architected using **Microsoft Defender XDR** and **Microsoft Sentinel** to achieve comprehensive threat detection, investigation, response, threat hunting, and automation capabilities.

You learned how to compare SIEM and XDR architectures, assess SOC maturity levels, map detections to the MITRE ATT&CK framework, evaluate detection coverage, develop detection engineering strategies, and design automated SOC workflows that align with Microsoft Security best practices.

> **Key Architect Lesson:** A successful SOC is not defined by the number of alerts it receives but by its ability to detect, investigate, prioritize, and respond to threats efficiently. Microsoft Defender XDR and Sentinel together form a unified security operations platform that delivers visibility, intelligence, automation, and resilience across the entire enterprise attack surface.

---

## 📌 Lab Metadata

| Property | Value |
|-----------|--------|
| Lab Number | 11 |
| Domain | Security Operations Center (SOC) Architecture |
| Architect Focus | Defender XDR & Sentinel Design |
| Skill Level | Microsoft Cybersecurity Architect Expert (SC-100) |
| Estimated Duration | 3–4 Hours |
| Security Platforms | Microsoft Defender XDR, Microsoft Sentinel |
| Security Frameworks | MITRE ATT&CK, Zero Trust |
| Repository Track | Microsoft Security Architect Expert Labs |
| Primary Outcome | Enterprise SOC Architecture Design |
