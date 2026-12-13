# 🔐 Lab 17: Privileged Access Strategy

### *Designing a Secure Enterprise Privileged Access Architecture Using PIM, PAWs, Enterprise Access Model, and Just-In-Time Access*

---

# 🎯 Lab Overview

Privileged accounts represent the highest-value targets for attackers because they provide elevated access to critical systems, identities, cloud services, applications, and sensitive data. Modern ransomware attacks, insider threats, nation-state campaigns, and identity-based attacks frequently exploit excessive privileges, standing privileges, and poorly governed administrative accounts.

This hands-on lab focuses on designing and implementing an enterprise-grade **Privileged Access Strategy** using Microsoft Entra ID Privileged Identity Management (PIM), the Enterprise Access Model (EAM), Privileged Access Workstations (PAWs), and Just-In-Time (JIT) access principles.

As a Microsoft Cybersecurity Architect, you will build a Zero Trust privileged access architecture that minimizes standing privileges, reduces attack surfaces, and enforces strong governance controls across administrative identities.

---

# 🏆 Architect Vision

> **"The most dangerous account in any organization is the one that has permanent privilege and no oversight."**

Modern privileged access strategy focuses on:

✅ Least Privilege

✅ Zero Trust

✅ Identity Protection

✅ Just-In-Time Access

✅ Continuous Verification

✅ Administrative Isolation

✅ Privileged Session Monitoring

---

# 📘 Executive Summary

Organizations often accumulate excessive administrative privileges over time, creating significant security risks.

Common challenges include:

- Permanent administrative access
- Shared administrator accounts
- Weak governance controls
- Unmanaged privileged sessions
- Privileged credential theft
- Lack of access reviews

This lab demonstrates how Microsoft security solutions can secure privileged identities through:

✅ Microsoft Entra PIM

✅ Just-In-Time Administration

✅ Enterprise Access Model

✅ Privileged Access Workstations (PAWs)

✅ Conditional Access

✅ Identity Protection

✅ Access Reviews

✅ Privileged Access Monitoring

Upon completion, you will be able to architect a complete privileged access strategy aligned with Microsoft Zero Trust architecture guidance.

---

# 🏢 Business Scenario

## Organization

Contoso Global Holdings operates:

- 35,000 Employees
- Microsoft 365
- Azure Subscription Estate
- Hybrid Active Directory
- Global IT Operations Teams
- Security Operations Center

Recent security assessments identified:

- Excessive Global Administrators
- Permanent Privileged Assignments
- Shared Administrative Accounts
- No Administrative Device Segregation
- Lack of Access Reviews

Executive leadership has requested a privileged access transformation program.

As the Security Architect, you have been assigned to design and implement the solution.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design a Privileged Access Strategy

✅ Deploy Microsoft Entra PIM

✅ Implement Enterprise Access Model

✅ Configure Privileged Access Workstations

✅ Implement Just-In-Time Access

✅ Reduce Standing Privileges

✅ Configure Access Reviews

✅ Secure Administrative Accounts

✅ Monitor Privileged Activity

✅ Align Identity Security with Zero Trust Principles

---

# 🧰 Prerequisites

## Azure Requirements

- Azure Subscription
- Microsoft Entra ID P2 License
- Global Administrator Role
- Security Administrator Role

---

## Microsoft Security Services

### Microsoft Entra ID

- Privileged Identity Management Enabled

### Microsoft Defender for Endpoint

- Recommended for PAW Security

### Microsoft Sentinel

- Recommended for Monitoring

### Microsoft Intune

- Required for PAW Management

---

## Required Roles

- Global Administrator
- Privileged Role Administrator
- Security Administrator

---

# 🏗️ Privileged Access Architecture Overview

```mermaid
flowchart TD

Admin[Administrator]

Admin --> PAW[Privileged Access Workstation]

PAW --> EntraID[Microsoft Entra ID]

EntraID --> PIM[Privileged Identity Management]

PIM --> Approval

Approval --> JIT[Just-In-Time Access]

JIT --> AzureResources[Azure Resources]

JIT --> Microsoft365[Microsoft 365]

AzureResources --> Logs

Microsoft365 --> Logs

Logs --> Sentinel[Microsoft Sentinel]
```

---

# 🔑 Part 1: Privileged Access Discovery and Assessment

## Objective

Discover administrative identities and assess privilege exposure.

---

## Step 1: Review Administrative Roles

Navigate:

```text
Microsoft Entra Admin Center
→ Roles and Administrators
```

Document:

- Global Administrators
- Privileged Role Administrators
- Security Administrators
- Application Administrators

---

## Step 2: Identify Standing Privileges

