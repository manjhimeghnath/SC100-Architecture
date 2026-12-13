# 🔐 Lab 15: Conditional Access Master Design

### *Designing Zero Trust Access Controls with Device Trust, Location Intelligence, Risk-Based Policies, and Authentication Contexts*

---

# 📘 Executive Summary

Microsoft Entra Conditional Access is the policy enforcement engine of Microsoft's Zero Trust architecture. It enables organizations to make dynamic access decisions based on identity, device posture, risk signals, locations, applications, and authentication strength requirements.

In this lab, you will design and implement an enterprise-grade Conditional Access architecture using **Device Controls**, **Location Controls**, **Risk-Based Access Policies**, and **Authentication Contexts**. You will also learn how Security Architects balance user productivity, security requirements, regulatory compliance, and operational simplicity while building scalable access control frameworks.

By the end of this lab, you will gain Microsoft Cybersecurity Architect Expert-level knowledge of designing, implementing, and validating Conditional Access strategies for hybrid and cloud-first organizations.

---

# 🎯 Learning Objectives

After completing this lab, you will be able to:

✅ Design Conditional Access architectures aligned with Zero Trust

✅ Implement Device Compliance Controls

✅ Configure Location-Based Access Restrictions

✅ Deploy Risk-Based Conditional Access Policies

✅ Implement Authentication Contexts

✅ Design Authentication Strength Requirements

✅ Integrate Identity Protection Signals

✅ Protect Privileged Administrative Access

✅ Secure Business-Critical Applications

✅ Build Enterprise-Scale Access Governance Frameworks

---

# 🏗️ Zero Trust Conditional Access Architecture

```mermaid
flowchart LR

A[User Identity]
--> B[Conditional Access Engine]

C[Device Compliance]
--> B

D[Location Signal]
--> B

E[User Risk]
--> B

F[Sign-In Risk]
--> B

G[Authentication Context]
--> B

B --> H[Policy Evaluation]

H --> I[Grant Access]
H --> J[Block Access]
H --> K[Require MFA]
H --> L[Require Compliant Device]
H --> M[Require Authentication Strength]
```

---

# 🎯 Architect Focus

## Conditional Access as the Zero Trust Policy Engine

Conditional Access evaluates:

- Who is requesting access?
- What device is being used?
- From where is access occurring?
- How risky is the sign-in?
- Which application is being accessed?
- What security controls must be enforced?

---

# 🔑 Core Topics Covered

| Domain | Security Objective |
|----------|-------------------|
| Device Controls | Validate Trusted Endpoints |
| Location Controls | Restrict Geographic Access |
| User Risk | Evaluate User Threat Exposure |
| Sign-In Risk | Detect Suspicious Logins |
| Authentication Context | Protect Sensitive Resources |
| Authentication Strength | Enforce Strong Auth |
| Identity Protection | Dynamic Risk Mitigation |
| Application Access | Granular Zero Trust Enforcement |

---

# 🧰 Prerequisites

## Licensing Requirements

### Microsoft Entra ID P2

Required for:

- Identity Protection
- User Risk Policies
- Sign-In Risk Policies
- Authentication Context

---

## Azure Requirements

- Global Administrator
- Conditional Access Administrator
- Security Administrator

---

## Required Services

- Microsoft Entra ID
- Microsoft Intune
- Microsoft Defender XDR
- Microsoft Entra Identity Protection

---

## Lab Environment

- Azure Subscription
- Test User Accounts
- Test Devices
- Microsoft 365 Tenant

---

# 🧪 Lab Scenario

Contoso Corporation requires a modern access control architecture based on Zero Trust principles.

Business Requirements:

- Allow secure remote access
- Restrict access from high-risk locations
- Require compliant devices
- Protect privileged users
- Secure sensitive applications
- Minimize user friction

As the Security Architect, you must design Conditional Access policies to satisfy security and compliance requirements while maintaining productivity.

---

# 🚀 Lab Part 1: Review Existing Conditional Access Environment

---

## Step 1: Open Microsoft Entra Admin Center

