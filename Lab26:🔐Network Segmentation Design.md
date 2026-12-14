# 🔐 Lab 26: Network Segmentation Design
### Designing Enterprise-Grade Network Security Using Hub & Spoke Architecture, Microsegmentation, NSGs, and Azure Firewall Strategy

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Modern cyberattacks often succeed because attackers are able to move laterally across flat networks after compromising a single system. Effective network segmentation is one of the most powerful security controls available to Security Architects for limiting blast radius, reducing attack surfaces, enforcing least privilege, and supporting Zero Trust architectures.

This hands-on lab focuses on designing and implementing an enterprise-grade **Network Segmentation Architecture** using:

- Hub & Spoke Network Design
- Microsegmentation
- Network Security Groups (NSGs)
- Azure Firewall Strategy
- East-West Traffic Controls
- Zero Trust Network Design
- Network Threat Containment
- Defense-in-Depth Security Controls

By completing this lab, you will understand how Microsoft Security Architects design secure Azure network architectures that provide scalable connectivity while enforcing strict security boundaries between workloads, applications, and business units.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Hub & Spoke network architectures

✅ Implement secure network segmentation strategies

✅ Configure Network Security Groups (NSGs)

✅ Design Azure Firewall architectures

✅ Implement Microsegmentation principles

✅ Restrict East-West traffic movement

✅ Secure workload-to-workload communications

✅ Apply Zero Trust networking concepts

✅ Integrate network security monitoring

✅ Build Security Architect-level network isolation models

✅ Align network architecture with SC-100 Security Architect requirements

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Network Architecture | Hub & Spoke Design |
| Network Security | Segmentation Controls |
| Zero Trust | Microsegmentation |
| Azure Security | NSGs |
| Perimeter Security | Azure Firewall |
| Security Operations | Monitoring & Visibility |
| Cloud Security | East-West Traffic Protection |
| Governance | Network Security Standards |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Hub Virtual Network | Central Connectivity |
| Spoke VNets | Workload Isolation |
| Azure Firewall | Central Security Control |
| Network Security Groups | Traffic Filtering |
| Application Security Groups | Granular Segmentation |
| Route Tables | Traffic Steering |
| Azure Bastion | Secure Administration |
| Private Endpoints | Secure PaaS Access |
| Azure Monitor | Network Monitoring |
| Microsoft Sentinel | Security Analytics |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Access
- Owner or Network Contributor Rights

## Security Services

- Azure Firewall
- Azure Monitor
- Microsoft Defender for Cloud
- Microsoft Sentinel

## Recommended Lab Environment

- Hub Virtual Network
- Three Spoke Networks
- Windows VM
- Linux VM
- Azure Firewall

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Azure Networking Basics
- TCP/IP and Routing Concepts
- Zero Trust Principles

---

# 🏢 Enterprise Scenario

Contoso Corporation operates a multi-business-unit environment consisting of:

- Finance Department
- Human Resources Department
- Sales Department
- Shared Services
- Cloud-Native Applications
- Hybrid Workloads

The organization currently operates using broad network access and has limited workload isolation.

The security team requires:

- Hub & Spoke Architecture
- Centralized Inspection
- Workload Segmentation
- East-West Traffic Control
- Firewall Governance
- Network Threat Containment

As a Microsoft Security Architect, your responsibility is to design and validate a secure enterprise segmentation model.

---

# 🏛️ Enterprise Network Segmentation Architecture

```text
                    Internet
                        │
                        ▼
                 Azure Firewall
                        │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼

     Hub VNet      Shared Services   Azure Bastion
        │
        │
 ┌──────┼──────────────┬───────────────┐
 │      │              │               │

 ▼      ▼              ▼               ▼

Finance  HR         Sales        Development
Spoke    Spoke      Spoke        Spoke

 │        │            │            │

 NSGs    NSGs        NSGs        NSGs

 │        │            │            │

 Workloads Isolated by Microsegmentation
```

---

# 🔬 Lab Exercise 1: Design Hub & Spoke Network Architecture

## Objective

