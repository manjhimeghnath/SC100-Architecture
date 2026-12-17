# 🛡️ Core Microsoft Security Frameworks & Methodologies

> **A practical, GitHub-ready implementation and evangelism guide** | Microsoft Cybersecurity Architect (SC-100) | Zero Trust | Azure | Hybrid & Multicloud | Security Operations | Data & AI Security

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, Consultants, Evangelists, Presales Specialists, Enterprise Security Leaders, and SC-100 Learners  
**Document type:** Architecture reference, implementation checklist, customer workshop playbook, and evangelist enablement guide

> **Scope note:** This document translates Microsoft guidance into an **illustrative architecture and implementation playbook**. Product eligibility, licensing, service coverage, regulatory requirements, and portal interfaces must be confirmed for each customer. Proposed exercises, deliverables, KPIs, and consulting sequences are recommendations rather than mandatory Microsoft prescriptions.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Microsoft Cloud Adoption Framework (CAF): Secure Methodology](#2-microsoft-cloud-adoption-framework-caf-secure-methodology)
3. [Azure Well-Architected Framework (WAF): Security Pillar](#3-azure-well-architected-framework-waf-security-pillar)
4. [Microsoft Cybersecurity Reference Architecture (MCRA)](#4-microsoft-cybersecurity-reference-architecture-mcra)
5. [Microsoft Cloud Security Benchmark (MCSB)](#5-microsoft-cloud-security-benchmark-mcsb)
6. [Implement MCSB with Defender for Cloud](#6-implement-mcsb-with-defender-for-cloud)
7. [Integrated Enterprise Transformation Scenario](#7-integrated-enterprise-transformation-scenario)
8. [Security Architect Master Checklist](#8-security-architect-master-checklist)
9. [Security Evangelist Playbook](#9-security-evangelist-playbook)
10. [Security Metrics and Evidence](#10-security-metrics-and-evidence)
11. [Architecture Deliverables](#11-architecture-deliverables)
12. [SC-100 Scenario Interpretation](#12-sc-100-scenario-interpretation)
13. [Official Microsoft References](#13-official-microsoft-references)
14. [Final Evangelist Message](#14-final-evangelist-message)

---

# 1. Executive Summary

| Framework | Key question | Primary scope | Architect / Evangelist output |
|---|---|---|---|
| **CAF Secure** | How should the organization securely adopt and operate cloud? | Enterprise strategy, governance, landing zones, transformation | Security roadmap, governance model, cloud adoption strategy |
| **WAF Security** | How do we secure this individual workload? | Architecture, SDLC, protection, testing and resilience | Threat model, design review, workload controls |
| **MCRA** | How should enterprise security capabilities integrate? | Zero Trust across identity, endpoints, data, cloud, SOC, AI and multicloud | Current-/target-state integrated reference architecture |
| **MCSB** | Which security controls should be implemented and measured? | Baselines, assessment, posture, control mappings | Control matrix, remediation plan, compliance evidence |

## The security architect's full responsibility

1. **Business alignment:** Prioritize crown-jewel assets, regulatory obligations, business risks, and security investments.
2. **Architecture:** Map security requirements to Zero Trust and defense-in-depth controls.
3. **Implementation:** Select, deploy and integrate appropriate Microsoft and third-party technologies.
4. **Governance:** Define accountabilities, policy, exceptions, control ownership, and evidence.
5. **Security operations:** Detect, investigate, contain, recover, and continuously improve.
6. **Validation:** Verify effectiveness through tests, telemetry, reporting and remediation.
7. **Evangelism:** Explain the *problem → risk → design decision → demonstration → measurable outcome* clearly to decision-makers and practitioners.

**Connecting principle:** Business requirements → risk assessment → governance → architecture → technology implementation → control validation → continuous improvement.

---

# 2. Microsoft Cloud Adoption Framework (CAF): Secure Methodology

## 2.1 Objective and guiding principles

CAF Secure integrates security across strategy, planning, readiness, adoption, governance and operations. Align cloud transformation with **Zero Trust**: **verify explicitly, use least privilege, assume breach**. Address confidentiality, integrity, availability, incident preparedness, posture modernization and ongoing security sustainment.

## 2.2 A. Establish enterprise security strategy

### Actions
- [ ] Identify business objectives, stakeholders, essential processes, critical workloads and crown-jewel data.
- [ ] Inventory existing cloud/on-premises assets, identities, dependencies and security capabilities.
- [ ] Assess threat exposure, security maturity, risk tolerance, regulatory and contractual requirements.
- [ ] Conduct current-state / desired-state gap analysis.
- [ ] Set measurable transformation objectives and acceptable residual-risk criteria.
- [ ] Define the security operating model, accountability matrix and executive sponsorship.
- [ ] Create a prioritized, funded, phased security modernization roadmap.
- [ ] Agree on security KPIs, risk management, review cadence and exception management.

**Toolbox:** Defender for Cloud, Microsoft Secure Score, Defender XDR, Security Exposure Management, Microsoft Sentinel, Microsoft Purview, Entra ID, Azure Advisor and Azure Resource Graph.

**Best practices:** Prioritize issues by **business impact + exploitability + exposure**, separate strategic capability development from urgent remediation, and assign a named owner to every significant risk.

**Evidence:** Security strategy, maturity baseline, risk register, current-/target-state architecture, transformation roadmap, executive decision register.

## 2.3 B. Modernize security operations

### Actions
- [ ] Assess SOC strategy, people, process, telemetry availability and detection coverage.
- [ ] Select security log sources and define ingestion, retention, data boundaries and cost controls.
- [ ] Connect endpoint, identity, email, cloud, application and relevant third-party signals.
- [ ] Improve alert triage, incident correlation and severity classification.
- [ ] Develop hunting hypotheses, KQL detections and incident response runbooks.
- [ ] Deploy automation for well-understood workflows; require oversight for high-impact actions.
- [ ] Practice tabletop exercises, escalation paths, recovery and after-action reviews.
- [ ] Track detection effectiveness, response speed, false positives and unresolved investigations.

| Function | Technologies |
|---|---|
| SIEM, analytics, hunting | Microsoft Sentinel, KQL |
| XDR, cross-domain incidents | Microsoft Defender XDR |
| Endpoint / identity / messaging | Defender for Endpoint, Identity, Office 365 |
| Cloud posture and protection | Defender for Cloud |
| Response automation | Sentinel automation rules, Azure Logic Apps |
| Intelligence and assistance | Microsoft Threat Intelligence, Security Copilot (where available) |

**Evangelist message:** A modern SOC is measured by **speed and quality of risk reduction**, not the raw number of collected alerts.

## 2.4 C. Implement Zero Trust

### Identity
- [ ] Centralize identities in Microsoft Entra ID as appropriate to the environment.
- [ ] Adopt phishing-resistant MFA, Conditional Access and identity risk signals.
- [ ] Enforce least-privilege Azure RBAC and just-in-time privileged roles through PIM.
- [ ] Govern joiner/mover/leaver access, guests, app registrations and workload identities.
- [ ] Review access regularly; monitor identity compromise indications.

### Devices
- [ ] Inventory managed and unmanaged devices.
- [ ] Use Microsoft Intune compliance controls and supported Defender for Endpoint protections.
- [ ] Configure attack surface reduction, device hardening and vulnerability management.
- [ ] Consider device risk in access policy where supported.

### Applications and workloads
- [ ] Use modern authentication, managed identities, constrained API permissions and Key Vault secrets.
- [ ] Protect application access and integrations; audit permissions and service identities.

### Networks and infrastructure
- [ ] Restrict east-west and north-south connectivity.
- [ ] Apply segmentation, remote administrative access controls, private endpoints where appropriate.
- [ ] Inspect and log relevant flows; minimize public exposure.

### Information
- [ ] Discover/classify sensitive datasets; apply Purview labels, DLP, encryption and sharing controls.
- [ ] Monitor risky data movement and data access.

**Key technologies:** Entra ID, ID Protection, ID Governance, PIM, Entra Private Access/Internet Access, Intune, Defender XDR, Purview, Azure Firewall, Private Link.

**Deliverables:** Zero Trust maturity assessment, identity architecture, privileged access model, secure access design, roadmap and validation criteria.

## 2.5 D. Cloud governance

### Actions
- [ ] Define management groups, subscriptions, ownership, naming and tagging standards.
- [ ] Configure policy initiatives at appropriate scopes and enforce approved resource types/regions.
- [ ] Guard against unnecessary public exposure and weak encryption/configuration settings.
- [ ] Establish role assignments, segregation of duties, privileged access and emergency access.
- [ ] Use Azure Policy audit before deploying disruptive deny/modify/remediation rules.
- [ ] Define exceptions, expiry dates, approvers and review processes.
- [ ] Record configuration changes and detect drift through continuous assessment.
- [ ] Standardize infrastructure as code and security checks in deployment pipelines.

**Toolbox:** Azure Management Groups, subscriptions, Azure Policy, Azure RBAC, Resource Graph, Defender for Cloud, Azure Landing Zones, Bicep, Terraform, GitHub Actions, Azure DevOps.

## 2.6 E. Secure Azure landing zones

### Actions
- [ ] Design tenant and subscription boundaries aligned to environment and ownership.
- [ ] Separate production and nonproduction environments.
- [ ] Build management, identity, connectivity and security-monitoring foundations.
- [ ] Choose hub-and-spoke or Virtual WAN based on connectivity and operations needs.
- [ ] Configure segmentation, firewall, DNS, private connectivity and restricted administration.
- [ ] Establish resource policy, logging, monitoring, encryption, backup and recovery defaults.
- [ ] Deploy repeatable landing-zone foundations using version-controlled IaC.
- [ ] Validate access, resource policies, telemetry, incident escalation, backup and resilience before hosting critical workloads.

| Requirement | Example service |
|---|---|
| Enterprise cloud foundation | Azure Landing Zones |
| Segmentation | Azure VNets, NSGs, routing controls |
| Connectivity | Azure Virtual WAN, VPN Gateway, ExpressRoute |
| Inspection / application protection | Azure Firewall, Azure WAF |
| Private services | Azure Private Link |
| Secure administration | Azure Bastion, Entra PIM |
| Controls and assessment | Azure Policy, Defender for Cloud |
| Operational telemetry | Azure Monitor, Log Analytics, Sentinel |
| Repeatable deployment | Bicep, Terraform |

## 2.7 F. Build secure applications

### Actions
- [ ] Integrate Microsoft SDL practices into requirements and SDLC.
- [ ] Threat model assets, trust boundaries, authentication and data flows.
- [ ] Implement secure authorization, OAuth/OIDC where appropriate and least privilege.
- [ ] Use managed identities, Key Vault, secret rotation and restricted pipeline permissions.
- [ ] Scan code, libraries, containers and infrastructure templates.
- [ ] Secure APIs with authentication, traffic filtering and throttling as appropriate.
- [ ] Gate releases on relevant security findings and approved exceptions.
- [ ] Validate security tests, production monitoring and rollback readiness.

**Toolbox:** Entra ID, Key Vault, GitHub Advanced Security, GitHub Actions, Azure DevOps, Azure API Management, Azure WAF, Defender for Cloud.

## 2.8 G. Protect data

### Actions
- [ ] Identify data owners, sensitive repositories, classifications and legal retention needs.
- [ ] Configure sensitivity labels, DLP rules, secure sharing and insider-risk investigation processes.
- [ ] Encrypt sensitive data in transit/at rest and govern customer-managed keys if required.
- [ ] Implement secure key/certificate management, auditing, backup and deletion.
- [ ] Validate data access and egress controls across cloud, collaboration and AI uses.

**Toolbox:** Microsoft Purview Information Protection, DLP, Audit, Insider Risk Management, eDiscovery; Azure Key Vault; encryption controls; Defender for Cloud.

## 2.9 CAF evangelist workshop

**Audience:** CISO, infrastructure leadership, identity and cloud teams, SOC, compliance, application owners.

**Explain:** Why adoption without embedded security governance compounds risk; why Zero Trust belongs in the transformation plan.

**Demonstrate:** (1) current security posture, (2) policy-based landing zone guardrails, (3) a Conditional Access design, (4) Sentinel/Defender incident flow.

**Capture:** Business priorities, required controls, constraints, ownership, phased roadmap and executive decisions.

**Suggested talk track:** “Secure cloud adoption is an operating model involving people, policy, engineering and verification, not a purchase of isolated security tools.”

---

# 3. Azure Well-Architected Framework (WAF): Security Pillar

## 3.1 Purpose

Secure each **workload** using confidentiality, integrity, availability, Zero Trust, defense-in-depth and continuous review. The official Microsoft checklist structures security architecture review under **SE:01–SE:12**.

## 3.2 Implement the twelve security design recommendations

### SE:01 — Establish a security baseline
- [ ] Record business, compliance and threat requirements for the actual workload.
- [ ] Establish secure configurations, control ownership, exceptions and review frequencies.
- [ ] Measure drift and compliance; remediate assigned findings.
- **Tools:** MCSB, Azure Policy, Defender for Cloud, Resource Graph.
- **Evidence:** Signed baseline, policy compliance, exception records and remediation results.

### SE:02 — Secure Development Lifecycle
- [ ] Perform threat modeling, code reviews, SAST, dependency and container scanning.
- [ ] Protect CI/CD identities, repositories, build environments and deployment credentials.
- [ ] Introduce security gates with documented risk acceptance.
- **Tools:** Microsoft SDL, Threat Modeling Tool, GitHub Advanced Security, Azure DevOps, Defender for Cloud.
- **Evidence:** Threat model, pipeline controls, scan findings and change approvals.

### SE:03 — Classify and protect data
- [ ] Inventory data, classify sensitivity and define authorized flows and retention.
- [ ] Apply labeling, encryption, restricted sharing and DLP where relevant.
- [ ] Review keys, custody, backup and recovery requirements.
- **Tools:** Microsoft Purview, Azure Key Vault, Azure encryption, Azure Monitor.
- **Evidence:** Data-flow diagram, classification rules and protection validation.

### SE:04 — Define intentional segmentation
- [ ] Identify workload trust boundaries, user/admin functions and environment separation.
- [ ] Separate networks, identities and resources by need and sensitivity.
- [ ] Explain and validate all necessary flows.
- **Tools:** VNets, NSGs, Azure Firewall, Private Link, Entra, Azure RBAC.
- **Evidence:** Segmentation design and approved connectivity matrix.

### SE:05 — Secure identity and access
- [ ] Use centralized identity, strong authentication, conditional access and least privilege.
- [ ] Govern privileged access, workload identities, credential lifecycle and access reviews.
- [ ] Closely monitor exceptional and identity-less access.
- **Tools:** Entra ID, ID Protection, PIM, ID Governance, Azure RBAC, managed identities.
- **Evidence:** Role matrix, Conditional Access policy, PIM review and sign-in evidence.

### SE:06 — Secure network traffic
- [ ] Diagram ingress, egress, east-west traffic and administration paths.
- [ ] Restrict public exposure; enforce relevant firewall, WAF, DDoS and private service controls.
- [ ] Validate connectivity from permitted and prohibited sources.
- **Tools:** Azure Firewall, NSGs, Application Gateway/WAF, DDoS Protection, Bastion, Network Watcher.
- **Evidence:** Network flow map and control test results.

### SE:07 — Encrypt data
- [ ] Identify encryption needs at rest and in transit by data classification.
- [ ] Choose platform-managed or customer-managed keys based on business requirements.
- [ ] Secure access, rotation, backup and audit of cryptographic resources.
- **Tools:** Azure Key Vault, Managed HSM, TLS, Azure service encryption features.
- **Evidence:** Encryption settings, key access policy, lifecycle and recovery tests.

### SE:08 — Harden workload resources
- [ ] Minimize installed services, open ports, weak defaults and unnecessary public endpoints.
- [ ] Define patching, vulnerability assessment and secure configuration tracking.
- [ ] Validate hardening after deployment changes.
- **Tools:** Defender for Cloud, Defender for Endpoint, Azure Update Manager, Azure Policy, Intune.
- **Evidence:** Hardening checklist, patch reports and vulnerability remediation trend.

### SE:09 — Protect application secrets
- [ ] Avoid hardcoded secrets and plaintext pipeline credentials.
- [ ] Prefer managed identities; centralize remaining credentials and audit access.
- [ ] Implement lifecycle rotation and emergency replacement.
- **Tools:** Managed Identities, Key Vault, Azure RBAC, Azure Monitor, GitHub Actions.
- **Evidence:** Secrets inventory without secret values, access review and rotation tests.

### SE:10 — Monitor threats
- [ ] Select telemetry sources based on attack scenarios and priority assets.
- [ ] Collect diagnostic, audit, application, endpoint, network and identity signals as appropriate.
- [ ] Implement incident correlation, detection rules, hunting and SOC escalation.
- **Tools:** Sentinel, Defender XDR, Defender for Cloud, Azure Monitor, Log Analytics, KQL, Logic Apps.
- **Evidence:** Telemetry inventory, detection validation and incident routing tests.

### SE:11 — Test security effectiveness
- [ ] Conduct reviews, authorized penetration testing, assessment and safe simulation.
- [ ] Validate access, segmentation, security monitoring and response controls.
- [ ] Retest remediated weaknesses and capture results.
- **Tools:** Threat Modeling Tool, Defender for Cloud, Defender XDR, Sentinel, Azure Policy.
- **Evidence:** Test plan, findings, retest record and risk acceptance.

### SE:12 — Prepare incident response
- [ ] Name response owners and decision-makers.
- [ ] Document triage, containment, evidence handling, notification, recovery and postmortems.
- [ ] Exercise service restoration, backup and incident escalation.
- **Tools:** Defender XDR, Sentinel, Logic Apps, Azure Backup, Azure Site Recovery.
- **Evidence:** Runbooks, tabletop report, RTO/RPO testing and after-action records.

## 3.3 CIA triad: architectural explanation

| Objective | Practical security controls | Example Microsoft technologies |
|---|---|---|
| **Confidentiality** | Least privilege, authentication, segmentation, encryption and DLP | Entra, Purview, Key Vault |
| **Integrity** | Change control, code scanning, secure configuration, monitoring | Azure Policy, GitHub Advanced Security, Defender |
| **Availability** | Resilience, backups, disaster recovery and tested incident response | Azure Backup, Site Recovery, Azure Monitor |

**Evangelist talk track:** “A workload is not secure merely because logins are protected. We must also prevent unauthorized modification and sustain the business service through disruption.”

## 3.4 Workload review meeting template

1. **Context:** Business purpose, criticality, data sensitivity, availability objectives.
2. **Threat model:** Assets, interfaces, trust boundaries, scenarios and abuse cases.
3. **Gap review:** Walk through SE:01–SE:12 and record evidence.
4. **Architecture decisions:** Record alternatives, cost, security/reliability tradeoffs and constraints.
5. **Priorities:** Rank remediation by material business risk.
6. **Verification:** Assign owners, test criteria, dates and review outcomes.

---

# 4. Microsoft Cybersecurity Reference Architecture (MCRA)

## 4.1 Purpose and method

MCRA is a **technical reference architecture**, not a mandatory one-product design. Use it to assess and transform integrated security across legacy IT, identity, endpoints, hybrid/multicloud, OT/IoT, AI agents, infrastructure, data and SOC operations.

### Architect's working method
1. Inventory existing capabilities, owners and integration points.
2. Illustrate the **current state** and identify missing security paths.
3. Define a **target-state Zero Trust architecture** using MCRA patterns.
4. Map major attack scenarios to prevention/detection/response/recovery controls.
5. Select Microsoft and third-party integrations based on proven requirements.
6. Validate permissions, telemetry, workflows, supported connectors and licensing.
7. Define a staged deployment roadmap, target metrics and governance ownership.

## 4.2 Integrated domains

### A. Identity & privileged access
- [ ] Centralized identity and hybrid synchronization architecture.
- [ ] Strong authentication, risk-based access and governance.
- [ ] PIM/JIT administration, access reviews and workload identity controls.
- [ ] Identity attack detection and emergency-account protection.
- **Tools:** Entra ID, Cloud Sync/Connect Sync, ID Protection, PIM, ID Governance, Defender for Identity.

### B. Endpoints
- [ ] Inventory, enroll, secure and continuously assess endpoints.
- [ ] Deploy EDR, vulnerability management, ASR and privileged workstation safeguards.
- [ ] Use device compliance in access policy where suitable.
- **Tools:** Intune, Defender for Endpoint, Windows security baselines, Security Exposure Management.

### C. Networks and secure access
- [ ] Segment sensitive workloads, minimize east-west exposure and control internet ingress/egress.
- [ ] Govern remote workforce, third-party and privileged administrative access.
- [ ] Design secure cloud/on-premise connectivity and monitor permitted flows.
- **Tools:** Azure Firewall, NSGs, Azure DDoS Protection, Private Link, Bastion, Entra Private Access/Internet Access, VPN/ExpressRoute.

### D. Applications and cloud infrastructure
- [ ] Secure application authorization, API gateways, identities, secrets, CI/CD and dependencies.
- [ ] Detect cloud misconfigurations and vulnerabilities.
- **Tools:** Entra ID, Key Vault, Azure WAF, API Management, GitHub Advanced Security, Defender for Cloud.

### E. Data security
- [ ] Inventory and classify information; enforce labels, encryption, DLP and sharing controls.
- [ ] Audit sensitive access and monitor insider/data exfiltration risks.
- [ ] Assess AI/agent data access and connector permissions.
- **Tools:** Microsoft Purview suite, Key Vault, Defender for Cloud.

### F. SecOps/SOC
- [ ] Correlate endpoint, identity, cloud, application and relevant third-party signals.
- [ ] Establish detection engineering, KQL hunting, threat intelligence, incident orchestration and recovery.
- [ ] Validate automated containment and maintain human review for high-impact actions.
- **Tools:** Sentinel, Defender XDR, Defender for Endpoint/Identity/Cloud, Security Copilot, Logic Apps, Azure Monitor.

## 4.3 Attack-chain mitigation reference

| Defensive stage | Example risks | Protection and detection | Relevant products |
|---|---|---|---|
| **Initial access** | Phishing, stolen credentials, exposed apps | Phishing-resistant MFA, Conditional Access, endpoint and email defense, patching | Entra ID Protection, Defender for Office 365, Defender for Endpoint, Defender for Cloud |
| **Privilege escalation** | Standing privileges, overbroad admin rights | JIT/JEA access, role separation, access reviews and identity monitoring | Entra PIM, Azure RBAC, Defender for Identity |
| **Lateral movement** | Flat networks, excessive trust, compromised identities | Network segmentation, restricted administration, EDR, identity signals | Azure Firewall/NSG, Defender for Endpoint/Identity, Sentinel |
| **Exfiltration** | Uncontrolled transfers, excess data access | Data classification, DLP, encryption, access governance, investigation | Purview, Entra, Defender XDR, Sentinel |
| **Ransomware / disruption** | Endpoint compromise, service outage and backup damage | ASR/EDR, isolation, protected backups, rehearsed incident recovery | Defender for Endpoint, Defender XDR, Sentinel, Azure Backup/Site Recovery |

**Architect caution:** No single control or product guarantees full attack-chain prevention. Build layered **prevention, detection, response and recovery**.

## 4.4 Hybrid and multicloud

- [ ] Inventory Azure subscriptions, AWS accounts, GCP projects and on-premises systems.
- [ ] Establish platform-specific ownership, security baselines and exception handling.
- [ ] Integrate supported cloud posture assessments, workload protection and telemetry.
- [ ] Use a shared governance model, not an assumption of identical features across each cloud.
- [ ] Confirm regional, connector, license, data residency and API capability differences.

| Environment | Illustrative security integration |
|---|---|
| Azure | Defender for Cloud, Azure Policy, Sentinel |
| AWS | AWS-native protection + supported Defender for Cloud onboarding/assessments |
| GCP | GCP-native protection + supported Defender for Cloud onboarding/assessments |
| On-premises | Defender for Servers/Identity, Azure Arc where appropriate |
| Enterprise SOC | Sentinel and Defender XDR integrations |

## 4.5 AI, Microsoft Copilot and agent security

- [ ] Create an inventory of AI systems, agents, models and connectors.
- [ ] Define acceptable use, business owners and approval workflow.
- [ ] Classify data accessible by agents and ensure authorization boundaries.
- [ ] Govern human, service and agent identities using least privilege.
- [ ] Review excessive permissions and high-impact autonomous actions.
- [ ] Assess prompt injection, data poisoning, unsafe tool execution and data leakage risks.
- [ ] Log relevant activity and route high-risk signals to SecOps where supported.
- [ ] Retain human authorization for consequential actions and test incident recovery.

**Tools to evaluate:** Entra, Purview, Defender capabilities, Microsoft Security Copilot, Microsoft Foundry security features and Microsoft Agent 365 capabilities where appropriate/available.

**Evangelist talk track:** “AI agents introduce identities, data access and possible actions. Treat their permissions, tools and oversight as an enterprise security architecture decision.”

## 4.6 MCRA-ready artefacts

- Current-/target-state architecture,
- Zero Trust control-to-capability map,
- Integration and telemetry matrix,
- Attack-chain coverage assessment,
- Hybrid/multicloud architecture,
- AI and agent threat model,
- Architecture decision records and migration roadmap.

---

# 5. Microsoft Cloud Security Benchmark (MCSB)

## 5.1 Purpose and version note

MCSB defines technical security principles and implementation guidance for cloud risk reduction, security posture assessments and alignment to common industry standards. **MCSB v2 is described in Microsoft's documentation as preview** and offers expanded Azure-focused policy guidance and an AI security domain. Confirm the current benchmark version and supported assessments before implementing a customer baseline.

## 5.2 Security domains and recommended actions

| Domain | Implementation actions | Microsoft tools / services |
|---|---|---|
| **NS: Network Security** | Segmentation, private access, firewall/IDS/IPS, WAF, DDoS defense, secure protocols, DNS | Azure Firewall, NSG, WAF, DDoS Protection, Private Link, Network Watcher |
| **IM: Identity Management** | Central identity, service authentication, SSO, strong authentication, Conditional Access and protected secrets | Entra ID, ID Protection, managed identities, Key Vault |
| **PA: Privileged Access** | Separate privileged identities, avoid standing access, PIM, lifecycle governance, emergency access and access reviews | Entra PIM, ID Governance, Azure RBAC |
| **DP: Data Protection** | Data discovery/classification, threat monitoring, transit/at-rest encryption, key/certificate security | Purview, Key Vault, Managed HSM, Azure encryption |
| **AM: Asset Management** | Inventory, ownership, approved services, asset lifecycle tracking and unauthorized asset cleanup | Azure Resource Graph, Azure Policy, Defender for Cloud |
| **LT: Logging & Threat Detection** | Threat detection, identity/network/audit logs, SIEM correlation, retention and investigation | Sentinel, Defender XDR, Azure Monitor, Log Analytics |
| **IR: Incident Response** | Notification, classification, investigation, containment, automation and post-incident lessons | Sentinel, Defender XDR, Logic Apps |
| **PV: Posture & Vulnerability Management** | Baseline assessment, hardened configurations, vulnerability scanning, drift detection and remediation | Defender for Cloud, Defender Vulnerability Management, Azure Policy, Update Manager |
| **ES: Endpoint Security** | Endpoint protection, EDR, anti-malware, administration restrictions, hardening | Defender for Endpoint, Intune |
| **BR: Backup & Recovery** | Automated protected backups, restricted administration, validated restore and disaster-recovery testing | Azure Backup, Site Recovery, Azure Monitor |
| **DS: DevOps Security** | Threat modeling, secure pipelines, source/dependency scans, secret management and release checks | Microsoft SDL, GitHub Advanced Security, Azure DevOps, Key Vault |
| **AI: Artificial Intelligence Security** | Approved models, platform/app security, agent permissions, content safeguards and AI threat monitoring | Microsoft Foundry, Entra, Purview, Defender for Cloud |

### Important representative control IDs

- **NS-1:** Establish network segmentation boundaries.
- **NS-2:** Secure cloud-native services using network controls.
- **NS-5:** Deploy DDoS protection.
- **NS-6:** Deploy a web application firewall.
- **IM-1:** Use centralized identity/authentication.
- **IM-3:** Manage application identities securely and automatically.
- **IM-6:** Use strong authentication.
- **PA-1:** Separate/limit privileged users.
- **PA-2:** Avoid standing user privileges.
- **PA-4:** Review user access regularly.
- **DP-1:** Discover, classify and label sensitive data.
- **DP-3:** Encrypt sensitive data in transit.
- **DP-4:** Enable encryption at rest by default.
- **LT-5:** Centralize security log management and analysis.
- **ES-1:** Use endpoint detection and response.
- **BR-1:** Ensure regular automated backups.

> **Mapping caveat:** MCSB alignment to CIS, NIST, PCI DSS, ISO or SOC 2 is a mapping aid, **not proof of overall compliance**. Policy evaluations only cover what the particular assessment can measure. Maintain process-level, manual and third-party audit evidence separately.

---

# 6. Implement MCSB with Defender for Cloud

## Practical implementation workflow

### 1. Scope and prerequisites
- [ ] Inventory eligible Azure subscriptions/management groups, AWS accounts and GCP projects.
- [ ] Assign owners; review access permissions, Defender plans, cost, support and service coverage.
- [ ] Identify the applicable benchmark/standards and control requirements.

### 2. Onboard and inspect
- [ ] Enable Microsoft Defender for Cloud for the intended environment.
- [ ] Review **Regulatory compliance** and the MCSB standard applicable to the scope.
- [ ] If evaluating **MCSB v2 preview**, review availability and explicitly enable it as documented.
- [ ] Inspect control assessments, affected resources and recommendations.

### 3. Manage controls and enforce guardrails
- [ ] Map finding → control → affected resource → business risk → accountable owner.
- [ ] Apply suitable audit/deny/remediation policy effects only where supported.
- [ ] Pilot disruptive rules and document justified exceptions.
- [ ] Verify remediation via refreshed evidence, not assumptions.

### 4. Continuous assessment
- [ ] Schedule reviews of risk trends, new assets, open exceptions and overdue findings.
- [ ] Export/report posture and retain relevant audit artifacts.
- [ ] Coordinate technical reviews with compliance and organizational risk owners.

### Suggested remediation register

| Field | What to record |
|---|---|
| Finding ID / Control ID | Unique assessment reference and mapped control |
| Resource / scope / owner | Impacted service and accountable team |
| Business impact and likelihood | Evidence-based prioritization |
| Proposed action | Configuration or process change |
| Assignee and target | Owner and agreed closure date |
| Exception | Justification, approval and expiry if applicable |
| Test and evidence | Validation method, status and supporting screenshots/export |

### Evidence placeholders for GitHub portfolio

- `evidence/01-defender-for-cloud-overview.png` — security posture summary
- `evidence/02-mcsb-control-assessment.png` — control details and impacted assets
- `evidence/03-azure-policy-assignment.png` — assigned policy and scope
- `evidence/04-remediation-validation.png` — fixed setting / reassessment

> Never publish real customer identities, tenants, access tokens, subscription IDs or sensitive security findings to a public repository. Use a fictional scenario and sanitized screenshots.

---

# 7. Integrated Enterprise Transformation Scenario

**Fictional customer:** A financial-services enterprise migrating a critical online banking application and modernizing its hybrid ecosystem.

| Stage | Framework | Architect actions | Deliverables |
|---|---|---|---|
| **1. Strategy** | CAF | Assess business risk, data sensitivity, governance, roles, secure adoption and landing zone needs | Strategy, risk assessment, operating model, roadmap |
| **2. Workload design** | WAF | Threat model banking app, implement authentication, segmentation, encryption, monitoring, recovery | Secure workload architecture and SE:01–SE:12 review |
| **3. Enterprise integration** | MCRA | Connect identity, endpoint, multicloud, data security and SOC response | Target Zero Trust diagram and attack-chain coverage |
| **4. Control validation** | MCSB | Evaluate baseline, remediate misconfigurations, validate evidence and track posture | Mapping, gap assessment, remediation register |
| **5. Sustainment** | All four | Run reviews and exercises, measure residual exposure, refresh architecture | Executive scorecard and continuous-improvement plan |

### Integrated demo storyline
1. Demonstrate a risky sign-in scenario and a conditional access design.
2. Show workload isolation and approved connection paths.
3. Review a relevant Defender incident and associated Sentinel investigation.
4. Review a Defender for Cloud configuration finding against MCSB.
5. Show how a remediation changes the control assessment and business risk explanation.

**Customer message:** “We are not assembling four competing frameworks. CAF guides the program, MCRA connects enterprise capabilities, WAF secures workloads, and MCSB gives a control baseline.”

---

# 8. Security Architect Master Checklist

| Area | Must address | Technologies |
|---|---|---|
| [ ] Strategy | Risk, executive goals, roadmap | CAF, Defender for Cloud |
| [ ] Governance | Policies, scope, exceptions, ownership | Azure Policy, Management Groups |
| [ ] Identity | MFA, Conditional Access, PIM, reviews | Entra ID, Entra ID Governance |
| [ ] Endpoint | EDR, hardening, patching | Defender for Endpoint, Intune |
| [ ] Network | Segmentation, protected ingress/egress | Azure Firewall, NSGs, Private Link |
| [ ] Application | SDL, threats, APIs and CI/CD | SDL, GitHub Advanced Security, Azure WAF |
| [ ] Data | Classification, DLP, encryption | Purview, Key Vault |
| [ ] Cloud | CSPM/CWPP, drift controls | Defender for Cloud, Azure Policy |
| [ ] SOC | Detection, investigation, SOAR | Sentinel, Defender XDR |
| [ ] Privilege | Least privilege/JIT | Entra PIM, Azure RBAC |
| [ ] Compliance | Control traceability and evidence | MCSB, Defender for Cloud |
| [ ] Resilience | Backup, restoration, CR/DR | Azure Backup, Site Recovery |
| [ ] AI | Agent permissions, data access, oversight | Entra, Purview, Foundry controls |
| [ ] Improvement | Exposure tracking, risk-based remediation | Security Exposure Management |

---

# 9. Security Evangelist Playbook

## 9.1 What an evangelist must be able to do

### Strategy and executive communication
- [ ] Explain the difference between enterprise strategy, workload architecture, reference architecture and control baselines.
- [ ] Express technical findings in terms of risk, business continuity, financial exposure and governance.
- [ ] Connect security investment priorities with measurable outcomes.
- [ ] Describe shared responsibility and the need to validate regulatory requirements.

### Architecture leadership
- [ ] Whiteboard integrated Zero Trust, hybrid/multicloud SOC and data security architectures.
- [ ] Explain tradeoffs: security versus usability, reliability, cost and operational overhead.
- [ ] Develop current-state, gap and target-state capability diagrams.
- [ ] State explicit assumptions, control ownership and integration dependencies.

### Technical demonstration
- [ ] Demonstrate Entra Conditional Access and PIM in a controlled lab.
- [ ] Show Defender for Endpoint/Defender XDR incident context.
- [ ] Investigate a Sentinel incident using safe sample or lab-generated signals.
- [ ] Review Defender for Cloud recommendations and Azure Policy.
- [ ] Demonstrate Purview labeling/DLP with fictional data.
- [ ] Show a secure Azure landing zone pattern, WAF review and MCSB mapping.
- [ ] Explain AI agent identity, tool permissions and data security risks.

## 9.2 Customer-facing workshop portfolio

| Workshop | Discussion | Demonstration | Takeaway |
|---|---|---|---|
| Zero Trust Strategy | Identity-centric security and maturity | Conditional Access / PIM | Prioritized identity transformation |
| Secure Cloud Adoption | CAF, governance and landing zones | Azure Policy and landing-zone controls | Cloud migration security roadmap |
| Secure Azure Workloads | WAF SE:01–SE:12 | Threat model and workload security review | Gap report and design decisions |
| Enterprise Reference Architecture | MCRA capability map | Integrated Defender/Sentinel architecture | Target-state blueprint |
| Cloud Security Posture | MCSB controls | Defender for Cloud compliance | Remediation backlog |
| SOC Modernization | XDR + SIEM + SOAR | Triage, KQL hunting and playbook concept | SOC integration plan |
| Data Security | Classification and DLP | Purview labels/DLP demonstration | Information protection plan |
| AI and Copilot Security | Agent identities/data risk | Permissions, data access and monitoring review | AI governance recommendations |

## 9.3 Standard 7-part demo structure

1. **Customer pain:** What business process is at risk?
2. **Attack/risk scenario:** What could go wrong?
3. **Design principle:** Which framework and Zero Trust principle apply?
4. **Architecture:** Which protections, signals and trust boundaries are used?
5. **Configuration:** Which products and settings implement the requirement?
6. **Validation:** What approved test/evidence supports the claim?
7. **Outcome:** What reduced exposure, strengthened control or operational improvement is measurable?

## 9.4 Three reusable talk tracks

> **Executive:** “Security transformation succeeds when controls, governance and operational response are aligned to the business risks they reduce.”

> **Architect:** “MCRA defines the integrated target state, WAF tests each workload's design decisions, MCSB establishes measurable baselines, and CAF governs the wider program.”

> **Operations:** “A finding is not resolved when we deploy a product. It is resolved when we validate the control, document ownership and monitor it over time.”

## 9.5 Evangelist readiness checklist

- [ ] Can explain each framework in 60 seconds without confusing its purpose.
- [ ] Can map a customer security problem to the correct primary framework.
- [ ] Can identify relevant Microsoft products without making unsupported licensing/feature claims.
- [ ] Can explain gaps and tradeoffs responsibly.
- [ ] Can demonstrate configurations using compliant, isolated lab data.
- [ ] Can show evidence and communicate limitations transparently.
- [ ] Can present a phased transformation path and measurable success criteria.

---

# 10. Security Metrics and Evidence

These are **suggested KPI categories**, not universal Microsoft targets; establish actual targets from customer baselines and risk tolerance.

| Security objective | Illustrative KPI / evidence |
|---|---|
| Strong authentication | % of applicable users with phishing-resistant MFA |
| Privileged protection | % of eligible roles using JIT/PIM; standing-access exceptions |
| Device compliance | % of managed endpoints meeting device policy |
| Vulnerability reduction | % of critical/high-priority vulnerabilities fixed within agreed policy |
| Network exposure | Number and severity of unnecessary external exposures |
| Cloud posture | % of applicable assessed controls passing; age of open findings |
| Data protection | % of identified sensitive repositories with required classification/protection |
| SecOps improvement | Detection fidelity, MTTD, MTTR, false-positive trend |
| IR readiness | % of required response playbooks validated |
| Recovery assurance | % of critical workloads with successfully tested RTO/RPO |
| AI assurance | % of inventoried AI solutions assessed for security and permissions |

**Reporting guidance:** Show the baseline, present status, residual risk, supporting evidence, owner, and next decision. Never describe a Secure Score or compliance dashboard result as a comprehensive security guarantee.

---

# 11. Architecture Deliverables

## Strategy and governance
1. Enterprise Cybersecurity Strategy
2. Cloud Security Adoption Strategy
3. Security Governance Framework
4. Business Risk Assessment
5. Security Transformation Roadmap

## Architecture and design
6. Current-State Security Architecture
7. Target-State Zero Trust Architecture
8. Hybrid and Multicloud Security Architecture
9. Secure Azure Landing Zone Design
10. Identity and Access Security Architecture
11. Network Security Architecture
12. Application Security Architecture
13. Data Security Architecture
14. Security Operations Architecture
15. AI and Agent Security Architecture

## Benchmark and compliance
16. Security Control Matrix
17. MCSB Control Mapping
18. Workload Security Baseline
19. Security Gap Assessment
20. Remediation and Exception Register

## Operations and assurance
21. Incident Response Plan
22. Monitoring and Detection Strategy
23. Vulnerability Management Plan
24. Backup and Disaster Recovery Plan
25. Security Validation and Evidence Report

## Evangelism
26. Executive Security Assessment
27. Transformation Business Case
28. Enterprise Architecture Presentation
29. Zero Trust Demonstration Guide
30. Security Modernization Workshop Pack

### Suggested repository layout

```text
SC100-Architecture/
└── Frameworks-and-Methodologies/
    ├── README.md
    ├── diagrams/
    │   ├── caf-lifecycle.md
    │   ├── waf-security-review.md
    │   └── mcra-zero-trust.md
    ├── checklists/
    │   └── security-assessment-checklist.md
    ├── workshops/
    │   └── evangelist-talk-tracks.md
    └── evidence/
        └── README.md
```

### Conceptual architecture (Mermaid)

```mermaid
flowchart TD
    B[Business Objectives and Risks] --> CAF[CAF Secure: Strategy and Governance]
    CAF --> MCRA[MCRA: Enterprise Zero Trust Target Architecture]
    MCRA --> WAF[WAF: Secure Individual Workloads]
    WAF --> MCSB[MCSB: Control Baseline and Assessment]
    MCSB --> SOC[Defender XDR, Sentinel and Security Operations]
    SOC --> IMP[Continuous Improvement]
    IMP --> CAF
    MCRA --> I[Identity and Devices]
    MCRA --> N[Networks, Apps and Infrastructure]
    MCRA --> D[Data, AI and Multicloud]
```

### Control improvement flow (Mermaid)

```mermaid
flowchart LR
    A[Discover Asset and Risk] --> B[Select Relevant Security Control]
    B --> C[Assign Owner and Implement]
    C --> D[Validate and Capture Evidence]
    D --> E{Effective?}
    E -- No --> F[Remediate Risk or Record Exception]
    F --> C
    E -- Yes --> G[Monitor and Periodically Reassess]
    G --> A
```

---

# 12. SC-100 Scenario Interpretation

| Scenario | Primary framework | Why |
|---|---|---|
| Organization moving many apps to Azure without governance | **CAF Secure** | Enterprise cloud adoption, governance and risk ownership |
| One Azure banking workload needs a security design review | **WAF Security** | Workload architecture, CIA, design and testing |
| Global enterprise integrating Microsoft security across AWS, GCP and on-premises | **MCRA** | Enterprise capability integration and Zero Trust target-state design |
| Organization needs continuous cloud configuration control assessment | **MCSB** | Prescriptive control baseline and remediation |
| Banking enterprise requires end-to-end Zero Trust transformation | **All four** | Program + integrated technical architecture + workload design + measured controls |

**Suggested consulting sequence:** CAF strategy → MCRA integrated architecture → WAF workload designs → MCSB control implementation/assessment → ongoing SecOps and governance. This is a useful consulting sequence, not a mandatory product deployment order.

---

# 13. Official Microsoft References

Primary Microsoft Learn material; review for updates before consulting or examination use.

| Topic | Official reference |
|---|---|
| CAF Secure methodology | [Secure overview](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/overview) |
| CAF security strategy | [Integrate security into cloud adoption strategy](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/strategy) |
| CAF landing zones | [Prepare your secure cloud estate](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/ready) |
| CAF adoption | [Perform cloud adoption securely](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/secure/adopt) |
| WAF Security principles | [Security design principles](https://learn.microsoft.com/en-us/azure/well-architected/security/principles) |
| WAF SE:01–SE:12 | [Security design review checklist](https://learn.microsoft.com/en-us/azure/well-architected/security/checklist) |
| MCRA | [Microsoft Cybersecurity Reference Architecture](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture) |
| MCSB introduction | [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/introduction) |
| MCSB v2 preview | [Benchmark overview and domains](https://learn.microsoft.com/en-us/security/benchmark/azure/overview) |
| Control/policy mapping | [MCSB v2 to Azure Policy mapping](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-controls-policy-mapping) |
| CIS mappings | [MCSB v2 to CIS Controls](https://learn.microsoft.com/en-us/security/benchmark/azure/mcsb-v2-cis-controls-mapping) |
| Defender for Cloud benchmark | [MCSB in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-regulatory-compliance) |
| Defender for Cloud policy control | [Manage MCSB recommendations](https://learn.microsoft.com/en-us/azure/defender-for-cloud/manage-mcsb) |
| Compliance dashboard | [Improve regulatory compliance](https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard) |
| SC-100 training | [Design solutions aligned to MCRA and MCSB](https://learn.microsoft.com/en-us/training/modules/design-solutions-microsoft-cybersecurity-cloud-security-benchmark/) |

---

# 14. Final Evangelist Message

> **CAF explains how to securely transform. WAF explains how to protect each workload. MCRA explains how enterprise security components integrate. MCSB explains what controls to assess and continually improve.**

A Microsoft Security Evangelist must be able to **understand the business risk, design the architecture, select and integrate controls, validate effectiveness, communicate the results and guide the next improvement**.

## Portfolio execution principles

- **Know:** Explain each framework and the problems it solves.
- **Design:** Build realistic fictional customer architectures with explicit trust boundaries.
- **Implement:** Demonstrate security controls within a safe lab or authorized customer environment.
- **Prove:** Capture sanitized evidence of functioning configurations and test outcomes.
- **Evangelize:** Present the business value, architectural decisions, limitations, risks and recommended roadmap.

**License:** This is an original educational implementation guide referencing Microsoft documentation. Microsoft trademarks and product names remain the property of their respective owners.
