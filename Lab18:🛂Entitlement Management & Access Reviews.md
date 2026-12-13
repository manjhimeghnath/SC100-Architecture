# 🛂 Lab 18: Entitlement Management & Access Reviews

### *Implementing Identity Governance, Lifecycle Management, and Guest Access Control with Microsoft Entra ID Governance*

---

# 📘 Executive Summary

Identity Governance is a fundamental pillar of Zero Trust and modern Identity and Access Management (IAM) architectures. Organizations must ensure that users have the right access to the right resources at the right time while continuously validating whether that access remains justified.

In this lab, you will design and implement a comprehensive Identity Governance framework using **Microsoft Entra ID Governance**, focusing on **Entitlement Management**, **Access Reviews**, **Lifecycle Management**, and **Guest Access Governance**. You will learn how Security Architects automate access provisioning, govern business resources, manage external users, and establish compliance-driven access certification processes.

By completing this lab, you will gain Microsoft Cybersecurity Architect Expert-level knowledge of designing scalable Identity Governance solutions that reduce security risks, improve compliance, and support Zero Trust principles.

---

# 🎯 Learning Objectives

By completing this lab, you will be able to:

✅ Design Identity Governance Architectures

✅ Implement Entitlement Management

✅ Create Access Packages

✅ Configure Access Reviews

✅ Automate User Lifecycle Processes

✅ Govern Guest User Access

✅ Implement Joiner-Mover-Leaver (JML) Workflows

✅ Reduce Privilege Creep

✅ Improve Regulatory Compliance

✅ Apply Zero Trust Identity Governance Controls

---

# 🏗️ Identity Governance Architecture

```mermaid
flowchart LR

A[Employee]
--> B[Access Package]

C[Guest User]
--> B

B --> D[Entitlement Management]

D --> E[Approval Workflow]

E --> F[Access Granted]

F --> G[Access Review]

G --> H[Lifecycle Management]

H --> I[Access Removal]
```

---

# 🎯 Security Architect Focus

## Identity Governance at Scale

A Microsoft Security Architect must ensure:

- Access is approved
- Access is justified
- Access is time-bound
- Access is reviewed
- Access is removed when no longer required

---

# 🔑 Core Topics Covered

| Domain | Security Objective |
|----------|-------------------|
| Entitlement Management | Controlled Resource Access |
| Access Reviews | Periodic Certification |
| Lifecycle Management | Automated Joiner-Mover-Leaver |
| Guest Access | External Collaboration Governance |
| Approvals | Controlled Access Requests |
| Governance Policies | Compliance Alignment |
| Identity Governance | Least Privilege Enforcement |
| Auditing | Continuous Verification |

---

# 🧰 Prerequisites

## Licensing Requirements

### Microsoft Entra ID Governance

Recommended:

- Microsoft Entra ID P2
- Microsoft Entra ID Governance License

---

## Administrative Roles

- Global Administrator
- Identity Governance Administrator
- User Administrator
- Security Administrator

---

## Required Services

- Microsoft Entra ID
- Microsoft Entra ID Governance
- Microsoft Defender for Cloud Apps (Optional)
- Microsoft Purview (Optional)

---

## Lab Environment

- Azure Subscription
- Microsoft 365 Tenant
- Test Users
- Test Guest Accounts
- Test Groups
- SharePoint Online Site

---

# 🧪 Lab Scenario

Contoso Corporation collaborates with:

- Employees
- Contractors
- Vendors
- Partners
- Consultants

The organization lacks visibility into:

- Who has access
- Why access was granted
- Whether access is still required
- Which external users remain active

The Security Office has requested:

- Automated Access Provisioning
- Access Certifications
- Guest User Governance
- Lifecycle Automation
- Governance-Based Access Controls

As the Security Architect, you must design and implement a complete Identity Governance model.

---

# 🚀 Lab Part 1: Explore Microsoft Entra ID Governance

---

## Step 1: Open Microsoft Entra Admin Center

