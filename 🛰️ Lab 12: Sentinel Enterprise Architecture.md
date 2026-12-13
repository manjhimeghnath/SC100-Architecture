# 🛰️ Lab 12: Sentinel Enterprise Architecture

### *Designing a Scalable Microsoft Sentinel Architecture for Enterprise SOC and MSSP Operations*

---

# 🎯 Lab Overview

Microsoft Sentinel is Microsoft's cloud-native Security Information and Event Management (SIEM) and Security Orchestration, Automation, and Response (SOAR) platform. Enterprise organizations and Managed Security Service Providers (MSSPs) rely on Sentinel to centralize threat detection, investigation, hunting, automation, and incident response across diverse environments.

This hands-on lab focuses on architecting a scalable Microsoft Sentinel deployment capable of supporting enterprise environments, multi-tenant monitoring, cross-workspace visibility, and MSSP operational models.

As a Microsoft Cybersecurity Architect, you will design and implement an enterprise-grade Sentinel architecture aligned with Zero Trust principles, Security Operations Center (SOC) best practices, and Microsoft's security reference architecture.

---

# 📘 Executive Summary

Modern enterprises operate across multiple Azure subscriptions, Microsoft 365 tenants, hybrid datacenters, multicloud environments, and distributed business units. Security teams require unified visibility, centralized threat detection, and scalable monitoring capabilities.

In this lab, you will design and validate a Microsoft Sentinel Enterprise Architecture that includes:

✅ Data Connectors

✅ Analytics Rules

✅ Multi-Tenant Monitoring

✅ MSSP Security Operations Model

✅ Cross-Workspace Visibility

✅ Centralized Threat Detection

✅ Security Automation & Orchestration

✅ Enterprise Governance

By the end of this lab, you will understand how to architect Microsoft Sentinel for large enterprises and Managed Security Service Providers (MSSPs).

---

# 🏢 Business Scenario

## Company Profile

Contoso Cyber Defense Services is an MSSP provider managing security operations for:

- Financial Institutions
- Healthcare Providers
- Retail Organizations
- Government Agencies

The company manages:

- 25+ Azure Tenants
- Microsoft 365 Environments
- Hybrid Infrastructure
- AWS Workloads
- Google Cloud Workloads
- Third-Party Security Products

The MSSP requires:

- Centralized Monitoring
- Multi-Tenant Visibility
- Automated Threat Detection
- Customer Segregation
- Scalable Architecture

As the Lead Security Architect, you will design the Sentinel Enterprise Architecture.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise Sentinel Architecture

✅ Configure Data Connectors

✅ Implement Analytics Rules

✅ Create Cross-Tenant Monitoring

✅ Build MSSP Monitoring Models

✅ Implement Security Automation

✅ Enable Threat Hunting

✅ Optimize Log Ingestion Strategy

✅ Secure Sentinel Workspaces

✅ Design Scalable SOC Operations

---

# 🧰 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Role
- Security Administrator Role
- Log Analytics Workspace

---

## Microsoft Sentinel

- Microsoft Sentinel Enabled
- Azure Monitor Enabled
- Log Analytics Workspace Available

---

## Microsoft Security Services

### Microsoft Defender XDR

- Enabled

### Microsoft Entra ID

- Identity Protection Enabled

### Defender for Cloud

- Defender CSPM Enabled

### Microsoft 365

- Microsoft 365 E5 Security (Recommended)

---

# 🏗️ Enterprise Sentinel Architecture

```mermaid
flowchart LR

Users --> M365[Microsoft 365]

Azure --> Sentinel

AWS --> Sentinel

GCP --> Sentinel

M365 --> Sentinel

DefenderXDR[Microsoft Defender XDR]
--> Sentinel

Sentinel --> Analytics[Analytics Rules]

Analytics --> Incidents[Incidents]

Incidents --> Automation[Automation Rules]

Automation --> SOC[Security Operations Center]

SOC --> MSSP[MSSP Monitoring]
```

---

# 🔌 Part 1: Data Connectors Architecture

## Objective

Implement data ingestion from multiple security and cloud platforms.

---

## Step 1: Deploy Microsoft Sentinel

Navigate:

