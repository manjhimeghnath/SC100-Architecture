# 🔐 Lab 27: Azure Firewall Enterprise Design
### Designing Enterprise-Scale Network Security Using Azure Firewall, Threat Intelligence, DNAT, Network Rules, and Governance Controls

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Modern enterprises require centralized network security controls capable of inspecting, filtering, monitoring, and governing traffic across cloud, hybrid, and multi-tier application environments. Azure Firewall provides a cloud-native, highly available, and scalable security service that enables organizations to implement centralized security policies while supporting Zero Trust security principles.

This hands-on lab focuses on designing and implementing an **Enterprise Azure Firewall Architecture** using:

- Azure Firewall Premium
- Threat Intelligence Filtering
- Network Rules
- Application Rules
- DNAT (Destination NAT)
- Firewall Policies
- Governance Controls
- Logging and Monitoring
- Security Operations Integration

By completing this lab, you will gain practical experience in designing enterprise-grade Azure Firewall architectures aligned with Microsoft Security best practices and SC-100 Cybersecurity Architect objectives.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Azure Firewall enterprise architectures

✅ Implement centralized firewall governance

✅ Configure Network Rules

✅ Configure Application Rules

✅ Implement DNAT policies

✅ Enable Threat Intelligence filtering

✅ Design secure inbound and outbound connectivity

✅ Integrate Azure Firewall with Microsoft Sentinel

✅ Implement Zero Trust network inspection

✅ Build enterprise network security architectures

✅ Align Azure Firewall strategy with SC-100 requirements

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Network Security | Azure Firewall Architecture |
| Zero Trust | Traffic Inspection |
| Security Operations | Monitoring & Visibility |
| Threat Protection | Threat Intelligence |
| Governance | Firewall Policy Management |
| Hybrid Security | Inbound & Outbound Protection |
| Cloud Security | Azure Networking |
| Security Architecture | Enterprise Firewall Design |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Azure Firewall Premium | Centralized Security Control |
| Firewall Policy | Policy Management |
| Threat Intelligence | Malicious Traffic Detection |
| DNAT Rules | Secure Publishing |
| Network Rules | Layer 3 / Layer 4 Filtering |
| Application Rules | Layer 7 Filtering |
| Azure Monitor | Logging |
| Log Analytics | Security Analytics |
| Microsoft Sentinel | SIEM & SOAR |
| Hub & Spoke Network | Enterprise Connectivity |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Permissions
- Owner or Network Contributor Rights

## Required Services

- Azure Firewall Premium
- Azure Monitor
- Log Analytics Workspace
- Microsoft Sentinel

## Recommended Lab Environment

- Hub Virtual Network
- Spoke Networks
- Azure Firewall Subnet
- Windows VM
- Linux VM

## Knowledge Requirements

- Azure Networking Fundamentals
- Network Security Concepts
- Firewall Technologies
- TCP/IP and Routing Principles
- Security Monitoring Basics

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a multi-region Azure environment containing:

- Production Workloads
- Development Workloads
- Business Applications
- Hybrid Connectivity
- Internet-Facing Services

The security team requires:

- Centralized Traffic Inspection
- Threat Intelligence Protection
- Secure Application Publishing
- Governance-Based Policy Management
- Security Event Monitoring
- Zero Trust Network Security

As a Microsoft Security Architect, your responsibility is to design and validate a robust Azure Firewall architecture capable of protecting enterprise workloads against modern threats.

---

# 🏛️ Azure Firewall Enterprise Architecture

```text
                    Internet
                       │
                       ▼

              Azure Firewall Premium

                       │

     ┌──────────────┬──────────────┬─────────────┐

     ▼              ▼              ▼

Threat Intel   Network Rules   Application Rules

                       │

                 Firewall Policy

                       │

      ┌─────────────┬─────────────┬─────────────┐

      ▼             ▼             ▼

  Finance       HR Systems      Sales Apps

      │             │             │

      └─────────────┴─────────────┘

                    Hub VNet

                         │

                 Microsoft Sentinel
```

