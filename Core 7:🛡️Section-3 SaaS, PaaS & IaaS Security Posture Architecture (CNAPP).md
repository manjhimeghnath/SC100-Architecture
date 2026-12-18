# ☁️ SaaS, PaaS & IaaS Security Posture Architecture (CNAPP)

> **Microsoft Security Architect | SC-100 Expert Preparation | Security Evangelist Portfolio**  
> **Focus:** Microsoft Defender for Cloud, Cloud Security Posture Management (CSPM), Cloud Workload Protection (CWPP), Azure Arc, hybrid and multicloud architecture  
> **Portfolio path:** `SC100-Architecture/SaaS-PaaS-IaaS-Security-Posture-CNAPP/README.md`  
> **Document type:** Enterprise solution architecture, implementation and validation field guide  
> **Use:** Learning, architecture reviews, customer workshops, demos, and evidence-driven portfolio documentation

> [!IMPORTANT]
> This guide uses a **fictional enterprise scenario**. Product eligibility, regional availability, cloud coverage, prerequisites, licensing and features can change. Confirm them against the linked Microsoft Learn documentation before customer deployment. **CNAPP is a broader security architecture approach**, not a guarantee that every SaaS, PaaS and IaaS resource is covered by one Microsoft Defender plan.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Microsoft Defender for Cloud: CSPM](#2-microsoft-defender-for-cloud-cspm)
3. [Microsoft Defender for Cloud: CWPP](#3-microsoft-defender-for-cloud-cwpp)
4. [Hybrid and Multicloud with Azure Arc](#4-hybrid-and-multicloud-with-azure-arc)
5. [SaaS, PaaS and IaaS Security Solutioning](#5-saas-paas-and-iaas-security-solutioning)
6. [Integrated Enterprise Financial Services Scenario](#6-integrated-enterprise-financial-services-scenario)
7. [Security Architect Master Implementation Checklist](#7-security-architect-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security KPIs, Testing and Evidence](#9-security-kpis-testing-and-evidence)
10. [30 Architecture Deliverables](#10-30-architecture-deliverables)
11. [SC-100 Scenario-Based Interpretation](#11-sc-100-scenario-based-interpretation)
12. [Mermaid Architecture and Process Diagrams](#12-mermaid-architecture-and-process-diagrams)
13. [Official Microsoft Learn References](#13-official-microsoft-learn-references)
14. [Final Security Evangelist Message](#14-final-security-evangelist-message)

---

## 1. Executive Summary

### 1.1 Why CNAPP matters

A modern enterprise runs workloads across **Azure, AWS, Google Cloud, on-premises infrastructure, managed databases, containers, APIs and SaaS services**. Traditional perimeter controls alone cannot answer:

- Which cloud assets exist and which are internet exposed?
- Which configurations fail internal or regulatory standards?
- Can a low-privileged identity reach a sensitive data store through a viable attack path?
- Which virtual machines, containers, databases and cloud services are receiving runtime threat protection?
- Who owns remediation, and how can results be validated over time?

**Cloud-Native Application Protection Platform (CNAPP)** is an architectural approach that brings posture assessment, workload protection, risk context and security operations together. Microsoft Defender for Cloud supplies relevant CSPM and CWPP capabilities across supported environments; the exact footprint varies by cloud, plan and workload.

### 1.2 Architect's design principles

| Principle | Design decision | Customer outcome |
|---|---|---|
| Inventory before enforcement | Establish asset, subscription, account, project and cluster scope | Avoid unmanaged blind spots |
| Secure by design | Define baseline policies and deployment guardrails | Reduce preventable misconfigurations |
| Continuous posture assessment | Use Secure Score, recommendations, regulatory views | Track control gaps |
| Risk-based prioritization | Use attack paths and cloud context where supported | Concentrate remediation on meaningful exposure |
| Runtime protection | Enable relevant CWPP plans for eligible workloads | Improve detection and investigation |
| Zero Trust | Reduce implicit trust between identity, network and workloads | Limit opportunities for lateral movement |
| Hybrid/multicloud governance | Connect supported resources using appropriate native connectors and Azure Arc | Consolidate visibility where supported |
| Evidence and accountability | Link risks to owners, deadlines and proof of remediation | Demonstrate measurable progress |

### 1.3 Key distinction: posture versus protection

- **CSPM:** *Are we configured safely, and what should we fix first?*
- **CWPP:** *Are our running workloads monitored and protected against threats?*
- **CNAPP:** *How do posture, exposure, identities, workloads and security operations work together?*

**Evangelist sound bite:** “Finding an exposed database is posture management. Detecting malicious activity against a protected workload is runtime threat protection. An architect designs both, then proves their effectiveness.”

### 1.4 Architectural inputs and outputs

**Inputs:** inventory, application criticality, data sensitivity, cloud topology, workload types, identity boundaries, compliance obligations, operating model, budget and expected SOC response.

**Outputs:** target-state diagrams, prioritized risks, protection-plan assignments, hybrid onboarding strategy, governance policies, remediation backlog, validation evidence and cost model.

---

## 2. Microsoft Defender for Cloud: CSPM

### 2.1 Key evangelist notes

Microsoft Defender for Cloud offers **Foundational CSPM** and **Defender CSPM**. Foundational CSPM covers baseline posture recommendations; paid Defender CSPM adds advanced capabilities including context-aware attack path analysis and cloud security explorer, subject to prerequisites and feature support. See [CSPM documentation](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management).

CSPM addresses preventable risks such as public exposure, weak boundaries, excessive permissions, insecure settings and missing security controls. A high score is **not** proof of immunity or regulatory certification.

### 2.2 Core CSPM capabilities

| Capability | Security architect interpretation | Validation evidence |
|---|---|---|
| Secure Score | Aggregated improvement signal from eligible security recommendations | Baseline score, trend and high-impact action register |
| Recommendations | Specific configuration hygiene and security findings | Resource, finding, owner, status and remediation proof |
| Attack Path Analysis | Contextual paths from exploitable internet entry toward critical assets | Captured path, affected nodes and closure verification |
| Cloud Security Explorer | Graph-based exploration of assets, relationships and exposure | Query criteria and saved investigation result |
| Regulatory compliance dashboards | Views mapped to available standards and assessments | Exported control status and independent audit evidence |
| Governance workflow | Assign or track remediation responsibility | SLA, exception and closed-ticket record |
| Agentless assessment | Selected posture/vulnerability capabilities without a traditional machine agent | Prerequisite check and scan coverage assessment |

### 2.3 Secure Score decision-making

**Risk:** Leadership asks the CISO to “get security score to 100%,” irrespective of application downtime or resources at risk.

**Architect response:**

1. Establish scope by business unit, subscription and cloud account.
2. Capture baseline score and highest-impact recommendations.
3. Cross-reference asset criticality and actual attack paths.
4. Separate low-disruption changes from architectural remediations.
5. Assign owners and risk treatment deadlines.
6. Validate corrected configurations and monitor for reoccurrence.

**Best practice:** Use Secure Score as a *directional posture measure*, not the sole remediation priority or a certification of security.

### 2.4 Attack Path Analysis: customer scenario

**Scenario:** An internet-facing cloud VM has a serious vulnerability and an attached identity that can access a sensitive storage resource.

**Business risk:** One weak entry point may expose protected customer information.

**Solution architecture:**

- Enable the **Defender CSPM** plan and required scanning capabilities.
- Review attack paths and affected resources in Defender for Cloud.
- Reduce public exposure, fix vulnerabilities and tighten identity permissions.
- Add segmentation, private connectivity and resource-level controls where relevant.
- Reassess the path and preserve before/after evidence.

**Implementation checklist**

- [ ] Confirm licensing and supported cloud/resource coverage.
- [ ] Enable required agentless scanning or other documented prerequisites.
- [ ] Open Defender for Cloud → **Attack path analysis**.
- [ ] Review the path's externally exploitable entry and critical target.
- [ ] Identify the smallest effective set of remediation actions.
- [ ] Obtain application owner approval for potentially disruptive changes.
- [ ] Retest and verify the finding/path is addressed.

**Validation:** Confirm changed resource configurations, absence or changed status of relevant findings, and effective access restrictions. The absence of an attack path alone does not prove an environment is risk-free.

**Evangelist talk track:** “We are not fixing every alert with equal urgency. We are closing combinations of weaknesses that connect an exploitable entry point to a high-value asset.”

### 2.5 Cloud Security Explorer: customer scenario

**Scenario:** Security wants to identify cloud resources that combine sensitive exposure, reachable network paths and high privilege.

**Architect response:** Use Cloud Security Explorer to investigate supported security graph relationships and build a repeatable triage workflow. Validate what fields and resource types are supported in the tenant before proposing specific searches.

**Workshop demonstration:**

1. Display a high-level cloud risk question.
2. Open **Cloud Security Explorer**.
3. Select supported assets and relationships available in the environment.
4. Review the returned results and identify owners.
5. Convert findings into remediation tickets.
6. Re-run the same investigation after remediation.

**Evidence:** [Screenshot placeholder: Explorer query / result count / affected resources / remediation results]

### 2.6 Regulatory compliance view

**Scenario:** A bank wants cloud configuration evidence mapped to selected standards.

**Solution:** Assign the applicable standards; review supported compliance assessments, then map recommendations to responsible control owners. Supplement posture results with access reviews, operational logs, independent tests and policy documentation.

> [!CAUTION]
> A compliance dashboard reflects evaluated controls and configuration evidence within its supported scope. It does **not** certify that the organization complies with GDPR, ISO 27001, HIPAA or another regulation.

### 2.7 Common CSPM architecture mistakes

- Treating secure score as a risk score for every business asset.
- Enabling a plan without checking prerequisites or billing impact.
- Auto-remediating production resources without testing and rollback.
- Relying on a single dashboard while cloud resources remain unconnected.
- Treating a missing recommendation as proof that a control is effective.

---

## 3. Microsoft Defender for Cloud: CWPP

### 3.1 Key evangelist notes

CWPP provides **workload-specific threat detection and protection**. In Microsoft Defender for Cloud, select the plan matching the resource, not a generic “protect everything” switch. The support matrix differs among Azure, AWS and GCP. See [CWPP training](https://learn.microsoft.com/en-us/training/modules/enable-configure-workload-protection-plans/) and [multicloud support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/multicloud-support-matrix).

### 3.2 Defender for Servers: Plan 1 vs Plan 2

| Dimension | Plan 1 | Plan 2 |
|---|---|---|
| Primary value | Baseline server threat protection with Microsoft Defender for Endpoint capabilities | Plan 1 features plus broader posture and server security capabilities |
| Endpoint detection and response | Included for supported servers | Included for supported servers |
| Agentless machine scanning | Not the Plan 1 differentiator | Supported capabilities subject to configuration |
| File integrity monitoring | Not included as a Plan 1 benefit | Available within supported Plan 2 feature scope |
| Just-in-time VM access | Not included as a Plan 1 benefit | Included where supported |
| Other capabilities | Verify current plan matrix | Additional discovery, assessment and operational features |
| Architect's selection | When baseline EDR-focused protection fulfills risk needs | When advanced assessment and controls justify added cost |

**Important:** Check the current documentation for platform support, onboarding methods, required components and per-resource versus subscription-level activation. [Official comparison](https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers-select-plan).

**Scenario:** The organization protects hundreds of server instances but has not defined whether advanced scanning, JIT or file integrity monitoring is required.

**Solutioning steps:**

1. Classify servers into regulated, critical and standard operational tiers.
2. Identify OS, cloud location, existing EDR licensing and agent readiness.
3. Select Plan 1 or Plan 2 according to required controls, not labels.
4. Validate onboarding state and EDR signal visibility.
5. Record cost assumptions and exceptions per scope.

**Expected evidence:** server onboarding coverage, enabled plan screenshot, sample harmless validation alert/detection, documented exceptions.

### 3.3 Defender for Containers (AKS and supported Kubernetes)

**Risks:** vulnerable container images, excessive cluster permissions, unmonitored runtime behavior, weak cluster control plane settings and insecure deployment pipelines.

**Architectural practices:**

- Inventory AKS clusters and supported EKS, GKE or Arc-connected Kubernetes estates.
- Enable **Defender for Containers** where supported; verify prerequisite sensors, extensions and connectivity.
- Apply Kubernetes RBAC, cluster hardening and admission/deployment controls.
- Integrate image scanning and review runtime findings.
- Track findings to team-owned repositories, deployment workflows and incident response.

**Scenario:** A retail application is hosted on AKS and ships vulnerable container images repeatedly.

**Solution:** Apply image assessment, enforce approved image lifecycle practices, enable supported runtime protection, and set CI/CD remediation gates. An image scan does not replace runtime detections or cluster access control.

**Validation:** cluster coverage, sensor health, selected vulnerability closure, policy compliance and approved synthetic detection exercise.

### 3.4 Database workload protection

| Environment | Design consideration | Security outcome |
|---|---|---|
| Azure SQL / SQL on machines | Choose the applicable Defender plan; restrict network and identity exposure | Detect suspicious database activity and address known posture risks |
| Azure Cosmos DB | Validate dedicated Azure plan eligibility | Monitor supported threat signals |
| Open-source databases | Check specific engine and cloud support before proposing coverage | Avoid unsupported cross-cloud assumptions |
| Database running on multicloud VMs | Check Arc/Defender for SQL on machines onboarding | Extend eligible workload protection |

**Scenario:** A customer assumes that enabling “Defender for Databases” once covers every database in every cloud.

**Solution:** Create a detailed database catalog by **engine, hosting model and cloud provider**, map supported Defender plan availability, then address gaps using native cloud controls and complementary security processes.

### 3.5 Defender for Storage

**Risks:** unauthorized storage access, suspicious activity and malicious file uploads.

**Architecture:** Prioritize critical Azure Storage accounts, determine supported threat detection and malware-scanning requirements, and validate event response and costs. Combine with private networking, RBAC, encryption and data governance.

**Scenario:** A file-ingestion service accepts customer documents into Azure Blob Storage. Enable eligible detection and scanning capabilities, quarantine/process suspicious submissions according to application design, and validate operational handling.

### 3.6 Defender for Key Vault

**Risks:** suspicious secret access and compromised workloads attempting sensitive operations.

**Solutioning:** Enable the relevant Azure workload protection plan where supported, combine with private endpoints, managed identities, least privilege, diagnostics and secure key/secret lifecycle controls.

**Validation:** access-policy/RBAC evidence, detection coverage and approved test scenarios.

### 3.7 Defender for App Service

**Risks:** attempts to exploit web applications hosted on eligible Azure App Service resources.

**Solutioning:** Map eligible application tiers, enable the plan, integrate application diagnostics and pair runtime detection with secure development, WAF, identity and patching controls.

### 3.8 Defender for APIs

**Risks:** business-critical APIs exposing sensitive data and accepting abuse.

**Solutioning:** Validate API Management integration, required onboarding and supported API visibility; combine posture and threat detection with OAuth/identity, rate limits and API governance. Do not assume all APIs or gateway brands are covered.

### 3.9 Licensing and workload-selection worksheet

| Decision | Discovery question | Owner |
|---|---|---|
| Scope | Which subscriptions, accounts and projects are in scope? | Cloud platform owner |
| Asset volume | How many eligible servers, clusters, databases and storage accounts? | Asset management |
| Features | Which features are mandatory versus optional? | Security architecture |
| Existing tools | Which EDR, CSPM and scanning licenses already exist? | Procurement / SOC |
| Dependencies | Which agents, connectors, and network paths are required? | Cloud operations |
| Pilot | Can we test protection on representative nonproduction workloads? | Application owner |
| Run cost | What are metered components, trials and expected telemetry charges? | FinOps |
| Operations | Who monitors alerts, remediates and manages exceptions? | SOC and service owners |

> [!NOTE]
> Plan entitlements, pricing meters and feature availability should be checked against current commercial documentation. This guide intentionally avoids unsupported price figures.

---

## 4. Hybrid and Multicloud with Azure Arc

### 4.1 Key evangelist notes

**Azure Arc** extends Azure resource representation and selected management experiences to supported non-Azure servers and Kubernetes clusters. **Defender for Cloud multicloud connectors** are used to connect AWS accounts and GCP projects for cloud posture visibility. These are complementary onboarding mechanisms, not equivalent substitutes.

**Architect message:** “Azure Arc helps establish a management footprint for supported external resources; Defender for Cloud connectors establish cloud security visibility. Workload protection may require additional agents, sensors, plans and permissions.”

References: [Multicloud dependencies](https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-multicloud-security-determine-multicloud-dependencies) · [Arc Kubernetes requirements](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/system-requirements).

### 4.2 Reference onboarding options

| Environment | Typical onboarding | Important distinction |
|---|---|---|
| Azure subscription | Azure-native Defender for Cloud setup | Enable the appropriate posture and workload plans |
| On-premises Windows/Linux server | Azure Arc-enabled Servers (where appropriate) | Agent connectivity and feature prerequisites matter |
| AWS account | Defender for Cloud AWS connection | Agentless posture and workload-specific onboarding differ |
| GCP project | Defender for Cloud GCP connection | Verify per-feature GCP support |
| AWS EC2 / GCP Compute Engine | Supported multicloud CWPP / Arc workflow | Verify agent deployment and coverage |
| AKS | Azure-native Kubernetes integration | Separate posture and runtime requirements |
| EKS / GKE | Supported cloud connector and Kubernetes protection | Check service, sensor and regional availability |
| Other CNCF-certified Kubernetes | Azure Arc-enabled Kubernetes when supported | Some capabilities and extensions have preview/architecture constraints |

### 4.3 Hybrid scenario: on-premises domain application

**Scenario:** A financial institution operates domain-joined application servers in a private data center while deploying new services in Azure.

**Business risk:** The SOC can see Azure risks but lacks consistent management information for on-premises assets.

**Solutioning blueprint:**

1. Inventory supported non-Azure servers and their security ownership.
2. Validate Arc network, OS, identity and agent prerequisites.
3. Connect pilot servers to Azure Arc.
4. Apply eligible Azure management/policy or Defender capabilities.
5. Verify EDR and vulnerability visibility where licensed and configured.
6. Document gaps that remain under on-premises tooling.

**Validation:** Connected status, correct resource labels, policy assignments, agent state, security findings and SOC ownership.

### 4.4 AWS and GCP scenario: unified risk view

**Scenario:** The business runs Azure SQL workloads, AWS EC2/EKS and GCP compute projects, but reporting is fragmented.

**Design:**

- Connect AWS organizations/accounts and GCP organizations/projects at approved scopes.
- Apply least-privilege cross-cloud permissions for connector access.
- Confirm supported Foundational CSPM/Defender CSPM capabilities per provider.
- Deploy CWPP for eligible VMs, containers and databases separately.
- Establish cloud-specific ownership, centralized issue triage and evidence records.
- Capture feature gaps in an explicit coverage matrix.

### 4.5 Governance for Arc-connected resources

- Define naming conventions, resource groups, tagging and management hierarchy.
- Enforce relevant Azure Policy assignments only where the particular resource type and extension support them.
- Secure onboarding identities and credentials.
- Restrict management permissions using Azure RBAC and identity governance.
- Monitor agent health, drift, policy compliance and connector permissions.
- Plan offboarding, asset deletion and revocation of external privileges.

### 4.6 Coverage limitations and pitfalls

> [!WARNING]
> **Do not promise identical protection across Azure, AWS and GCP.** Selected plans are Azure-only; others work in supported multicloud scenarios. Azure Arc connection alone does not automatically install or activate every Defender service. Some Arc-connected Kubernetes deployment options have preview status. Validate the [official multicloud support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/multicloud-support-matrix).

**Common mistakes:**

- Confusing an Azure Arc inventory record with completed threat protection.
- Assuming CSPM connectors provide full endpoint EDR.
- Enabling connectors without confirming cloud permission boundaries.
- Duplicating agent installation for previously onboarded hosts.
- Leaving newly connected assets without an accountable operator.

---

## 5. SaaS, PaaS and IaaS Security Solutioning

### 5.1 Shared responsibility mapping

| Service model | Typical examples | Customer-controlled security focus | Microsoft tooling to evaluate |
|---|---|---|---|
| SaaS | Microsoft 365 and other subscribed cloud apps | Data access, identity, configuration, third-party application governance | Microsoft Defender for Cloud Apps, Microsoft Purview, Microsoft Entra; evaluate coverage individually |
| PaaS | Azure SQL, Azure Storage, App Service, managed APIs | Identity, secrets, network connectivity, data classification, service configuration | Defender for Cloud CSPM and supported service-specific CWPP plans |
| IaaS | Azure VMs, AWS/GCP VMs | OS security, agent coverage, patching, networking, identity, runtime detections | Defender for Servers and supported multicloud services |
| Containers | AKS, supported EKS/GKE/Arc clusters | Image lifecycle, Kubernetes RBAC, exposure, runtime protection | Defender for Containers, Defender CSPM |

**Architect caution:** SaaS security requires dedicated SaaS governance and data security design. Defender for Cloud CSPM/CWPP should not be represented as a blanket solution for every SaaS application.

### 5.2 End-to-end solutioning method

**Discover → Classify → Map controls → Select Defender plans → Validate dependencies → Pilot → Operationalize → Measure**

**Detailed solutioning practice:**

1. **Discovery:** collect cloud account structures, critical applications, data location, threat models and current tooling.
2. **Risk analysis:** distinguish exploitable business-critical risks from general hygiene findings.
3. **Control mapping:** identify cloud-native preventive controls and proposed detection capabilities.
4. **Product selection:** map each supported cloud/workload to CSPM, CWPP and adjunct data/identity controls.
5. **Techno-commercial sizing:** identify edition, billing meter, deployment breadth, logging and support effort.
6. **Proof of value:** test on a representative supported environment with measurable success criteria.
7. **Operational integration:** confirm routing to owners, ticket workflow, detection response and executive reporting.
8. **Governance:** record exceptions, periodic reassessment and continuous improvement milestones.

### 5.3 Zero Trust alignment

| Zero Trust principle | CNAPP-aligned implementation |
|---|---|
| Verify explicitly | Enforce identity context, authenticated workload identities and monitored access |
| Use least privilege | Reduce excessive permissions and scope cloud roles |
| Assume breach | Segment workloads, monitor runtime behavior, investigate attack paths and rehearse response |

### 5.4 Customer discovery questions

**Business and governance**

- Which workloads cause the greatest financial or regulatory impact if compromised?
- Is the initiative motivated by risk reduction, audit findings, cloud transformation or tool consolidation?
- Who accepts residual risk and who funds the remediation plan?

**Technical architecture**

- Which production assets are running in Azure, AWS, GCP and private data centers?
- Are Kubernetes clusters registered and owned?
- Which databases and storage resources hold sensitive data?
- Which workloads are publicly accessible or depend on high-privilege identities?
- Are EDR, CSPM, SIEM and incident response already deployed?

**Operations and commercials**

- Is the SOC equipped to triage added alerts?
- Is centralized reporting more important than cross-cloud feature parity?
- Which subscriptions or services require cost allocation and tagging?
- What is the acceptable remediation window for critical findings?

### 5.5 Assumptions, dependencies and exclusions

**Illustrative assumptions:** customer provides approved cloud access, sufficient licensing, supported networks and application owner sign-off.

**Dependencies:** Azure permissions, AWS/GCP connector roles, Arc connectivity, sensors/extensions, region/plan eligibility, supported OS and Kubernetes versions.

**Potential exclusions:** unsupported SaaS products, unsupported provider/resource types, custom application vulnerabilities not covered by a selected plan, and third-party incident response systems without a tested integration.

---

## 6. Integrated Enterprise Financial Services Scenario

> **Fictional case study:** Contoso Meridian Bank operates digital banking and internal data services in Azure, selected AWS applications, GCP analytics and a private data center. Customer data is regulated; the board requests better posture visibility and threat detection without an unbounded license rollout.

### 6.1 As-is state

| Area | Existing issue | Business effect |
|---|---|---|
| Azure subscriptions | Inconsistent security baselines | Misconfigurations poorly prioritized |
| Azure VMs | Uneven endpoint coverage | Missed suspicious host behavior |
| AKS clusters | Vulnerable images and mixed runtime telemetry | Application exposure |
| Azure databases/storage | Different controls by resource owner | Sensitive-data risk |
| AWS/GCP | Separate posture dashboards | Fragmented reporting |
| On-premises servers | Inconsistent cloud asset inventory | Hybrid blind spots |
| SOC | No documented resource-owner escalation | Slow remediation |

### 6.2 Target-state objectives

1. Establish an authoritative supported asset inventory.
2. Introduce continuous cloud configuration assessment.
3. Prioritize exploitable paths affecting critical financial workloads.
4. Protect supported server, container, database, storage and application resources.
5. Connect supported AWS/GCP and on-premises infrastructure.
6. Integrate findings with incident handling and evidence management.
7. Control cost through scope-based plan selection and metering review.

### 6.3 Reference architecture layers

| Layer | Main components | Purpose |
|---|---|---|
| Governance | Management groups, Azure Policy, cloud account ownership | Standards, responsibility, exceptions |
| Posture | Defender for Cloud CSPM / Defender CSPM | Secure Score and graph-context findings |
| Workload protection | Defender for Servers, Containers, Databases, Storage and other eligible plans | Workload-specific detection and controls |
| Hybrid | Azure Arc-enabled Servers/Kubernetes | Resource representation and applicable management |
| Multicloud | Defender for Cloud AWS/GCP connectors | Supported native posture and protection integration |
| SecOps | Microsoft Defender portal, Defender XDR and/or Sentinel based on deployment | Investigation, ticketing and response workflows |
| Evidence | Dashboards, screenshots, tickets and audit records | Demonstrated control effectiveness |

### 6.4 Phased design (illustrative, not a promised schedule)

**Phase A: Discover and baseline**

- Register cloud environments and assign system owners.
- Export inventory and classify critical workloads.
- Review enabled plan status and current spend.
- Record the most material findings and existing coverage gaps.

**Phase B: Secure the highest risks**

- Prioritize internet-facing, sensitive-data and privileged-resource exposures.
- Establish Defender CSPM advanced capability where justified.
- Enable proportionate server and container protection for critical environments.
- Apply compensating controls for unsupported resources.

**Phase C: Extend to hybrid and multicloud**

- Pilot AWS/GCP connectors and Arc connections.
- Test resource discovery, role boundaries and feature availability.
- Onboard eligible workloads with appropriate agents and sensors.

**Phase D: Operationalize and optimize**

- Institute triage SLAs, exception review, alert playbooks and FinOps reviews.
- Confirm detection ownership, reporting and periodic reassessment.
- Expand coverage based on risk and achieved proof of value.

### 6.5 Acceptance criteria

- [ ] Subscription/account/project owners approve in-scope inventory.
- [ ] CSPM findings are assigned, prioritized and tracked.
- [ ] Critical workload protection plans and onboarding health are verified.
- [ ] At least one end-to-end safe incident or alert exercise is documented.
- [ ] Hybrid/multicloud capability gaps are recorded, not hidden.
- [ ] Compliance evidence is corroborated beyond dashboard scores.
- [ ] Ongoing incremental cost and responsible operations team are documented.

---

## 7. Security Architect Master Implementation Checklist

### 7.1 Prerequisites

- [ ] Identify cloud environments, business owners and classifications.
- [ ] Confirm Azure subscription access and management group model.
- [ ] Validate AWS/GCP account/project onboarding permissions.
- [ ] Identify supported Operating Systems, databases and Kubernetes versions.
- [ ] Review Microsoft Defender for Cloud support and region matrices.
- [ ] Record licensing, trial behavior, budget and billing owners.
- [ ] Obtain change approvals and define rollback procedures.

### 7.2 CSPM rollout

- [ ] Open Microsoft Defender for Cloud and review environment settings.
- [ ] Capture Foundational CSPM baseline.
- [ ] Prioritize relevant recommendations and critical assets.
- [ ] Assess necessity of paid Defender CSPM.
- [ ] Enable required scanning for selected advanced features.
- [ ] Review Attack Path Analysis and Cloud Security Explorer.
- [ ] Verify supported compliance standard assignments.
- [ ] Assign remediation owners and track status.

### 7.3 CWPP rollout

- [ ] Map each eligible resource to a plan.
- [ ] Compare Defender for Servers Plan 1 and Plan 2.
- [ ] Validate EDR sensor status for protected hosts.
- [ ] Verify Defender for Containers prerequisites and cluster coverage.
- [ ] Validate supported databases by type and hosting location.
- [ ] Pilot relevant Storage, Key Vault, App Service and API plans.
- [ ] Test safe detection activities under security team approval.
- [ ] Verify plan costs, activation scope and decommissioning procedure.

### 7.4 Hybrid/multicloud rollout

- [ ] Onboard a representative on-premises server with Azure Arc.
- [ ] Test cloud connector functionality for approved AWS accounts.
- [ ] Test cloud connector functionality for approved GCP projects.
- [ ] Check Arc and Kubernetes agent/sensor health.
- [ ] Verify RBAC, tagging, discovered inventory and asset ownership.
- [ ] Compare actual coverage with the official support matrix.
- [ ] Document unsupported assets and substitute controls.

### 7.5 Operations and governance

- [ ] Establish severity-based triage criteria.
- [ ] Integrate selected alerts/findings with SOC workflows.
- [ ] Define reporting, ownership, exceptions and escalation paths.
- [ ] Review telemetry retention and privacy requirements.
- [ ] Record monthly posture/coverage and cost review responsibilities.
- [ ] Capture approved architecture and validation evidence.

---

## 8. Security Evangelist Playbook

### 8.1 Executive presentation: why this matters

**Opening:** “Our cloud estate grows faster than any one team can inspect manually. We need to answer two different questions: where are we exposed, and are our important workloads protected when something goes wrong?”

**Message 1: Visibility**  
“Establish a reliable inventory of assets and meaningful security recommendations across supported cloud environments.”

**Message 2: Prioritization**  
“Go beyond counting misconfigurations. Find the exposures that threaten high-value assets.”

**Message 3: Protection**  
“Add runtime protection to the servers, containers, databases and cloud services that need it.”

**Message 4: Operational confidence**  
“Assign owners, test detections and report measurable improvement, not just product activation.”

### 8.2 Security architect's storytelling framework

1. **Business catalyst:** audit pressure, cloud growth, ransomware or tool fragmentation.
2. **Hidden exposure:** the business does not know which cloud paths lead to its most valuable assets.
3. **Architectural proof:** demonstrate a recommendation, attack path or coverage gap.
4. **Remediation choice:** propose controls aligned to application impact and support constraints.
5. **Business outcome:** improved accountability, reduced exposure and validated runtime visibility.

### 8.3 Customer workshop agenda

| Session | Discussion | Demonstration artifact |
|---|---|---|
| Discovery | Cloud inventory, data sensitivity and threats | Asset classification matrix |
| CSPM | Recommendations, Secure Score and attack paths | Risk triage walkthrough |
| CWPP | Server/containers/databases plan selection | Protection coverage matrix |
| Multicloud | AWS/GCP connectors and Azure Arc | Onboarding reference diagram |
| Operations | SOC workflow, ownership and metrics | Sample remediation ticket and dashboard |
| Commercials | Licensing, metering and phased investment | Assumptions and cost worksheet |

### 8.4 Safe customer demonstration plan

**Demo A: Posture-to-remediation**

- Show a preapproved nonproduction security recommendation.
- Explain business asset ownership and severity context.
- Fix a reversible lab configuration after change approval.
- Recheck the finding; document any platform assessment latency rather than assuming instant closure.

**Demo B: Workload protection**

- Show a protected lab server or Kubernetes cluster and onboarding health.
- Use Microsoft-approved, non-destructive validation steps.
- Display the resulting test telemetry if the selected plan supports the exercise.
- Explain triage, escalation and root-cause review.

**Demo C: Multicloud visibility**

- Show a sandbox AWS/GCP connector and eligible sample resource.
- Compare cloud-native inventory with Defender for Cloud visibility.
- Explicitly call out unsupported feature gaps.

### 8.5 Executive FAQ and answers

**Q: Does Defender for Cloud protect all cloud workloads from one license?**  
**A:** No. Plans are workload- and cloud-dependent; scope and feature availability must be mapped.

**Q: Is 100% Secure Score equivalent to being secure?**  
**A:** No. It does not replace threat modeling, detection testing, business control validation or regulatory assessment.

**Q: Do we need Azure Arc for every AWS and GCP assessment?**  
**A:** Not for basic supported agentless connector-based posture assessments. Specific workload-protection or management capabilities can require other components.

**Q: Can a centralized view replace individual cloud provider controls?**  
**A:** No. Native identity, network, encryption and operations safeguards still matter.

**Q: What should we do first?**  
**A:** Prioritize asset discovery, critically exposed workloads, high-value data, current protection status and operational owners.

### 8.6 Speaking notes for architect/evangelist

- **30-second pitch:** “CNAPP joins continuous cloud posture insight with protection of selected running workloads. Microsoft Defender for Cloud helps identify risks, prioritize exploitable paths and extend supported capabilities across Azure, AWS, GCP and hybrid environments. The real architecture value comes from risk-based scope, validation and accountable response.”
- **Technical pitch:** “Secure Score and recommendations measure configuration posture; Defender CSPM adds supported graph-based context; Defender for Servers, Containers and other workload plans add tailored threat protection. Azure Arc and native connectors extend management and security visibility but require workload-by-workload design decisions.”
- **Board-level pitch:** “Success means knowing what we own, reducing plausible attack paths to critical data, and confirming that the response team can act on relevant signals.”

---

## 9. Security KPIs, Testing and Evidence

### 9.1 Suggested metrics (define baseline before setting targets)

| KPI | Definition | Evidence source |
|---|---|---|
| Asset inventory coverage | In-scope assets discovered / assets in authoritative inventory | Cloud inventory reconciliation |
| CSPM coverage | Eligible assets assessed / eligible in-scope assets | Defender for Cloud inventory |
| Critical finding age | Time a critical recommendation remains open | Finding and ticket timestamps |
| Attack-path remediation | Validated closure of actionable high-priority paths | Before/after path review |
| Server EDR coverage | Healthy protected servers / eligible in-scope servers | Coverage report and EDR state |
| Container protection coverage | Supported protected clusters / eligible in-scope clusters | Cluster monitoring state |
| Connector health | Healthy cloud/Arc connectors / expected connectors | Connectivity and inventory records |
| Owner assignment | Findings assigned to accountable owners / open findings | Remediation tracker |
| Test detection success | Passed approved protection tests / attempted tests | SOC test report |
| Cost variance | Actual cost compared with approved forecast | Billing and FinOps report |

### 9.2 Validation test cases

| Test | Preconditions | Expected outcome |
|---|---|---|
| CSPM recommendation | Nonproduction misconfiguration with approved rollback | Finding visible and documented |
| Attack path triage | Defender CSPM and prerequisites enabled | Supported qualifying path can be reviewed or documented absence explained |
| Server onboarding | Eligible server, correct plan and sensor | Protection status healthy |
| Kubernetes coverage | Eligible cluster, sensors/extensions configured | Cluster appears within supported protection view |
| Azure Arc connectivity | Supported external host and outbound connectivity | Connected resource appears in Azure |
| Multicloud connector | Authorized AWS/GCP environment | Expected sample resources discovered |
| Alert response | Approved benign validation procedure | Assigned SOC workflow receives and handles eligible signal |
| Cost review | Billing scope and meter access | Costs traceable to deployment scope |

### 9.3 Evidence and screenshot placeholders

- [ ] `EVIDENCE-01`: CSPM environment overview and plan selection.
- [ ] `EVIDENCE-02`: Secure Score baseline and prioritized findings.
- [ ] `EVIDENCE-03`: Attack Path Analysis supported example.
- [ ] `EVIDENCE-04`: Cloud Security Explorer supported result.
- [ ] `EVIDENCE-05`: Regulatory compliance control assessment.
- [ ] `EVIDENCE-06`: Defender for Servers plan and protected host.
- [ ] `EVIDENCE-07`: Defender for Containers cluster protection status.
- [ ] `EVIDENCE-08`: Database/Storage relevant protection settings.
- [ ] `EVIDENCE-09`: Azure Arc-connected server or Kubernetes asset.
- [ ] `EVIDENCE-10`: AWS/GCP cloud connection status.
- [ ] `EVIDENCE-11`: Responsibility and remediation ticket sample.
- [ ] `EVIDENCE-12`: Safe validation test and lessons learned.
- [ ] `EVIDENCE-13`: Licence/coverage mapping and cost assumptions.
- [ ] `EVIDENCE-14`: Executive posture improvement report.

> **Security hygiene for public GitHub:** Redact tenant IDs, subscription IDs, hostnames, IPs, account numbers, customer names, request headers, secrets and other sensitive details before committing screenshots.

---

## 10. 30 Architecture Deliverables

| # | Deliverable | Purpose |
|---|---|---|
| 01 | Executive architecture summary | Explain business motivations |
| 02 | Current-state security assessment | Capture as-is risks |
| 03 | Asset discovery register | Establish scope |
| 04 | Application criticality matrix | Prioritize business-critical services |
| 05 | Data classification map | Identify sensitive data |
| 06 | Cloud service responsibility matrix | Distinguish SaaS/PaaS/IaaS obligations |
| 07 | Subscription/account/project topology | Show management boundaries |
| 08 | CSPM target-state design | Establish posture architecture |
| 09 | Secure Score baseline report | Track improvement |
| 10 | Recommendation remediation backlog | Control configuration risk |
| 11 | Exposure/attack-path register | Track contextual risks |
| 12 | Cloud Security Explorer query catalogue | Repeat risk investigations |
| 13 | Regulatory control mapping | Link technical findings to obligations |
| 14 | CWPP plan selection matrix | Match protections to workloads |
| 15 | Defender for Servers design | Plan server protection |
| 16 | Defender for Containers design | Plan Kubernetes protection |
| 17 | Database protection matrix | Map engine/provider coverage |
| 18 | Storage protection design | Cover eligible data services |
| 19 | Key Vault security design | Protect secret operations |
| 20 | App Service/API protection assessment | Identify eligible application protections |
| 21 | Azure Arc onboarding architecture | Extend hybrid management |
| 22 | AWS/GCP integration architecture | Extend cloud posture visibility |
| 23 | Multicloud capability gap register | Avoid unsupported promises |
| 24 | Identity and RBAC boundary model | Constrain privileged access |
| 25 | Network and data-flow diagram | Verify communication paths |
| 26 | Incident-response integration plan | Operationalize selected findings |
| 27 | Implementation and change plan | Plan safe rollout |
| 28 | Validation and acceptance test pack | Demonstrate outcomes |
| 29 | Licensing and TCO assumptions register | Guide purchase decisions |
| 30 | Evangelist executive presentation | Communicate the solution clearly |

---

## 11. SC-100 Scenario-Based Interpretation

### 11.1 Decision patterns

| Exam-style signal | Recommended interpretation | Common trap |
|---|---|---|
| “Continuous assessment across Azure, AWS and GCP” | CSPM with supported multicloud connectors | Assuming it installs workload sensors automatically |
| “Prioritize exploitable ways to reach critical data” | Defender CSPM attack path analysis | Prioritizing only by Secure Score |
| “Investigate cloud relationships and exposure” | Cloud Security Explorer | Treating it as raw SIEM logs |
| “Runtime server threat protection” | Defender for Servers with required components | Confusing EDR with posture score |
| “File integrity and JIT required for VMs” | Evaluate Defender for Servers Plan 2 | Selecting Plan 1 without feature check |
| “AKS/EKS/GKE threat protection” | Defender for Containers with eligibility review | Assuming every cluster is identical |
| “Bring on-premises servers under Azure management” | Azure Arc-enabled Servers | Assuming Arc alone provides all CWPP |
| “AWS/GCP resource governance” | Native Defender connectors and supported Arc services | Assuming Azure-only plans extend to every cloud |
| “Protect Azure SQL, Cosmos, storage and secrets” | Plan-by-service selection | Referring to one universal database/storage plan |
| “Secure Microsoft 365 and other SaaS apps” | Entra, Purview and SaaS-specific controls such as Defender for Cloud Apps | Misrepresenting Defender for Cloud as blanket SaaS security |

### 11.2 Practice scenarios and model responses

**Scenario A:** *A financial application has an exposed VM connected through high privileges to confidential storage.*  
**Model architecture answer:** Enable relevant advanced CSPM capabilities, investigate supported attack paths, correct underlying vulnerabilities and public access, scope identities, and verify remediation.

**Scenario B:** *The CISO needs minimum viable EDR for supported servers while allowing a later upgrade to advanced posture controls.*  
**Model architecture answer:** Compare Defender for Servers Plan 1 with Plan 2 against the required controls, agent health, environment and cost; pilot a suitable plan and document upgrade criteria.

**Scenario C:** *An enterprise wants one dashboard for AWS, GCP, Azure and on-premises servers.*  
**Model architecture answer:** Connect non-Azure cloud accounts/projects for supported posture assessment, onboard appropriate non-Azure hosts with Azure Arc, choose CWPP where eligible, and document feature gaps.

**Scenario D:** *An auditor accepts a high Secure Score as proof of compliance.*  
**Model architecture answer:** Explain that Secure Score is posture guidance, then request evidence of specific regulatory controls, operational controls, audit trails and independent compliance validation.

**Scenario E:** *The business wants protection for a third-party SaaS app.*  
**Model architecture answer:** Start with SaaS-specific identity, configuration and data governance; assess Microsoft Defender for Cloud Apps and Microsoft Purview as applicable. Do not presume Defender for Cloud CWPP covers the SaaS vendor's infrastructure.

### 11.3 SC-100 memory anchors

- **CSPM:** posture, misconfigurations, secure score, recommendations, compliance views, contextual attack paths.
- **CWPP:** eligible running server, container, database, storage and other workload threat protection.
- **Arc:** Azure management plane extension to supported external resources.
- **Multicloud connector:** cloud account/project integration for eligible posture/workload experiences.
- **Plan 1 vs Plan 2:** server-feature and cost selection; verify capabilities and prerequisites.
- **Security architecture:** identity, network, data, operations and governance remain foundational.

---

## 12. Mermaid Architecture and Process Diagrams

### 12.1 High-level CNAPP and hybrid/multicloud architecture

```mermaid
flowchart TB
  AZ[Azure: VMs, AKS, Databases, Storage]
  AW[AWS: EC2, EKS, Cloud Resources]
  GC[GCP: Compute, GKE, Cloud Resources]
  OP[On-premises Servers and Kubernetes]
  AWSCon[Defender for Cloud AWS Connector]
  GCPCon[Defender for Cloud GCP Connector]
  ARC[Azure Arc-enabled Resources]
  DFC[Microsoft Defender for Cloud]
  CSPM[CSPM / Defender CSPM]
  CWPP[Supported CWPP Plans]
  SOC[SecOps and Remediation Workflow]
  AZ --> DFC
  AW --> AWSCon --> DFC
  GC --> GCPCon --> DFC
  OP --> ARC --> DFC
  DFC --> CSPM
  DFC --> CWPP
  CSPM --> SOC
  CWPP --> SOC
```

### 12.2 CSPM risk prioritization process

```mermaid
flowchart LR
  A[Discover Assets] --> B[Assess Configuration]
  B --> C[Collect Recommendations]
  C --> D[Review Business Criticality]
  D --> E{Eligible Advanced CSPM?}
  E -->|Yes| F[Analyze Exposed Attack Paths]
  E -->|No| G[Risk Triage with Available Findings]
  F --> H[Assign Remediation]
  G --> H
  H --> I[Test Changes Safely]
  I --> J[Validate and Record Evidence]
  J --> B
```

### 12.3 CWPP plan selection flow

```mermaid
flowchart TD
  A[Classify Workload and Cloud] --> B{Resource Type}
  B -->|Server| C[Evaluate Defender for Servers P1 or P2]
  B -->|Kubernetes| D[Evaluate Defender for Containers]
  B -->|Database| E[Check Engine and Provider Support]
  B -->|Azure PaaS| F[Check Storage, Key Vault, App Service and API Plans]
  C --> G[Verify Plan Prerequisites and Coverage]
  D --> G
  E --> G
  F --> G
  G --> H[Pilot Protection and Test Detection]
  H --> I[Operationalize with SOC and Owners]
```

### 12.4 Security architect delivery lifecycle

```mermaid
flowchart LR
  DISC[Discover] --> DESIGN[Analyze Threats and Design]
  DESIGN --> SELECT[Select CSPM and CWPP]
  SELECT --> DEPLOY[Pilot and Deploy]
  DEPLOY --> VERIFY[Verify Protection]
  VERIFY --> OPERATE[Monitor and Respond]
  OPERATE --> REPORT[Report and Optimize]
  REPORT --> DISC
```

**Diagram interpretation:** The diagrams represent logical patterns, not all required data paths, agents, cloud-specific prerequisites or guaranteed feature parity. Refine them to match the validated customer environment.

---

## 13. Official Microsoft Learn References

### 13.1 Core architecture

1. [What is Microsoft Defender for Cloud?](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction)
2. [Cloud Security Posture Management (CSPM)](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-cloud-security-posture-management)
3. [Security Explorer and Attack Paths](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-attack-path)
4. [Identify and remediate attack paths](https://learn.microsoft.com/en-us/azure/defender-for-cloud/how-to-manage-attack-path)
5. [Manage security posture learning path](https://learn.microsoft.com/en-us/training/paths/manage-security-posture-defender-cloud/)

### 13.2 Workload protection

6. [Enable and configure workload protection plans](https://learn.microsoft.com/en-us/training/modules/enable-configure-workload-protection-plans/)
7. [Select Defender for Servers Plan 1 or Plan 2](https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-defender-for-servers-select-plan)
8. [Multicloud Defender support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/multicloud-support-matrix)
9. [Defender for Containers onboarding and components](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-containers-enable)

### 13.3 Hybrid, multicloud and governance

10. [Plan multicloud CSPM / CWPP dependencies](https://learn.microsoft.com/en-us/azure/defender-for-cloud/plan-multicloud-security-determine-multicloud-dependencies)
11. [Azure Arc-enabled Kubernetes requirements](https://learn.microsoft.com/en-us/azure/azure-arc/kubernetes/system-requirements)
12. [Azure Arc multicloud connector](https://learn.microsoft.com/en-us/azure/azure-arc/multicloud-connector/add-public-cloud)
13. [Arc Kubernetes via multicloud connector (preview)](https://learn.microsoft.com/en-us/azure/azure-arc/multicloud-connector/onboard-elastic-kubernetes-service-clusters-arc)
14. [Azure Arc VM onboarding via multicloud connector](https://learn.microsoft.com/en-us/azure/azure-arc/multicloud-connector/onboard-multicloud-vms-arc)

### 13.4 Adjacent Microsoft security disciplines

15. [Microsoft Defender for Cloud Apps](https://learn.microsoft.com/en-us/defender-cloud-apps/what-is-defender-for-cloud-apps)
16. [Microsoft Purview documentation](https://learn.microsoft.com/en-us/purview/)
17. [Microsoft Cloud Security Benchmark](https://learn.microsoft.com/en-us/security/benchmark/azure/overview)
18. [Azure Well-Architected Framework security pillar](https://learn.microsoft.com/en-us/azure/well-architected/security/overview)

> **Reference note:** The official links are the authoritative source for changing product coverage, plan licensing, supported cloud environments and deployment specifics. Review before implementing a real customer design.

---

## 14. Final Security Evangelist Message

> **“The objective is not to deploy more security dashboards. It is to understand the cloud estate, close the exposures that matter to the business, protect eligible workloads during runtime, and prove that security operations can respond.”**

### Architect's final review

- **Visibility:** Do we know which resources are actually in scope?
- **Prioritization:** Can we connect findings to critical business impact?
- **Protection:** Have we verified that eligible workloads have the correct defensive plans and healthy components?
- **Multicloud reality:** Have we explicitly identified Azure-only capabilities and cross-cloud differences?
- **Evidence:** Can we demonstrate completed controls, not merely intended policies?
- **Commercial discipline:** Is the licensing and operating cost sustainable?
- **Ownership:** Does a named team detect, assess, remediate and report?

### Portfolio statement

This guide demonstrates a **Microsoft Security Architect and Security Evangelist approach** to SaaS, PaaS and IaaS security posture through **Defender for Cloud CSPM + CWPP**, hybrid onboarding with **Azure Arc**, and a pragmatic multicloud service model. It is structured for **SC-100 study, customer architecture workshops, security solutioning, proof-of-value planning, operational validation and GitHub portfolio evidence**.

**Recommended next artefacts:** a sanitized lab screenshot set, a CNAPP protection-coverage matrix, a cost-and-licensing worksheet, a customer-facing architecture slide, and an executive risk-remediation one-pager.

---

*Prepared as educational and demonstration architecture material. Customer deployments require environment-specific validation, change controls and authoritative product/license checks.*