```text
Azure Portal
→ Microsoft Sentinel
→ Create
```

Select:

- Subscription
- Resource Group
- Log Analytics Workspace

---

## Step 2: Configure Microsoft Native Connectors

Navigate:

```text
Microsoft Sentinel
→ Content Hub
→ Data Connectors
```

Enable:

- Microsoft Entra ID
- Microsoft Defender XDR
- Microsoft Defender for Cloud
- Office 365
- Microsoft Defender for Endpoint
- Microsoft Defender for Identity
- Microsoft Defender for Cloud Apps

---

## Step 3: Configure Infrastructure Connectors

Enable:

- Azure Activity Logs
- Azure Resource Logs
- Azure Firewall
- Azure Application Gateway
- Key Vault Logs

---

## Step 4: Configure Third-Party Connectors

Examples:

- Palo Alto Networks
- Cisco Secure Firewall
- Fortinet
- Check Point
- Zscaler
- CrowdStrike
- Splunk Forwarding

---

## Expected Results

✅ Security Data Ingested

✅ Connectors Validated

✅ Log Sources Centralized

---

# 📈 Part 2: Analytics Rules Architecture

## Objective

Create enterprise-grade threat detection capabilities.

---

## Step 1: Review Built-in Templates

Navigate:

```text
Microsoft Sentinel
→ Analytics
→ Rule Templates
```

Review:

- Identity Attacks
- Privilege Escalation
- Malware Detection
- Suspicious Sign-ins

---

## Step 2: Deploy Analytics Rules

Configure:

- Scheduled Rules
- Near Real-Time Rules
- Machine Learning Rules

---

## Step 3: Define Severity Mapping

| Incident Type | Severity |
|--------------|----------|
| Credential Theft | High |
| Ransomware | High |
| Malware Activity | Medium |
| Failed Logins | Low |
| Insider Threat | High |

---

## Step 4: Validate Incident Creation

Generate:

- Failed Sign-ins
- High-Risk User Activity
- Privileged Access Events

Verify incidents appear.

---

## Analytics Workflow

```mermaid
flowchart TD

Logs --> AnalyticsRules

AnalyticsRules --> Alert

Alert --> Incident

Incident --> Automation

Automation --> SOC
```

---

## Expected Results

✅ Analytics Rules Enabled

✅ Incidents Generated

✅ Detection Logic Validated

---

# 🌍 Part 3: Multi-Tenant Monitoring Architecture

## Objective

Monitor multiple customer tenants from a centralized security operations platform.

---

## Step 1: Configure Azure Lighthouse

Navigate:

```text
Azure Lighthouse
```

Enable:

- Delegated Resource Management
- Customer Tenant Access

---

## Step 2: Establish Cross-Tenant Access

Configure:

- Tenant Delegation
- RBAC Assignments
- Access Governance

---

## Step 3: Connect Customer Workspaces

Validate:

- Log Visibility
- Incident Visibility
- Security Dashboards

---

## Step 4: Implement Cross-Workspace Queries

Example Query:

```kusto
union workspace("CustomerA").SecurityEvent,
workspace("CustomerB").SecurityEvent
| summarize count() by Computer
```

---

## Multi-Tenant Monitoring Architecture

```mermaid
flowchart LR

TenantA --> SentinelSOC

TenantB --> SentinelSOC

TenantC --> SentinelSOC

TenantD --> SentinelSOC

SentinelSOC --> MSSPTeam[MSSP SOC Team]
```

---

## Expected Results

✅ Multiple Tenants Connected

✅ Cross-Tenant Monitoring Available

✅ Security Visibility Centralized

---

# 🏢 Part 4: MSSP Design Architecture

## Objective

Build a Microsoft Sentinel architecture suitable for MSSP operations.

---

## Step 1: Define MSSP Monitoring Model

Design:

- Shared SOC
- Dedicated Analyst Teams
- Customer Segregation

---

## Step 2: Implement Customer Segmentation

Separate:

- Workspaces
- Dashboards
- Incident Queues
- Reporting

---

## Step 3: Establish Security Operations Processes

Create:

- Incident Response Procedures
- Escalation Workflows
- Reporting Standards

---

## Step 4: Configure Sentinel Workbooks