---

# 🔬 Lab Exercise 1: Deploy Azure Firewall Enterprise Architecture

## Objective

Implement Azure Firewall as the centralized network security control.

---

## Step 1: Create Firewall Subnet

Create subnet:

```text
AzureFirewallSubnet
```

Minimum size:

```text
/26
```

---

## Step 2: Deploy Azure Firewall Premium

Create:

```text
AzureFirewall01
```

SKU:

```text
Premium
```

---

## Step 3: Assign Public IP

Deploy:

```text
Standard Public IP
```

Associate with Azure Firewall.

---

## Step 4: Validate Deployment

Review:

- Firewall Status
- Provisioning State
- Public IP Association

✅ Validation Check

Azure Firewall is successfully deployed.

---

# 🔬 Lab Exercise 2: Configure Threat Intelligence Protection

## Objective

Protect the environment against known malicious IPs and domains.

---

## Step 1: Navigate to Firewall Policy

Open:

```text
Azure Firewall Policy
```

---

## Step 2: Enable Threat Intelligence

Configure:

```text
Alert

or

Alert and Deny
```

Recommendation:

```text
Alert and Deny
```

---

## Step 3: Review Threat Intelligence Events

Monitor:

- Malicious IP Connections
- Threat Indicators
- Blocked Requests

---

## Step 4: Validate Threat Detection

Generate controlled testing traffic.

Verify logs.

✅ Validation Check

Threat Intelligence filtering is active.

---

# 🔬 Lab Exercise 3: Configure Network Rules

## Objective

Control Layer 3 and Layer 4 network traffic.

---

## Step 1: Create Network Rule Collection

Configure:

```text
Allow-DNS
```

---

## Step 2: Allow Secure Web Traffic

Allow:

```text
TCP 443
```

---

## Step 3: Configure Required Business Traffic

Examples:

```text
SQL Traffic

DNS Queries

HTTPS Traffic
```

---

## Step 4: Test Connectivity

Run:

```powershell
Test-NetConnection
```

Validate connectivity.

✅ Validation Check

Allowed traffic successfully traverses firewall.

---

# 🔬 Lab Exercise 4: Configure Application Rules

## Objective

Control Layer 7 web application access.

---

## Step 1: Create Application Rule Collection

Create:

```text
BusinessApplications
```

---

## Step 2: Allow Business Services

Examples:

```text
Microsoft 365

learn.microsoft.com

portal.azure.com
```

---

## Step 3: Block Unauthorized Sites

Create deny rules.

Test access.

---

## Step 4: Review Firewall Logs

Review:

- Allowed URLs
- Blocked URLs
- User Requests

✅ Validation Check

Application-layer filtering operational.

---

# 🔬 Lab Exercise 5: Deploy DNAT Rules

## Objective

Publish internal services securely.

---

## Step 1: Identify Internal Resource

Example:

```text
Web Server

10.1.1.10
```

---

## Step 2: Create DNAT Rule

Map:

```text
Firewall Public IP

↓

Internal Server
```

---

## Step 3: Configure Access

Example:

```text
443 → Web Server

3389 → Management VM
```

---

## Step 4: Validate Connectivity

Test externally.

Review logs.

✅ Validation Check

Secure inbound connectivity established.

---

# 🔬 Lab Exercise 6: Implement Firewall Governance

## Objective

Centralize policy management and compliance.

---

## Step 1: Create Firewall Policy

Deploy:

```text
Enterprise-FW-Policy
```

---

## Step 2: Create Rule Collection Groups

Example:

```text
Infrastructure

Applications

Security

Management
```

---

## Step 3: Define Governance Standards

Implement:

- Naming Standards
- Rule Documentation
- Change Control
- Approval Process

---

## Step 4: Validate Policy Enforcement

Review inheritance and rule consistency.

✅ Validation Check

Firewall governance controls implemented.

---

