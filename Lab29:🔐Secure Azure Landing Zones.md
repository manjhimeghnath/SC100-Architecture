# 🔐 Lab 29: Secure Azure Landing Zones
### Designing Enterprise-Scale Secure Azure Landing Zones with Governance, Policies, and Management Groups

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

A secure Azure environment begins long before workloads are deployed. Enterprise organizations require a standardized cloud foundation that delivers governance, security, compliance, operational consistency, and scalable resource deployment. Azure Landing Zones provide this foundation by implementing Microsoft Cloud Adoption Framework (CAF) and Enterprise-Scale Architecture principles.

This hands-on lab focuses on designing and implementing a **Secure Azure Landing Zone Architecture** using:

- Azure Management Groups
- Azure Policy
- Governance Controls
- Role-Based Access Control (RBAC)
- Subscription Design
- Enterprise-Scale Segmentation
- Security Baselines
- Platform Operations
- Zero Trust Governance

By completing this lab, you will gain practical experience designing secure cloud foundations that support enterprise governance, compliance requirements, cost management, and long-term cloud adoption strategies.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Secure Azure Landing Zones

✅ Create Management Group Hierarchies

✅ Implement Governance Controls

✅ Configure Azure Policies

✅ Design Enterprise Subscription Structures

✅ Apply Security Guardrails

✅ Implement RBAC Governance

✅ Establish Organizational Segmentation

✅ Standardize Cloud Deployments

✅ Support Zero Trust Cloud Foundations

✅ Align Azure Landing Zone designs with SC-100 objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Cloud Governance | Azure Landing Zones |
| Enterprise Architecture | Management Groups |
| Security Governance | Azure Policy |
| Access Control | RBAC |
| Cloud Security | Security Baselines |
| Compliance | Governance Enforcement |
| Resource Organization | Subscription Strategy |
| Security Architecture | Enterprise Cloud Foundations |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Azure Landing Zones | Cloud Foundation |
| Management Groups | Governance Hierarchy |
| Subscriptions | Resource Isolation |
| Azure Policy | Compliance Enforcement |
| RBAC | Access Governance |
| Azure Monitor | Visibility & Monitoring |
| Microsoft Defender for Cloud | Posture Management |
| Log Analytics | Operational Monitoring |
| Microsoft Sentinel | Security Operations |
| Cloud Adoption Framework | Governance Model |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Access
- Management Group Contributor Rights
- Owner Access on Subscription

## Required Services

- Azure Policy
- Azure Monitor
- Microsoft Defender for Cloud
- Log Analytics Workspace
- Microsoft Sentinel

## Recommended Lab Environment

- Azure Tenant
- Multiple Test Subscriptions
- Security Administrator Account
- Governance Administrator Account

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Azure Governance Concepts
- Identity and Access Management
- Cloud Security Fundamentals

---

# 🏢 Enterprise Scenario

Contoso Corporation is migrating multiple business units to Azure.

The company requires:

- Centralized Governance
- Security Baselines
- Compliance Enforcement
- Subscription Segmentation
- Resource Standardization
- Enterprise Monitoring
- Security Visibility

The cloud platform team must create a secure landing zone architecture that supports future cloud growth while maintaining governance and security controls.

As a Microsoft Security Architect, your responsibility is to design and validate a Secure Azure Landing Zone Architecture that aligns with Microsoft Enterprise-Scale guidance.

---

# 🏛️ Secure Azure Landing Zone Architecture

```text
                     Tenant Root Group
                              │
 ┌────────────────────────────┼────────────────────────────┐
 │                            │                            │

 ▼                            ▼                            ▼

Platform                  Landing Zones                Sandbox

 │                            │                            │

 ▼                            ▼                            ▼

Management              Production                Development

Identity                Non-Production            Testing

Connectivity

 │

 ▼

Subscriptions

 │

 ▼

Resource Groups

 │

 ▼

Azure Workloads

 │

 ▼

Policies + RBAC + Monitoring
```

---