Navigate to:

```text
https://entra.microsoft.com
```

---

## Step 2: Access Conditional Access Portal

Navigate:

```text
Identity
→ Protection
→ Conditional Access
```

---

## Step 3: Review Existing Policies

Inspect:

- Policy Assignments
- Targeted Applications
- User Scope
- Exclusions
- Grant Controls

---

### Expected Outcome

✅ Conditional Access Inventory Completed

✅ Existing Risks Identified

✅ Design Baseline Established

---

# 🚀 Lab Part 2: Device Controls Design

---

## Why Device Controls Matter

Conditional Access can verify device trustworthiness before allowing access.

Examples:

- Managed Device
- Compliant Device
- Hybrid Joined Device
- Intune Managed Device

---

## Step 1: Review Device Compliance

Navigate:

```text
Microsoft Intune
→ Devices
→ Compliance Policies
```

Verify:

- Device Encryption
- Antivirus Status
- Secure Boot
- OS Version

---

## Step 2: Create Device Compliance Policy

Policy Name:

```text
Require Compliant Device
```

Settings:

```text
Users: All Users
Apps: All Cloud Apps
Grant Access:
✓ Require Compliant Device
```

---

## Step 3: Test Device Access

Validate:

✅ Compliant Device Access

✅ Non-Compliant Device Block

---

### Device Control Architecture

```mermaid
flowchart LR

A[User]

--> B[Managed Device]

B --> C[Intune Compliance]

C --> D[Conditional Access]

D --> E[Grant Access]
```

---

# 🚀 Lab Part 3: Implement Location Controls

---

## Why Location Controls?

Reduce unauthorized access from:

- High-Risk Countries
- Unknown Locations
- Restricted Regions

---

## Step 1: Configure Named Locations

Navigate:

```text
Conditional Access
→ Named Locations
```

Create:

- Corporate Offices
- Trusted Networks
- Restricted Regions

---

## Step 2: Build Location Policy

Policy:

```text
Block High-Risk Countries
```

Conditions:

```text
Users:
All Users

Locations:
Selected Countries

Grant:
Block Access
```

---

## Step 3: Validate Policy

Test:

✅ Trusted Network Access

✅ Restricted Region Block

---

### Location Control Model

```mermaid
flowchart LR

A[User Location]

--> B[Named Location]

--> C[Conditional Access]

--> D[Grant or Block]
```

---

# 🚀 Lab Part 4: Configure Risk-Based Access

---

## Identity Protection Signals

Evaluate:

- User Risk
- Sign-In Risk
- Leaked Credentials
- Anonymous IP Usage
- Impossible Travel

---

## Step 1: Review Identity Protection

Navigate:

```text
Identity Protection
→ Risky Users
```

Review:

- User Risk Level
- Risk Detections
- Risk History

---

## Step 2: Create User Risk Policy

Configuration:

```text
Users:
All Users

User Risk:
High

Control:
Require Password Change
```

---

## Step 3: Create Sign-In Risk Policy

Configuration:

```text
Users:
All Users

Sign-In Risk:
Medium and Above

Grant:
Require MFA
```

---

### Risk-Based Access Model

```mermaid
flowchart TD

A[User Sign-In]

--> B[Risk Evaluation]

B --> C[Low Risk]

B --> D[Medium Risk]

B --> E[High Risk]

C --> F[Allow Access]

D --> G[Require MFA]

E --> H[Block or Remediate]
```

---

# 🚀 Lab Part 5: Authentication Context Design

---

## What is Authentication Context?

Authentication Context provides granular protection for sensitive resources.

Examples:

- Financial Data
- HR Applications
- Production Systems
- Administrative Portals

---

## Step 1: Create Authentication Context

Navigate:

```text
Conditional Access
→ Authentication Context
```

Create:

```text
High-Security Resource
```

---

## Step 2: Create Context-Aware Policy

Settings:

```text
Authentication Context:
High-Security Resource

Grant Control:
Require MFA

Require Authentication Strength
```

---

## Step 3: Associate Context

