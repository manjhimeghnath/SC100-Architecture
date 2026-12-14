# 🔐 Lab 32: Infrastructure Incident Response
### Designing Enterprise Incident Response, Breach Containment, Recovery Architecture, and Crisis Management for Modern Hybrid, Multi-Cloud, and AI-Powered Environments

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Cybersecurity incidents are no longer a matter of "if" but "when." Modern organizations must be prepared to rapidly detect, contain, investigate, recover, and learn from cyberattacks that target infrastructure, applications, identities, cloud resources, AI systems, and sensitive data.

As a Microsoft Cybersecurity Architect and Security Evangelist, designing a comprehensive Infrastructure Incident Response Architecture is critical to ensuring business resilience, operational continuity, regulatory compliance, and stakeholder confidence.

This hands-on lab focuses on designing and implementing an enterprise-grade **Infrastructure Incident Response Architecture** using:

- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Defender for Cloud
- Microsoft Purview
- Microsoft 365 Copilot Security Scenarios
- Data Security Posture Management (DSPM)
- Breach Containment Strategies
- Recovery Design Frameworks
- Crisis Management Processes
- Zero Trust Incident Response

By completing this lab, you will gain practical experience designing response workflows, containment strategies, recovery architectures, executive communication processes, and Security Operations capabilities aligned with Microsoft Cybersecurity Architect Expert (SC-100) expectations.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Infrastructure Incident Response Architectures

✅ Implement Breach Containment Strategies

✅ Design Recovery and Business Resilience Models

✅ Utilize Microsoft Sentinel for Incident Coordination

✅ Investigate Infrastructure Security Incidents

✅ Leverage Microsoft Defender XDR Capabilities

✅ Protect Data using Microsoft Purview

✅ Apply DSPM principles during incident response

✅ Build Crisis Management Processes

✅ Integrate Security Operations and Executive Response

✅ Align Incident Response Programs with SC-100 objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Incident Response | Incident Handling |
| Security Operations | Microsoft Sentinel |
| Threat Detection | Defender XDR |
| Cyber Resilience | Recovery Design |
| Data Security | Microsoft Purview |
| AI Security | Copilot Security Governance |
| Governance | Crisis Management |
| Security Architecture | Enterprise Response Framework |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Sentinel | SIEM & Incident Coordination |
| Microsoft Defender XDR | Threat Detection & Response |
| Microsoft Defender for Cloud | Cloud Incident Visibility |
| Microsoft Purview | Data Discovery & Protection |
| DSPM for AI | Data Exposure Identification |
| Microsoft 365 Copilot | Productivity & Investigation Support |
| Logic Apps | Automated Response |
| Azure Backup | Recovery Support |
| Azure Site Recovery | Business Continuity |
| Executive Crisis Team | Strategic Decision Making |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Security Administrator Permissions
- Sentinel Contributor Permissions

## Microsoft Security Requirements

- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Defender for Cloud
- Microsoft Purview
- Microsoft 365 Copilot
- Microsoft Entra ID P2

## Recommended Lab Environment

- Azure Virtual Machines
- Hybrid Servers
- Microsoft 365 Tenant
- Defender XDR Enabled
- Sentinel Workspace
- Purview Portal

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Microsoft Security Fundamentals
- Security Operations Concepts
- Cloud Security Basics
- Zero Trust Architecture

---

# 🏢 Enterprise Scenario

Contoso Corporation experiences a sophisticated cyberattack targeting:

- Azure Infrastructure
- Active Directory Identities
- Business Applications
- Microsoft 365 Data
- AI-Assisted Workflows
- Critical Business Records

The organization requires:

- Rapid Detection
- Effective Containment
- Executive Decision Making
- Secure Recovery
- Data Risk Visibility
- Regulatory Reporting
- Security Operations Coordination

As a Microsoft Security Architect, your responsibility is to design and validate a robust incident response strategy capable of protecting business operations during major cybersecurity incidents.

---

# 🏛️ Infrastructure Incident Response Architecture