# 🔬 Lab Exercise 1: Design Management Group Hierarchy

## Objective

Create a scalable governance hierarchy across the Azure environment.

---

## Step 1: Open Management Groups

Navigate:

```text
Azure Portal
```

Open:

```text
Management Groups
```

---

## Step 2: Create Enterprise Hierarchy

Deploy:

```text
Tenant Root Group

Platform

Landing Zones

Sandbox
```

---

## Step 3: Create Child Management Groups

Under Platform:

```text
Identity

Management

Connectivity
```

Under Landing Zones:

```text
Production

Non-Production
```

---

## Step 4: Validate Hierarchy

Review:

- Parent Relationships
- Child Structures
- Scope Inheritance

✅ Validation Check

Management group structure is correctly configured.

---

# 🔬 Lab Exercise 2: Implement Subscription Strategy

## Objective

Create governance-aligned subscription segmentation.

---

## Step 1: Create Platform Subscriptions

Deploy:

```text
Identity Subscription

Management Subscription

Connectivity Subscription
```

---

## Step 2: Create Production Subscriptions

Deploy:

```text
Finance-Prod

HR-Prod

Sales-Prod
```

---

## Step 3: Create Non-Production Subscriptions

Deploy:

```text
Finance-Dev

HR-Dev

Sales-Dev
```

---

## Step 4: Associate Subscriptions

Map subscriptions to the correct management groups.

✅ Validation Check

Subscription inheritance is operational.

---

# 🔬 Lab Exercise 3: Configure Azure Policies

## Objective

Implement governance and compliance guardrails.

---

## Step 1: Navigate to Azure Policy

Open:

```text
Azure Policy
```

---

## Step 2: Assign Built-in Policies

Examples:

```text
Allowed Locations

Allowed Resource Types

Enforce Tags

Require Encryption
```

---

## Step 3: Configure Initiative Definitions

Create:

```text
Security Baseline Initiative
```

containing:

- Security Controls
- Compliance Controls
- Operational Controls

---

## Step 4: Validate Compliance

Review:

```text
Compliance Dashboard
```

✅ Validation Check

Policy enforcement is functioning correctly.

---

# 🔬 Lab Exercise 4: Configure Role-Based Access Control (RBAC)

## Objective

Implement least privilege access.

---

## Step 1: Define Administrative Roles

Deploy:

```text
Owner

Contributor

Reader

Security Administrator
```

---

## Step 2: Assign Roles by Scope

Scopes:

```text
Management Group

Subscription

Resource Group
```

---

## Step 3: Apply Least Privilege Principles

Review permissions.

Remove excessive privileges.

---

## Step 4: Validate Access

Test using administrative accounts.

✅ Validation Check

RBAC controls successfully implemented.

---

# 🔬 Lab Exercise 5: Deploy Governance Baselines

## Objective

Standardize cloud deployments.

---

## Step 1: Define Naming Standards

Examples:

```text
rg-fin-prod-sg

law-monitoring-prod

kv-fin-prod
```

---

## Step 2: Define Required Tags

Mandatory:

```text
CostCenter

Environment

Owner

BusinessUnit
```

---

## Step 3: Apply Standards

Use Azure Policy enforcement.

---

## Step 4: Validate Deployments

Verify compliant resources.

✅ Validation Check

Governance baselines successfully enforced.

---

# 🔬 Lab Exercise 6: Enable Security Posture Monitoring

## Objective

Implement cloud security governance.

---

## Step 1: Enable Defender for Cloud

Review:

```text
Secure Score
```

---

## Step 2: Review Security Recommendations

Evaluate:

- Governance Issues
- Security Misconfigurations
- Compliance Findings

---

## Step 3: Review Regulatory Compliance

Assess:

- CIS
- NIST
- ISO 27001

---

## Step 4: Validate Security Posture

Review recommendations.

✅ Validation Check

Security posture monitoring operational.

---

# 🔬 Lab Exercise 7: Enable Centralized Monitoring

## Step 1: Create Log Analytics Workspace

Deploy:

```text
LandingZone-LAW
```

---

## Step 2: Configure Azure Monitor

Collect:

- Activity Logs
- Diagnostic Logs
- Resource Logs

---

## Step 3: Integrate Microsoft Sentinel

Connect:

```text
Microsoft Sentinel
```

to monitoring resources.

---

## Step 4: Validate Visibility

Review:

- Security Events
- Activity Logs
- Incidents

✅ Validation Check

Centralized monitoring established.

---

# 🔬 Lab Exercise 8: Implement Enterprise Landing Zone Governance

## Governance Layer

Implement:

- Management Groups
- Policies
- Initiatives

---

## Security Layer

Implement:

- Defender for Cloud
- RBAC
- Secure Score

---

## Operations Layer

Implement:

- Azure Monitor
- Log Analytics
- Sentinel

---

## Compliance Layer

Implement:

- Regulatory Controls
- Tagging Policies
- Resource Standards

✅ Validation Check

Secure Landing Zone Architecture fully operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Create Management Group

```powershell
New-AzManagementGroup `
-GroupName Platform `
-DisplayName Platform
```

---

## Create Child Management Group

```powershell
New-AzManagementGroup `
-GroupName Production `
-ParentId Platform
```

---

## Create Resource Group

```powershell
New-AzResourceGroup `
-Name Governance-RG `
-Location SoutheastAsia
```

---

## Assign Azure Policy

```powershell
New-AzPolicyAssignment `
-Name AllowedLocations `
-PolicyDefinitionName "Allowed locations"
```

---

## Create Log Analytics Workspace

```powershell
New-AzOperationalInsightsWorkspace `
-Name LandingZone-LAW `
-ResourceGroupName Governance-RG `
-Location SoutheastAsia `
-Sku PerGB2018
```

---

## View Secure Score

```powershell
Get-AzSecuritySecureScore
```

---

## Review Compliance Status

```powershell
Get-AzPolicyState
```

---

## Review Management Groups

```powershell
Get-AzManagementGroup
```

---

# 💰 Cost Optimization Best Practices

## Governance Optimization

✅ Standardize Deployments

✅ Prevent Resource Sprawl

✅ Control Resource Creation

✅ Use Management Group Inheritance

---

## Monitoring Optimization

✅ Retain Logs Appropriately

✅ Archive Historical Data

✅ Monitor Sentinel Costs

✅ Collect Required Logs Only

---

## Security Optimization

✅ Apply Built-in Policies First

✅ Prioritize High-Risk Findings

✅ Regularly Review Secure Score

---

# 📸 Evidence Collection

## Screenshot 1

Management Group Hierarchy

```text
/docs/screenshots/lab29-management-groups.png
```

---

## Screenshot 2

Subscription Strategy

```text
/docs/screenshots/lab29-subscriptions.png
```

---

## Screenshot 3

Azure Policy Assignments

```text
/docs/screenshots/lab29-policy-assignments.png
```

---

## Screenshot 4

Compliance Dashboard

```text
/docs/screenshots/lab29-compliance-dashboard.png
```

---

## Screenshot 5

RBAC Configuration

```text
/docs/screenshots/lab29-rbac.png
```

---

## Screenshot 6

Defender for Cloud Governance

```text
/docs/screenshots/lab29-defender-governance.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab29-sentinel-monitoring.png
```

---

# 📊 Mermaid Diagram: Secure Azure Landing Zone Architecture

```mermaid
flowchart TB

Tenant["Tenant Root Group"]

Platform["Platform"]

Landing["Landing Zones"]

Sandbox["Sandbox"]

Identity["Identity"]

Management["Management"]

Connectivity["Connectivity"]

Prod["Production"]

NonProd["Non-Production"]

Tenant --> Platform
Tenant --> Landing
Tenant --> Sandbox

Platform --> Identity
Platform --> Management
Platform --> Connectivity

Landing --> Prod
Landing --> NonProd

Prod --> ProdSub["Production Subscriptions"]

NonProd --> DevSub["Non-Production Subscriptions"]

ProdSub --> Workloads["Azure Workloads"]

DevSub --> Workloads

Workloads --> Security["Policies + RBAC + Monitoring"]
```

