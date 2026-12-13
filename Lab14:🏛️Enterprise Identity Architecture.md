# 🏛️ Lab 14: Enterprise Identity Architecture

### *Designing Modern Enterprise Identity Solutions with Microsoft Entra ID, Hybrid Identity, Federation, and Passwordless Authentication*

---

# 🎯 Lab Overview

Identity has become the primary security perimeter in modern enterprises. As organizations embrace cloud adoption, hybrid work, SaaS applications, and Zero Trust security principles, identity architecture plays a critical role in protecting users, applications, devices, workloads, and data.

This hands-on lab focuses on designing and implementing an **Enterprise Identity Architecture** using Microsoft Entra ID, Hybrid Identity, Federation Services, and Passwordless Authentication. The lab aligns with Microsoft Cybersecurity Architect Expert (SC-100) competencies and prepares learners to architect secure, scalable, and resilient identity solutions.

As a Security Architect, you will design an enterprise-grade identity platform that supports on-premises Active Directory, Microsoft Entra ID, cloud applications, third-party identity providers, and modern authentication methods.

---

# 📘 Executive Summary

Organizations require a unified identity strategy to support:

- Hybrid workforce access
- Cloud applications
- Legacy systems
- Zero Trust security
- Regulatory compliance
- Passwordless authentication

This lab demonstrates how Microsoft Entra ID serves as the identity control plane for enterprise environments while integrating with:

✅ Active Directory Domain Services (AD DS)

✅ Microsoft Entra Connect Sync

✅ Federation Services

✅ Conditional Access

✅ Identity Protection

✅ Passwordless Authentication

✅ Single Sign-On (SSO)

✅ Multi-Factor Authentication (MFA)

✅ Hybrid Identity Management

By completing this lab, you will gain practical enterprise architecture experience that reflects real-world identity transformation projects.

---

# 🏢 Business Scenario

## Company Profile

Contoso Global Manufacturing operates:

- 25,000 Employees
- Global Offices
- Azure and Microsoft 365
- On-Premises Datacenters
- Active Directory Forests
- Third-Party SaaS Applications
- Hybrid Workforce

Current challenges include:

- Multiple Identity Stores
- Password Fatigue
- Legacy Authentication
- Decentralized Access Management
- Inconsistent User Lifecycle Processes

As the Lead Security Architect, your objective is to create an Enterprise Identity Architecture using Microsoft Entra ID as the centralized identity platform.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Microsoft Entra ID Architecture

✅ Implement Hybrid Identity

✅ Configure Federation Services

✅ Enable Passwordless Authentication

✅ Implement Single Sign-On

✅ Secure Identity with Conditional Access

✅ Deploy Identity Protection Controls

✅ Design High Availability Identity Solutions

✅ Align Identity Architecture with Zero Trust

✅ Create Architect-Level Identity Diagrams

---

# 🧰 Prerequisites

## Azure Requirements

- Azure Subscription
- Microsoft Entra ID Tenant
- Global Administrator Role
- Security Administrator Role

---

## Hybrid Identity Requirements

- Windows Server Active Directory
- Domain Controller
- DNS Services
- Hybrid Test Environment

---

## Microsoft Licensing

### Recommended

- Microsoft Entra ID P1 or P2
- Microsoft 365 E5 Security
- Azure Subscription

---

## Required Tools

- Microsoft Entra Admin Center
- Active Directory Users and Computers
- PowerShell 7.x
- Microsoft Graph PowerShell SDK

---

# 🏗️ Enterprise Identity Architecture Overview

```mermaid
flowchart TD

Users --> EntraID[Microsoft Entra ID]

Users --> ActiveDirectory[On-Prem Active Directory]

ActiveDirectory --> EntraConnect[Microsoft Entra Connect]

EntraConnect --> EntraID

EntraID --> SaaSApps[SaaS Applications]

EntraID --> AzureApps[Azure Applications]

EntraID --> ConditionalAccess[Conditional Access]

ConditionalAccess --> MFA[MFA]

ConditionalAccess --> Passwordless[Passwordless]

EntraID --> IdentityProtection[Identity Protection]

IdentityProtection --> Sentinel[Microsoft Sentinel]
```