Implement a scalable and secure network architecture using Hub & Spoke design principles.

---

## Step 1: Create Hub Virtual Network

Create:

```text
Hub-VNet
```

Address Space:

```text
10.0.0.0/16
```

Purpose:

- Centralized Security Controls
- Shared Services
- Routing Management
- Firewall Services

---

## Step 2: Create Spoke Networks

Create:

| Spoke Network | Purpose |
|---------------|----------|
| Finance-Spoke | Finance Applications |
| HR-Spoke | Human Resources |
| Sales-Spoke | Sales Applications |
| Dev-Spoke | Development Resources |

---

## Step 3: Configure VNet Peering

Configure:

```text
Hub ↔ Finance

Hub ↔ HR

Hub ↔ Sales

Hub ↔ Dev
```

---

## Step 4: Validate Connectivity

Review:

- Effective Routes
- Network Reachability
- VNet Peering Status

✅ Validation Check

Hub & Spoke architecture is operational.

---

# 🔬 Lab Exercise 2: Implement Network Security Groups (NSGs)

## Objective

Control inbound and outbound traffic using least privilege principles.

---

## Step 1: Create NSGs

Deploy:

```text
Finance-NSG

HR-NSG

Sales-NSG

Dev-NSG
```

---

## Step 2: Configure Security Rules

Example:

### Allow HTTPS

```text
Port 443
```

### Allow RDP from Bastion

```text
Port 3389
```

### Allow SSH from Bastion

```text
Port 22
```

---

## Step 3: Block Unauthorized Access

Deny:

```text
Any to Any
```

for non-approved traffic.

---

## Step 4: Associate NSGs

Attach NSGs to:

- Subnets
- Network Interfaces

✅ Validation Check

Traffic filtering is successfully enforced.

---

# 🔬 Lab Exercise 3: Implement Microsegmentation

## Objective

Prevent unauthorized workload-to-workload communications.

---

## Step 1: Create Application Security Groups

Deploy:

```text
ASG-Finance

ASG-HR

ASG-Sales

ASG-Dev
```

---

## Step 2: Group Servers

Assign servers to ASGs.

Example:

```text
Finance Web Servers

Finance App Servers

Finance Database Servers
```

---

## Step 3: Configure ASG-Based Rules

Example:

```text
Web Tier → App Tier

App Tier → Database Tier
```

Only.

---

## Step 4: Validate Isolation

Verify:

```text
Database Tier cannot be accessed directly from User Networks
```

✅ Validation Check

Microsegmentation successfully limits lateral movement.

---

# 🔬 Lab Exercise 4: Deploy Azure Firewall Strategy

## Objective

Centralize traffic inspection and policy enforcement.

---

## Step 1: Deploy Azure Firewall

Create:

```text
AzureFirewall01
```

---

## Step 2: Configure Firewall Policies

Create:

### Network Rules

Allow:

- DNS
- HTTPS
- Required Business Traffic

---

### Application Rules

Allow:

- Microsoft 365
- Business SaaS Applications

---

### Threat Intelligence Mode

Enable:

```text
Alert and Deny
```

---

## Step 3: Update Route Tables

Force traffic through:

```text
Azure Firewall
```

---

## Step 4: Validate Traffic Inspection

Review:

- Firewall Logs
- Rule Hits
- Traffic Flows

✅ Validation Check

Centralized inspection is operational.

---

# 🔬 Lab Exercise 5: Control East-West Traffic

## Objective

Reduce lateral movement opportunities.

---

## Step 1: Review Existing Communication Paths

Map:

- Finance ↔ HR
- Finance ↔ Sales
- HR ↔ Sales

---

## Step 2: Restrict Communication

Allow only approved business traffic.

Example:

```text
Finance Systems

↓

Shared Services

↓

Approved Applications
```

---

## Step 3: Test Network Restrictions

Use:

```powershell
Test-NetConnection
```

Verify denied traffic.

✅ Validation Check

Unauthorized East-West access is blocked.

---

# 🔬 Lab Exercise 6: Secure PaaS Services