---

# 📊 Mermaid Diagram: Azure Governance Process Flow

```mermaid
flowchart LR

Governance["Governance Requirements"]

ManagementGroups["Management Groups"]

Policies["Azure Policies"]

RBAC["RBAC Controls"]

Resources["Azure Resources"]

Monitoring["Security Monitoring"]

Compliance["Compliance Validation"]

Governance --> ManagementGroups

ManagementGroups --> Policies

Policies --> RBAC

RBAC --> Resources

Resources --> Monitoring

Monitoring --> Compliance
```

---

# 📊 Mermaid Diagram: Policy Enforcement Lifecycle

```mermaid
sequenceDiagram

participant User
participant AzurePolicy
participant ResourceManager
participant ComplianceEngine
participant DefenderForCloud

User->>ResourceManager: Deploy Resource

ResourceManager->>AzurePolicy: Evaluate Policies

AzurePolicy-->>ResourceManager: Allow / Deny Decision

ResourceManager->>ComplianceEngine: Register Resource

ComplianceEngine->>DefenderForCloud: Security Assessment

DefenderForCloud-->>User: Compliance & Security Recommendations
```

---

# 📊 Mermaid Diagram: Enterprise Landing Zone Governance Model

```mermaid
flowchart TB

ManagementGroups["Management Groups"]

Subscriptions["Subscriptions"]

Policies["Azure Policies"]

RBAC["RBAC"]

Workloads["Workloads"]

Defender["Defender for Cloud"]

Sentinel["Microsoft Sentinel"]

ManagementGroups --> Subscriptions

Subscriptions --> Policies

Policies --> RBAC

RBAC --> Workloads

Workloads --> Defender

Defender --> Sentinel
```

---

# 📚 Microsoft Learn Resources

## Azure Landing Zones

https://learn.microsoft.com/azure/cloud-adoption-framework/ready/landing-zone/

## Cloud Adoption Framework

https://learn.microsoft.com/azure/cloud-adoption-framework/

## Azure Management Groups

https://learn.microsoft.com/azure/governance/management-groups/

## Azure Policy

https://learn.microsoft.com/azure/governance/policy/

## Azure RBAC

https://learn.microsoft.com/azure/role-based-access-control/

## Microsoft Defender for Cloud

https://learn.microsoft.com/azure/defender-for-cloud/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Azure Governance Documentation

https://learn.microsoft.com/azure/governance/

---

# 🎓 Skills Validated

✅ Azure Landing Zone Design

✅ Management Group Architecture

✅ Azure Governance Framework

✅ Azure Policy Management

✅ RBAC Design

✅ Subscription Strategy

✅ Compliance Enforcement

✅ Security Posture Management

✅ Enterprise Cloud Foundation Design

✅ Cloud Adoption Framework Implementation

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design secure cloud foundations using Azure Landing Zones, Management Groups, Azure Policy, RBAC, and enterprise governance controls. A well-designed landing zone ensures security, compliance, governance, operational consistency, and scalability are embedded into the environment before workloads are deployed.

Key concepts reinforced include:

- Azure Landing Zone Architecture
- Enterprise Governance
- Management Groups
- Azure Policy Enforcement
- Subscription Design
- RBAC Governance
- Security Posture Management
- Compliance Monitoring

Completing this lab provides practical experience with one of the most fundamental architectural responsibilities of a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and establishes the foundation upon which every secure Azure environment is built.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> The most expensive security issue in the cloud is often not a cyberattack, but a poorly designed foundation. Security Architects who focus only on protecting workloads miss the larger objective of securing the entire cloud operating model. Azure Landing Zones provide the governance, policy, identity, monitoring, and compliance framework required to scale securely. Successful Security Architects design the platform first, enforce guardrails early, and ensure every future workload inherits security by design rather than relying on security as an afterthought.
