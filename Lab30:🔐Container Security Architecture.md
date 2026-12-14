# 🔐 Lab 30: Container Security Architecture
### Designing Enterprise-Grade AKS Security, Kubernetes Governance, and Container Workload Protection for Zero Trust Cloud-Native Environments

<p align="center">

![Azure](https://img.shields.io/badge/Azure-Landing%20Zones-0078D4?style=for-the-badge&logo=microsoftazure)
![Security Architect](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-Expert-red?style=for-the-badge)
![Microsoft Security](https://img.shields.io/badge/Microsoft-Security-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Containerized applications have become the foundation of modern cloud-native architectures. While containers provide agility, scalability, and automation, they also introduce unique security challenges across the container lifecycle, Kubernetes control plane, runtime workloads, software supply chain, and multi-tenant environments.

Microsoft Azure Kubernetes Service (AKS) provides a managed Kubernetes platform that integrates with Microsoft security services to deliver governance, threat protection, compliance monitoring, and workload protection across container environments.

This hands-on lab focuses on designing and implementing an enterprise-grade **Container Security Architecture** using:

- Azure Kubernetes Service (AKS)
- Kubernetes Governance
- Workload Protection
- Microsoft Defender for Containers
- Azure Policy for Kubernetes
- Container Image Security
- Kubernetes RBAC
- Network Policies
- Runtime Threat Detection
- Zero Trust Container Security

By completing this lab, you will gain practical experience securing containerized applications and Kubernetes environments following Microsoft Cybersecurity Architect Expert (SC-100) principles.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design secure Azure Kubernetes Service (AKS) architectures

✅ Implement Kubernetes governance and policy controls

✅ Secure Kubernetes clusters using Azure-native security capabilities

✅ Configure Microsoft Defender for Containers

✅ Implement Kubernetes RBAC

✅ Secure container supply chains

✅ Configure workload protection controls

✅ Monitor runtime container threats

✅ Enable security posture management for AKS

✅ Integrate Kubernetes security with Microsoft Sentinel

✅ Align cloud-native security with SC-100 requirements

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| Cloud Native Security | AKS Security |
| Kubernetes Governance | Azure Policy |
| Workload Protection | Defender for Containers |
| Identity Security | Kubernetes RBAC |
| Container Security | Image Scanning |
| Zero Trust | Runtime Protection |
| Security Operations | Kubernetes Monitoring |
| Security Architecture | Cloud Native Design |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| Azure Kubernetes Service (AKS) | Container Orchestration |
| Microsoft Defender for Containers | Threat Protection |
| Azure Policy for Kubernetes | Governance |
| Azure Container Registry (ACR) | Secure Image Storage |
| Microsoft Entra ID | Identity Integration |
| Kubernetes RBAC | Least Privilege Access |
| Network Policies | Traffic Segmentation |
| Azure Key Vault | Secrets Management |
| Azure Monitor | Container Monitoring |
| Microsoft Sentinel | Security Analytics |

---

# 📋 Prerequisites

## Azure Requirements

- Azure Subscription
- Global Administrator Access
- Owner or Contributor Permissions

## Required Services

- Azure Kubernetes Service (AKS)
- Azure Container Registry (ACR)
- Microsoft Defender for Cloud
- Microsoft Sentinel
- Azure Monitor

## Recommended Lab Environment

- AKS Cluster
- Azure Container Registry
- Sample Containerized Application
- Azure Key Vault
- Log Analytics Workspace

## Knowledge Requirements

- AZ-900 Fundamentals
- SC-900 Fundamentals
- Kubernetes Fundamentals
- Container Concepts
- Identity and Access Management
- Zero Trust Security Principles

---

# 🏢 Enterprise Scenario

Contoso Corporation is modernizing its application platform using Kubernetes and containers.

The organization is deploying:

- Customer-Facing Applications
- Internal Business Applications
- Microservices Platforms
- DevSecOps Pipelines
- API Services

The security team requires:

- Governance Controls
- Container Image Protection
- Runtime Threat Detection
- Compliance Monitoring
- Kubernetes Security Baselines
- Workload Protection

As a Microsoft Security Architect, your responsibility is to design and validate a secure AKS architecture capable of protecting enterprise workloads throughout the container lifecycle.

---

# 🏛️ Container Security Reference Architecture

```text
                    Developers
                         │
                         ▼

              Azure Container Registry

                         │

             Image Scanning & Validation

                         │

                         ▼

                 Azure Kubernetes Service

                         │

       ┌─────────────────┼─────────────────┐

       ▼                 ▼                 ▼

   Node Pools      Kubernetes RBAC    Network Policies

       │                 │                 │

       └─────────────────┼─────────────────┘
                         │

                         ▼

           Microsoft Defender for Containers

                         │

                         ▼

                Microsoft Sentinel

                         │

                         ▼

                  SOC Operations
```

---

# 🔬 Lab Exercise 1: Deploy a Secure AKS Environment

## Objective

Implement a secure Kubernetes foundation using Azure Kubernetes Service.

---

## Step 1: Create Resource Group

Create:

```text
AKS-Security-RG
```

---

## Step 2: Deploy AKS Cluster

Create:

```text
Contoso-AKS
```

Configure:

- Private Cluster (Optional)
- Azure CNI
- Managed Identity
- Availability Zones

---

## Step 3: Integrate Microsoft Entra ID

Enable:

```text
Microsoft Entra Authentication
```

---

## Step 4: Validate Cluster Deployment

Review:

- Cluster Health
- Node Pools
- API Server Connectivity

✅ Validation Check

AKS cluster deployed successfully.

---

# 🔬 Lab Exercise 2: Implement Kubernetes Governance

## Objective

Establish governance controls across Kubernetes workloads.

---

## Step 1: Enable Azure Policy for AKS

Navigate:

```text
Azure Policy
```

Enable:

```text
Azure Policy Add-on for AKS
```

---

## Step 2: Assign Kubernetes Policies

Examples:

```text
Disallow Privileged Containers

Require Approved Images

Require Resource Limits

Restrict HostPath Mounts
```

---

## Step 3: Evaluate Compliance

Review:

```text
Policy Compliance Dashboard
```

---

## Step 4: Validate Policy Enforcement

Deploy compliant and non-compliant workloads.

✅ Validation Check

Governance policies successfully enforced.

---

# 🔬 Lab Exercise 3: Secure Kubernetes Access

## Objective

Implement least privilege access controls.

---

## Step 1: Configure Kubernetes RBAC

Create roles for:

```text
Cluster Administrators

Developers

Security Team

Operations Team
```

---

## Step 2: Integrate Microsoft Entra Groups

Assign access through:

```text
Entra Security Groups
```

---

## Step 3: Apply Least Privilege

Limit:

- Namespace Access
- Resource Access
- Administrative Functions

---

## Step 4: Validate Permissions

Verify access using test accounts.

✅ Validation Check

RBAC controls operational.

---

# 🔬 Lab Exercise 4: Secure Container Supply Chain

## Objective

Prevent vulnerable container images from reaching production.

---

## Step 1: Deploy Azure Container Registry

Create:

```text
ContosoACR
```

---

## Step 2: Enable Image Scanning

Review:

```text
Container Vulnerability Findings
```

---

## Step 3: Configure Trusted Registries

Allow only:

```text
Azure Container Registry
```

approved repositories.

---

## Step 4: Validate Image Security

Review:

- Vulnerabilities
- Image Signatures
- Security Findings

✅ Validation Check

Container supply chain protections enabled.

---

# 🔬 Lab Exercise 5: Enable Workload Protection

## Objective

Protect workloads at runtime.

---

## Step 1: Enable Defender for Containers

Navigate:

```text
Microsoft Defender for Cloud
```

Enable:

```text
Defender for Containers
```

---

## Step 2: Review Security Alerts

Analyze:

- Suspicious Activities
- Container Escapes
- Kubernetes Threats

---

## Step 3: Review Vulnerability Findings

Inspect:

```text
Runtime Security Recommendations
```

---

## Step 4: Validate Threat Detection

Generate test activities.

✅ Validation Check

Runtime protection functioning correctly.

---

# 🔬 Lab Exercise 6: Implement Network Segmentation

## Objective

Restrict lateral movement within the cluster.

---

## Step 1: Enable Network Policies

Configure:

```text
Kubernetes Network Policies
```

---

## Step 2: Create Namespace Isolation

Example:

```text
Finance Namespace

HR Namespace

Sales Namespace
```

---

## Step 3: Restrict Communication

Allow only approved traffic paths.

---

## Step 4: Validate Segmentation

Test pod-to-pod communication.

✅ Validation Check

Microsegmentation controls successfully enforced.

---

# 🔬 Lab Exercise 7: Enable Monitoring and Threat Detection

## Step 1: Enable Azure Monitor for Containers

Configure:

```text
Container Insights
```

---

## Step 2: Connect Log Analytics Workspace

Deploy:

```text
AKS-Security-LAW
```

---

## Step 3: Integrate Microsoft Sentinel

Connect:

- Defender for Containers
- AKS Audit Logs
- Azure Activity Logs

---

## Step 4: Review Security Events

Analyze:

- Threat Detections
- Compliance Violations
- Runtime Alerts

✅ Validation Check

Container security visibility established.

---

# 🔬 Lab Exercise 8: Design Enterprise Container Security Architecture

## Governance Layer

Implement:

- Azure Policy
- Compliance Controls
- Naming Standards

---

## Identity Layer

Implement:

- Microsoft Entra ID
- Kubernetes RBAC
- Managed Identities

---

## Protection Layer

Implement:

- Defender for Containers
- Image Scanning
- Threat Detection

---

## Operations Layer

Implement:

- Azure Monitor
- Sentinel
- Log Analytics

✅ Validation Check

Enterprise AKS security architecture operational.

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
-Name AKS-Security-RG `
-Location SoutheastAsia
```

---

## Create AKS Cluster

```powershell
New-AzAksCluster `
-ResourceGroupName AKS-Security-RG `
-Name Contoso-AKS
```

---

## Retrieve AKS Credentials

```powershell
Get-AzAksCredential `
-ResourceGroupName AKS-Security-RG `
-Name Contoso-AKS
```

---

## Enable Defender for Containers

```powershell
Set-AzSecurityPricing `
-Name KubernetesService `
-PricingTier Standard
```

---

## Create Azure Container Registry

```powershell
New-AzContainerRegistry `
-ResourceGroupName AKS-Security-RG `
-Name ContosoACR `
-Sku Premium
```

---

## Connect AKS to ACR

```powershell
az aks update `
--attach-acr ContosoACR
```

---

## Retrieve Kubernetes Nodes

```powershell
kubectl get nodes
```

---

## View Kubernetes Namespaces

```powershell
kubectl get namespaces
```

---

# 💰 Cost Optimization Best Practices

## AKS Optimization

✅ Use Autoscaling

✅ Right-size Node Pools

✅ Remove Unused Clusters

✅ Use Spot Node Pools for Testing

---

## Monitoring Optimization

✅ Retain Logs Appropriately

✅ Archive Historical Data

✅ Review Sentinel Consumption

✅ Limit Non-Essential Logging

---

## Governance Optimization

✅ Use Built-In Policies

✅ Enforce Resource Standards

✅ Automate Compliance Reviews

---

# 📸 Evidence Collection

## Screenshot 1

AKS Cluster Deployment

```text
/docs/screenshots/lab30-aks-cluster.png
```

---

## Screenshot 2

Azure Policy for Kubernetes

```text
/docs/screenshots/lab30-kubernetes-policy.png
```

---

## Screenshot 3

Kubernetes RBAC Configuration

```text
/docs/screenshots/lab30-rbac.png
```

---

## Screenshot 4

Container Registry Security

```text
/docs/screenshots/lab30-acr-security.png
```

---

## Screenshot 5

Defender for Containers Dashboard

```text
/docs/screenshots/lab30-defender-containers.png
```

---

## Screenshot 6

Network Policy Enforcement

```text
/docs/screenshots/lab30-network-policies.png
```

---

## Screenshot 7

Microsoft Sentinel Monitoring

```text
/docs/screenshots/lab30-sentinel-container-security.png
```

---

# 📊 Mermaid Diagram: Container Security Architecture

```mermaid
flowchart TB

Developer[Developers]

ACR[Azure Container Registry]

Scan[Image Security Scanning]

AKS[Azure Kubernetes Service]

RBAC[Kubernetes RBAC]

Policy[Azure Policy for Kubernetes]

Network[Network Policies]

Defender[Microsoft Defender for Containers]

Sentinel[Microsoft Sentinel]

SOC[Security Operations]

Developer --> ACR

ACR --> Scan

Scan --> AKS

AKS --> RBAC
AKS --> Policy
AKS --> Network

RBAC --> Defender
Policy --> Defender
Network --> Defender

Defender --> Sentinel

Sentinel --> SOC
```

---

# 📊 Mermaid Diagram: Secure Container Deployment Workflow

```mermaid
flowchart LR

Code[Application Code]

Build[Image Build]

Scan[Vulnerability Scan]

Registry[Azure Container Registry]

AKS[AKS Deployment]

Runtime[Runtime Protection]

Monitor[Sentinel Monitoring]

Code --> Build

Build --> Scan

Scan --> Registry

Registry --> AKS

AKS --> Runtime

Runtime --> Monitor
```

---

# 📊 Mermaid Diagram: Kubernetes Governance Lifecycle

```mermaid
sequenceDiagram

participant Developer
participant AzurePolicy
participant AKS
participant Defender
participant Sentinel

Developer->>AKS: Deploy Container

AKS->>AzurePolicy: Policy Validation

AzurePolicy-->>AKS: Allow / Deny Decision

AKS->>Defender: Runtime Monitoring

Defender->>Sentinel: Security Events

Sentinel-->>Developer: Compliance & Security Findings
```

---

# 📊 Mermaid Diagram: Container Runtime Threat Protection Flow

```mermaid
flowchart TB

Container[Container Workload]

Activity[Runtime Activity]

Defender[Defender for Containers]

ThreatDetection[Threat Detection Engine]

Alert[Security Alert]

Sentinel[Microsoft Sentinel]

SOC[Security Analyst]

Container --> Activity

Activity --> Defender

Defender --> ThreatDetection

ThreatDetection --> Alert

Alert --> Sentinel

Sentinel --> SOC
```

---

# 📚 Microsoft Learn Resources

## Azure Kubernetes Service

https://learn.microsoft.com/azure/aks/

## AKS Security Concepts

https://learn.microsoft.com/azure/aks/concepts-security

## Microsoft Defender for Containers

https://learn.microsoft.com/azure/defender-for-cloud/defender-for-containers-introduction

## Azure Policy for Kubernetes

https://learn.microsoft.com/azure/governance/policy/concepts/policy-for-kubernetes

## Kubernetes RBAC

https://kubernetes.io/docs/reference/access-authn-authz/rbac/

## Azure Container Registry

https://learn.microsoft.com/azure/container-registry/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

## Zero Trust Security Model

https://learn.microsoft.com/security/zero-trust/

---

# 🎓 Skills Validated

✅ Azure Kubernetes Service (AKS) Security

✅ Kubernetes Governance

✅ Azure Policy for Kubernetes

✅ Microsoft Defender for Containers

✅ Kubernetes RBAC

✅ Container Supply Chain Security

✅ Runtime Threat Detection

✅ Container Workload Protection

✅ Cloud-Native Security Architecture

✅ Security Monitoring & Analytics

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects secure modern containerized environments using Azure Kubernetes Service, Azure Policy, Defender for Containers, Kubernetes RBAC, and workload protection controls. Container security requires protection across the entire lifecycle, including image creation, registry security, deployment governance, runtime protection, and continuous monitoring.

Key concepts reinforced include:

- AKS Security Architecture
- Kubernetes Governance
- Container Supply Chain Security
- Workload Protection
- Runtime Threat Detection
- Kubernetes RBAC
- Network Segmentation
- Security Monitoring and Compliance

Completing this lab provides practical experience with cloud-native security architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)** and modern cloud security consultant.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Traditional infrastructure security focused on protecting servers. Modern cloud-native security focuses on protecting identities, workloads, APIs, containers, and the software supply chain. As a Microsoft Security Architect, you must assume containers are ephemeral, workloads are dynamic, and threats can emerge anywhere within the deployment pipeline. Successful container security architectures combine governance, image scanning, least-privilege access, runtime protection, and continuous monitoring into a unified Zero Trust model. Security must be embedded into every stage of the container lifecycle rather than added after deployment.