Assign to:

- SharePoint Sites
- Sensitive Applications
- Administrative Services

---

### Authentication Context Architecture

```mermaid
flowchart LR

A[Protected Resource]

--> B[Authentication Context]

--> C[Conditional Access]

--> D[Authentication Strength]

--> E[Access Decision]
```

---

# 🚀 Lab Part 6: Authentication Strength Design

---

## Available Authentication Strengths

### Standard MFA

Examples:

- Authenticator App
- SMS
- Phone Call

---

### Strong MFA

Examples:

- FIDO2
- Windows Hello for Business
- Certificate-Based Authentication

---

### Phishing-Resistant MFA

Examples:

- FIDO2 Security Keys
- Certificate-Based Authentication

---

## Create Authentication Strength Policy

Require:

```text
FIDO2 Security Key
OR
Windows Hello for Business
```

Apply To:

```text
Privileged Administrators
```

---

### Expected Outcome

✅ Phishing-Resistant MFA Implemented

✅ Privileged Access Protected

---

# 🚀 Lab Part 7: Administrative Access Protection

---

## Protected Roles

Protect:

- Global Administrator
- Security Administrator
- Conditional Access Administrator
- Privileged Role Administrator

---

## Policy Configuration

Require:

✅ MFA

✅ Compliant Device

✅ Low Sign-In Risk

✅ Trusted Location

---

### Administrator Protection Architecture

```mermaid
flowchart TD

A[Administrator Login]

--> B[MFA]

--> C[Risk Evaluation]

--> D[Compliant Device]

--> E[Trusted Location]

--> F[Access Granted]
```

---

# 🚀 Lab Part 8: Design Conditional Access Governance

---

## Governance Controls

Implement:

### Policy Documentation

Document:

- Purpose
- Users
- Applications
- Exceptions

---

### Change Management

Require:

- Testing
- Approval
- Rollback Procedure

---

### Emergency Access

Create:

```text
Break Glass Accounts
```

Requirements:

- Excluded from Conditional Access
- Monitored Continuously
- Strong Password Protection

---

## Governance Checklist

✅ Documentation

✅ Change Control

✅ Emergency Access

✅ Testing Procedures

✅ Policy Review Cycle

---

# 🚀 Lab Part 9: Validate Architecture

---

## Validation Tests

### User Access

✅ Allowed

### High-Risk Sign-In

✅ Challenged

### Restricted Location

✅ Blocked

### Non-Compliant Device

✅ Blocked

### Authentication Context

✅ Applied

---

## Architect Review Checklist

| Security Area | Validation |
|-------------|------------|
| Device Controls | ✅ |
| Location Controls | ✅ |
| Risk-Based Policies | ✅ |
| Authentication Context | ✅ |
| MFA Enforcement | ✅ |
| Governance Controls | ✅ |

---

# 🤖 Automation Section (PowerShell)

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes "Policy.Read.All","Policy.ReadWrite.ConditionalAccess"
```

---

## List Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## List Named Locations

```powershell
Get-MgIdentityConditionalAccessNamedLocation
```

---

## Review Authentication Contexts

```powershell
Get-MgIdentityConditionalAccessAuthenticationContextClassReference
```

---

## Review Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Review Risky Users

```powershell
Get-MgRiskyUser
```

---

## Export Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy |
Export-Csv CAPolicies.csv -NoTypeInformation
```

---

## Export Risky Users

```powershell
Get-MgRiskyUser |
Export-Csv RiskyUsers.csv -NoTypeInformation
```

---

## Review Directory Roles

```powershell
Get-MgDirectoryRole
```

---

## Generate Conditional Access Inventory

```powershell
Get-MgIdentityConditionalAccessPolicy |
Select-Object DisplayName,State |
Export-Csv CAInventory.csv -NoTypeInformation
```

---

# 💰 Cost Optimization Best Practices

✅ Use Test Users Instead of Production Users

✅ Validate Policies Using Report-Only Mode

✅ Start with Small Pilot Groups

✅ Reuse Existing Intune Environment