# 🔬 Lab Exercise 7: Enable Security Monitoring

## Step 1: Configure Diagnostic Settings

Enable:

```text
Azure Firewall Logs
```

---

## Step 2: Send Logs to Log Analytics

Configure:

```text
FirewallWorkspace
```

---

## Step 3: Integrate Microsoft Sentinel

Connect:

- Azure Firewall
- Azure Activity Logs
- Defender for Cloud

---

## Step 4: Review Security Events

Monitor:

- Blocked Connections
- Threat Intelligence Hits
- DNAT Events
- Rule Violations

✅ Validation Check

Security visibility established.

---

# 🔬 Lab Exercise 8: Design Zero Trust Firewall Strategy

## Identity Layer

Implement:

- Conditional Access
- MFA
- Identity Protection

---

## Network Layer

Implement:

- Azure Firewall
- Threat Intelligence
- Network Rules

---

## Application Layer

Implement:

- Application Rules
- URL Filtering
- FQDN Controls

---

## Monitoring Layer

Implement:

- Sentinel
- Defender for Cloud
- Azure Monitor

✅ Validation Check

Zero Trust Network Security Architecture successfully deployed.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Create Public IP

```powershell
New-AzPublicIpAddress `
-Name Firewall-PIP `
-ResourceGroupName Network-RG `
-Location SoutheastAsia `
-Sku Standard
```

---

## Create Azure Firewall

```powershell
New-AzFirewall `
-Name AzureFirewall01 `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
```

---

## Create Firewall Policy

```powershell
New-AzFirewallPolicy `
-Name Enterprise-FW-Policy `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
```

---

## Enable Threat Intelligence

```powershell
Set-AzFirewall `
-ThreatIntelMode Deny
```

---

## Retrieve Firewall Logs

```powershell
Get-AzDiagnosticSetting
```

---

## Create Route Table

```powershell
New-AzRouteTable `
-Name Firewall-Route `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
```

---

## Validate Firewall Status

```powershell
Get-AzFirewall
```

---

## Review Effective Routes

```powershell
Get-AzEffectiveRouteTable
```

---

# 💰 Cost Optimization Best Practices

## Firewall Architecture

✅ Centralize inspection using Hub & Spoke

✅ Consolidate firewall policies

✅ Reuse policy collections

✅ Implement policy inheritance

---

## Monitoring Optimization

✅ Enable only required diagnostics

✅ Configure log retention

✅ Archive historical logs

✅ Monitor ingestion costs

---

## Governance Optimization

✅ Remove stale firewall rules

✅ Regularly review DNAT policies

✅ Audit unused rule collections

---

# 📸 Evidence Collection

## Screenshot 1

Azure Firewall Deployment

```text
/docs/screenshots/lab27-firewall-deployment.png
```

---

## Screenshot 2

Threat Intelligence Configuration

```text
/docs/screenshots/lab27-threat-intelligence.png
```

---

## Screenshot 3

Network Rule Collection

```text
/docs/screenshots/lab27-network-rules.png
```

---

## Screenshot 4

Application Rule Collection

```text
/docs/screenshots/lab27-application-rules.png
```

---

## Screenshot 5

DNAT Configuration

```text
/docs/screenshots/lab27-dnat-rules.png
```

---

## Screenshot 6

Firewall Policy Governance

```text
/docs/screenshots/lab27-firewall-policy.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab27-sentinel-firewall-monitoring.png
```

---

# 📊 Mermaid Diagram: Azure Firewall Enterprise Architecture

```mermaid
flowchart TB

Internet[Internet]

Firewall[Azure Firewall Premium]

Policy[Firewall Policy]

ThreatIntel[Threat Intelligence]

NetworkRules[Network Rules]

ApplicationRules[Application Rules]

Finance[Finance Spoke]

HR[HR Spoke]

Sales[Sales Spoke]

Sentinel[Microsoft Sentinel]

Internet --> Firewall

Firewall --> ThreatIntel
Firewall --> NetworkRules
Firewall --> ApplicationRules