Evaluate:

- Permanent Assignments
- Active Assignments
- Eligible Assignments

---

## Step 3: Review Privileged Accounts

Validate:

- Named Accounts
- Shared Accounts
- Service Accounts
- Break Glass Accounts

---

## Step 4: Assess Identity Risk

Navigate:

```text
Microsoft Entra ID
→ Identity Protection
```

Review:

- Risky Users
- Risky Sign-ins
- Privileged User Activity

---

## Expected Results

✅ Administrative Accounts Identified

✅ Standing Privileges Documented

✅ Privileged Risks Assessed

---

# 👑 Part 2: Microsoft Entra PIM Deployment

## Objective

Implement Privileged Identity Management.

---

## Step 1: Enable PIM

Navigate:

```text
Microsoft Entra ID
→ Identity Governance
→ Privileged Identity Management
```

Enable:

```text
Microsoft Entra Roles
Azure Resources
Groups
```

---

## Step 2: Review Role Assignments

Analyze:

- Active Assignments
- Eligible Assignments
- Approval Requirements

---

## Step 3: Convert Permanent Assignments

Transition:

```text
Permanent Active
→ Eligible Assignment
```

---

## Step 4: Configure Role Activation

Enable:

✅ MFA

✅ Justification

✅ Ticket Number

✅ Approval Workflow

✅ Time-Limited Access

---

## PIM Workflow

```mermaid
flowchart LR

User --> RequestRole

RequestRole --> Approval

Approval --> Activation

Activation --> TimeLimitedAccess

TimeLimitedAccess --> Expiration

Expiration --> RemoveAccess
```

---

## Expected Results

✅ PIM Enabled

✅ Eligible Roles Configured

✅ Standing Privileges Reduced

---

# 🏢 Part 3: Enterprise Access Model (EAM)

## Objective

Implement Microsoft's Enterprise Access Model.

---

## Security Tiers

### Control Plane

Highest Privilege Level

Examples:

- Global Administrators
- Identity Administrators
- Security Architects

---

### Management Plane

Administrative Operations

Examples:

- Azure Administrators
- Security Operators
- Server Administrators

---

### Data Plane

Business Application Access

Examples:

- Application Owners
- Business Users

---

## Step 1: Define Administrative Tiers

Document:

| Tier | Description |
|--------|-------------|
| Control Plane | Identity & Security Management |
| Management Plane | Infrastructure Operations |
| Data Plane | Business Applications |

---

## Step 2: Assign Administrative Roles

Ensure:

✅ Role Separation

✅ Segregation of Duties

✅ Least Privilege

---

## Enterprise Access Model

```mermaid
flowchart TD

ControlPlane

ControlPlane --> ManagementPlane

ManagementPlane --> DataPlane

ControlPlane --> PIM

ManagementPlane --> JIT

DataPlane --> BusinessApps
```

---

## Expected Results

✅ Administrative Separation Enforced

✅ Role Governance Defined

✅ Administrative Boundaries Established

---

# 💻 Part 4: Privileged Access Workstations (PAWs)

## Objective

Secure administrative activities using isolated workstations.

---

## Step 1: Build PAW Architecture

Requirements:

- Dedicated Device
- Administrative Use Only
- Defender for Endpoint
- Intune Managed

---

## Step 2: Configure PAW Security

Implement:

- BitLocker
- MFA
- Device Compliance
- Application Control

---

## Step 3: Restrict Administrative Activities

Allow:

- Azure Portal
- Microsoft Entra Admin Center
- PowerShell Administration

Block:

- Personal Browsing
- Email
- Social Media

---

## Step 4: Apply Conditional Access

Require:

```text
Privileged Roles
→ Compliant Device
→ PAW Required
```

---

## PAW Architecture

```mermaid
flowchart TD

Administrator

Administrator --> PAW

PAW --> ConditionalAccess

ConditionalAccess --> EntraID

EntraID --> PIM

PIM --> AdministrativeResources
```

---

## Expected Results

✅ PAW Deployed

✅ Administrative Activities Isolated

✅ Device Security Enforced

---

# ⏳ Part 5: Just-In-Time Access

## Objective

Implement temporary privileged access.

---

## Step 1: Configure JIT Activation

Navigate:

```text
PIM
→ Role Settings
```

Enable:

- Approval Required
- MFA Required
- Activation Duration

---

## Step 2: Configure Maximum Duration

Examples:

| Role | Duration |
|--------|----------|
| Global Administrator | 2 Hours |
| Security Administrator | 4 Hours |
| Contributor | 8 Hours |

---

## Step 3: Configure Notifications

Notify:

- Security Team
- Approvers
- Auditors