Navigate to:

```text
https://entra.microsoft.com
```

---

## Step 2: Access Identity Governance

Navigate:

```text
Identity Governance
```

Review:

- Entitlement Management
- Access Reviews
- Lifecycle Workflows
- Access Requests

---

## Step 3: Review Governance Features

Validate:

✅ Entitlement Management Available

✅ Access Reviews Available

✅ Lifecycle Workflows Available

---

### Expected Outcome

Baseline Governance Services Identified.

---

# 🚀 Lab Part 2: Implement Entitlement Management

---

## What is Entitlement Management?

Entitlement Management automates resource access through controlled access packages.

Resources may include:

- Azure AD Groups
- Teams
- SharePoint Sites
- Enterprise Applications

---

## Step 1: Create a Catalog

Navigate:

```text
Identity Governance
→ Entitlement Management
→ Catalogs
```

Create:

```text
Business Collaboration Catalog
```

---

## Step 2: Add Resources

Include:

- Security Groups
- Microsoft Teams
- SharePoint Sites

---

## Step 3: Create an Access Package

Navigate:

```text
Access Packages
→ New Access Package
```

Name:

```text
Partner Collaboration Access
```

---

## Configure Package Properties

### Resources

- Partner Team
- SharePoint Site
- Business Group

### Access Duration

```text
90 Days
```

### Approval Required

```text
Yes
```

---

### Architecture Overview

```mermaid
flowchart LR

A[User Request]

--> B[Access Package]

--> C[Approval]

--> D[Provisioning]

--> E[Resource Access]
```

---

# 🚀 Lab Part 3: Configure Approval Workflows

---

## Step 1: Configure Request Policy

Settings:

```text
Who Can Request?
External Users

Approval:
Required
```

---

## Step 2: Configure Approvers

Examples:

- Business Owner
- Department Manager
- Security Team

---

## Step 3: Test Access Request

Submit request

Validate:

✅ Approval Email Sent

✅ Request Logged

✅ Resource Assigned

---

### Expected Outcome

Controlled Access Approval Process Operational.

---

# 🚀 Lab Part 4: Implement Access Reviews

---

## Why Access Reviews Matter

Access Reviews help identify:

- Stale Access
- Privilege Creep
- Orphaned Accounts
- Compliance Violations

---

## Step 1: Navigate to Access Reviews

```text
Identity Governance
→ Access Reviews
```

---

## Step 2: Create Access Review

Review Target:

```text
Partner Collaboration Group
```

Reviewers:

```text
Resource Owner
```

Frequency:

```text
Quarterly
```

---

## Step 3: Configure Review Actions

Upon Completion:

```text
Remove Denied Users
```

Enable:

```text
Auto Apply Results
```

---

### Access Review Workflow

```mermaid
flowchart TD

A[Access Assigned]

--> B[Periodic Review]

--> C[Reviewer Decision]

C --> D[Retain Access]

C --> E[Remove Access]

D --> F[Continue Access]

E --> G[Automatic Revocation]
```

---

# 🚀 Lab Part 5: Lifecycle Management

---

## Joiner-Mover-Leaver Model

### Joiner

New Employee

Action:

- Provision Resources

---

### Mover

Role Change

Action:

- Update Access

---

### Leaver

Exit Organization

Action:

- Revoke Access

---

## Step 1: Open Lifecycle Workflows

Navigate:

```text
Identity Governance
→ Lifecycle Workflows
```

---

## Step 2: Create Joiner Workflow

Actions:

- Assign Group Membership
- Assign Access Package
- Notify Manager

---

## Step 3: Create Leaver Workflow

Actions:

- Remove Access
- Disable Account
- Notify Security Team

---

### Lifecycle Workflow Architecture

```mermaid
flowchart LR

A[Joiner]
--> D[Provision Access]

B[Mover]
--> E[Modify Access]

C[Leaver]
--> F[Remove Access]
```

---

# 🚀 Lab Part 6: Guest Access Governance

---

