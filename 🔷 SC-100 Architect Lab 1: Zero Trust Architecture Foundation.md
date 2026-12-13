# 🔷 SC-100 Architect Lab 1: Zero Trust Architecture Foundation

> ## 🛡️ Designing an Enterprise Zero Trust Security Strategy Using Microsoft Security Technologies

---

# 🎯 Lab Objective

This foundational SC-100 Architect Lab introduces the core architectural principles of **Zero Trust Security** and demonstrates how Microsoft Security solutions enable organizations to transition from traditional perimeter-based security models to a modern identity-centric and data-centric security architecture.

By completing this lab, you will think and operate like a:

✅ Microsoft Cybersecurity Architect

✅ Enterprise Security Consultant

✅ Zero Trust Strategist

✅ Security Transformation Advisor

✅ Executive Security Presenter

✅ Security Evangelist

The objective is not merely to deploy technical controls but to design a business-aligned security strategy that reduces risk while enabling productivity and innovation.

---

# 🎙️ Executive Summary

Cybersecurity threats continue to evolve beyond traditional network boundaries. Users work remotely, applications reside in multiple clouds, data moves across devices, and AI services access enterprise information in real time.

The traditional security model relied heavily on:

❌ Trusted internal networks

❌ Implicit trust

❌ Static access controls

❌ Perimeter-based defenses

The Zero Trust model assumes:

✅ No request is automatically trusted

✅ Every access request is validated

✅ Access is continuously monitored

✅ Protection follows the identity and the data

Microsoft Zero Trust is built upon three foundational principles:

- Verify Explicitly
- Use Least Privilege Access
- Assume Breach

This lab focuses on designing a practical enterprise Zero Trust strategy using Microsoft Entra ID, Microsoft Defender, Microsoft Sentinel, Microsoft Purview, and Security Service Edge (SSE).

---

# 🏢 Business Scenario

## Company

### Contoso Global Financial Services

```text
Employees: 25,000

Countries: 15

Industry: Financial Services
```

---

## Current Environment

✅ Hybrid Active Directory

✅ Azure Environment

✅ Microsoft 365

✅ Third-Party SaaS Applications

✅ Remote Workforce

✅ Mobile Workforce

✅ Microsoft Copilot Adoption Initiative

---

## Existing Challenges

| Challenge | Risk |
|------------|---------|
| VPN Dependency | High |
| Legacy Authentication | Critical |
| Excessive Permissions | High |
| Insider Threats | High |
| AI Data Exposure | High |
| Inconsistent Security Controls | High |
| Limited Visibility | Critical |

---

## Executive Goal

Design an enterprise-wide Zero Trust architecture capable of:

✅ Protecting identities

✅ Securing devices

✅ Protecting corporate data

✅ Securing cloud workloads

✅ Supporting AI capabilities

✅ Improving cyber resilience

---

# 🧠 Learning Outcomes

After completing this lab, you will be able to:

✅ Explain Zero Trust principles

✅ Design a Zero Trust security architecture

✅ Map Microsoft security products to Zero Trust

✅ Create a Zero Trust maturity roadmap

✅ Identify legacy security anti-patterns

✅ Evaluate cost versus risk tradeoffs

✅ Build executive-level Zero Trust presentations

✅ Design identity-centric security models

✅ Map security controls to business outcomes

✅ Explain Zero Trust from an Evangelist perspective

---

# 🏗️ Zero Trust Core Principles

## Principle 1: Verify Explicitly

Always verify:

✅ Identity

✅ Device

✅ Application

✅ Risk Signals

✅ Location

✅ Session Context

---

## Principle 2: Use Least Privilege Access

Provide only the access required.

Examples:

✅ Just-In-Time Access

✅ Role-Based Access Control

✅ Privileged Identity Management

✅ Conditional Access

---

## Principle 3: Assume Breach

Design security controls assuming compromise already exists.

Examples:

✅ Continuous Monitoring

✅ Threat Detection

✅ Segmentation

✅ XDR

✅ SIEM

---

# 🔍 Understanding Legacy Security vs Zero Trust

## Traditional Security Model

```mermaid
flowchart LR

User

--> VPN

--> InternalNetwork

--> Application

--> Data
```

---

### Weaknesses

❌ Network Trust

❌ Lateral Movement

❌ Excessive Access

❌ Limited Visibility

---

## Zero Trust Security Model

```mermaid
flowchart LR

User

--> IdentityVerification

--> DeviceVerification

--> RiskEvaluation

--> ApplicationAccess

--> DataProtection

--> ContinuousMonitoring
```

---

### Benefits

✅ Explicit Verification

✅ Real-Time Risk Monitoring

✅ Strong Identity Controls

✅ Reduced Attack Surface

---

# 🏗️ Enterprise Zero Trust Architecture

```mermaid
flowchart TB

User[User]

--> EntraID[Microsoft Entra ID]

EntraID

--> ConditionalAccess[Conditional Access]

ConditionalAccess

--> DeviceTrust[Device Trust]

DeviceTrust

--> ApplicationAccess[Application Access]

ApplicationAccess

--> DataProtection[Microsoft Purview]

DataProtection

--> Monitoring[Defender XDR]

Monitoring

--> Sentinel[Microsoft Sentinel]

Sentinel

--> Response[Security Operations]
```