## Objective

Eliminate unnecessary public exposure.

---

## Step 1: Deploy Private Endpoints

Deploy for:

- Storage Accounts
- Key Vault
- SQL Database

---

## Step 2: Disable Public Access

Configure:

```text
Public Network Access = Disabled
```

---

## Step 3: Validate Connectivity

Confirm:

```text
Private IP Communication Only
```

✅ Validation Check

PaaS services are isolated from public internet exposure.

---

# 🔬 Lab Exercise 7: Enable Network Monitoring

## Step 1: Enable Network Watcher

Configure:

```text
Network Watcher
```

---

## Step 2: Enable NSG Flow Logs

Collect:

- Allowed Traffic
- Denied Traffic
- Port Activity

---

## Step 3: Connect Logs to Sentinel

Integrate:

- Azure Firewall Logs
- NSG Logs
- Diagnostic Logs

---

## Step 4: Review Security Events

Validate:

- Connection Attempts
- Network Attacks
- Policy Violations

✅ Validation Check

Network visibility is established.

---

# 🔬 Lab Exercise 8: Design Zero Trust Network Segmentation

## Identity Layer

Implement:

- Conditional Access
- MFA
- Device Compliance

---

## Network Layer

Implement:

- Hub & Spoke
- NSGs
- Azure Firewall
- Route Tables

---

## Application Layer

Implement:

- ASGs
- Microsegmentation
- Private Endpoints

---

## Monitoring Layer

Implement:

- Defender for Cloud
- Sentinel
- Network Watcher

✅ Validation Check

Zero Trust Network Architecture successfully implemented.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Create Resource Group

```powershell
New-AzResourceGroup `
-Name Network-RG `
-Location SoutheastAsia
```

---

## Create Hub VNet

```powershell
New-AzVirtualNetwork `
-Name Hub-VNet `
-ResourceGroupName Network-RG `
-Location SoutheastAsia `
-AddressPrefix "10.0.0.0/16"
```

---

## Create Network Security Group

```powershell
New-AzNetworkSecurityGroup `
-Name Finance-NSG `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
```

---

## Create Application Security Group

```powershell
New-AzApplicationSecurityGroup `
-Name ASG-Finance `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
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

## Create Route Table

```powershell
New-AzRouteTable `
-Name HubRouteTable `
-ResourceGroupName Network-RG `
-Location SoutheastAsia
```

---

## Enable Network Watcher

```powershell
Register-AzResourceProvider `
-ProviderNamespace Microsoft.Network
```

---

## Verify Effective Routes

```powershell
Get-AzEffectiveRouteTable
```

---

# 💰 Cost Optimization Best Practices

## Network Resources

✅ Reuse Hub Components

✅ Minimize Public IP Usage

✅ Consolidate Shared Services

✅ Deploy Firewall Policies Efficiently

---

## Monitoring Costs

✅ Enable Flow Logs Selectively

✅ Reduce Log Retention

✅ Archive Older Logs

✅ Monitor Storage Consumption

---

## Firewall Optimization

✅ Consolidate Rules

✅ Remove Unused Policies

✅ Review Traffic Patterns Regularly

---

# 📸 Evidence Collection

## Screenshot 1

Hub & Spoke Topology

```text
/docs/screenshots/lab26-hub-spoke-topology.png
```

---

## Screenshot 2

VNet Peering Configuration

```text
/docs/screenshots/lab26-vnet-peering.png
```

---

## Screenshot 3

Network Security Groups

```text
/docs/screenshots/lab26-nsg-rules.png
```

---

## Screenshot 4

Application Security Groups

```text
/docs/screenshots/lab26-asg-configuration.png
```

---

## Screenshot 5

Azure Firewall Policy

```text
/docs/screenshots/lab26-firewall-policy.png
```

---

## Screenshot 6

Private Endpoint Connectivity

```text
/docs/screenshots/lab26-private-endpoints.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab26-sentinel-network-monitoring.png
```

---

# 📊 Mermaid Diagram: Hub & Spoke Network Security Architecture

```mermaid
flowchart TB