---

## Step 4: Validate JIT Workflow

Test:

- Role Request
- Approval
- Activation
- Expiration

---

## JIT Architecture

```mermaid
sequenceDiagram

Admin->>PIM: Request Access

PIM->>Approver: Approval Request

Approver->>PIM: Approved

PIM->>Admin: Temporary Access Granted

Timer->>PIM: Time Expires

PIM->>Admin: Access Revoked
```

---

## Expected Results

✅ Temporary Privileges Configured

✅ Automatic Revocation Enabled

✅ Auditability Improved

---

# 📋 Part 6: Governance and Access Reviews

## Objective

Continuously govern privileged access.

---

## Step 1: Configure Access Reviews

Navigate:

```text
Identity Governance
→ Access Reviews
```

Create:

- Quarterly Reviews
- Monthly Critical Role Reviews

---

## Step 2: Review Privileged Assignments

Evaluate:

- Role Necessity
- Business Justification
- Usage Frequency

---

## Step 3: Review Dormant Privileges

Identify:

- Inactive Accounts
- Unused Assignments
- Excess Privileges

---

## Step 4: Automate Revocation

Enable:

```text
Remove Access for Non-Responders
```

---

## Governance Workflow

```mermaid
flowchart LR

RoleAssigned

RoleAssigned --> Monitor

Monitor --> Review

Review --> Approve

Review --> Revoke

Approve --> Continue

Revoke --> RemoveAccess
```

---

## Expected Results

✅ Governance Operational

✅ Reviews Scheduled

✅ Access Certifications Enabled

---

# 🔍 Part 7: Monitoring Privileged Activities

## Objective

Monitor administrative access and detect abuse.

---

## Step 1: Connect Logs to Sentinel

Ingest:

- Audit Logs
- Sign-In Logs
- PIM Logs
- Activity Logs

---

## Step 2: Create Alerts

Monitor:

- Global Administrator Activation
- Role Assignment Changes
- Conditional Access Changes

---

## Step 3: Investigate High-Risk Events

Review:

- Privileged Escalations
- Security Policy Changes
- Break Glass Usage

---

## Step 4: Create Dashboard

Include:

- Active Privileged Users
- PIM Activations
- Access Review Results

---

## Monitoring Architecture

```mermaid
flowchart LR

PIMLogs

AuditLogs

SignInLogs

PIMLogs --> Sentinel

AuditLogs --> Sentinel

SignInLogs --> Sentinel

Sentinel --> SOC

SOC --> Investigation
```

---

## Expected Results

✅ Monitoring Implemented

✅ Alerting Enabled

✅ Administrative Visibility Improved

---

# 📊 Privileged Access Security Assessment Matrix

| Control Area | Status |
|--------------|---------|
| PIM Implementation | ⬜ |
| JIT Access | ⬜ |
| Enterprise Access Model | ⬜ |
| PAW Deployment | ⬜ |
| MFA Enforcement | ⬜ |
| Governance Reviews | ⬜ |
| Role Segregation | ⬜ |
| Monitoring & Alerting | ⬜ |
| Break Glass Accounts | ⬜ |
| Administrative Compliance | ⬜ |

---

# 🤖 Automation Section (PowerShell)

## Connect to Microsoft Graph

```powershell
Connect-MgGraph -Scopes `
"RoleManagement.Read.All",
"Directory.Read.All",
"AuditLog.Read.All"
```

---

## Connect Azure

```powershell
Connect-AzAccount
```

---

## Review Directory Roles

```powershell
Get-MgDirectoryRole
```

---

## List Privileged Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment
```

---

## Review PIM Eligible Assignments

```powershell
Get-MgRoleManagementDirectoryRoleEligibilitySchedule
```

---

## Review CA Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Review Risky Users

```powershell
Get-MgRiskyUser
```

---

## Review Administrative Units

```powershell
Get-MgDirectoryAdministrativeUnit
```

---

## Export Role Assignments

```powershell
Get-MgRoleManagementDirectoryRoleAssignment |
Export-Csv .\PrivilegedRoles.csv -NoTypeInformation
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv .\RiskyUsers.csv -NoTypeInformation
```

---

# 🔎 Sample KQL Queries

## Privileged Role Activations

```kusto
AuditLogs
| where OperationName contains "Activate eligible assignment"
```

---

## Global Administrator Changes

```kusto
AuditLogs
| where TargetResources contains "Global Administrator"
```

---

## High-Risk Privileged Sign-Ins

```kusto
SigninLogs
| where RiskLevelAggregated != "none"
```

---

## PIM Activity Monitoring

```kusto
AuditLogs
| where OperationName contains "Privileged"
```