---

# 🔵 Part 1: Microsoft Entra Architecture

## Objective

Design and evaluate Microsoft Entra ID as the central enterprise identity platform.

---

## Step 1: Review Tenant Configuration

Navigate:

```text
Microsoft Entra Admin Center
→ Overview
```

Review:

- Tenant Name
- Tenant ID
- Domain Configuration
- Licensing

---

## Step 2: Review Identity Components

Evaluate:

- Users
- Groups
- Devices
- Applications
- Roles

---

## Step 3: Review Role-Based Access Control

Navigate:

```text
Microsoft Entra Admin Center
→ Roles and Administrators
```

Assess:

- Privileged Roles
- Custom Roles
- Role Assignments

---

## Step 4: Review Administrative Units

Analyze:

- Geographic Segmentation
- Business Unit Segmentation
- Delegated Administration

---

## Expected Results

✅ Tenant Architecture Assessed

✅ Identity Components Documented

✅ Administrative Model Reviewed

---

# 🔄 Part 2: Hybrid Identity Architecture

## Objective

Integrate on-premises Active Directory with Microsoft Entra ID.

---

## Step 1: Review Active Directory Environment

Verify:

- Domain Controllers
- Forest Structure
- Organizational Units
- DNS Services

---

## Step 2: Deploy Microsoft Entra Connect

Navigate:

```text
Microsoft Entra Admin Center
→ Hybrid Identity
```

Configure:

- Password Hash Synchronization
- Pass-Through Authentication
- Seamless SSO

---

## Step 3: Configure Synchronization

Sync:

- Users
- Groups
- Contacts

Verify:

```text
Microsoft Entra ID
→ Users
```

---

## Step 4: Validate Hybrid Identity Health

Review:

```text
Microsoft Entra Connect Health
```

Validate:

- Synchronization Status
- Authentication Events
- Domain Controller Health

---

## Hybrid Identity Architecture

```mermaid
flowchart LR

OnPremAD[On-Prem Active Directory]

DomainControllers[Domain Controllers]

EntraConnect[Microsoft Entra Connect]

EntraID[Microsoft Entra ID]

OnPremAD --> DomainControllers

DomainControllers --> EntraConnect

EntraConnect --> EntraID

EntraID --> Microsoft365

EntraID --> AzureApps

EntraID --> SaaSApps
```

---

## Expected Results

✅ Hybrid Identity Operational

✅ Synchronization Successful

✅ Health Monitoring Enabled

---

# 🔐 Part 3: Federation Architecture

## Objective

Implement identity federation for enterprise applications.

---

## Step 1: Review Federation Requirements

Identify:

- External Partners
- SaaS Applications
- Third-Party Authentication Systems

---

## Step 2: Configure Enterprise Application

Navigate:

```text
Microsoft Entra Admin Center
→ Enterprise Applications
```

Create Application:

```text
Contoso HR Portal
```

---

## Step 3: Configure Federation Protocol

Select:

- SAML 2.0
- OpenID Connect
- OAuth 2.0

---

## Step 4: Configure Single Sign-On

Implement:

- Identity Provider Configuration
- Claims Mapping
- User Assignment

---

## Federation Architecture

```mermaid
flowchart LR

Users --> EntraID

EntraID --> SAML[SAML Provider]

EntraID --> OIDC[OpenID Connect]

SAML --> EnterpriseApps

OIDC --> CloudApps

EnterpriseApps --> Authorization

CloudApps --> Authorization
```

---

## Expected Results

✅ Federation Enabled

✅ SSO Configured

✅ Authentication Flow Validated

---

# 🔑 Part 4: Passwordless Authentication

## Objective

Implement modern authentication methods and eliminate password dependency.

---

## Step 1: Enable Passwordless Authentication

Navigate:

```text
Microsoft Entra Admin Center
→ Authentication Methods
```

Enable:

- Microsoft Authenticator
- FIDO2 Security Keys
- Windows Hello for Business

---

## Step 2: Configure Registration Campaign

Enable:

```text
Authentication Methods
→ Registration Campaign
```

Target:

- Pilot Users
- Administrators