## Why Guest Access Governance?

Guest accounts often become:

- Dormant
- Over-Privileged
- Unmanaged

---

## Step 1: Review Guest Users

Navigate:

```text
Users
→ All Users
→ User Type = Guest
```

Review:

- Invitation Status
- Last Sign-In
- Group Membership

---

## Step 2: Create Guest Access Review

Target:

```text
All Guest Users
```

Frequency:

```text
Every 90 Days
```

---

## Step 3: Configure Removal Action

```text
Remove Inactive Guest Users
```

---

### Guest Governance Architecture

```mermaid
flowchart TD

A[Guest User]

--> B[Access Package]

--> C[Access Review]

--> D[Retention Decision]

D --> E[Keep Access]

D --> F[Remove Guest]
```

---

# 🚀 Lab Part 7: Governance Reporting

---

## Review Governance Metrics

Track:

- Total Access Packages
- Active Approvals
- Pending Requests
- Guest Users
- Completed Reviews

---

## Review Audit Logs

Navigate:

```text
Entra ID
→ Audit Logs
```

Validate:

✅ Requests Logged

✅ Approvals Logged

✅ Access Changes Logged

---

## Governance Dashboard Metrics

Include:

| Metric | Description |
|----------|-------------|
| Active Packages | Current Access Packages |
| Guest Accounts | External Users |
| Expired Access | Revoked Access |
| Reviews Completed | Governance Validation |
| Policy Violations | Non-Compliant Access |

---

# 🚀 Lab Part 8: Design Governance Policies

---

## Establish Governance Standards

### Access Certification

- Quarterly Reviews
- Owner Approval

---

### Guest Access

- Time-Bound Access
- Automated Removal

---

### Lifecycle Controls

- Automated Provisioning
- Automated Deprovisioning

---

### Compliance Alignment

Support:

- ISO 27001
- NIST
- SOC 2
- GDPR

---

## Governance Checklist

✅ Least Privilege

✅ Access Reviews

✅ Guest Governance

✅ Lifecycle Automation

✅ Access Certification

---

# 🚀 Lab Part 9: Validate Architecture

---

## Validation Tests

### Access Request

✅ Approved

### Resource Assignment

✅ Completed

### Access Review

✅ Executed

### Guest Governance

✅ Operational

### Lifecycle Workflow

✅ Operational

---

## Architect Review Checklist

| Area | Validation |
|---------|------------|
| Entitlement Management | ✅ |
| Access Reviews | ✅ |
| Lifecycle Management | ✅ |
| Guest Access Governance | ✅ |
| Approval Workflow | ✅ |
| Compliance Alignment | ✅ |

---

# 🤖 Automation Section (PowerShell)

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes `
"EntitlementManagement.ReadWrite.All",
"AccessReview.Read.All",
"Directory.Read.All"
```

---

## View Access Packages

```powershell
Get-MgEntitlementManagementAccessPackage
```

---

## View Catalogs

```powershell
Get-MgEntitlementManagementCatalog
```

---

## View Access Package Assignments

```powershell
Get-MgEntitlementManagementAssignment
```

---

## Review Guest Users

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'"
```

---

## Export Guest User Inventory

```powershell
Get-MgUser `
-Filter "userType eq 'Guest'" |
Export-Csv GuestUsers.csv -NoTypeInformation
```

---

## View Access Reviews

```powershell
Get-MgIdentityGovernanceAccessReviewDefinition
```

---

## Export Governance Inventory

```powershell
Get-MgUser |
Export-Csv GovernanceInventory.csv -NoTypeInformation
```

---

## Review Directory Audit Events

```powershell
Get-MgAuditLogDirectoryAudit
```

---

## Export Audit Logs

```powershell
Get-MgAuditLogDirectoryAudit |
Export-Csv AuditLogs.csv -NoTypeInformation
```

---

# 💰 Cost Optimization Best Practices

✅ Use Existing Microsoft 365 Tenant

✅ Use Pilot Groups Before Enterprise Rollout