---

# 💰 Cost Optimization Best Practices

✅ Use Existing Entra ID P2 Licensing

✅ Reuse Existing Sentinel Workspace

✅ Pilot PIM Before Full Deployment

✅ Limit Initial PAW Deployment Scope

✅ Use Existing Intune Environment

✅ Start with Critical Roles Only

✅ Configure Focused Log Retention

✅ Leverage Built-In PIM Reports

✅ Implement Phased Rollout Strategy

✅ Monitor Sentinel Data Ingestion Costs

---

# 📸 Evidence Collection

Capture screenshots for:

## Screenshot 1

Privileged Identity Management Dashboard

---

## Screenshot 2

Eligible Role Assignments

---

## Screenshot 3

PIM Activation Workflow

---

## Screenshot 4

Enterprise Access Model Documentation

---

## Screenshot 5

PAW Device Configuration

---

## Screenshot 6

Conditional Access Policies

---

## Screenshot 7

Identity Protection Dashboard

---

## Screenshot 8

Access Reviews

---

## Screenshot 9

Role Activation Audit Logs

---

## Screenshot 10

Microsoft Sentinel Privileged Monitoring Dashboard

---

## Screenshot 11

Break Glass Account Configuration

---

## Screenshot 12

Privileged Access Architecture Diagram

---

# ✅ Success Validation Checklist

| Validation Item | Status |
|-----------------|---------|
| Privileged Accounts Assessed | ⬜ |
| PIM Enabled | ⬜ |
| Eligible Roles Configured | ⬜ |
| Standing Privileges Reduced | ⬜ |
| Enterprise Access Model Implemented | ⬜ |
| PAW Deployed | ⬜ |
| JIT Access Configured | ⬜ |
| Access Reviews Scheduled | ⬜ |
| Monitoring Enabled | ⬜ |
| Governance Operational | ⬜ |

---

# 🎓 Architect Insights

## Privileged Identity Management

PIM is the cornerstone of modern privileged access security and significantly reduces standing privilege risks.

---

## Enterprise Access Model

Administrative separation reduces attack paths and limits privilege escalation opportunities.

---

## PAWs

Privileged Access Workstations provide a highly secure administrative environment and help mitigate credential theft attacks.

---

## Just-In-Time Access

Organizations should eliminate permanent privileged access whenever operationally feasible.

---

## Zero Trust Administration

Administrative access should always require verification, monitoring, approval, and time-bound permissions.

---

# 🏛️ Privileged Access Lifecycle

```mermaid
flowchart LR

Identify[Identify Privileged User]

Identify --> Assign[Assign Eligible Role]

Assign --> Request[Request Activation]

Request --> Approve[Approval Process]

Approve --> Activate[JIT Access]

Activate --> Monitor[Monitor Activity]

Monitor --> Review[Access Review]

Review --> Revoke[Remove Unnecessary Access]
```

---

# 📚 Microsoft Learning Resources

## Microsoft Entra Privileged Identity Management

https://learn.microsoft.com/entra/id-governance/privileged-identity-management/

---

## Enterprise Access Model

https://learn.microsoft.com/security/privileged-access-workstations/privileged-access-access-model

---

## Privileged Access Workstations

https://learn.microsoft.com/security/privileged-access-workstations/

---

## Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

---

## Microsoft Entra Identity Protection

https://learn.microsoft.com/entra/id-protection/

---

## Access Reviews

https://learn.microsoft.com/entra/id-governance/access-reviews-overview

---

## Zero Trust Identity Security

https://learn.microsoft.com/security/zero-trust/identity/

---

## Microsoft Cybersecurity Reference Architecture

https://learn.microsoft.com/security/cybersecurity-reference-architecture/

---

# 🏁 Take Away from this Lab

In this lab, you designed and implemented an **Enterprise Privileged Access Strategy** using Microsoft Entra Privileged Identity Management (PIM), Enterprise Access Model (EAM), Privileged Access Workstations (PAWs), Just-In-Time (JIT) access, Identity Protection, and governance controls. You discovered and assessed privileged identities, reduced standing access, implemented temporary privilege elevation, enforced administrative isolation, and established continuous monitoring and review processes.

As a Microsoft Cybersecurity Architect, privileged access protection should be considered one of the highest-priority security initiatives because compromise of privileged identities often leads directly to enterprise-wide compromise.

> **Key Architect Lesson:** The goal of privileged access strategy is not simply to manage administrator accounts. The goal is to minimize trust, reduce standing privilege, isolate administration, continuously verify access, and ensure every privileged action is governed, monitored, and auditable within a Zero Trust architecture.