```text
                     Security Alert

                            │

                            ▼

              Microsoft Defender XDR

                            │

                            ▼

                 Microsoft Sentinel

                            │

     ┌──────────────┬──────────────┬──────────────┐

     ▼              ▼              ▼

Containment    Investigation    Escalation

     │              │              │

     ▼              ▼              ▼

Purview DSPM   Security Team   Crisis Team

     │              │              │

     └──────────────┴──────────────┘

                    ▼

            Recovery Activities

                    ▼

          Business Operations

                    ▼

             Lessons Learned
```

---

# 🔬 Lab Exercise 1: Detect and Validate Security Incidents

## Objective

Identify incidents using Microsoft Security tools and validate severity.

---

## Step 1: Open Microsoft Sentinel

Navigate:

```text
Microsoft Sentinel
```

Review:

```text
Incidents
```

---

## Step 2: Review Security Alerts

Analyze:

- High Severity Incidents
- Identity Alerts
- Infrastructure Alerts
- Cloud Security Alerts

---

## Step 3: Correlate Events

Investigate:

- User Activity
- Endpoint Activity
- Cloud Activity
- Data Access

---

## Step 4: Classify Incident

Determine:

```text
Low

Medium

High

Critical
```

✅ Validation Check

Security incident successfully identified and classified.

---

# 🔬 Lab Exercise 2: Implement Breach Containment

## Objective

Limit attacker movement and reduce impact.

---

## Step 1: Isolate Affected Systems

Examples:

```text
Compromised VM

Compromised User

Compromised Endpoint
```

---

## Step 2: Disable Unauthorized Access

Actions:

- Disable Accounts
- Revoke Sessions
- Block Malicious IPs

---

## Step 3: Apply Conditional Access Controls

Enforce:

```text
Require MFA

Block Risky Sign-ins
```

---

## Step 4: Validate Containment

Review:

- Access Logs
- Authentication Attempts
- Network Activity

✅ Validation Check

Threat propagation successfully contained.

---

# 🔬 Lab Exercise 3: Investigate Data Exposure Using Microsoft Purview

## Objective

Determine business impact and affected data.

---

## Step 1: Open Microsoft Purview

Navigate:

```text
Microsoft Purview Portal
```

---

## Step 2: Review Data Assets

Identify:

- Sensitive Data
- Regulated Data
- Business-Critical Information

---

## Step 3: Analyze DSPM Findings

Review:

- Overexposed Data
- Excessive Permissions
- Data Sharing Risks

---

## Step 4: Assess Impact

Determine:

```text
Potential Data Exposure
```

✅ Validation Check

Data exposure assessment completed.

---

# 🔬 Lab Exercise 4: Investigate AI and Microsoft 365 Copilot Risks

## Objective

Assess AI-related risks during incidents.

---

## Step 1: Review Copilot Data Access

Evaluate:

```text
Microsoft 365 Copilot Access Scope
```

---

## Step 2: Validate Permissions

Review:

- SharePoint Permissions
- OneDrive Access
- Teams Content Access

---

## Step 3: Review DSPM for AI Findings

Analyze:

- Overshared Data
- Sensitive Content Exposure
- AI Data Access Risks

---

## Step 4: Implement Remediation

Reduce unnecessary exposure.

✅ Validation Check

AI-related risks identified and mitigated.

---

# 🔬 Lab Exercise 5: Execute Recovery Design

## Objective

Restore normal business operations securely.

---

## Step 1: Identify Recovery Scope

Assess:

```text
Infrastructure

Applications

Identities

Data
```

---

## Step 2: Restore Services

Use:

- Azure Backup
- Azure Site Recovery
- Infrastructure as Code

---

## Step 3: Validate Integrity

Verify:

- Authentication
- Applications
- Data Availability

---

## Step 4: Resume Operations

Coordinate with stakeholders.

✅ Validation Check

Business services restored successfully.

---

# 🔬 Lab Exercise 6: Implement Crisis Management Framework

## Objective

Coordinate organizational response activities.

---

## Step 1: Activate Crisis Team

