# SC-100: Microsoft Cybersecurity Architect — Exam Cheat Sheet

A quick-reference study guide covering the core domains, frameworks, architecture decisions, and key Microsoft security technologies for the **SC-100** expert-level certification.

---

## 📊 Exam Domain Weights Overview

| Domain | Topic | Weight |
| :--- | :--- | :---: |
| **1** | Design solutions that align with security best practices and priorities | **20–25%** |
| **2** | Design security operations, identity, and compliance capabilities | **25–30%** |
| **3** | Design security solutions for infrastructure | **25–30%** |
| **4** | Design security solutions for applications and data | **20–25%** |

---

## 1. Design Solutions That Align with Security Best Practices and Priorities (20–25%)

### Core Microsoft Frameworks & Methodologies
* **Microsoft Cloud Adoption Framework (CAF) — Secure Methodology:**
  * Covers business alignment, risk insights, security integration, and governance across the cloud lifecycle.
  * **Key Pillars:** Modernize security operations, adopt Zero Trust, enforce governance, build secure applications, and protect infrastructure/data.
* **Azure Well-Architected Framework (WAF) — Security Pillar:**
  * Focuses on **Confidentiality, Integrity, and Availability (CIA)** across workloads.
  * Core principles: Plan security readiness, design for threat modeling, enforce Zero Trust/defense-in-depth, and continuously validate/monitor.
* **Microsoft Cybersecurity Reference Architecture (MCRA):**
  * Best-practice visual blueprint showing how Microsoft security capabilities integrate with hybrid/multi-cloud platforms (AWS, GCP, on-premises).
  * **Critical Attack Chain Mitigation:** Stop lateral movement, privilege escalation, and ransomware.
* **Microsoft Cloud Security Benchmark (MCSB):**
  * Prescriptive security control baseline (default standard inside **Microsoft Defender for Cloud**).
  * Maps controls to CIS, NIST, and PCI-DSS frameworks across domains like Network Security, Identity Management, Privileged Access, and Data Protection.

### Zero Trust Principles
1. **Verify explicitly:** Always authenticate and authorize based on all available data points (identity, location, device health, service/workload, data classification, anomalies).
2. **Use least privilege access:** Limit user access with Just-In-Time (JIT) and Just-Enough-Access (JEA), risk-based adaptive policies, and data protection.
3. **Assume breach:** Minimize blast radius and segment access. Verify end-to-end encryption and use analytics to get visibility, drive threat detection, and improve defenses.

### Ransomware & Resilience Architecture
* Follow the **3-2-1 Backup Rule** with **immutable backups** (WORM policies in Azure Storage / Azure Backup).
* Implement **Multi-User Authorization (MUA)** for Recovery Services vaults to prevent malicious deletion of backups.
* Separate administrative tiers (**Enterprise Access Model**):
  * **Control Plane (Tier 0):** Identity providers, Global Admins, Azure Root Management Group.
  * **Management Plane:** Azure RBAC, infrastructure management tools.
  * **Data/Workload Plane:** Application data, VMs, databases.

---

## 2. Design Security Operations, Identity, and Compliance Capabilities (25–30%)

### Security Operations (SecOps) & SIEM/XDR
* **Microsoft Sentinel (Cloud-native SIEM/SOAR):**
  * **Workspace Architecture:** Single workspace (default/best for cost & KQL correlation) vs. multiple workspaces (required for strict data residency, RBAC separation, or separate billing/tenants).
  * **Azure Lighthouse:** Essential for Managed Security Service Providers (MSSPs) to manage multiple customer Sentinel workspaces from a single tenant.
  * **Data Tiers:**
    * *Analytics Logs:* Full KQL, alerts, 90 days free retention (up to 12 years total).
    * *Basic Logs:* Lower cost, limited KQL, 30 days retention (good for high-volume verbose logs).
    * *Archive Logs:* Cold storage up to 12 years; requires Search Jobs or Restore to query.