Create dashboards for:

- Executive Reporting
- SOC Operations
- Customer Compliance
- SLA Measurements

---

## MSSP Design Architecture

```mermaid
flowchart TD

Customers --> MSSPWorkspace

MSSPWorkspace --> AnalyticsRules

AnalyticsRules --> Incidents

Incidents --> SOCAnalysts

SOCAnalysts --> Customers

SOCAnalysts --> Reports

Reports --> ExecutiveStakeholders
```

---

## Expected Results

✅ MSSP Architecture Designed

✅ Operations Model Defined

✅ Customer Segregation Validated

---

# 🤖 Part 5: Security Automation & SOAR

## Objective

Implement automated security response using Sentinel.

---

## Step 1: Configure Playbooks

Navigate:

```text
Microsoft Sentinel
→ Automation
→ Playbooks
```

Create:

- User Containment
- Alert Notifications
- Incident Escalation
- Ticket Creation

---

## Step 2: Configure Automation Rules

Examples:

| Incident Severity | Action |
|------------------|---------|
| High | Immediate Escalation |
| Medium | Analyst Assignment |
| Low | Notification |

---

## Step 3: Validate SOAR Operations

Verify:

- Trigger Execution
- Workflow Processing
- Incident Updates

---

## Automation Architecture

```mermaid
flowchart LR

Incident --> AutomationRule

AutomationRule --> Playbook

Playbook --> Teams

Playbook --> Email

Playbook --> ServiceNow

Playbook --> IncidentManagement
```

---

## Expected Results

✅ Automation Rules Configured

✅ Playbooks Validated

✅ Response Time Reduced

---

# 📊 Enterprise Monitoring Dashboard

| Security Area | Status |
|--------------|---------|
| Data Connectors | ⬜ |
| Analytics Rules | ⬜ |
| Multi-Tenant Monitoring | ⬜ |
| MSSP Integration | ⬜ |
| SOAR Automation | ⬜ |
| Threat Hunting | ⬜ |
| Workbooks | ⬜ |
| Cross-Workspace Visibility | ⬜ |

---

# 🤖 Automation Section (PowerShell)

## Connect Azure

```powershell
Connect-AzAccount
```

---

## List Sentinel Workspaces

```powershell
Get-AzOperationalInsightsWorkspace
```

---

## Review Sentinel Solutions

```powershell
Get-AzSentinelAlertRule
```

---

## Review Analytics Rules

```powershell
Get-AzSentinelAlertRule
```

---

## Review Data Connectors

```powershell
Get-AzSecurityInsightsDataConnector
```

---

## Review Incidents

```powershell
Get-AzSecurityInsightsIncident
```

---

## Review Automation Rules

```powershell
Get-AzSecurityInsightsAutomationRule
```

---

## List Playbooks

```powershell
Get-AzLogicApp
```

---

## Export Sentinel Incidents

```powershell
Get-AzSecurityInsightsIncident |
Export-Csv .\SentinelIncidents.csv -NoTypeInformation
```

---

## Export Analytics Rules

```powershell
Get-AzSentinelAlertRule |
Export-Csv .\AnalyticsRules.csv -NoTypeInformation
```

---

# 🔎 Sample KQL Queries

## Top Security Incidents

```kusto
SecurityIncident
| summarize Count=count() by Severity
```

---

## Failed Password Activity

```kusto
SigninLogs
| where ResultType != 0
```

---

## High-Risk Users

```kusto
AADRiskyUsers
| project UserPrincipalName, RiskLevel
```

---

## Incident Trend Analysis

```kusto
SecurityIncident
| summarize Count=count() by bin(TimeGenerated, 7d)
```

---

## Cross-Workspace Query

```kusto
union workspace("Workspace1").SecurityEvent,
workspace("Workspace2").SecurityEvent
| summarize Count=count() by Computer
```

---

# 💰 Cost Optimization Best Practices

✅ Enable Basic Logs for Non-Critical Sources

✅ Use Data Collection Rules (DCRs)

✅ Filter Unnecessary Log Sources

✅ Configure Appropriate Retention Policies

✅ Archive Older Data

✅ Optimize Analytics Rule Frequency

✅ Use Workspace Transformations

