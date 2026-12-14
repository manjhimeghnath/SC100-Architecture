# 🔐 Lab 25: Security Service Edge (SSE) Architecture
### Building Identity-Centric Secure Access for Internet, Private Applications, and SaaS Services Using Zero Trust Principles

<p align="center">

![Azure](https://img.shields.io/badge/Microsoft-Security%20Service%20Edge-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Zero%20Trust-Identity%20Centric-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Traditional network security models relied heavily on VPN technology, network trust boundaries, and perimeter-based controls. However, with hybrid workforces, cloud-native applications, SaaS adoption, and remote users becoming the norm, modern organizations require a more scalable and secure access model.

Security Service Edge (SSE) represents the security component of Secure Access Service Edge (SASE), focusing on securing user access to Internet resources, SaaS applications, and private applications through identity-centric security controls rather than network-centric controls.

This hands-on lab focuses on designing and implementing an enterprise-grade Security Service Edge (SSE) Architecture using:

- Internet Access Security
- Private Application Access
- SaaS Application Protection
- Identity-Centric Access Controls
- Zero Trust Network Access (ZTNA)
- Conditional Access
- Continuous Verification
- Microsoft Entra Internet Access
- Microsoft Entra Private Access
- Microsoft Defender for Cloud Apps

By completing this lab, you will understand how Microsoft Security Architects modernize secure access architectures and transition organizations from traditional VPN-based models to Zero Trust access models.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Understand Security Service Edge (SSE) architecture

✅ Compare SSE with Traditional VPN architectures

✅ Implement Microsoft Entra Internet Access

✅ Configure Microsoft Entra Private Access

✅ Secure SaaS applications using identity controls

✅ Implement Zero Trust Network Access (ZTNA)

✅ Design Identity-Centric Security architectures

✅ Apply Conditional Access policies

✅ Implement Continuous Access Evaluation

✅ Integrate Microsoft Defender for Cloud Apps

✅ Build enterprise-grade secure access architectures

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Secure Access | SSE Architecture |
| Zero Trust | Identity-Centric Security |
| Identity Protection | Conditional Access |
| SaaS Security | Defender for Cloud Apps |
| Application Security | Private Access |
| Internet Security | Secure Internet Access |
| Access Governance | Policy Enforcement |
| Security Operations | Monitoring & Visibility |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Microsoft Entra Internet Access | Secure Internet Traffic |
| Microsoft Entra Private Access | Secure Private Applications |
| Conditional Access | Identity-Based Access Controls |
| Microsoft Entra ID | Authentication & Authorization |
| Continuous Access Evaluation | Session Protection |
| Microsoft Defender for Cloud Apps | SaaS Security |
| Global Secure Access | Unified Access Layer |
| ZTNA | Application-Level Connectivity |
| Microsoft Sentinel | Security Monitoring |
| Defender XDR | Threat Detection |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Permissions
- Security Administrator Permissions

## Microsoft Security Requirements

- Microsoft Entra ID P2
- Microsoft Defender for Cloud Apps
- Microsoft Defender XDR
- Microsoft Sentinel

## Recommended Lab Environment

- Windows 11 Client
- Hybrid User Account
- Microsoft 365 Tenant
- Test SaaS Application
- Azure Virtual Machine

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Identity and Access Management
- Zero Trust Principles
- Conditional Access

---

# 🏢 Enterprise Scenario

Contoso Corporation currently provides remote access through:

- Traditional VPN Infrastructure
- Firewall-Based Access Controls
- Publicly Exposed Applications
- SaaS Applications
- Hybrid Work Environments

The organization wants to:

- Reduce VPN dependency
- Improve user experience
- Strengthen identity-driven security
- Secure access to SaaS applications
- Provide secure private application access
- Implement Zero Trust Architecture

As a Microsoft Security Architect, your responsibility is to design and validate a modern Security Service Edge architecture.

---

# 🏛️ Security Service Edge (SSE) Architecture

```text
                    Users
                      │
                      │
        ┌──────────────────────────┐
        │ Microsoft Entra ID       │
        │ Identity Verification    │
        └──────────────────────────┘
                      │
          ┌───────────┼───────────┐
          │           │           │
          ▼           ▼           ▼

  Internet Access   SaaS Access   Private Access
       │               │               │
       ▼               ▼               ▼

 Microsoft       Defender for     Entra Private
 Entra           Cloud Apps       Access
 Internet
 Access

          │           │           │
          ▼           ▼           ▼

   Internet      SaaS Apps     Private Apps
                               Internal Apps
                               Datacenter Apps
```

---

# 🔬 Lab Exercise 1: Understand SSE vs Traditional VPN

## Objective

Understand why organizations are transitioning from VPN-centric security models to SSE architectures.

---

## Traditional VPN Challenges

| Challenge | Impact |
|------------|---------|
| Network-level access | Excessive trust |
| Flat network exposure | Lateral movement |
| Scalability limitations | Poor user experience |
| Infrastructure dependency | High operational cost |
| Limited visibility | Increased risk |

---

## SSE Advantages

| Feature | Benefit |
|-----------|-------------|
| Identity-Based Access | Least Privilege |
| Application-Based Connectivity | Reduced Attack Surface |
| Zero Trust Controls | Continuous Verification |
| Cloud-Native Scalability | Global Reach |
| Centralized Visibility | Better Monitoring |

---

✅ Validation Check

Understand core architectural differences between VPN and SSE.

---

# 🔬 Lab Exercise 2: Configure Microsoft Entra Internet Access

## Objective

Secure internet-bound traffic using identity-aware security controls.

---

## Step 1: Navigate to Global Secure Access

Open:

```text
Microsoft Entra Admin Center
```

Navigate:

```text
Global Secure Access
```

---

## Step 2: Enable Internet Access

Configure:

```text
Microsoft Entra Internet Access
```

---

## Step 3: Configure Traffic Profiles

Enable:

- Web Traffic
- Microsoft 365 Traffic
- Policy-Based Routing

---

## Step 4: Validate Traffic Inspection

Verify:

- User Authentication
- Policy Evaluation
- Traffic Enforcement

✅ Validation Check

Internet traffic is governed by identity-centric controls.

---

# 🔬 Lab Exercise 3: Configure Microsoft Entra Private Access

## Objective

Provide secure access to internal applications without VPN.

---

## Step 1: Enable Private Access

Open:

```text
Global Secure Access
```

Enable:

```text
Microsoft Entra Private Access
```

---

## Step 2: Deploy Connector

Deploy:

```text
Private Access Connector
```

inside the datacenter or Azure environment.

---

## Step 3: Publish Internal Application

Example:

```text
HR Application
```

```text
Payroll Portal
```

```text
Finance ERP
```

---

## Step 4: Test Application Access

Validate:

- User Authentication
- Authorization
- Access Enforcement

✅ Validation Check

Users access applications without VPN connectivity.

---

# 🔬 Lab Exercise 4: Secure SaaS Application Access

## Objective

Provide secure SaaS connectivity using identity-driven controls.

---

## Step 1: Open Defender for Cloud Apps

Navigate:

```text
Microsoft Defender Portal
```

Open:

```text
Cloud Apps
```

---

## Step 2: Integrate SaaS Application

Examples:

- Salesforce
- ServiceNow
- Workday
- Box
- GitHub

---

## Step 3: Configure Cloud App Policies

Create:

- Session Policies
- Access Policies
- Data Protection Policies

---

## Step 4: Monitor User Sessions

Review:

- Downloads
- Uploads
- Risky Activities

✅ Validation Check

SaaS applications are monitored and protected.

---

# 🔬 Lab Exercise 5: Implement Identity-Centric Controls

## Objective

Apply Zero Trust identity verification.

---

## Step 1: Create Conditional Access Policies

Implement:

| Policy | Objective |
|-----------|------------|
| Require MFA | Identity Verification |
| Device Compliance | Trusted Devices |
| Location Restrictions | Risk Reduction |
| Risk-Based Policies | Adaptive Security |

---

## Step 2: Configure Continuous Access Evaluation

Enable:

```text
Continuous Access Evaluation (CAE)
```

---

## Step 3: Configure Session Controls

Implement:

- Session Monitoring
- Sign-In Risk Evaluation
- Token Revocation

✅ Validation Check

Identity becomes the primary access control plane.

---

# 🔬 Lab Exercise 6: Implement Zero Trust Network Access (ZTNA)

## Objective

Replace network-level trust with application-level trust.

---

## Step 1: Define Application Access Groups

Create:

```text
HR Users
Finance Users
Engineering Users
```

---

## Step 2: Assign Application Access

Example:

```text
HR Users → HR Portal

Finance Users → ERP Platform

Engineering Users → DevOps Platform
```

---

## Step 3: Validate ZTNA Enforcement

Verify:

- Least Privilege Access
- Application Isolation
- User-Based Authorization

✅ Validation Check

Users access only authorized applications.

---

# 🔬 Lab Exercise 7: Enable Security Monitoring

## Step 1: Integrate Microsoft Sentinel

Connect:

- Entra ID Logs
- Conditional Access Logs
- Global Secure Access Logs
- Defender for Cloud Apps

---

## Step 2: Configure Analytics Rules

Create detections for:

- Impossible Travel
- Suspicious Authentication
- Unusual Application Access

---

## Step 3: Review Security Incidents

Validate:

- Detection
- Investigation
- Response

✅ Validation Check

Security operations visibility is established.

---

# 🔬 Lab Exercise 8: Build a Complete Enterprise SSE Architecture

## Security Controls Implemented

### Identity Layer

- MFA
- Conditional Access
- CAE
- Risk-Based Policies

---

### Internet Access Layer

- Secure Internet Traffic
- Content Filtering
- Policy Enforcement

---

### SaaS Layer

- Session Monitoring
- Data Protection
- Threat Detection

---

### Private Access Layer

- Application-Based Access
- Zero Trust Network Access

---

### Monitoring Layer

- Microsoft Sentinel
- Defender XDR
- Defender for Cloud Apps

✅ Validation Check

Enterprise SSE Architecture is fully operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes "Policy.ReadWrite.ConditionalAccess"
```

---

## Retrieve Conditional Access Policies

```powershell
Get-MgIdentityConditionalAccessPolicy
```

---

## Retrieve Named Locations

```powershell
Get-MgIdentityConditionalAccessNamedLocation
```

---

## Retrieve Security Defaults

```powershell
Get-MgPolicyIdentitySecurityDefaultEnforcementPolicy
```

---

## Retrieve Users

```powershell
Get-MgUser
```

---

## Review Sign-In Events

```powershell
Get-MgAuditLogSignIn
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

## Connect to Microsoft Sentinel

```powershell
Connect-AzAccount
```

---

## Retrieve Sentinel Incidents

```powershell
Get-AzSentinelIncident
```

---

# 💰 Cost Optimization Best Practices

## SSE Deployment

✅ Enable services gradually

✅ Pilot with selected user groups

✅ Test policies before broad deployment

✅ Avoid duplicate security controls

---

## Monitoring Optimization

✅ Retain only required logs

✅ Use Data Collection Rules

✅ Leverage Workbooks for reporting

✅ Archive historical logs

---

## Licensing Optimization

✅ Use appropriate Entra licensing

✅ Review SaaS integrations periodically

✅ Remove unused connectors

---

# 📸 Evidence Collection

## Screenshot 1

Global Secure Access Overview

```text
/docs/screenshots/lab25-global-secure-access.png
```

---

## Screenshot 2

Microsoft Entra Internet Access

```text
/docs/screenshots/lab25-internet-access.png
```

---

## Screenshot 3

Microsoft Entra Private Access

```text
/docs/screenshots/lab25-private-access.png
```

---

## Screenshot 4

Conditional Access Policies

```text
/docs/screenshots/lab25-conditional-access.png
```

---

## Screenshot 5

Defender for Cloud Apps Dashboard

```text
/docs/screenshots/lab25-defender-cloud-apps.png
```

---

## Screenshot 6

ZTNA Application Access

```text
/docs/screenshots/lab25-ztna-validation.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab25-sentinel-monitoring.png
```

---

# 📊 Mermaid Diagram: Security Service Edge Reference Architecture

```mermaid
flowchart TB

User["Remote Users"]

Entra["Microsoft Entra ID"]

CA["Conditional Access"]

GSA["Global Secure Access"]

Internet["Entra Internet Access"]

Private["Entra Private Access"]

MDCA["Defender for Cloud Apps"]

InternetApps["Internet Resources"]

SaaSApps["SaaS Applications"]

PrivateApps["Private Applications"]

Sentinel["Microsoft Sentinel"]

User --> Entra
Entra --> CA
CA --> GSA

GSA --> Internet
GSA --> Private
GSA --> MDCA

Internet --> InternetApps
MDCA --> SaaSApps
Private --> PrivateApps

Internet --> Sentinel
Private --> Sentinel
MDCA --> Sentinel
```

---

# 📊 Mermaid Diagram: Identity-Centric Access Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant ConditionalAccess
participant SSE
participant Application

User->>EntraID: Authentication Request

EntraID->>ConditionalAccess: Evaluate Identity

ConditionalAccess->>ConditionalAccess: MFA + Device + Risk Validation

ConditionalAccess->>SSE: Permit Access

SSE->>Application: Secure Application Connection

Application-->>User: Authorized Session

Note over SSE,Application: Continuous Verification and Monitoring
```

---

# 📊 Mermaid Diagram: Traditional VPN vs SSE Access Model

```mermaid
flowchart LR

subgraph Traditional_VPN
User1[Remote User]
VPN[VPN Gateway]
Network[Corporate Network]
Apps1[All Internal Applications]

User1 --> VPN
VPN --> Network
Network --> Apps1
end

subgraph Modern_SSE
User2[Remote User]
Identity[Identity Verification]
ZTNA[ZTNA Policy Engine]
Apps2[Authorized Application Only]

User2 --> Identity
Identity --> ZTNA
ZTNA --> Apps2
end
```

---

# 📚 Microsoft Learn Resources

## Global Secure Access

https://learn.microsoft.com/entra/global-secure-access/

## Microsoft Entra Internet Access

https://learn.microsoft.com/entra/global-secure-access/concept-internet-access

## Microsoft Entra Private Access

https://learn.microsoft.com/entra/global-secure-access/concept-private-access

## Microsoft Defender for Cloud Apps

https://learn.microsoft.com/defender-cloud-apps/

## Conditional Access

https://learn.microsoft.com/entra/identity/conditional-access/

## Zero Trust Guidance

https://learn.microsoft.com/security/zero-trust/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ Security Service Edge (SSE) Architecture

✅ Microsoft Entra Internet Access

✅ Microsoft Entra Private Access

✅ Zero Trust Network Access (ZTNA)

✅ SaaS Security Architecture

✅ Identity-Centric Security Design

✅ Conditional Access Architecture

✅ Continuous Access Evaluation

✅ Microsoft Defender for Cloud Apps

✅ Modern Remote Access Architecture

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how modern organizations replace traditional VPN-based access models with Security Service Edge (SSE) architectures built on Zero Trust principles. By leveraging Microsoft Entra Internet Access, Microsoft Entra Private Access, Conditional Access, and Defender for Cloud Apps, organizations can provide secure connectivity to Internet, SaaS, and private applications while significantly reducing attack surfaces.

Key concepts reinforced include:

- SSE Architecture Design
- Internet Access Security
- Private Application Security
- SaaS Access Protection
- Identity-Centric Controls
- Zero Trust Network Access (ZTNA)
- Conditional Access Enforcement
- Continuous Verification
- Security Monitoring and Analytics

Completing this lab provides practical experience with one of the most important modern security architecture patterns expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and enterprise security consultant.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Traditional VPNs were designed to connect users to networks. Security Service Edge (SSE) is designed to connect verified identities to authorized applications. As a Microsoft Security Architect, your goal should not be to provide network access, but to provide secure, least-privileged access to business resources based on identity, device posture, risk signals, and continuous verification. The future of enterprise access is identity-centric, application-aware, and Zero Trust by design.