---

## Step 3: Configure Windows Hello for Business

Deploy:

- Biometrics
- PIN Authentication
- Device Registration

---

## Step 4: Test Passwordless Sign-In

Verify Login Using:

- Face Recognition
- Fingerprint
- Authenticator App
- Security Key

---

## Passwordless Architecture

```mermaid
flowchart TD

User --> AuthenticationMethod

AuthenticationMethod --> Authenticator

AuthenticationMethod --> FIDO2

AuthenticationMethod --> WHFB

Authenticator --> EntraID

FIDO2 --> EntraID

WHFB --> EntraID
```

---

## Expected Results

✅ Passwordless Authentication Enabled

✅ Pilot Deployment Successful

✅ User Registration Completed

---

# 🛡️ Part 5: Conditional Access and Identity Protection

## Objective

Secure enterprise identities using Zero Trust principles.

---

## Step 1: Configure MFA Policy

Navigate:

```text
Microsoft Entra Admin Center
→ Conditional Access
```

Create Policy:

```text
Require MFA for All Users
```

---

## Step 2: Configure Identity Protection

Enable:

```text
User Risk Policies

Sign-In Risk Policies
```

---

## Step 3: Create Conditional Access Controls

Conditions:

- User Risk
- Device Compliance
- Location
- Application

---

## Step 4: Review Risky Users

Navigate:

```text
Identity Protection
→ Risky Users
```

Investigate:

- High-Risk Users
- Sign-In Risks
- Remediation Actions

---

## Zero Trust Identity Model

```mermaid
flowchart LR

User --> Identity

Identity --> ConditionalAccess

ConditionalAccess --> MFA

ConditionalAccess --> DeviceTrust

ConditionalAccess --> RiskAssessment

RiskAssessment --> AccessGranted

RiskAssessment --> AccessBlocked
```

---

## Expected Results

✅ MFA Enabled

✅ Risk Policies Configured

✅ Zero Trust Controls Implemented

---

# 📊 Enterprise Identity Architecture Review Matrix

| Identity Domain | Status |
|----------------|---------|
| Microsoft Entra ID | ⬜ |
| Hybrid Identity | ⬜ |
| Federation Services | ⬜ |
| Passwordless Authentication | ⬜ |
| Single Sign-On | ⬜ |
| Conditional Access | ⬜ |
| Identity Protection | ⬜ |
| Governance Controls | ⬜ |

---

# 🤖 Automation Section (PowerShell)

## Install Microsoft Graph Module