✅ Monitor Daily Data Ingestion Costs

✅ Leverage Commitment Tiers for Large Deployments

✅ Use Separate Development and Production Workspaces

---

# 📸 Evidence Collection

Capture screenshots for:

## Screenshot 1

Sentinel Deployment Overview

---

## Screenshot 2

Configured Data Connectors

---

## Screenshot 3

Analytics Rules Dashboard

---

## Screenshot 4

Security Incidents

---

## Screenshot 5

Cross-Tenant Monitoring Dashboard

---

## Screenshot 6

Azure Lighthouse Configuration

---

## Screenshot 7

MSSP Operations Dashboard

---

## Screenshot 8

Sentinel Workbook

---

## Screenshot 9

Automation Rules

---

## Screenshot 10

Playbook Execution

---

## Screenshot 11

Threat Hunting Results

---

## Screenshot 12

Executive Security Dashboard

---

# ✅ Success Validation Checklist

| Validation Item | Status |
|-----------------|---------|
| Sentinel Deployed | ⬜ |
| Connectors Enabled | ⬜ |
| Analytics Rules Created | ⬜ |
| Incidents Generated | ⬜ |
| Multi-Tenant Monitoring Configured | ⬜ |
| Azure Lighthouse Enabled | ⬜ |
| MSSP Architecture Designed | ⬜ |
| Workbooks Deployed | ⬜ |
| Playbooks Validated | ⬜ |
| Threat Hunting Completed | ⬜ |

---

# 🎓 Architect Insights

## Data Connectors

Data quality directly impacts detection capability. Prioritize critical security telemetry first.

---

## Analytics Rules

Effective detection engineering balances visibility, detection accuracy, and false-positive reduction.

---

## Multi-Tenant Monitoring

Azure Lighthouse enables scalable monitoring across customer environments while maintaining security boundaries.

---

## MSSP Design

Successful MSSP architectures require customer segregation, operational scalability, and automation-first principles.

---

## Automation

SOAR integration significantly reduces Mean Time to Respond (MTTR) and analyst workload.

---

# 🛰️ Enterprise Sentinel Operations Lifecycle

```mermaid
flowchart LR

Collect[Collect Data]

Collect --> Analyze[Analytics Rules]

Analyze --> Detect[Threat Detection]

Detect --> Investigate[Investigation]

Investigate --> Respond[Response]

Respond --> Automate[Automation]

Automate --> Improve[Continuous Improvement]
```

---

# 📚 Microsoft Learning Resources

## Microsoft Sentinel Documentation

https://learn.microsoft.com/azure/sentinel/

---

## Microsoft Sentinel Architecture

https://learn.microsoft.com/azure/sentinel/architecture

---

## Azure Lighthouse

https://learn.microsoft.com/azure/lighthouse/

---

## Data Connectors

https://learn.microsoft.com/azure/sentinel/connect-data-sources

---

## Sentinel Automation

https://learn.microsoft.com/azure/sentinel/automation

---

## Sentinel Workbooks

https://learn.microsoft.com/azure/sentinel/monitor-your-data

---

## Microsoft Defender XDR

https://learn.microsoft.com/defender-xdr/

---

## Cybersecurity Reference Architecture

https://learn.microsoft.com/security/cybersecurity-reference-architecture/

---

# 🏁 Take Away from this Lab

In this lab, you designed and implemented a **Microsoft Sentinel Enterprise Architecture** capable of supporting large organizations and Managed Security Service Providers (MSSPs). You configured data connectors, designed analytics rules, implemented multi-tenant monitoring through Azure Lighthouse, established MSSP operational models, and deployed automation capabilities using Microsoft Sentinel's SIEM and SOAR features.

The lab demonstrated how Microsoft Sentinel serves as a centralized security operations platform capable of ingesting telemetry from Microsoft, hybrid, multicloud, and third-party security platforms while enabling enterprise-scale monitoring, threat detection, response automation, and compliance reporting.

> **Key Architect Lesson:** Enterprise SOC success depends not only on security monitoring but on the architecture behind it. A well-designed Sentinel deployment combines scalable data ingestion, detection engineering, automation, multitenant governance, and operational maturity to deliver an efficient and resilient security operations capability.
