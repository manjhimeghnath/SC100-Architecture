# 🔐 Lab 24: Hybrid Infrastructure Security
### Securing Active Directory, Hybrid Identity, Azure Arc, and Enterprise Connectivity Across Hybrid Environments

<p align="center">

![Azure](https://img.shields.io/badge/Hybrid-Security-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Hybrid](https://img.shields.io/badge/Microsoft-Hybrid%20Identity-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Modern enterprises rarely operate entirely in the cloud. Most organizations maintain a combination of on-premises infrastructure, Active Directory Domain Services (AD DS), cloud workloads, and hybrid applications. As a Microsoft Cybersecurity Architect, securing this hybrid ecosystem is a critical responsibility.

This hands-on lab focuses on designing and implementing a secure Hybrid Infrastructure Security architecture using:

- Active Directory Domain Services (AD DS)
- Microsoft Entra Hybrid Identity
- Azure Arc
- Secure Hybrid Connectivity
- Zero Trust Security Principles
- Microsoft Defender Integration
- Azure Governance Controls

By completing this lab, you will understand how to securely integrate on-premises environments with Azure while maintaining governance, identity protection, monitoring, and compliance.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Understand Hybrid Infrastructure Security Architecture

✅ Design Hybrid Identity using Microsoft Entra ID

✅ Deploy and manage Azure Arc-enabled servers

✅ Secure Active Directory Domain Services (AD DS)

✅ Implement Hybrid Authentication Models

✅ Configure Secure Connectivity between Azure and On-Premises environments

✅ Apply Zero Trust principles to Hybrid Infrastructure

✅ Integrate Microsoft Defender security controls

✅ Monitor Hybrid Resources using Azure services

✅ Align Hybrid Infrastructure Security with SC-100 Security Architect requirements

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Identity Security | Hybrid Identity |
| Infrastructure Security | AD DS Security |
| Hybrid Management | Azure Arc |
| Networking | Secure Connectivity |
| Governance | Azure Policy |
| Monitoring | Azure Monitor |
| Cloud Security | Defender for Cloud |
| Zero Trust | Identity & Network Protection |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| AD DS | On-Premises Identity Services |
| Microsoft Entra ID | Cloud Identity Provider |
| Azure AD Connect Cloud Sync | Identity Synchronization |
| Azure Arc | Hybrid Resource Management |
| Defender for Cloud | Security Posture Management |
| Azure Monitor | Monitoring & Visibility |
| Azure Policy | Governance Enforcement |
| Azure VPN Gateway | Secure Connectivity |
| ExpressRoute | Private Azure Connectivity |
| Microsoft Sentinel | Security Operations |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Permissions
- Owner Access to Azure Subscription

## On-Premises Requirements

- Windows Server 2022 VM
- Active Directory Domain Services
- DNS Server
- Internet Connectivity

## Recommended Licenses

- Microsoft Entra ID P2
- Microsoft Defender for Cloud
- Microsoft Sentinel
- Azure Arc

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Active Directory Concepts
- Azure Networking Basics

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a hybrid infrastructure consisting of:

- On-Premises Active Directory
- Azure Virtual Machines
- Hybrid Identities
- Hybrid Workloads
- Branch Office Connectivity
- Security Operations Center (SOC)

The organization requires a secure, scalable, and compliant hybrid architecture aligned with Zero Trust principles.

As a Security Architect, your mission is to secure the organization's identity infrastructure, resource management, and connectivity between cloud and on-premises environments.

---

# 🏛️ Hybrid Infrastructure Security Architecture

```text
                     Microsoft Entra ID
                              │
                              │
                 Azure AD Connect Cloud Sync
                              │
                              │
┌──────────────────────────────────────────────────────┐
│             On-Premises Datacenter                   │
│                                                      │
│   Active Directory Domain Services (AD DS)          │
│                 │                                    │
│           Domain Controllers                         │
│                 │                                    │
│            Member Servers                            │
└──────────────────────────────────────────────────────┘
                              │
                    VPN / ExpressRoute
                              │
                              │
┌──────────────────────────────────────────────────────┐
│                    Microsoft Azure                   │
│                                                      │
│ Azure Arc Enabled Servers                            │
│ Microsoft Defender for Cloud                         │
│ Azure Monitor                                        │
│ Microsoft Sentinel                                   │
└──────────────────────────────────────────────────────┘
```

---

# 🔬 Lab Exercise 1: Secure Active Directory Domain Services (AD DS)

## Objective

Establish a secure and hardened Active Directory environment.

---

## Step 1: Verify Domain Controller Health

Open:

```powershell
dcdiag /v
```

Review:

- DNS Health
- Replication
- SYSVOL Status
- Authentication

---

## Step 2: Review Domain Functional Level

Navigate:

```text
Active Directory Domains and Trusts
```

Verify:

```text
Windows Server 2016+
```

functional level.

---

## Step 3: Harden AD DS

Implement:

- Strong Password Policy
- Account Lockout Policy
- Protected Users Group
- Tiered Administrative Accounts

---

## Step 4: Validate Hardened Configuration

Review:

- Domain Controllers
- Administrative Accounts
- Authentication Policies

✅ Validation Check

AD DS security baseline is successfully implemented.

---

# 🔬 Lab Exercise 2: Configure Hybrid Identity

## Objective

Integrate on-premises Active Directory with Microsoft Entra ID.

---

## Step 1: Deploy Azure AD Connect Cloud Sync

Navigate:

```text
Microsoft Entra Admin Center
```

Open:

```text
Hybrid Identity
```

Configure:

```text
Cloud Sync
```

---

## Step 2: Enable Synchronization

Synchronize:

- Users
- Groups
- Devices

---

## Step 3: Verify Synchronization

Navigate:

```text
Users → Hybrid Users
```

Verify:

- Synced Users
- Synced Groups
- Source Anchor

✅ Validation Check

Hybrid identities are synchronized successfully.

---

# 🔬 Lab Exercise 3: Implement Hybrid Authentication Security

## Step 1: Enable Multi-Factor Authentication

Configure MFA for:

- Administrators
- Privileged Users
- Security Teams

---

## Step 2: Create Conditional Access Policies

Implement:

| Policy | Objective |
|----------|-------------|
| Require MFA | Strong Authentication |
| Block Legacy Authentication | Reduce Attack Surface |
| Require Compliant Devices | Device Security |
| Risk-based Access | Identity Protection |

---

## Step 3: Test User Access

Validate:

- Hybrid Authentication
- MFA Challenges
- Conditional Access Enforcement

✅ Validation Check

Hybrid authentication security controls are functioning correctly.

---

# 🔬 Lab Exercise 4: Deploy Azure Arc

## Objective

Manage on-premises resources through Azure.

---

## Step 1: Navigate to Azure Arc

Open:

```text
Azure Arc
```

---

## Step 2: Generate Onboarding Script

Select:

```text
Servers
```

Generate installation script.

---

## Step 3: Register Server

Run onboarding script on:

```text
AD-Server01
```

---

## Step 4: Validate Azure Arc Registration

Verify:

```text
Azure Arc → Servers
```

Confirm:

```text
Connected
```

status.

✅ Validation Check

Server appears successfully as Azure Arc-enabled resource.

---

# 🔬 Lab Exercise 5: Secure Azure Arc Resources

## Step 1: Enable Defender for Cloud

Navigate:

```text
Microsoft Defender for Cloud
```

Enable:

- Defender for Servers
- Vulnerability Assessment
- Endpoint Protection

---

## Step 2: Assign Azure Policies

Apply policies to Arc-enabled machines:

- Security Baselines
- Monitoring Policies
- Compliance Controls

---

## Step 3: Validate Recommendations

Review:

```text
Defender Recommendations
```

✅ Validation Check

Security recommendations are generated successfully.

---

# 🔬 Lab Exercise 6: Implement Secure Connectivity

## Objective

Protect communication between Azure and On-Premises infrastructure.

---

## Step 1: Create Virtual Network Gateway

Deploy:

```text
Azure VPN Gateway
```

---

## Step 2: Configure Site-to-Site VPN

Configure:

```text
On-Premises ↔ Azure
```

connectivity.

---

## Step 3: Validate Connectivity

Run:

```powershell
Test-NetConnection
```

Validate communication.

---

## Step 4: Evaluate ExpressRoute (Optional)

Review architecture advantages:

- Private Connectivity
- Reduced Exposure
- Lower Latency
- Regulatory Compliance

✅ Validation Check

Secure hybrid connectivity established.

---

# 🔬 Lab Exercise 7: Enable Hybrid Monitoring

## Step 1: Create Log Analytics Workspace

Deploy:

```text
Hybrid-LAW
```

---

## Step 2: Enable Azure Monitor Agent

Install:

```text
Azure Monitor Agent
```

on Arc-enabled machines.

---

## Step 3: Connect to Microsoft Sentinel

Deploy:

```text
Microsoft Sentinel
```

and onboard data sources.

---

## Step 4: Validate Monitoring

Review:

- Security Incidents
- Analytics Rules
- Hunting Queries
- Workbooks

✅ Validation Check

Hybrid infrastructure telemetry is visible.

---

# 🔬 Lab Exercise 8: Apply Zero Trust to Hybrid Infrastructure

## Identity Controls

Implement:

- MFA
- Conditional Access
- PIM
- Identity Protection

---

## Device Controls

Implement:

- Defender for Endpoint
- Device Compliance

---

## Network Controls

Implement:

- VPN Security
- ExpressRoute Security
- NSGs
- Segmentation

---

## Data Controls

Implement:

- Encryption
- Key Vault
- DLP

---

## Monitoring Controls

Implement:

- Sentinel
- Defender for Cloud
- Azure Monitor

✅ Validation Check

Zero Trust security controls are operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Verify Domain Controller Health

```powershell
dcdiag /v
```

---

## Install Azure AD Connect Provisioning Agent

```powershell
Start-Process AzureADConnectProvisioningAgentSetup.exe
```

---

## Login to Azure Arc

```powershell
az login
```

---

## Install Azure Arc Agent

```powershell
Invoke-WebRequest `
-Uri https://aka.ms/AzureConnectedMachineAgent `
-OutFile AzureArcAgent.msi
```

---

## Install Agent

```powershell
msiexec /i AzureArcAgent.msi
```

---

## Connect Server to Azure Arc

```powershell
azcmagent connect `
--resource-group Hybrid-RG `
--tenant-id xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx `
--location southeastasia `
--subscription-id xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

---

## Verify Azure Arc Status

```powershell
azcmagent show
```

---

## Create Log Analytics Workspace

```powershell
New-AzOperationalInsightsWorkspace `
-ResourceGroupName Hybrid-RG `
-Name Hybrid-LAW `
-Location SoutheastAsia `
-Sku PerGB2018
```

---

## Enable Defender for Cloud

```powershell
Set-AzSecurityPricing `
-Name VirtualMachines `
-PricingTier Standard
```

---

# 💰 Cost Optimization Best Practices

## Azure Arc Cost Management

✅ Onboard only required servers

✅ Use tagging and governance

✅ Remove stale resources

✅ Enable policies selectively

---

## Monitoring Cost Control

✅ Limit unnecessary log ingestion

✅ Configure retention policies

✅ Use Data Collection Rules

✅ Archive logs when possible

---

## Connectivity Cost Savings

✅ Use VPN during lab exercises

✅ Evaluate ExpressRoute only when required

✅ Shut down unused lab resources

---

# 📸 Evidence Collection

## Screenshot 1

AD DS Health Validation

```text
/docs/screenshots/lab24-ad-ds-health.png
```

---

## Screenshot 2

Hybrid Identity Synchronization

```text
/docs/screenshots/lab24-hybrid-identity.png
```

---

## Screenshot 3

Conditional Access Policies

```text
/docs/screenshots/lab24-conditional-access.png
```

---

## Screenshot 4

Azure Arc Connected Servers

```text
/docs/screenshots/lab24-azure-arc.png
```

---

## Screenshot 5

Defender for Cloud Recommendations

```text
/docs/screenshots/lab24-defender-recommendations.png
```

---

## Screenshot 6

Hybrid Connectivity Validation

```text
/docs/screenshots/lab24-hybrid-connectivity.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab24-sentinel-monitoring.png
```

---

# 📊 Mermaid Diagram: Hybrid Infrastructure Security Architecture

```mermaid
flowchart LR

AD["Active Directory"]
Sync["Cloud Sync"]

Entra["Microsoft Entra ID"]

VPN["VPN / ExpressRoute"]

Arc["Azure Arc"]

Defender["Defender for Cloud"]

Monitor["Azure Monitor"]

Sentinel["Microsoft Sentinel"]

AD --> Sync
Sync --> Entra

AD --> VPN

VPN --> Arc

Arc --> Defender
Arc --> Monitor

Defender --> Sentinel
Monitor --> Sentinel
```

---

# 📊 Mermaid Diagram: Hybrid Identity Security Flow

```mermaid
flowchart LR

User --> ADDS

ADDS --> CloudSync

CloudSync --> Entra

Entra --> MFA

MFA --> ConditionalAccess

ConditionalAccess --> AzureResource

AzureResource --> Defender

Defender --> Sentinel
```

---

# 📚 Microsoft Learn Resources

## Active Directory Security

https://learn.microsoft.com/windows-server/identity/ad-ds/

## Microsoft Entra Hybrid Identity

https://learn.microsoft.com/entra/identity/hybrid/

## Azure Arc

https://learn.microsoft.com/azure/azure-arc/

## Microsoft Defender for Cloud

https://learn.microsoft.com/azure/defender-for-cloud/

## Azure Monitor

https://learn.microsoft.com/azure/azure-monitor/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Zero Trust Guidance

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Active Directory Security Architecture

✅ Microsoft Entra Hybrid Identity

✅ Azure Arc Governance

✅ Hybrid Infrastructure Security

✅ Secure Connectivity Design

✅ Defender for Cloud Integration

✅ Security Monitoring

✅ Hybrid Authentication Security

✅ Zero Trust Implementation

✅ Enterprise Hybrid Security Architecture

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design and secure hybrid enterprise infrastructures by integrating Active Directory Domain Services, Microsoft Entra ID, Azure Arc, Defender for Cloud, and secure connectivity solutions.

You learned how to secure on-premises identity systems, synchronize identities into Microsoft Entra ID, onboard servers into Azure Arc, implement secure VPN connectivity, enforce governance through Azure policies, and monitor hybrid resources using Microsoft Sentinel.

Key concepts reinforced include:

- Active Directory Security
- Hybrid Identity Architecture
- Azure Arc Governance
- Secure Hybrid Connectivity
- Defender for Cloud
- Hybrid Monitoring
- Zero Trust Security
- Enterprise Security Architecture

Completing this lab provides practical experience aligned with **Microsoft Certified Cybersecurity Architect Expert (SC-100)** objectives and prepares you for designing secure hybrid infrastructures in real-world enterprise environments.

---

> 💡 **Microsoft Security Architect Insight:**  
> Hybrid environments significantly expand the attack surface. Successful Security Architects treat identity as the primary security boundary, extend governance consistently across on-premises and cloud assets through Azure Arc, and apply Zero Trust principles uniformly regardless of where resources reside.