Internet[Internet]

Firewall[Azure Firewall]

Hub[Hub VNet]

Finance[Finance Spoke]

HR[HR Spoke]

Sales[Sales Spoke]

Dev[Development Spoke]

Sentinel[Microsoft Sentinel]

Internet --> Firewall

Firewall --> Hub

Hub --> Finance
Hub --> HR
Hub --> Sales
Hub --> Dev

Finance --> Sentinel
HR --> Sentinel
Sales --> Sentinel
Dev --> Sentinel
```

---

# 📊 Mermaid Diagram: Microsegmentation Process Flow

```mermaid
flowchart LR

User[User]

Web[Web Tier]

App[Application Tier]

DB[Database Tier]

NSG[NSG Rules]

ASG[Application Security Groups]

User --> Web

Web --> NSG

NSG --> ASG

ASG --> App

App --> DB

DB --> ASG

ASG --> NSG

style DB fill:#ffcccc
```

---

# 📊 Mermaid Diagram: Zero Trust Network Enforcement Flow

```mermaid
sequenceDiagram

participant User
participant EntraID
participant ConditionalAccess
participant Firewall
participant NSG
participant Application

User->>EntraID: Authentication Request

EntraID->>ConditionalAccess: Evaluate Policies

ConditionalAccess->>Firewall: Permit Session

Firewall->>NSG: Traffic Evaluation

NSG->>Application: Authorized Access

Application-->>User: Service Access Granted

Note over Firewall,NSG: Continuous Monitoring & Policy Enforcement
```

---

# 📊 Mermaid Diagram: East-West Traffic Control Model

```mermaid
flowchart LR

Finance[Finance Workloads]

HR[HR Workloads]

Sales[Sales Workloads]

Firewall[Azure Firewall]

Finance --> Firewall

HR --> Firewall

Sales --> Firewall

Firewall --> SharedServices[Shared Services]

SharedServices --> Finance
SharedServices --> HR
SharedServices --> Sales

style Firewall fill:#FFD580
```

---

# 📚 Microsoft Learn Resources

## Azure Virtual Networks

https://learn.microsoft.com/azure/virtual-network/

## Azure Hub-Spoke Architecture

https://learn.microsoft.com/azure/architecture/networking/architecture/hub-spoke

## Azure Firewall

https://learn.microsoft.com/azure/firewall/

## Network Security Groups

https://learn.microsoft.com/azure/virtual-network/network-security-groups-overview

## Private Endpoints

https://learn.microsoft.com/azure/private-link/

## Azure Network Watcher

https://learn.microsoft.com/azure/network-watcher/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Zero Trust Networking

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Hub & Spoke Network Design

✅ Azure Firewall Architecture

✅ Microsegmentation Design

✅ Network Security Groups

✅ Application Security Groups

✅ East-West Traffic Protection

✅ Private Endpoint Security

✅ Network Monitoring

✅ Zero Trust Network Architecture

✅ Enterprise Network Segmentation

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design secure, scalable, and resilient network architectures using Hub & Spoke topologies, Azure Firewall, Network Security Groups, and microsegmentation principles. Effective network segmentation dramatically reduces lateral movement opportunities, limits attack propagation, and strengthens Zero Trust implementations.

Key concepts reinforced include:

- Hub & Spoke Architecture
- Network Segmentation Design
- Microsegmentation
- Azure Firewall Strategy
- East-West Traffic Controls
- Private Connectivity
- Security Monitoring
- Zero Trust Networking

Completing this lab provides practical experience with enterprise network security architecture patterns expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and modern cloud security consultant.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Traditional networks were designed to maximize connectivity. Modern security architectures are designed to maximize control. As a Microsoft Security Architect, your goal is not simply to connect resources, but to ensure every connection is explicitly authorized, continuously monitored, and limited to the minimum access required. Hub & Spoke architecture, microsegmentation, NSGs, and Azure Firewall work together to transform flat networks into Zero Trust environments where compromise of one workload does not automatically lead to compromise of the entire enterprise.
