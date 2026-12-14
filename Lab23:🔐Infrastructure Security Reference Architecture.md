# 🔐 Lab 23: Infrastructure Security Reference Architecture
### Designing Secure Azure Landing Zones, Security Boundaries, and Subscription Strategies for Enterprise-Scale Cloud Adoption

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

A secure and scalable cloud foundation is the cornerstone of every successful Microsoft Azure deployment. As a Microsoft Cybersecurity Architect, you must design enterprise-grade Azure environments that align with governance, Zero Trust principles, security controls, compliance requirements, and operational excellence.

This hands-on lab focuses on designing and implementing an **Infrastructure Security Reference Architecture** using:

- Azure Landing Zones
- Security Boundaries
- Subscription Segmentation Strategies
- Azure Governance
- RBAC
- Azure Policy
- Microsoft Defender for Cloud
- Microsoft Sentinel

By completing this lab, you will gain practical experience in designing secure enterprise-scale Azure environments that align with Microsoft Cloud Adoption Framework (CAF) and Azure Landing Zone design principles.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Azure Landing Zone architecture

✅ Build enterprise Management Group hierarchies

✅ Implement secure subscription strategies

✅ Establish Azure security boundaries

✅ Configure Azure Governance using Policy

✅ Implement RBAC-based access control

✅ Design Hub-Spoke network segmentation

✅ Integrate Microsoft Defender for Cloud

✅ Enable security monitoring with Microsoft Sentinel

✅ Apply Zero Trust principles across cloud infrastructure

✅ Build Security Architect-level Azure governance models

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Cloud Governance | Azure Landing Zones |
| Identity & Access | RBAC, Entra ID |
| Security Architecture | Security Boundaries |
| Governance | Azure Policy |
| Monitoring | Azure Monitor |
| Cloud Security | Defender for Cloud |
| Security Operations | Microsoft Sentinel |
| Zero Trust | Identity, Device, Network, Data |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Azure Landing Zones | Cloud foundation architecture |
| Management Groups | Governance hierarchy |
| Subscriptions | Isolation and billing boundaries |
| Resource Groups | Resource organization |
| Azure Policy | Governance enforcement |
| RBAC | Least privilege access |
| Defender for Cloud | Security posture management |
| Microsoft Sentinel | SIEM/SOAR |
| Azure Monitor | Monitoring and observability |
| Virtual Networks | Network segmentation |
| Private Endpoints | Secure access |
| Azure Key Vault | Secrets management |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator account
- Owner permissions on Azure Subscription

## Recommended Services

- Microsoft Defender for Cloud
- Microsoft Sentinel
- Azure Monitor
- Microsoft Entra ID P2
- Azure Policy

## Knowledge Requirements

- Azure Fundamentals (AZ-900)
- Security Fundamentals (SC-900)
- Networking Fundamentals
- Identity and Access Management Basics

---

# 🏢 Enterprise Scenario

Contoso Corporation is implementing Azure as its strategic cloud platform.

The organization requires:

- Multiple business units
- Production and Non-Production environments
- Shared services architecture
- Centralized monitoring
- Regulatory compliance controls
- Zero Trust implementation
- Enterprise governance

As a Security Architect, your responsibility is to design a secure and scalable Azure foundation.

---

# 🏛️ Azure Landing Zone Architecture

```text
Tenant Root Group
│
├── Platform
│   ├── Identity
│   ├── Management
│   └── Connectivity
│
├── Landing Zones
│   ├── Production
│   │   ├── Finance
│   │   ├── HR
│   │   └── Sales
│   │
│   └── Non-Production
│       ├── Finance
│       ├── HR
│       └── Sales
│
└── Sandbox
```

---

# 🔬 Lab Exercise 1: Create Enterprise Management Group Hierarchy

## Step 1: Sign in to Azure

Navigate to:

```text
https://portal.azure.com
```

Open:

```text
Management Groups
```

---

## Step 2: Create Parent Management Groups

Create the following:

| Management Group |
|------------------|
| Platform |
| Landing Zones |
| Sandbox |

---

## Step 3: Create Child Management Groups

Under Landing Zones create:

| Child Management Group |
|-------------------------|
| Production |
| Non-Production |

---

## Step 4: Validate Hierarchy

Expected Outcome:

```text
Tenant Root Group
├── Platform
├── Landing Zones
│   ├── Production
│   └── Non-Production
└── Sandbox
```

✅ Validation Check

Management Groups appear correctly under the Tenant Root Group.

---

# 🔬 Lab Exercise 2: Design Subscription Strategy

## Objective

Create enterprise subscription boundaries that support governance, cost allocation, isolation, and security.

---

## Step 1: Create Platform Subscriptions

### Identity Subscription

Purpose:

- Entra ID integrations
- Azure AD DS
- Identity Services

### Management Subscription

Purpose:

- Azure Monitor
- Log Analytics
- Microsoft Sentinel
- Security Management

### Connectivity Subscription

Purpose:

- Hub VNet
- Azure Firewall
- VPN Gateway
- ExpressRoute

---

## Step 2: Create Production Subscriptions

| Subscription |
|--------------|
| Finance-Prod |
| HR-Prod |
| Sales-Prod |

---

## Step 3: Create Non-Production Subscriptions

| Subscription |
|--------------|
| Finance-Dev |
| HR-Dev |
| Sales-Dev |

---

## Step 4: Associate Subscriptions

Assign subscriptions to Management Groups:

```text
Production
└── Finance-Prod
└── HR-Prod
└── Sales-Prod

Non-Production
└── Finance-Dev
└── HR-Dev
└── Sales-Dev
```

✅ Validation Check

Subscription inheritance is working properly.

---

# 🔬 Lab Exercise 3: Implement Security Boundaries

## Understanding Azure Security Boundaries

| Boundary | Purpose |
|-----------|-------------|
| Tenant | Identity isolation |
| Management Group | Governance scope |
| Subscription | Security & billing isolation |
| Resource Group | Operational organization |

---

## Step 1: Create Resource Groups

Create:

```text
Finance-Prod-RG
HR-Prod-RG
Sales-Prod-RG
```

---

## Step 2: Assign RBAC Permissions

| Role | Scope |
|--------|--------|
| Reader | Resource Group |
| Contributor | Subscription |
| Owner | Management Group |
| Security Admin | Security Resources |

---

## Step 3: Validate Separation

Use separate test accounts to verify:

- Access restrictions
- Resource visibility
- Privileged operations

✅ Validation Check

Security boundaries are enforced correctly.

---

# 🔬 Lab Exercise 4: Configure Azure Policy Governance

## Step 1: Open Azure Policy

Navigate to:

```text
Azure Policy
```

---

## Step 2: Create Compliance Policies

### Allowed Regions

Allow:

```text
East US
West Europe
Southeast Asia
```

---

### Allowed VM Sizes

Allow:

```text
B-Series
D-Series
```

---

### Mandatory Tags

Required Tags:

```text
Environment
BusinessUnit
Owner
CostCenter
```

---

## Step 3: Review Compliance

Navigate to:

```text
Policy → Compliance
```

Review:

- Compliant Resources
- Non-Compliant Resources
- Exemptions

✅ Validation Check

Policy Enforcement is operational.

---

# 🔬 Lab Exercise 5: Deploy Hub-Spoke Network Architecture

## Step 1: Create Hub Network

Create:

```text
Hub-VNet
```

Address Space:

```text
10.0.0.0/16
```

---

## Step 2: Create Spoke Networks

| Spoke Network |
|-------------|
| Finance-Spoke |
| HR-Spoke |
| Sales-Spoke |

---

## Step 3: Configure Peering

Configure:

```text
Hub ↔ Finance
Hub ↔ HR
Hub ↔ Sales
```

---

## Step 4: Validate Connectivity

Run:

```powershell
Test-NetConnection
```

✅ Validation Check

Hub-Spoke communication is successful.

---

# 🔬 Lab Exercise 6: Enable Microsoft Defender for Cloud

## Step 1: Open Defender for Cloud

Navigate:

```text
Microsoft Defender for Cloud
```

---

## Step 2: Enable Protection Plans

Enable:

- Defender for Servers
- Defender for SQL
- Defender for Storage
- Defender for Containers
- Defender for Key Vault

---

## Step 3: Review Security Posture

Navigate:

```text
Secure Score
```

Review:

- Recommendations
- Attack Paths
- Regulatory Compliance

✅ Validation Check

Secure Score is generated.

---

# 🔬 Lab Exercise 7: Configure Centralized Monitoring

## Step 1: Create Log Analytics Workspace

Create:

```text
corp-security-law
```

---

## Step 2: Enable Diagnostic Logging

Enable logging for:

- Azure Activity Logs
- Virtual Networks
- Key Vault
- Storage Accounts

---

## Step 3: Enable Microsoft Sentinel

Deploy:

```text
Microsoft Sentinel
```

Connect:

```text
Log Analytics Workspace
```

---

## Step 4: Validate Monitoring

Review:

- Incidents
- Analytics
- Workbooks
- Hunting Queries

✅ Validation Check

Logs are flowing into Sentinel.

---

# 🔬 Lab Exercise 8: Design Zero Trust Controls

## Identity Security

Implement:

- MFA
- Conditional Access
- PIM
- Passwordless Authentication

---

## Network Security

Implement:

- Azure Firewall
- NSGs
- Segmentation
- Private Endpoints

---

## Device Security

Implement:

- Intune
- Defender for Endpoint

---

## Data Security

Implement:

- Azure Key Vault
- Encryption
- DLP

---

## Application Security

Implement:

- Secure Access
- Least Privilege
- Identity-Based Access

✅ Validation Check

Zero Trust pillars are implemented.

---

# ⚙️ Automation Using PowerShell

## Connect Azure

```powershell
Connect-AzAccount
```

---

## Create Management Group

```powershell
New-AzManagementGroup `
-GroupName "Platform" `
-DisplayName "Platform"
```

---

## Associate Subscription

```powershell
New-AzManagementGroupSubscription `
-GroupId "Platform" `
-SubscriptionId "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

---

## Create Resource Group

```powershell
New-AzResourceGroup `
-Name "Finance-Prod-RG" `
-Location "Southeast Asia"
```

---

## Create Virtual Network

```powershell
New-AzVirtualNetwork `
-Name "Hub-VNet" `
-ResourceGroupName "Network-RG" `
-Location "Southeast Asia" `
-AddressPrefix "10.0.0.0/16"
```

---

## Create Log Analytics Workspace

```powershell
New-AzOperationalInsightsWorkspace `
-ResourceGroupName "Monitoring-RG" `
-Name "corp-security-law" `
-Location "Southeast Asia" `
-Sku PerGB2018
```

---

## Enable Microsoft Defender for Cloud

```powershell
Set-AzSecurityPricing `
-Name "VirtualMachines" `
-PricingTier "Standard"
```

---

## Assign Azure Policy

```powershell
New-AzPolicyAssignment `
-Name "AllowedLocations" `
-PolicyDefinitionName "Allowed locations"
```

---

## Review Secure Score

```powershell
Get-AzSecuritySecureScore
```

---

# 💰 Cost Optimization Best Practices

## Governance Controls

✅ Deploy only required resources

✅ Apply Azure Policy restrictions

✅ Separate Production and Development

✅ Standardize deployments

---

## Resource Optimization

✅ Use B-Series VM sizes

✅ Shut down VMs when not required

✅ Delete unused resources

✅ Reuse monitoring environments

✅ Minimize diagnostic retention periods

---

## Monitoring Optimization

✅ Collect required logs only

✅ Use Data Collection Rules

✅ Configure retention policies

✅ Avoid excessive ingestion charges

---

# 📸 Evidence Collection

## Screenshot 1

Management Group Hierarchy

```text
/docs/screenshots/lab23-management-groups.png
```

---

## Screenshot 2

Subscription Strategy

```text
/docs/screenshots/lab23-subscriptions.png
```

---

## Screenshot 3

Azure Policy Compliance

```text
/docs/screenshots/lab23-policy-compliance.png
```

---

## Screenshot 4

Hub-Spoke Network

```text
/docs/screenshots/lab23-network-topology.png
```

---

## Screenshot 5

Defender Secure Score

```text
/docs/screenshots/lab23-secure-score.png
```

---

## Screenshot 6

Microsoft Sentinel Overview

```text
/docs/screenshots/lab23-sentinel-overview.png
```

---

# 📊 Mermaid Diagram: Enterprise Landing Zone Architecture

```mermaid
flowchart TB