* **Microsoft Defender XDR:**
  * Unified portal combining **Defender for Endpoint**, **Defender for Office 365**, **Defender for Identity**, and **Defender for Cloud Apps**.
  * Integrates natively with Sentinel for automated incident synchronization and correlation.

### Identity & Access Management (Microsoft Entra)
* **Hybrid Identity:**
  * **Microsoft Entra Connect Sync** vs. **Cloud Sync** (lightweight agent, better for disconnected AD forests).
  * Authentication choices: Password Hash Sync (PHS - default/resilient), Pass-Through Authentication (PTA), Federation (AD FS - only if legacy protocols required).
* **Conditional Access (CA):**
  * Evaluate **Signals** (User/Risk, Device, Location, App) $\rightarrow$ **Decision** (Block, Grant + MFA, Require Compliant Device) $\rightarrow$ **Enforcement**.
  * Always maintain **Emergency Access ("Break-Glass") accounts** excluded from all CA policies.
* **Privileged Identity Management (PIM):**
  * Provides **Just-In-Time (JIT)** privileged access, approval workflows, time-bound role assignments, and audit histories.
* **Identity Governance:**
  * **Entitlement Management:** Access packages for internal/external lifecycle management.
  * **Access Reviews:** Periodic recertification of group memberships and app access.
* **Microsoft Entra Permissions Management (CIEM):**
  * Discovers, remediates, and monitors over-permissioned identities across **Azure, AWS, and GCP**.

### Regulatory Compliance & Governance
* **Microsoft Purview:**
  * **Compliance Manager:** Calculates compliance score and maps technical actions to regulations (GDPR, ISO 27001, HIPAA, NIST).
  * **Sensitivity Labels:** Classify, watermark, and encrypt files/emails/containers (Microsoft 365 + Azure data assets).
  * **Data Loss Prevention (DLP):** Prevents unauthorized sharing across Exchange, SharePoint, Teams, and Endpoints.
* **Azure Policy:**
  * Enforces organizational standards and compliance at scale across Management Groups, Subscriptions, and Resource Groups.
  * **Effects:** `Audit`, `Deny`, `Append`, `DeployIfNotExists` (DINE), `Modify`.

---

## 3. Design Security Solutions for Infrastructure (25–30%)

### SaaS, PaaS, and IaaS Security Posture (CNAPP)
* **Microsoft Defender for Cloud:**
  * **CSPM (Cloud Security Posture Management):** Secure Score, Attack Path Analysis, Cloud Security Explorer, and Regulatory Compliance dashboards.
  * **CWPP (Cloud Workload Protection Platform):** Threat protection plans for Servers (Plan 1 vs. Plan 2), Containers (AKS), Databases (SQL/Cosmos/OSS), Storage, Key Vault, App Service, and APIs.
* **Hybrid & Multi-Cloud:**
  * Use **Azure Arc** to project on-premises, AWS, and GCP servers/Kubernetes clusters into Azure for unified policy, tagging, and Defender for Cloud protection.

### Network Security Architecture
* **Segmentation Strategies:**
  * **Hub-and-Spoke Topology:** Centralized inspection (Azure Firewall / NVA) in the Hub; workloads isolated in peered Spokes.
  * **Azure Virtual WAN:** Global transit network architecture for large branch-to-cloud and site-to-site topologies.
* **Perimeter & DDoS Protection:**
  * **Azure DDoS Protection:** *Network Protection* (for VNet public IPs, adaptive tuning, cost protection) vs. *IP Protection* (per-IP pricing).
  * **Azure Web Application Firewall (WAF):** Protects Layer 7 HTTP/S traffic. Deploy on **Azure Front Door** (global edge, anycast) or **Application Gateway** (regional VNet integration).
* **Securing PaaS Connectivity:**
  * **Private Link / Private Endpoints:** Assigns a private IP from your VNet to a PaaS resource (eliminates public internet exposure).
  * **Service Endpoints:** Routes traffic over the Microsoft backbone, but the PaaS service still retains a public IP address.
* **Server Access:**
  * **Azure Bastion:** PaaS RDP/SSH access over TLS (port 443) without exposing public IPs on VMs.
  * **Just-In-Time (JIT) VM Access:** Locks down NSG rules until an authorized admin requests time-bound access.