✅ Leverage Built-In Governance Features

✅ Review Guest Accounts Regularly

✅ Remove Unused Access Packages

✅ Limit Long-Term External Access

✅ Use Automated Reviews

✅ Reuse Existing Security Groups

✅ Monitor Licensing Consumption

✅ Automate Access Revocation

---

# 📸 Evidence Collection

Capture screenshots of:

## Screenshot 1

Identity Governance Dashboard

---

## Screenshot 2

Access Package Catalog

---

## Screenshot 3

Access Package Configuration

---

## Screenshot 4

Approval Workflow

---

## Screenshot 5

Access Review Configuration

---

## Screenshot 6

Access Review Results

---

## Screenshot 7

Lifecycle Workflow

---

## Screenshot 8

Guest User Review

---

## Screenshot 9

Audit Logs

---

## Screenshot 10

Governance Dashboard

---

# 📊 Success Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Catalog Created | ⬜ |
| Access Package Created | ⬜ |
| Approval Workflow Configured | ⬜ |
| Access Review Created | ⬜ |
| Guest Review Configured | ⬜ |
| Lifecycle Workflow Implemented | ⬜ |
| Audit Logging Enabled | ⬜ |
| Governance Reports Generated | ⬜ |
| Compliance Alignment Verified | ⬜ |
| Architecture Validated | ⬜ |

---

# 🎓 Cybersecurity Architect Design Principles

## Least Privilege

Grant only necessary access.

---

## Just-In-Time Access

Provide access only when required.

---

## Access Certification

Validate ongoing business need.

---

## Lifecycle Governance

Automate Joiner-Mover-Leaver processes.

---

## Continuous Verification

Trust must be periodically validated.

---

## Zero Trust

Never assume access remains appropriate indefinitely.

---

# 📚 Further Learning Resources

## Microsoft Entra Identity Governance

https://learn.microsoft.com/entra/id-governance/

---

## Entitlement Management

https://learn.microsoft.com/entra/id-governance/entitlement-management-overview

---

## Access Reviews

https://learn.microsoft.com/entra/id-governance/access-reviews-overview

---

## Lifecycle Workflows

https://learn.microsoft.com/entra/id-governance/what-are-lifecycle-workflows

---

## Guest User Governance

https://learn.microsoft.com/entra/external-id/

---

## Microsoft Graph PowerShell

https://learn.microsoft.com/powershell/microsoftgraph/

---

## Zero Trust Identity Governance

https://learn.microsoft.com/security/zero-trust/

---

# 🏁 Take Away from this Lab

This lab demonstrated how Microsoft Security Architects can implement enterprise-grade Identity Governance using **Entitlement Management**, **Access Reviews**, **Lifecycle Management**, and **Guest Access Governance** within Microsoft Entra ID.

You learned how to automate access provisioning, enforce approval workflows, certify user access, govern guest accounts, and automate Joiner-Mover-Leaver processes to reduce risk while maintaining compliance and operational efficiency.

> **Key Architect Lesson:** Identity Governance is not just about granting access. It is about ensuring access is appropriately requested, approved, reviewed, justified, monitored, and removed when no longer needed. Strong governance transforms identity management from a reactive administrative task into a proactive security control aligned with Zero Trust architecture.

---

## 📌 Lab Metadata

| Property | Value |
|----------|----------|
| Lab Number | 18 |
| Domain | Identity Governance & Administration (IGA) |
| Architect Focus | Entitlement Management & Access Reviews |
| Skill Level | Microsoft Cybersecurity Architect Expert (SC-100) |
| Estimated Duration | 3–4 Hours |
| Microsoft Services | Entra ID Governance, Access Reviews, Lifecycle Workflows |
| Core Topics | Governance, Lifecycle Management, Guest Access |
| Security Framework | Zero Trust + Identity Governance |
| Repository Track | Microsoft Security Architect Expert Labs |
| Primary Outcome | Enterprise Identity Governance Architecture |