Tenant["Tenant Root Group"]

Platform["Platform"]

Identity["Identity"]
Management["Management"]
Connectivity["Connectivity"]

Landing["Landing Zones"]

Prod["Production"]
NonProd["Non-Production"]

FinanceProd["Finance-Prod"]
HRProd["HR-Prod"]
SalesProd["Sales-Prod"]

FinanceDev["Finance-Dev"]
HRDev["HR-Dev"]
SalesDev["Sales-Dev"]

Tenant --> Platform
Tenant --> Landing

ivity

Landing --> Prod
Landing --> NonProd

Prod --> FinanceProd
Prod --> HRProd
Prod --> SalesProd

NonProd --> FinanceDev
NonProd --> HRDev
NonProd --> SalesDev
```

---

# 📊 Mermaid Diagram: Security Boundary Model

```mermaid
flowchart LR

User --> MFA
MFA --> ConditionalAccess
ConditionalAccess --> PIM
PIM --> AzureResources

AzureResources --> Firewall
AzureResources --> NSG
AzureResources --> PrivateEndpoints

Firewall --> Defender
NSG --> Defender
PrivateEndpoints --> Defender

Defender --> Sentinel
Sentinel --> SOC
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

## Microsoft Defender for Cloud

https://learn.microsoft.com/azure/defender-for-cloud/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Microsoft Zero Trust

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Azure Landing Zone Architecture

✅ Security Boundary Design

✅ Subscription Segmentation

✅ Azure Governance

✅ Azure Policy Management

✅ RBAC Design

✅ Network Security Architecture

✅ Defender for Cloud

✅ SIEM/SOAR Integration

✅ Zero Trust Implementation

✅ Enterprise Security Architecture

✅ SC-100 Cybersecurity Architect Competencies

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design secure cloud foundations using Azure Landing Zones, governance frameworks, subscription strategies, security boundaries, and Zero Trust principles. You learned how to establish enterprise-scale governance, implement security controls, centralize monitoring, and create scalable architectures capable of supporting multi-business-unit environments.

Key concepts reinforced include:

- Azure Landing Zone Design
- Enterprise Governance Strategy
- Security Boundary Implementation
- RBAC and Least Privilege
- Azure Policy Enforcement
- Microsoft Defender for Cloud
- Microsoft Sentinel Integration
- Zero Trust Architecture Principles

Completing this lab provides practical experience aligned with **Microsoft Certified Cybersecurity Architect Expert (SC-100)** objectives and real-world enterprise cloud security architecture design practices.

---

> 💡 **Microsoft Security Architect Insight:**  
> Every successful Azure security architecture begins with a well-designed Landing Zone. Security, governance, compliance, networking, monitoring, and identity should be embedded into the architecture from day one rather than added later.