Include:

```text
CISO

SOC Manager

Cloud Architect

Legal Team

Executive Sponsor
```

---

## Step 2: Establish Communication Plan

Coordinate:

- Internal Updates
- Executive Briefings
- Stakeholder Communications

---

## Step 3: Track Decisions

Document:

- Risks
- Actions
- Recovery Status

---

## Step 4: Validate Coordination

Ensure teams remain aligned.

✅ Validation Check

Crisis management procedures operational.

---

# 🔬 Lab Exercise 7: Enable Continuous Monitoring

## Step 1: Review Sentinel Dashboards

Analyze:

- Active Incidents
- Alerts
- Threat Intelligence

---

## Step 2: Automate Responses

Configure:

```text
Logic Apps Playbooks
```

---

## Step 3: Enable Advanced Hunting

Review:

- Identity Events
- Infrastructure Events
- Cloud Events

---

## Step 4: Validate Monitoring

Confirm new threats are detected.

✅ Validation Check

Continuous monitoring established.

---

# 🔬 Lab Exercise 8: Conduct Post-Incident Review

## Objective

Improve organizational resilience.

---

## Step 1: Document Timeline

Capture:

- Detection
- Containment
- Recovery

---

## Step 2: Identify Gaps

Review:

- Security Controls
- Policies
- Procedures

---

## Step 3: Create Improvement Plan

Implement:

- Additional Controls
- Training
- Automation

---

## Step 4: Measure Readiness

Conduct tabletop exercises.

✅ Validation Check

Lessons learned incorporated.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Review Sentinel Incidents

```powershell
Get-AzSentinelIncident
```

---

## Review Security Alerts

```powershell
Get-AzSecurityAlert
```

---

## Retrieve Secure Score

```powershell
Get-AzSecuritySecureScore
```

---

## Retrieve Recommendations

```powershell
Get-AzSecurityTask
```

---

## Review Defender Security Findings

```powershell
Get-AzSecurityAssessment
```

---

## List Risky Users

```powershell
Get-MgRiskyUser
```

---

## Review Sign-In Logs

```powershell
Get-MgAuditLogSignIn
```

---

## Launch Incident Query

```powershell
Search-AzGraph `
-Query "SecurityResources"
```

---

# 💰 Cost Optimization Best Practices

## Monitoring

✅ Retain Logs Based on Compliance Requirements

✅ Archive Older Security Logs

✅ Optimize Data Ingestion

✅ Prioritize High-Value Data Sources

---

## Security Operations

✅ Automate Repetitive Tasks

✅ Use Risk-Based Investigation

✅ Reduce Alert Fatigue

✅ Continuously Tune Analytics Rules

---

## Recovery Optimization

✅ Test Backups Regularly

✅ Automate Recovery Workflows

✅ Reduce Downtime Using Recovery Plans

---

# 📸 Evidence Collection

## Screenshot 1

Microsoft Sentinel Incident Dashboard

```text
/docs/screenshots/lab32-sentinel-incidents.png
```

---

## Screenshot 2

Defender XDR Investigation

```text
/docs/screenshots/lab32-defender-xdr.png
```

---

## Screenshot 3

Breach Containment Activities

```text
/docs/screenshots/lab32-containment.png
```

---

## Screenshot 4

Microsoft Purview Data Investigation

```text
/docs/screenshots/lab32-purview-investigation.png
```

---

## Screenshot 5

DSPM for AI Assessment

```text
/docs/screenshots/lab32-dspm-ai.png
```

---

## Screenshot 6

Recovery Dashboard

```text
/docs/screenshots/lab32-recovery.png
```

---

## Screenshot 7

Post-Incident Review Report

```text
/docs/screenshots/lab32-lessons-learned.png
```

---

# 📊 Mermaid Diagram: Infrastructure Incident Response Architecture

```mermaid
flowchart TB

Alert[Security Alert]

Defender[Microsoft Defender XDR]

Sentinel[Microsoft Sentinel]

Containment[Breach Containment]

Investigation[Investigation]