ThreatIntel --> Policy
NetworkRules --> Policy
ApplicationRules --> Policy

Policy --> Finance
Policy --> HR
Policy --> Sales

Firewall --> Sentinel
```

---

# 📊 Mermaid Diagram: Azure Firewall Traffic Inspection Flow

```mermaid
sequenceDiagram

participant User
participant Firewall
participant ThreatIntel
participant RuleEngine
participant Application
participant Sentinel

User->>Firewall: Connection Request

Firewall->>ThreatIntel: Threat Intelligence Check

ThreatIntel-->>Firewall: Threat Evaluation

Firewall->>RuleEngine: Network & Application Rule Processing

RuleEngine-->>Firewall: Allow / Deny Decision

Firewall->>Application: Forward Approved Traffic

Application-->>User: Service Response

Firewall->>Sentinel: Log Security Event
```

---

# 📊 Mermaid Diagram: DNAT Processing Workflow

```mermaid
flowchart LR

Internet[Internet User]

PIP[Firewall Public IP]

DNAT[DNAT Rule]

Server[Internal Web Server]

Internet --> PIP

PIP --> DNAT

DNAT --> Server

Server --> DNAT

DNAT --> Internet
```

---

# 📊 Mermaid Diagram: Firewall Governance Model

```mermaid
flowchart TB

SecurityTeam[Security Team]

Governance[Firewall Governance]

Policies[Firewall Policies]

RuleGroups[Rule Collection Groups]

Monitoring[Sentinel Monitoring]

Audit[Compliance Auditing]

SecurityTeam --> Governance

Governance --> Policies

Policies --> RuleGroups

RuleGroups --> Monitoring

Monitoring --> Audit
```

---

# 📚 Microsoft Learn Resources

## Azure Firewall Documentation

https://learn.microsoft.com/azure/firewall/

## Azure Firewall Premium

https://learn.microsoft.com/azure/firewall/premium-features

## Firewall Policy

https://learn.microsoft.com/azure/firewall-manager/policy-overview

## Azure Firewall DNAT

https://learn.microsoft.com/azure/firewall/destination-nat-rules

## Azure Firewall Threat Intelligence

https://learn.microsoft.com/azure/firewall/threat-intel

## Azure Monitor

https://learn.microsoft.com/azure/azure-monitor/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Zero Trust Security

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Azure Firewall Enterprise Design

✅ Threat Intelligence Configuration

✅ Network Rule Management

✅ Application Rule Management

✅ DNAT Design & Publishing

✅ Firewall Governance

✅ Security Monitoring

✅ Sentinel Integration

✅ Zero Trust Network Security

✅ Enterprise Security Architecture

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design centralized network security architectures using Azure Firewall Premium, Threat Intelligence, DNAT, Network Rules, and Governance controls. Azure Firewall acts as a strategic security enforcement point capable of inspecting, governing, and monitoring inbound, outbound, and east-west traffic across enterprise-scale Azure environments.

Key concepts reinforced include:

- Azure Firewall Architecture
- Threat Intelligence Protection
- Network Rule Design
- Application Rule Filtering
- DNAT Publishing Strategy
- Firewall Governance
- Security Monitoring
- Zero Trust Inspection

Completing this lab provides practical experience with enterprise firewall architectures commonly deployed across regulated industries and large-scale Azure environments and directly aligns with the **Microsoft Certified Cybersecurity Architect Expert (SC-100)** certification objectives.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> A firewall should never be viewed as merely a traffic filter. In modern cloud environments, Azure Firewall serves as a strategic security enforcement platform that combines visibility, intelligence, governance, and policy control. The most effective Security Architects design firewall architectures that not only permit business traffic but continuously evaluate risk, leverage threat intelligence, enforce Zero Trust principles, and provide actionable telemetry for Security Operations teams. A well-governed firewall architecture becomes a foundational security control that supports compliance, resilience, and enterprise-wide cyber defense.