```powershell
Install-Module Microsoft.Graph -Scope CurrentUser
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph -Scopes `
"User.Read.All",
"Policy.Read.All",
"Directory.Read.All"
```

---

## Connect Azure

```powershell
Connect-AzAccount
```

---

## List Entra Users

```powershell
Get-MgUser
```

---

## List Entra Groups

```powershell
Get-MgGroup
```

---

## List Enterprise Applications

```powershell
Get-MgServicePrincipal
```

---

## Review Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## List Authentication Methods

```powershell
Get-MgPolicyAuthenticationMethodPolicy
```

---

## Review Directory Roles

```powershell
Get-MgDirectoryRole
```

---

## Export User Inventory

```powershell
Get-MgUser |
Export-Csv .\EntraUsers.csv -NoTypeInformation
```

---

## Export Group Inventory

```powershell
Get-MgGroup |
Export-Csv .\EntraGroups.csv -NoTypeInformation
```

---

# 🔎 Sample KQL Queries

## Risky Sign-Ins

```kusto
SigninLogs
| where RiskLevelAggregated != "none"
```

---

## Failed Authentication Attempts

```kusto
SigninLogs
| where ResultType != 0
```

---

## MFA Usage Analysis

```kusto
SigninLogs
| summarize count() by AuthenticationRequirement
```

---

## Passwordless Authentication Events

```kusto
SigninLogs
| where AuthenticationRequirement == "multiFactorAuthentication"
```

---

# 💰 Cost Optimization Best Practices

✅ Use Microsoft Developer Tenant

✅ Leverage Microsoft Learn Sandbox

✅ Use Trial Entra ID P2 Licenses

✅ Use Test Users Instead of Large User Sets

✅ Enable Passwordless for Pilot Users First

✅ Reuse Existing Azure Subscription

✅ Avoid Unnecessary Premium Features During Labs

✅ Configure Budget Alerts

✅ Remove Temporary Test Applications

✅ Use Existing Log Analytics Workspace

---

# 📸 Evidence Collection

Capture screenshots for:

## Screenshot 1

Microsoft Entra Tenant Overview

---

## Screenshot 2

Users and Groups Configuration

---

## Screenshot 3

Hybrid Identity Synchronization

---

## Screenshot 4

Microsoft Entra Connect Configuration

---

## Screenshot 5

Enterprise Application Federation

---

## Screenshot 6

Single Sign-On Configuration

---

## Screenshot 7

Passwordless Authentication Methods

---

## Screenshot 8

Windows Hello for Business Deployment

---

## Screenshot 9

Conditional Access Policies

---

## Screenshot 10

Identity Protection Dashboard

---

## Screenshot 11

Risky User Detection

---

## Screenshot 12

Zero Trust Identity Architecture Diagram

---

# ✅ Success Validation Checklist

| Validation Item | Status |
|-----------------|---------|
| Entra Architecture Reviewed | ⬜ |
| Hybrid Identity Configured | ⬜ |
| User Synchronization Working | ⬜ |
| Federation Implemented | ⬜ |
| SSO Operational | ⬜ |
| Passwordless Enabled | ⬜ |
| Conditional Access Configured | ⬜ |
| Identity Protection Enabled | ⬜ |
| Risk Monitoring Active | ⬜ |
| Zero Trust Identity Controls Validated | ⬜ |

---

# 🎓 Architect Insights

## Microsoft Entra Architecture

Microsoft Entra ID serves as the identity control plane for modern enterprises and Zero Trust implementations.

---

## Hybrid Identity

Most organizations operate in hybrid environments, making synchronization, authentication, and governance critical architectural considerations.

---

## Federation

Federation extends secure authentication to SaaS applications, business partners, and external organizations.

---

## Passwordless Authentication

Passwordless authentication significantly reduces phishing risks and improves user experience.

---

## Identity Security

Identity protection should combine risk-based controls, Conditional Access, MFA, and continuous monitoring.

---

# 🏛️ Enterprise Identity Lifecycle

```mermaid
flowchart LR

Create[User Provisioning]

Create --> Authenticate[Authentication]

Authenticate --> Authorize[Authorization]

Authorize --> Monitor[Monitoring]

Monitor --> Govern[Governance]

Govern --> Deprovision[Deprovisioning]
```

---

# 📚 Microsoft Learning Resources

## Microsoft Entra Documentation

https://learn.microsoft.com/entra/

---

## Hybrid Identity Documentation

https://learn.microsoft.com/entra/identity/hybrid/

---

## Microsoft Entra Connect

https://learn.microsoft.com/entra/identity/hybrid/connect/

---

## Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

---

## Identity Protection

https://learn.microsoft.com/entra/id-protection/

---

## Passwordless Authentication

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-passwordless

---

## Windows Hello for Business

https://learn.microsoft.com/windows/security/identity-protection/hello-for-business/

---

## Zero Trust Identity Guidance

https://learn.microsoft.com/security/zero-trust/identity/

---

# 🏁 Take Away from this Lab

In this lab, you designed and implemented an **Enterprise Identity Architecture** using **Microsoft Entra ID**, Hybrid Identity, Federation Services, Single Sign-On, Passwordless Authentication, and Zero Trust controls. You integrated on-premises Active Directory with cloud identity services, secured authentication flows, enabled federation, and deployed risk-based identity protection.

As a Microsoft Cybersecurity Architect, understanding identity architecture is fundamental because identity is the control plane that governs access to users, applications, devices, and data across hybrid and cloud environments.

> **Key Architect Lesson:** In modern cybersecurity architecture, identity is the new perimeter. A well-designed enterprise identity platform combines centralized identity management, hybrid integration, federation, passwordless authentication, Conditional Access, and continuous risk evaluation to deliver secure and seamless access across the digital estate.