Purview[Microsoft Purview]

Recovery[Recovery Design]

Crisis[Crisis Management]

Lessons[Lessons Learned]

Alert --> Defender

Defender --> Sentinel

Sentinel --> Containment
Sentinel --> Investigation

Investigation --> Purview

Containment --> Recovery

Purview --> Recovery

Recovery --> Crisis

Crisis --> Lessons
```

---

# 📊 Mermaid Diagram: Incident Response Process Flow

```mermaid
flowchart LR

Detect[Detection]

Analyze[Analysis]

Contain[Containment]

Eradicate[Eradication]

Recover[Recovery]

Review[Post-Incident Review]

Detect --> Analyze

Analyze --> Contain

Contain --> Eradicate

Eradicate --> Recover

Recover --> Review
```

---

# 📊 Mermaid Diagram: Crisis Management Workflow

```mermaid
sequenceDiagram

participant SOC
participant IRTeam
participant Architect
participant ExecutiveTeam
participant BusinessUnits

SOC->>IRTeam: Security Incident

IRTeam->>Architect: Technical Assessment

Architect->>ExecutiveTeam: Risk Briefing

ExecutiveTeam->>BusinessUnits: Recovery Guidance

BusinessUnits->>IRTeam: Operational Status

IRTeam->>SOC: Incident Closure Recommendation
```

---

# 📊 Mermaid Diagram: Purview DSPM & AI Risk Investigation

```mermaid
flowchart TB

DataSources[Microsoft 365 Data Sources]

Purview[Microsoft Purview]

DSPM[DSPM for AI]

Copilot[Microsoft 365 Copilot]

RiskAnalysis[Risk Analysis]

Remediation[Exposure Reduction]

DataSources --> Purview

Purview --> DSPM

DSPM --> Copilot

Copilot --> RiskAnalysis

RiskAnalysis --> Remediation
```

---

# 📚 Microsoft Learn Resources

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Microsoft Defender XDR

https://learn.microsoft.com/defender-xdr/

## Microsoft Defender for Cloud

https://learn.microsoft.com/azure/defender-for-cloud/

## Microsoft Purview

https://learn.microsoft.com/purview/

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft 365 Copilot Security & Compliance

https://learn.microsoft.com/microsoft-365-copilot/

## Incident Response Guidance

https://learn.microsoft.com/security/operations/

## Zero Trust Security Framework

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Infrastructure Incident Response Architecture

✅ Breach Containment Strategy

✅ Recovery Design

✅ Crisis Management

✅ Microsoft Sentinel Operations

✅ Defender XDR Investigation

✅ Microsoft Purview Investigation

✅ DSPM for AI

✅ Microsoft 365 Copilot Risk Governance

✅ Security Operations Architecture

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise incident response architectures capable of detecting, containing, investigating, recovering from, and learning from cyber incidents. By integrating Microsoft Defender XDR, Microsoft Sentinel, Microsoft Purview, DSPM for AI, and Microsoft 365 Copilot governance capabilities, organizations can build resilient security operations capable of handling modern cyber threats.

Key concepts reinforced include:

- Incident Response Architecture
- Breach Containment
- Recovery Design
- Crisis Management
- Microsoft Sentinel
- Defender XDR
- Microsoft Purview
- DSPM for AI
- Microsoft 365 Copilot Protection
- Cyber Resilience

Completing this lab provides practical experience with enterprise incident response and cyber resilience architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and modern Security Operations leader.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Effective incident response is no longer limited to infrastructure recovery. Modern Security Architects must simultaneously protect identities, applications, cloud resources, AI systems, and sensitive data during a cyber crisis. Organizations that integrate Microsoft Sentinel, Defender XDR, Microsoft Purview, DSPM for AI, and Microsoft 365 Copilot governance into their response strategy gain the ability to understand not only how attackers entered the environment, but also what data was exposed, what AI systems were affected, and how business operations can be safely restored. The strongest incident response programs are designed before a breach occurs, continuously tested, and tightly aligned with Zero Trust and cyber resilience principles.