✅ Use Existing Entra ID P2 Licensing

✅ Avoid Duplicate Policies

✅ Optimize Authentication Strength Policies

✅ Use Dynamic Groups for Administration

✅ Periodically Review Unused Policies

✅ Monitor Identity Protection Consumption

---

# 📸 Evidence Collection

Capture screenshots of:

## Screenshot 1

Conditional Access Dashboard

---

## Screenshot 2

Device Compliance Policy

---

## Screenshot 3

Named Locations Configuration

---

## Screenshot 4

Location-Based Policy

---

## Screenshot 5

Risk-Based Access Policy

---

## Screenshot 6

Identity Protection Dashboard

---

## Screenshot 7

Authentication Context Configuration

---

## Screenshot 8

Authentication Strength Policy

---

## Screenshot 9

Privileged Access Protection Policy

---

## Screenshot 10

Conditional Access Governance Documentation

---

# 📊 Success Validation Checklist

| Validation Item | Status |
|----------------|---------|
| Device Controls Implemented | ⬜ |
| Location Controls Configured | ⬜ |
| Risk-Based Policies Enabled | ⬜ |
| Authentication Context Created | ⬜ |
| Authentication Strength Configured | ⬜ |
| MFA Enforced | ⬜ |
| Admin Protection Validated | ⬜ |
| Governance Controls Implemented | ⬜ |
| Report-Only Testing Completed | ⬜ |
| Zero Trust Design Approved | ⬜ |

---

# 🎓 Cybersecurity Architect Design Principles

## Verify Explicitly

Always verify identity and access context.

---

## Least Privilege

Grant only necessary access.

---

## Assume Breach

Evaluate every sign-in as potentially hostile.

---

## Phishing-Resistant Authentication

Adopt stronger authentication wherever possible.

---

## Adaptive Security

Use risk signals to dynamically adjust controls.

---

## Governance First

Access policies must support compliance and operational governance.

---

# 📚 Further Learning Resources

## Microsoft Entra Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

---

## Authentication Context

https://learn.microsoft.com/entra/identity/conditional-access/concept-conditional-access-cloud-apps

---

## Authentication Strength

https://learn.microsoft.com/entra/identity/authentication/concept-authentication-strengths

---

## Identity Protection

https://learn.microsoft.com/entra/id-protection/

---

## Zero Trust Architecture

https://learn.microsoft.com/security/zero-trust/

---

## Microsoft Graph PowerShell

https://learn.microsoft.com/powershell/microsoftgraph/

---

## Entra Security Best Practices

https://learn.microsoft.com/entra/architecture/

---

# 🏁 Take Away from this Lab

This lab demonstrated how a Microsoft Security Architect can design a comprehensive Conditional Access strategy using **Device Controls**, **Location Controls**, **Risk-Based Access**, and **Authentication Contexts** to enforce Zero Trust principles across the enterprise.

You learned how to secure identities using adaptive access controls, device compliance validation, risk-aware authentication decisions, phishing-resistant authentication methods, and granular authorization mechanisms that protect business-critical resources while supporting user productivity.

> **Key Architect Lesson:** Conditional Access is the heart of Zero Trust enforcement in Microsoft Entra. Effective Security Architects design policies that dynamically evaluate identity, device, location, risk, and resource sensitivity to make intelligent access decisions while balancing security, usability, and governance across the organization.

---

## 📌 Lab Metadata

| Property | Value |
|----------|----------|
| Lab Number | 15 |
| Domain | Identity & Access Management |
| Architect Focus | Conditional Access Master Design |
| Skill Level | Microsoft Cybersecurity Architect Expert (SC-100) |
| Estimated Duration | 3–4 Hours |
| Microsoft Services | Microsoft Entra ID, Identity Protection, Intune |
| Core Topics | Device Controls, Location Controls, Risk-Based Access, Authentication Context |
| Security Framework | Zero Trust |
| Repository Track | Microsoft Security Architect Expert Labs |
| Primary Outcome | Enterprise Conditional Access Architecture |