---

# 📋 Zero Trust Pillars

## Pillar 1: Identity

### Microsoft Solutions

✅ Microsoft Entra ID

✅ Conditional Access

✅ Identity Protection

✅ PIM

✅ Access Reviews

---

### Architect Decision

Identity becomes the primary security boundary.

---

# Pillar 2: Devices

### Solutions

✅ Microsoft Intune

✅ Defender for Endpoint

✅ Device Compliance

✅ Endpoint DLP

---

### Architect Focus

Trust must be validated continuously.

---

# Pillar 3: Applications

### Solutions

✅ Defender for Cloud Apps

✅ Conditional Access

✅ App Governance

✅ OAuth Protection

---

### Architect Focus

Protect application access regardless of location.

---

# Pillar 4: Data

### Solutions

✅ Microsoft Purview

✅ Sensitivity Labels

✅ DLP

✅ Insider Risk

✅ DSPM for AI

---

### Architect Focus

Security follows the data.

---

# Pillar 5: Infrastructure

### Solutions

✅ Defender for Cloud

✅ Azure Policy

✅ Security Baselines

✅ Secure Landing Zones

---

# 🏛️ Zero Trust Maturity Model

```mermaid
flowchart LR

Traditional

--> Initial

--> Intermediate

--> Advanced

--> Optimized

--> ZeroTrustMature
```

---

## Level 1 – Traditional

Characteristics:

✅ VPN-Based Access

✅ Password Authentication

✅ Limited Monitoring

---

## Level 2 – Initial

Characteristics:

✅ MFA

✅ Basic Conditional Access

✅ Basic Device Compliance

---

## Level 3 – Intermediate

Characteristics:

✅ Defender XDR

✅ Sentinel

✅ DLP

✅ Identity Protection

---

## Level 4 – Advanced

Characteristics:

✅ Risk-Based Access

✅ Insider Risk

✅ Automated Response

✅ Zero Trust Controls

---

## Level 5 – Optimized

Characteristics:

✅ AI Governance

✅ DSPM

✅ Full Automation

✅ Continuous Validation

---

# 🛡️ Security Control Mapping

| Zero Trust Principle | Microsoft Solution |
|----------------------|--------------------|
| Verify Explicitly | Entra ID |
| Least Privilege | PIM |
| Session Control | Conditional Access |
| Device Validation | Intune |
| Threat Detection | Defender XDR |
| Monitoring | Sentinel |
| Data Protection | Purview |
| Insider Monitoring | Insider Risk |
| AI Governance | DSPM for AI |

---

# ⚖️ Cost Versus Risk Analysis

## Security Architecture Trade-Offs

| Control | Cost | Risk Reduction |
|----------|------|----------|
| MFA | Low | Very High |
| Conditional Access | Medium | High |
| PIM | Medium | Very High |
| Sentinel | Medium | High |
| DSPM for AI | Medium | High |
| Defender XDR | Medium | Very High |

---

## Executive Discussion

### Poor Security Investment

```text
Low Cost

High Organizational Risk
```

### Strategic Security Investment

```text
Controlled Cost

Significantly Lower Risk
```

---

# 🏢 Business Alignment Workshop

## Security Objective

Protect Customer Financial Data

---

## Security Control

```text
Purview DLP

Sensitivity Labels

Conditional Access
```

---

## Business Outcome

✅ Reduced Data Breach Risk

✅ Regulatory Compliance

✅ Audit Readiness

✅ Copilot Readiness

---

# 🛠️ Hands-On Validation Exercise

## Step 1 – Review Entra Security Controls

Navigate:

```text
Microsoft Entra Admin Center
```

Review:

✅ MFA

✅ Conditional Access

✅ Identity Protection

---

# 📸 Screenshot Placeholder

```text
Screenshot-01-EntraControls.png
```

---

## Step 2 – Review Conditional Access

Validate:

✅ User Risk Policy

✅ Sign-In Risk Policy

✅ Device Compliance Policy

---

# 📸 Screenshot Placeholder

```text
Screenshot-02-ConditionalAccess.png
```

---

## Step 3 – Review Defender XDR

Navigate:

```text
Microsoft Defender Portal
```

Review:

✅ Incidents

✅ Assets

✅ Recommendations

---

# 📸 Screenshot Placeholder

```text
Screenshot-03-DefenderXDR.png
```

---

## Step 4 – Review Sentinel Architecture

Navigate:

```text
Microsoft Sentinel
```

Review:

✅ Data Connectors

✅ Analytics Rules

✅ Incidents

---

# 📸 Screenshot Placeholder

```text
Screenshot-04-SentinelOverview.png
```

---

## Step 5 – Review Data Protection Architecture

Review:

✅ Labels

✅ DLP

✅ DSPM

✅ Insider Risk

---

# 📸 Screenshot Placeholder