### Endpoint & OT/IoT Security
* **Endpoint Security:** Combine **Microsoft Intune** (MDM/MAM compliance & patching) with **Defender for Endpoint** (EDR/XDR, Attack Surface Reduction rules, Vulnerability Management).
* **OT/IoT Security:** Use **Microsoft Defender for IoT** (agentless network sensor monitoring for ICS/SCADA/OT networks using passive deep packet inspection).

---

## 4. Design Security Solutions for Applications and Data (20–25%)

### DevSecOps & Application Security
* **Shift-Left Security:** Integrate SAST, DAST, Software Composition Analysis (SCA), and secret scanning directly into CI/CD pipelines (**GitHub Actions** / **Azure DevOps**).
* **GitHub Advanced Security (GHAS):**
  * *Code Scanning (CodeQL):* Finds vulnerabilities in source code.
  * *Secret Scanning & Push Protection:* Blocks accidental commits of API keys/tokens.
  * *Dependabot:* Alerts and auto-PRs for vulnerable open-source dependencies.
* **Container Security:**
  * Store images in **Azure Container Registry (ACR)** with Defender vulnerability scanning.
  * Enforce runtime security and admission control on **AKS** using **Azure Policy for AKS (Gatekeeper / OPA)**.
  * Use **Azure Key Vault** + CSI Driver for injecting secrets into pods rather than storing them in manifests/images.
* **API Security:**
  * Place **Azure API Management (APIM)** in front of backend APIs to enforce OAuth 2.0/JWT validation, rate limiting, throttling, and IP filtering.
  * Enable **Microsoft Defender for APIs** to discover shadow/unmanaged APIs and detect OWASP API Top 10 threats.

### Cryptographic & Secret Management
* **Azure Key Vault:** Store Secrets, Cryptographic Keys (software or HSM-backed), and Certificates. Use **RBAC** authorization over legacy Access Policies whenever possible.
* **Managed Identities:** Eliminate hardcoded credentials in code.
  * *System-assigned:* Tied to the lifecycle of a single Azure resource.
  * *User-assigned:* Standalone resource reusable across multiple services.
* **Encryption Models:**
  * **Encryption at Rest:** Platform-Managed Keys (PMK) vs. Customer-Managed Keys (CMK in Key Vault/Managed HSM) vs. Host-based encryption.
  * **Encryption in Use:** Azure Confidential Computing (hardware-based Trusted Execution Environments / TEEs).
  * **SQL Data Protection:** **Always Encrypted** (client-side encryption so DBAs/cloud admins cannot read sensitive columns), **Transparent Data Encryption (TDE)**, **Dynamic Data Masking (DDM)**, and **Row-Level Security (RLS)**.

---

## 🎯 Exam Tips & Architectural Decision Matrix

| Scenario Requirement | Recommended Microsoft Solution |
| :--- | :--- |
| Global Layer 7 load balancing + WAF + CDN | **Azure Front Door** with WAF |
| Regional Layer 7 load balancing + VNet integration + WAF | **Azure Application Gateway** with WAF |
| Eliminate public IPs on PaaS services (Storage, SQL, Key Vault) | **Azure Private Endpoint (Private Link)** |
| Manage permissions across AWS, GCP, and Azure identities | **Microsoft Entra Permissions Management** |
| Protect non-Azure VMs/Kubernetes with Azure Policy & Defender | **Azure Arc** |
| Automated SOC across multiple customer tenants (MSSP) | **Azure Lighthouse** + **Microsoft Sentinel** |
| Secure RDP/SSH access without public IPs on VMs | **Azure Bastion** (+ JIT VM Access in Defender) |
| Prevent DBAs from seeing sensitive plaintext SQL data | **Always Encrypted** |
| Stop accidental secret commits in source code repos | **GitHub Advanced Security (Push Protection)** |
| Protect legacy ICS/SCADA/OT networks without agents | **Microsoft Defender for IoT** |