```text
Screenshot-05-PurviewProtection.png
```

---

# ⚙️ Automation Section (PowerShell)

## Connect Microsoft Graph

```powershell
Connect-MgGraph `
-Scopes Directory.Read.All
```

---

## Review Users

```powershell
Get-MgUser -All
```

---

## Review Security Groups

```powershell
Get-MgGroup
```

---

## Connect Compliance PowerShell

```powershell
Connect-IPPSSession
```

---

## Review Sensitivity Labels

```powershell
Get-Label
```

---

## Review Label Policies

```powershell
Get-LabelPolicy
```

---

## Review DLP Policies

```powershell
Get-DlpCompliancePolicy
```

---

## Verify Audit Logging

```powershell
Get-AdminAuditLogConfig
```

---

## Export User Inventory

```powershell
Get-MgUser -All |
Export-Csv .\ZeroTrustUsers.csv `
-NoTypeInformation
```

---

## Export Label Inventory

```powershell
Get-Label |
Export-Csv .\ZeroTrustLabels.csv `
-NoTypeInformation
```

---

## Disconnect Sessions

```powershell
Disconnect-MgGraph

Disconnect-ExchangeOnline -Confirm:$false
```

---

# 📊 Zero Trust Architecture Diagram

```mermaid
flowchart TB

Identity[Identity]

--> Device[Device]

Device

--> Application[Application]

Application

--> Data[Data]

Data

--> Detection[Defender XDR]

Detection

--> Monitoring[Sentinel]

Monitoring

--> Response[SOAR & Incident Response]
```

---

# 💰 Cost Optimization Recommendations

## ✅ Start With Identity Controls

MFA and Conditional Access provide the highest security ROI.

---

## ✅ Prioritize Business-Critical Systems

Protect financial, HR, and executive environments first.

---

## ✅ Reuse Microsoft Security Investments

Leverage Entra, Defender, Sentinel, and Purview together.

---

## ✅ Use Risk-Based Controls

Apply adaptive security instead of broad restrictions.

---

## ✅ Build Incrementally

Identity → Device → Application → Data → AI Governance.

---

# 🔐 Architect Best Practices

### Identity Is The New Perimeter

Security begins with identity validation.

### Protect Data Wherever It Travels

Don't rely solely on network boundaries.

### Assume Breach

Design controls expecting compromise.

### Build For Visibility

You cannot protect what you cannot see.

### Automate Security Operations

Reduce response times through automation.

### Include AI Governance Early

Copilot and Agentic AI require Zero Trust design.

---

# ✅ Validation Checklist

| Control Area | Status |
|--------------|---------|
| Zero Trust Principles Understood | ✅ |
| Identity Controls Reviewed | ✅ |
| Conditional Access Reviewed | ✅ |
| Defender Reviewed | ✅ |
| Sentinel Reviewed | ✅ |
| Purview Reviewed | ✅ |
| Security Control Mapping Completed | ✅ |
| Zero Trust Architecture Created | ✅ |
| Business Alignment Discussion Completed | ✅ |

---

# 🎯 Architect Review Questions

1. Why is Identity considered the foundation of Zero Trust?
2. What are the limitations of perimeter-based security?
3. How does Conditional Access support Verify Explicitly?
4. Why is Least Privilege critical for modern security?
5. What does Assume Breach mean operationally?
6. How does Microsoft Purview support Zero Trust?
7. How should organizations measure Zero Trust maturity?

---

# 📚 Further Learning Resources

## Microsoft Zero Trust Guidance

```text
https://learn.microsoft.com/security/zero-trust/
```

## Microsoft Cybersecurity Reference Architecture

```text
https://learn.microsoft.com/security/cybersecurity-reference-architecture/
```

## Microsoft Entra Documentation

```text
https://learn.microsoft.com/entra/
```

## Microsoft Defender XDR

```text
https://learn.microsoft.com/defender-xdr/
```

## Microsoft Sentinel

```text
https://learn.microsoft.com/azure/sentinel/
```

## SC-100 Cybersecurity Architect Expert

```text
https://learn.microsoft.com/credentials/certifications/cybersecurity-architect-expert/
```

---

# 🎤 Evangelist Takeaway

> **"Zero Trust is not a product. It is an operating philosophy."**

Successful organizations do not purchase Zero Trust. They architect, implement, operate, and continuously evolve it. Microsoft Entra ID, Defender XDR, Sentinel, Purview, and AI governance solutions work together to create a security ecosystem where every identity, device, application, workload, and data access request is continuously validated, monitored, and protected.

---

# 🏁 Take Away from the Lab

This lab establishes the architectural foundation for the entire SC-100 Cybersecurity Architect journey. You learned how to move beyond traditional perimeter-based thinking and design a modern Zero Trust security strategy driven by identity, data protection, continuous verification, threat detection, and AI governance.

The architect mindset developed in this lab can be summarized as:

**Verify Explicitly → Enforce Least Privilege → Assume Breach → Protect Data → Monitor Continuously → Automate Response → Enable Business Securely**

This is the foundation upon which every advanced Microsoft Security architecture is built.
