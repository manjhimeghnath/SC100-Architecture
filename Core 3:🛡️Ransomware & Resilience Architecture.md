# 🛡️ Ransomware & Resilience Architecture

> **Microsoft Security Architect | SC-100 | Security Evangelist Portfolio**  
> **Security Solutioning Reference:** Immutable Backups · 3-2-1 Rule · Multi-User Authorization · Enterprise Access Model · Business Continuity & Disaster Recovery

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, Security Evangelists, consultants, presales architects, backup/platform teams, CISOs and SC-100 candidates  
**Document type:** Enterprise architecture and implementation checklist, fictional customer solutioning scenarios, evangelist workshop and evidence guide

> **Scope note:** All scenarios are fictional. The technical patterns, proposed deliverables and KPIs are recommended solutioning practices. Confirm current Azure product support, vault type, region, policy, licensing, permissions and regulatory requirements before production changes. An **RPO < 5 minutes** or **RTO ≤ 15 minutes** is a *customer requirement*, not a performance guarantee from Azure Site Recovery or geo-redundant storage.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Immutable Backups and the 3-2-1 Rule](#2-immutable-backups-and-the-3-2-1-rule)
3. [Multi-User Authorization (MUA)](#3-multi-user-authorization-mua)
4. [Enterprise Access Model and Administrative Tiering](#4-enterprise-access-model-and-administrative-tiering)
5. [Backup Governance and Disaster Recovery (BCDR)](#5-backup-governance-and-disaster-recovery-bcdr)
6. [Integrated Financial Services Scenario](#6-integrated-financial-services-scenario)
7. [Master Implementation Checklist](#7-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security Metrics and Evidence](#9-security-metrics-and-evidence)
10. [Architecture Deliverables](#10-architecture-deliverables)
11. [SC-100 Scenario Interpretation](#11-sc-100-scenario-interpretation)
12. [Architecture and Process Diagrams](#12-architecture-and-process-diagrams)
13. [Official Microsoft References](#13-official-microsoft-references)
14. [Final Evangelist Message](#14-final-evangelist-message)

---

# 1. Executive Summary

## 1.1 Why ransomware resilience matters

A modern ransomware incident can compromise **production workloads, privileged identities, backup-management permissions and recovery infrastructure**. Encryption detection alone is not a resilience strategy. The organization must be able to identify trusted recovery points, prevent their premature deletion, authorize high-risk backup changes independently, contain compromised administrative access and restore critical services to an agreed state.

| Core area | Critical question | Desired outcome | Microsoft technologies | Customer evidence |
|---|---|---|---|---|
| **Immutable backups / 3-2-1** | Can recovery data survive malicious deletion or production compromise? | Protected, independent and restorable copies | Azure Backup Immutable vault, Azure Blob immutable storage, soft delete | Vault configuration, locked state, copy inventory, restore test |
| **MUA** | Can a single compromised administrator destroy the backup recovery path? | Separate authorization boundary for critical operations | Azure Resource Guard, Azure Backup, Entra PIM | Guard ownership, protected operations, approval/denial logs |
| **Enterprise Access Model** | Can compromise of a support session lead to identity or backup control? | Isolated admin planes, devices and access pathways | Entra ID, Azure RBAC, PIM, PAWs, Defender | Tiering matrix, trusted admin path, privileged access log |
| **BCDR** | How much data loss and downtime can the business tolerate? | Designed, rehearsed and measurable continuity/recovery | Azure Site Recovery, Azure Backup, suitable data-tier replication and Azure Storage redundancy | Signed RTO/RPO, test failover, data checks, recovery runbook |

## 1.2 Universal security solutioning method

1. **Discover** critical business functions, data, assets and dependencies.
2. **Assess** privileged pathways, backup isolation, restore coverage and recovery bottlenecks.
3. **Design** separate production, recovery administration and security authorization boundaries.
4. **Implement** immutability, MUA, least privilege, replication and detection according to support constraints.
5. **Validate** protected-operation denial, clean recovery-point usability and end-to-end failover.
6. **Operate** monitoring, key management, retention, rehearsal, access review and exception governance.
7. **Evangelize** business impact, residual risks, costs, technologies, tested outcomes and prioritized decisions.

### Four essential architectural distinctions

- **Backup ≠ replication:** A replica may copy corrupted or malicious changes; independent point-in-time backups enable rollback.
- **Geo-redundancy ≠ immutability:** Region replication improves durability/availability, not protection from every malicious logical change.
- **Soft delete ≠ locked WORM immutability:** A recoverable deletion window is not the same as irreversibly preventing early deletion.
- **DR configuration ≠ proven RTO/RPO:** Workload and regional recovery targets require *end-to-end tests*, including databases, identity, networking, application startup and business validation.

---

# 2. Immutable Backups and the 3-2-1 Rule

## 2.1 Objective and key notes

**3-2-1 backup design rule:**

- **3 copies:** Production data plus at least two backup copies.
- **2 storage types/media:** Diverse storage types or independently managed backup technologies/locations where feasible.
- **1 off-site or otherwise isolated copy:** Keep one copy outside the primary failure/administrative boundary.

**Ransomware strengthening:** Choose at least one **immutable and independently administered** recovery copy where supported; for higher assurance, consider an additional separated/offline copy and routine verification.

**WORM:** *Write Once, Read Many.* Azure Backup vaulted **Immutable vault** settings can protect recovery points from certain destructive operations and can be **locked**, making vault immutability irreversible. Azure Blob immutable storage is a different mechanism for Blob storage workloads. Neither makes a single vault, without separate copies, automatically satisfy every 3-2-1 requirement.

## 2.2 Fictional customer scenario

**Situation:** An attacker compromises an Azure backup administrator's credentials and attempts to delete all Azure VM backups or shorten their retention before disrupting production.

**Risks:** Permanent loss of recovery points, removal of backup jobs, inability to perform clean restoration and prolonged interruption to business-critical services.

**Target outcome:** Locked immutability, administrative separation and multiple independently restorable recovery copies prevent a single compromised identity from removing all recovery options.

## 2.3 Customer discovery questions

- [ ] What are the protected workloads: Azure VMs, SQL/HANA in VMs, Azure Files, AKS, databases, objects, on-premises systems?
- [ ] Which use **Recovery Services vaults**, **Backup vaults**, operational snapshots or native platform backups?
- [ ] Are complete restoration dependencies included: configurations, secrets, network rules and identity services?
- [ ] How many actual independent copies exist, and in which subscriptions, regions and administrative boundaries?
- [ ] Is the critical copy immutable? Is vault immutability merely **Enabled**, or **Enabled and Locked**?
- [ ] Which retention obligations and legal holds apply, including eventual deletion requirements?
- [ ] Which regions, workloads and vault backup modes support intended immutability controls?
- [ ] Can operators recover when the production tenant, subscription or identity plane is distrusted?
- [ ] Have backup data, keys and restoration workflows been tested in isolation?

## 2.4 Recommended control architecture

| Protection layer | Required decision | Example tools |
|---|---|---|
| Backup schedule | Frequency and retention aligned to business RPO/compliance | Azure Backup policies |
| Backup storage | Vault type and redundancy appropriate for workload | Recovery Services vault, Backup vault |
| Tamper resistance | Enable and, after validation, lock immutable vault where supported | Azure Backup Immutable vault |
| File/object archive | Use native established WORM retention as required | Azure Blob immutable storage |
| Delete recovery | Preserve deleted data during configured soft-delete period | Azure Backup soft delete |
| Permission isolation | Avoid blanket Owner/Contributor roles for production/backup | Azure RBAC, Entra PIM |
| Additional authorization | Prevent one admin from carrying out protected backup changes | Resource Guard/MUA |
| Recovery assurance | Prove recovery point is accessible and clean enough to use | Azure Backup restore, Defender signals, validation scripts |
| Observability | Detect backup jobs, suspicious settings and permission changes | Azure Monitor, Log Analytics, Sentinel |

## 2.5 Implementation checklist

### A. Inventory and blueprint
- [ ] Classify workloads into criticality/recovery tiers; create a protected-item inventory.
- [ ] Record current/source copies, vaults, recovery points, retention periods, administrative owners and regions.
- [ ] Identify whether a true second independent backup copy is required beyond selected vault redundancy.
- [ ] Document data residency and legal retention requirements.
- [ ] Select protected recovery infrastructure subscription(s) and escalation owners.

### B. Configure Azure Backup protection
- [ ] Create or review an appropriate Azure Backup vault for each workload.
- [ ] Enable backup policies at a frequency matching the approved RPO; where necessary consider database transaction log backups or native service options.
- [ ] Enable/verify soft delete and authorized administrative access.
- [ ] Inspect **Properties → Immutable vault** on supported vaults.
- [ ] Choose **policy-based** or **specified-duration** immutability after reviewing supported options and retention impact.
- [ ] Test backup creation and required restore paths before irreversible configuration.
- [ ] **Lock immutable vault** only after policy, legal and operational sign-off; this lock is irreversible.
- [ ] Capture vault policy/lock/retention settings and backup recovery point status.

**Important:** Not every operational backup or snapshot is covered by Azure Backup vaulted immutability. Check the applicable support matrix, vault protections and workload-specific guidance.

### C. Independent recovery copies
- [ ] Assess separate subscription/region recovery copies where business resilience requires boundary independence.
- [ ] Verify workload-specific support for creating and restoring independent copies.
- [ ] Use an explicitly documented copy/backup process, rather than treating GZRS as synonymous with a second independently administered backup.
- [ ] Protect secondary copies with appropriate identity separation, encryption, monitoring and immutable retention.
- [ ] Test recovery from **each** defined copy path.

### D. Operational assurance
- [ ] Alert on failed/missing backups, unexpected policy modifications, deletion requests and suspicious privileged activity.
- [ ] Review backup job success, retention anomalies and vault protection state.
- [ ] Store recovery runbooks and emergency contacts outside the impacted production environment.
- [ ] Conduct restoration drills with data integrity and business application checks.
- [ ] Review backup storage, egress, long-term retention and restore-time cost implications.

## 2.6 Scenario validation matrix

| Controlled test | Expected outcome |
|---|---|
| Backup operator attempts prohibited delete while required immutable period is active | Deletion prevented by enforced immutable vault state |
| Operator attempts to turn off **locked** immutability | Change is not permitted |
| Authorized reviewer examines recovery-point inventory | Protected recovery points and policy visible |
| Workload restored in isolated recovery environment | Data accessible, verified and usable |
| Primary vault/management boundary unavailable in tabletop exercise | Documented independent recovery path exists and has been previously tested |

**Architect caution:** Immutable vault may be **enabled but reversible** until locked. If there is a shorter specified immutability duration than business retention, recovery points might remain retained after the immutable period ends but become modifiable. Select and validate protection duration carefully.

## 2.7 Evangelist notes and speaking script

> “A backup job marked successful is not proof that we can survive ransomware. We need recovery points attackers cannot easily erase, separate authority over those copies, and a restoration test demonstrating that critical business information is usable.”

**Deliverables:** 3-2-1 copy matrix, immutability and retention design, protected copy ownership model, restore evidence, cost/retention decision log.

---

# 3. Multi-User Authorization (MUA)

## 3.1 Objective and key notes

**MUA** adds a second Azure authorization boundary for critical Azure Backup actions. A **Resource Guard** resource controls authorization for selected sensitive operations on an associated Recovery Services vault or Backup vault.

**Best boundary:** An independently owned Resource Guard in a **separate subscription or tenant**, managed by the security team. For a **Recovery Services vault**, the Resource Guard must be in the **same Azure region** as the vault, even if it is placed in another subscription/tenant.

**Critical separation:** The routine vault/backup administrator **must not already have the Resource Guard permissions** that authorize destructive operations. Use carefully governed time-limited access and separate approval as appropriate.

## 3.2 Fictional customer scenario

**Situation:** A regulated financial institution wants to ensure a backup administrator cannot independently deactivate security protections or delete recovery data.

**Risks:** Compromised role permissions, malicious backup-policy reduction, defenders locked out of recovery access, deletion/retention control failure.

**Target outcome:** Require approval and independent Resource Guard authorization for protected operations, with an audit trail.

## 3.3 Important design distinction

**“Global Administrator” is not automatically the same thing as Azure subscription Owner or Resource Guard administrator.** Effective destructive access depends on Azure RBAC, tenant/subscription delegations and actual assigned rights. Design the intended isolation for **all paths that can obtain the requisite permissions**. Audit role escalation and cross-tenant administration, not merely job titles.

## 3.4 MUA responsibility matrix

| Persona | Responsibility | Control requirement |
|---|---|---|
| Backup Administrator | Configure scheduled/legal backup operations | Does not hold standing Resource Guard authorizing permissions |
| Security Administrator | Own/resource-guard policy and guard authorization | Separate identity/team authority, strong authentication |
| Privileged Access Approver | Approve guarded elevation where configured | Explicit business justification, time bound |
| Security Governance | Review boundaries, audits, exception policy | Verify role separation and protected operations |
| SOC | Detect suspicious control changes | Alert on role changes, attempted destructive actions and MUA modifications |

## 3.5 Key protected operations

Depending on **vault type, supported feature and configured protection**, MUA can protect operations such as:

- Disabling soft-delete or other protected security features.
- Removing MUA protection.
- Stopping protection and deleting backup data / backup instances.
- Certain backup-policy/retention changes.
- Disabling *reversible* immutability where supported.
- Other supported sensitive vault actions, as documented for the particular vault type.

**Mandatory versus optional:** Some operations are always protected when Resource Guard is linked; others can be excluded during configuration. Review the protected-action list before claiming that *every* deletion or setting modification requires MUA.

## 3.6 Solution implementation checklist

### A. Plan trust boundaries
- [ ] Identify Recovery Services vault / Backup vault type, region and critical operations.
- [ ] Design Resource Guard ownership independent of the backup team.
- [ ] Check role assignments inherited from subscription/management groups and cross-tenant capabilities.
- [ ] Decide same-tenant/different-subscription or separate-tenant Resource Guard isolation.
- [ ] Confirm regional and required resource-provider registration prerequisites.
- [ ] Define emergency and legitimate maintenance scenarios for protected operations.

### B. Resource Guard architecture
- [ ] Have the authorized security administrator create Resource Guard at supported scope.
- [ ] Ensure guard/vault regional constraints are satisfied.
- [ ] Ensure vault administrator lacks Contributor, Backup MUA Admin or Backup MUA Operator rights on the guard.
- [ ] Configure protected operations in line with policy; do not exclude deletion safeguards without documented justification.
- [ ] Associate each relevant backup vault with the intended guard through documented deployment procedures.

### C. Authorization workflow
- [ ] Decide use of Entra PIM/JIT permission management as appropriate.
- [ ] Define delegated approvers, clear purpose/justification, time limits and record retention.
- [ ] Require authentication and perform approvals from protected administrative sessions.
- [ ] Monitor approvals/denials, membership changes and role reassignment.
- [ ] Keep the separation intact during emergency-access procedures.

### D. Validate and monitor
- [ ] Verify backup admin alone cannot perform the selected critical operation.
- [ ] Verify authorized guard permission plus required vault permission enables an approved test operation.
- [ ] Verify audit logs identify requestor, authority and outcome.
- [ ] Verify removing/loosening MUA itself is protected as documented.
- [ ] Test guard owner access continuity without weakening separation.

**Portal references:** Search for **Resource Guards** in Azure portal; Azure Backup vault → relevant **Properties/Security** settings for MUA (exact location depends on current vault experience). Use the official step-by-step article in References.

## 3.7 Evangelist notes and speaking script

> “Backup immutability protects retained recovery points. Multi-User Authorization protects the authority to make dangerous backup changes. We separate the person managing backups from the person who may approve sensitive destructive operations.”

**Deliverables:** Guard/vault trust-boundary design, administrative responsibility matrix, approval workflow, protected-operation catalog, log and exception report.

---

# 4. Enterprise Access Model and Administrative Tiering

## 4.1 Objective and key notes

The Microsoft **Enterprise Access Model** extends traditional on-premises AD administrative tiering to cover modern hybrid/cloud environments, identities, workloads, management platforms and all access pathways.

| Model plane | What it protects | Examples |
|---|---|---|
| **Control plane** | Central decisions about identities and authority | Microsoft Entra ID, AD DS identity infrastructure, privileged identity system |
| **Management plane** | Infrastructure control and operational configuration | Azure RBAC management, privileged cloud management interfaces, automation/platform controllers |
| **Data / workload plane** | Business applications and information | VMs, applications, databases, storage, business data |

**Important nuance:** “Tier 0” is terminology from the legacy AD DS tier model that maps broadly to the **control plane** concept. Cloud permission scopes such as a root management group may be extremely privileged, but they should be classified by **actual access and escalation paths**, not assumed automatically equivalent to an Entra Global Administrator credential.

## 4.2 Fictional customer scenario

**Situation:** A support engineer uses one credential and general-purpose laptop to manage Exchange, troubleshoot departmental servers and browse the internet.

**Risk:** Phishing or local compromise on low-trust user activity can expose higher-trust sessions or privileged credentials. One account spans several authority boundaries.

**Target outcome:** Distinct administrative identities, dedicated hardened privileged-access devices, isolation of sensitive control-plane roles and tightly monitored privileged pathways.

## 4.3 Discovery questions

- [ ] Which on-premises forests, identity providers, federation/sync servers and Azure tenants exist?
- [ ] Which roles can modify identities, privileged groups, Azure RBAC or security policy?
- [ ] How do help desk, Exchange, infrastructure, backup and security staff authenticate today?
- [ ] Which admin accounts are used for email/web browsing or user-tier troubleshooting?
- [ ] Do administrative tools or automation hold standing control-plane credentials?
- [ ] Are service accounts, secrets, AI agents and CI/CD identities included in the access model?
- [ ] Are PAWs/privileged sessions available for high-impact management?
- [ ] What detection and emergency-access workflows exist for privileged compromises?

## 4.4 Recommended security architecture

| Attack surface | Required protection | Example Microsoft technologies |
|---|---|---|
| Tier 0/control-plane identities | Separate identities, phishing-resistant MFA, PIM/JIT | Entra ID, PIM, Conditional Access |
| PAW/secure admin device | Dedicated, hardened, compliant device with restricted usage | Intune, Defender for Endpoint, Windows security policies |
| On-premises AD administration | AD DS tier separation, admin authentication and controlled access | AD DS, Windows LAPS, Defender for Identity, PAW controls |
| Cloud management | Least-privilege role/scopes, audit, approvals | Azure RBAC, PIM, Azure Activity Log |
| Backup-security authorization | Independent high-impact admin boundary | Resource Guard/MUA |
| Service/automation identity | Managed identity, minimized credentials and privileges | Entra managed identities, workload federation, Key Vault |
| Security monitoring | Privileged sign-in, role changes and suspicious activity | Defender XDR, Microsoft Sentinel, Entra audit logs |

## 4.5 Solution implementation checklist

### A. Classify privileged access
- [ ] Build identity/system ownership inventory including direct and inherited privileges.
- [ ] Classify control-plane, management-plane and workload-plane access according to **influence over higher-value systems**.
- [ ] Identify cross-plane admin sessions and shared/daily-use privileged accounts.
- [ ] Map identity dependencies and potential lower-to-higher privilege escalation.

### B. Separate identities and sessions
- [ ] Provide dedicated administrative accounts for high-privilege operations.
- [ ] Consider **cloud-only privileged accounts** where appropriate to reduce certain hybrid synchronization/federation dependencies; do not require cloud-only for every role indiscriminately.
- [ ] Prevent browsing/email/general productivity on control-plane privileged devices.
- [ ] Design hardened PAWs for Tier 0/control-plane activity and appropriate privileged access tiers.
- [ ] Restrict logon and credential exposure across lower-trust systems.
- [ ] Protect emergency-access accounts with independent monitoring and testing.

### C. Apply least privilege
- [ ] Use Entra PIM and scoped Azure RBAC for eligible temporary elevation where supported.
- [ ] Separate backup operation roles from Resource Guard authorization.
- [ ] Limit application/service identities to exact resources and actions.
- [ ] Review collaboration-product and infrastructure rights separately rather than assuming one universal admin identity.

### D. Defend privileged pathways
- [ ] Require strong authentication and managed/hardened device posture for sensitive roles.
- [ ] Segregate administrative network access and management tools where feasible.
- [ ] Patch and EDR-protect privileged workstations.
- [ ] Route privileged changes and sessions to monitoring with privacy/retention controls.
- [ ] Periodically review roles, accounts, workstations and escalation dependencies.

## 4.6 Validation matrix

| Test | Expected result |
|---|---|
| User account attempts control-plane administrative operation | Denied due to lack of permissions |
| Tier 0 account attempts sign-in from ordinary unmanaged laptop | Blocked by corresponding enforced policy |
| Privileged user signs in from PAW with required strong authentication | Allowed only for approved role and scope |
| Backup admin attempts guard-controlled action without independent authorization | Denied |
| Privileged role activation or policy modification occurs | Relevant audit signals recorded and reviewed |

## 4.7 Evangelist notes and speaking script

> “A support engineer should not carry identity-system authority into a general-purpose browsing session. Enterprise Access Model designs separate who controls the environment from who operates workloads, and it hides neither from monitoring and governance.”

**Deliverables:** Access plane diagram, cross-plane privilege matrix, tiered admin account design, PAW standard, emergency-access policy and validation results.

---

# 5. Backup Governance and Disaster Recovery (BCDR)

## 5.1 Objective and core definitions

- **RPO (Recovery Point Objective):** Maximum acceptable data loss measured in time.
- **RTO (Recovery Time Objective):** Maximum acceptable duration until the business service is restored.
- **Backup:** Preserves independent recovery points for restore or rollback.
- **Replication/DR:** Helps resume service on alternate infrastructure; replicas can also carry corrupted data.
- **HA:** Minimizes disruption from local component failure; not a substitute for regional disaster recovery or immutable backups.
- **Failover:** Start the service from a secondary environment.
- **Failback:** Return service to the primary environment when controlled and safe.

## 5.2 Fictional regulated banking scenario

**Business requirement:** A critical financial application requires **RPO < 5 minutes** and **regional service recovery within 15 minutes**.

**Security architect interpretation:** Treat these values as **acceptance criteria to be validated through a workload-specific architecture and disaster drill**, not as a blanket Azure Site Recovery SLA.

**Decision:** Assess active-passive or active-active patterns. Use Azure Site Recovery for applicable VM replication/failover orchestration, pair it with a database technology capable of appropriate recovery characteristics, and select suitable storage redundancy. A GZRS/RA-GZRS account **alone** does not promise four-minute data currency or a 15-minute application restart.

## 5.3 Discovery questions

- [ ] Is this an IaaS VM app, managed Azure SQL service, container workload or mixed environment?
- [ ] Which **transactional system of record** must meet RPO < 5 minutes?
- [ ] Is synchronous or asynchronous application-aware database replication available and acceptable?
- [ ] What is the maximum allowable unavailability for **actual user transactions**, not merely VM startup?
- [ ] What application dependencies exist: Entra/AD, DNS, Key Vault, API gateway, firewall, private links, integrations, certificates and external payments?
- [ ] What secondary-region capacity, network connectivity and regulatory residency limits exist?
- [ ] Who declares DR and who may authorize failover/failback?
- [ ] Is accepting a limited-function/read-only mode a documented business option?
- [ ] How will financial data integrity and in-flight transaction reconciliation be handled?

## 5.4 Architecture option matrix

| Design model | Suitable use | Key design cautions |
|---|---|---|
| **Active-passive** | Standby environment receives replicated state; controlled activation | Failover orchestration, capacity, infrastructure startup, DNS and data consistency impact RTO/RPO |
| **Active-active** | Simultaneously serving regions where application design supports it | Requires multi-region conflict handling, data consistency strategy and operational complexity |
| **Azure Site Recovery (VM DR)** | VM replication and recovery plan orchestration | Plan for replication lag, recovery-point selection and whole-app recovery duration |
| **Database asynchronous replication** | Readable/restorable standby with varying RPO depending on technology | Committed transactions can lag; evaluate the actual database service documentation |
| **Database synchronous/near-synchronous capabilities** | Very tight data-loss budgets where supported | Latency, regional distance, performance and design constraints need specialist validation |
| **GZRS/RA-GZRS storage** | Storage durability across zones and geo-replication | Geo replication is asynchronous; RA-GZRS provides secondary **read** access, not automatic active-active write processing |
| **Independent immutable backups** | Clean point-in-time rollback following corruption/ransomware | Restore time may be longer than DR failover; do not use alone for 15-minute continuity unless tested |

## 5.5 Recommended multi-layer solution blueprint

1. **Primary Region A:** Load balancing/WAF, application tier and database tier; strong identity controls and telemetry.
2. **Secondary Region B:** Preplanned network/routing, reserved or preprovisioned capacity, application failover dependencies and appropriate database continuity mechanism.
3. **VM continuity:** ASR for supported Azure VMs, recovery plans, replication-health monitoring and tested failover/failback.
4. **Data tier:** Choose workload-specific database HA/DR strategy based on fidelity, data freshness and application consistency.
5. **Storage:** Select GZRS/RA-GZRS where supported and beneficial; review asynchronous lag and incident failover behavior.
6. **Ransomware recovery:** Maintain independent encrypted and immutable backup points separated from production administrators.
7. **Security governance:** Resource Guard, PIM, privileged account segregation and change approvals.
8. **SOC:** Defender, Sentinel, Azure Monitor alerting and runbooks.

## 5.6 Implementation checklist

### A. Business continuity requirements
- [ ] Conduct a business impact analysis (BIA) and classify critical services.
- [ ] Document **per-application and per-data-store** RPO/RTO, not just one enterprise-level number.
- [ ] Establish service dependencies, vendor contacts, recovery responsibility and mandatory regulatory constraints.
- [ ] Define minimum viable service and acceptable degraded operation.

### B. Azure Site Recovery design
- [ ] Select supported source/target topology and design target-region networking.
- [ ] Deploy a suitable Recovery Services vault and configure supported replication.
- [ ] Configure recovery points, replication policy and target compute/network readiness.
- [ ] Evaluate high-data-churn requirements and available capacity features where relevant.
- [ ] Create **recovery plans** that sequence web/app/database dependencies and appropriate manual/automated recovery steps.
- [ ] Monitor replication health, recovery points and agent state; implement alerts.

### C. Data and storage
- [ ] Evaluate native data-tier replication versus VM-level recovery to meet strict transactional RPO.
- [ ] Confirm database application-consistency requirements, transaction replay and integrity checks.
- [ ] Select required redundancy, considering data residency and supported failover capabilities.
- [ ] For RA-GZRS, design for **read-access secondary** and eventual consistency, not synchronous dual-region writes.
- [ ] Account for database failover, DNS/connection changes, secrets, storage dependencies and downstream integrations.

### D. Test failover and return
- [ ] Test failover in an isolated network without disrupting production transactions.
- [ ] Measure **last recoverable transaction versus outage time** for actual achieved RPO.
- [ ] Measure from incident declaration until authorized users can complete a business-critical transaction for actual RTO.
- [ ] Validate database reconciliation, security controls, app dependencies and monitoring.
- [ ] Exercise failback, failover decision-making, communication and audit capture.
- [ ] Remediate failures and retest; approve the design only against demonstrated criteria.

**Azure Site Recovery published guidance advises regular test failovers; its failover-readiness health checks flag lack of a successful test failover, including when the latest is more than 180 days old.**

## 5.7 BCDR governance responsibilities

| Role | Responsibility |
|---|---|
| Business owner | Approves service criticality, BIA and RTO/RPO |
| Application owner | Validates user transactions, functionality and dependencies |
| Data/platform owner | Validates replication consistency, database recovery and infrastructure readiness |
| Security architect | Designs isolation, privilege boundaries, immutable backup and recovery assurance |
| Backup/DR operator | Maintains protected copies, runbooks, jobs and exercises |
| Security authorization team | Owns Resource Guard and independent destructive-operation approvals |
| SOC/IR lead | Establishes trusted recovery threshold, containment and response communications |
| Compliance/legal | Confirms retention, evidence and jurisdictional requirements |

## 5.8 Evangelist notes and speaking script

> “The customer's five-minute RPO and fifteen-minute RTO are engineering requirements that we must measure. Azure Site Recovery can orchestrate VM recovery; a banking database may need additional application-native replication. We validate the entire transaction path and keep immutable backups because a replica alone cannot undo ransomware-related corruption.”

**Deliverables:** BIA and RTO/RPO matrix, design alternatives, region dependency map, database replication decision record, recovery plans, test measurements and approved residual risk.

---

# 6. Integrated Financial Services Scenario

**Fictional customer:** Northstar Financial Services operates a regulated banking application on Azure VMs and database services. The organization must resist backup deletion, prevent administrative compromise from spreading and achieve formally tested regional recovery.

| Project stage | Core topic | Action | Result to prove |
|---|---|---|---|
| **1. Understand business impact** | BCDR | Agree critical application processes, dependencies and RTO/RPO | Signed BIA and critical-service map |
| **2. Preserve recoverable data** | 3-2-1 + immutability | Create suitably isolated backup copies and lock verified immutability | Recovery point survives protected deletion attempt |
| **3. Control destructive actions** | Resource Guard/MUA | Separate guard ownership and require correct independent authorization | Backup admin alone cannot bypass guard |
| **4. Protect administrative planes** | Enterprise Access Model | Dedicated admin identities and PAW pathways; narrow PIM/RBAC roles | Cross-plane elevation restricted |
| **5. Recover regional service** | ASR + data-tier DR | Prepare alternate region and orchestrated recovery | Full transaction workflow meets tested target or exposes gap |
| **6. Sustain assurance** | Governance and SOC | Monitor changes, perform drills, track risk | Independent audit trail and executive resilience scorecard |

### Unified demonstration storyline

1. Present a fictional compromised-backup-admin threat.
2. Show locked vault immutability and protected retention settings.
3. Demonstrate that a protected operation requires Resource Guard authorization.
4. Show isolated PAW-based sensitive admin access and PIM role activation.
5. Run a **non-destructive lab restore** and show evidence of valid content.
6. Explain recovery plan failover, database integrity check, and measured RTO/RPO.
7. Report remaining gaps, ownership, cost and a prioritized improvement plan.

---

# 7. Master Implementation Checklist

| Domain | Required practices | Technology |
|---|---|---|
| [ ] Recovery inventory | Identify crown jewels, workloads, dependencies and owners | BIA, Azure Resource Graph |
| [ ] Backup policy | Frequency, retention, compliance and recovery points | Azure Backup |
| [ ] Immutable storage | Set and lock supported vault immutability after testing | Azure Backup Immutable vault |
| [ ] Independent copies | 3-2-1 separation, selected regions/subscriptions and restore paths | Azure Backup / separate processes |
| [ ] Soft delete | Verify configured deletion recovery safeguards | Azure Backup soft delete |
| [ ] MUA | Resource Guard with independent authorization | Azure Resource Guard, Entra PIM |
| [ ] Access isolation | Control/management/workload planes and PAWs | Entra ID, PIM, Intune, Defender |
| [ ] Workload continuity | Test ASR VM replicas and recovery plans | Azure Site Recovery |
| [ ] Database continuity | Match native data protection/replication to transaction RPO | Workload-specific Azure database HA/DR |
| [ ] Regional durability | Select redundancy and model asynchronous lag | GZRS/RA-GZRS where suitable |
| [ ] Monitoring | Jobs, settings, roles, risk and incidents | Azure Monitor, Defender, Sentinel |
| [ ] Recovery testing | Restore, failover, failback, reconciliation, RTO/RPO | ASR, Azure Backup, test plans |
| [ ] Compliance | Evidence, retention, approved exceptions, separation of duties | Governance controls |

---

# 8. Security Evangelist Playbook

## 8.1 Required advisory skills

- [ ] Explain **backup vs snapshots vs replication vs disaster recovery** without mixing their guarantees.
- [ ] Distinguish 3-2-1 logical copy requirements from Azure Storage replica count.
- [ ] Explain **soft delete**, **reversible immutability** and **locked immutability** accurately.
- [ ] Explain Resource Guard as separate **authorization**, not just an additional MFA prompt.
- [ ] Map privileged pathways to the modern Enterprise Access Model; contextualize legacy AD Tier 0/1/2 terminology.
- [ ] Explain why a single risky administrative session can threaten both production and backups.
- [ ] Translate recovery targets into functional acceptance tests and cost/capacity tradeoffs.
- [ ] Make no unsupported claim that ASR or GZRS alone guarantees a defined financial application RPO/RTO.

## 8.2 Customer workshop portfolio

| Workshop | Customer question | Practical lab / demonstration | Deliverable |
|---|---|---|---|
| Ransomware-Ready Backups | Can backups still be restored when admin credentials are stolen? | Locked vault configuration and independent restore test | Backup resilience assessment |
| Multi-User Authorization | Who approves destructive backup operations? | Resource Guard denied/approved workflow | MUA / separation-of-duties blueprint |
| Enterprise Access Model | Can an ordinary support session cause a control-plane compromise? | PAW/identity/PIM authorization matrix | Administrative access architecture |
| Business Continuity and DR | Can critical financial transactions resume after a regional outage? | Controlled recovery plan test / RTO-RPO report | BCDR gap report and architecture options |

## 8.3 Standard 7-part demonstration format

1. **Business concern:** What process or data cannot be lost?
2. **Threat scenario:** Which admin, backup or regional failure could cause harm?
3. **Security principle:** Zero Trust, least privilege, separation of duties and assume compromise.
4. **Architecture:** Show independent boundaries, backup and DR workflows.
5. **Configuration approach:** Explain prerequisites, features, roles and support constraints.
6. **Validation:** Show a safe protected-operation denial, recovery test or failover evidence.
7. **Executive result:** Explain what is protected, what remains unproven and what decision is needed.

## 8.4 Reusable speaking notes

> **CISO:** “We are protecting the ability to recover when ransomware reaches privileged identities, not simply purchasing backup capacity.”

> **Cloud/platform leader:** “The backup operator should manage normal jobs without being able to independently remove every layer of recovery protection.”

> **Identity leader:** “Control-plane credentials belong in isolated administrative pathways with phishing-resistant authentication and monitored temporary privileges.”

> **Business executive:** “A documented 15-minute target is not yet a proven 15-minute recovery. We will test the user's ability to complete a real transaction after failover.”

## 8.5 Safety and honesty in demonstrations

- Use lab identities, test vaults and **synthetic data**.
- Do not lock a vault with a permanent retention obligation until authorized stakeholders understand the irreversible outcome.
- Do not perform destructive backup changes against live business systems for a demo.
- Record the distinction between **expected** and **observed** recovery outcomes.
- Protect access tokens, subscription IDs, privileged logs, key material and customer-specific topology before publishing evidence.

---

# 9. Security Metrics and Evidence

These are **suggested KPI categories**, not Microsoft-prescribed universal performance targets.

| Measure | Example evidence |
|---|---|
| Backup coverage | % of applicable critical workloads with valid backup and required retention |
| Protected copies | Number and independence of recoverable copies by workload |
| Vault immutability | % of eligible critical vaults with approved locked state |
| Restore assurance | Successful restore tests with integrity/business validation |
| MUA coverage | % of in-scope vaults with independent guard and required protected operations |
| Permission hygiene | Standing Owner/Contributor assignments and privileged-access exceptions |
| PAW adoption | % of critical administrative sessions from approved privileged devices |
| Monitoring | Backup/guard/role change events ingested and alerted |
| RPO achieved | Difference between incident/failover point and last usable committed transaction |
| RTO achieved | Time from incident declaration to verified service transaction availability |
| Site Recovery readiness | Replication health, target setup and successful scheduled test failover |
| Governance | Open DR risks, overdue test findings and exceptions by owner |

### Suggested sanitized GitHub evidence placeholders

- `evidence/01-business-rto-rpo-matrix.png` — agreed service objectives
- `evidence/02-backup-vault-configuration.png` — backup and retention settings
- `evidence/03-immutability-locked.png` — verified protected vault state
- `evidence/04-resource-guard-separation.png` — MUA guard association and ownership
- `evidence/05-protected-operation-test.png` — authorized negative test outcome
- `evidence/06-admin-tiering-policy.png` — PIM/PAW access controls
- `evidence/07-recovery-point-restore.png` — isolated restore proof
- `evidence/08-asr-replication-health.png` — replication monitoring
- `evidence/09-test-failover-timeline.png` — functional recovery measurement
- `evidence/10-executive-resilience-scorecard.png` — results and open gaps

---

# 10. Architecture Deliverables

## Strategy and discovery
1. Critical Business Services / Crown-Jewel Inventory
2. Business Impact Assessment (BIA)
3. RPO/RTO Requirements Matrix
4. Current-State Backup and DR Gap Assessment
5. Ransomware and Privileged Access Risk Register

## Architecture and solutioning
6. Ransomware-Resilient Target Architecture
7. Three-Copy/Two-Media/Offsite or Isolated Copy Matrix
8. Immutable Vault Policy / Retention Blueprint
9. Multi-User Authorization / Resource Guard Design
10. Enterprise Access Plane and Tiering Architecture
11. PAW and Privileged Session Security Specification
12. Backup Subscription / Role Segregation Design
13. Recovery Region, Compute and Network Dependency Diagram
14. Application/Database DR Design Decision Record
15. ASR Replication and Failover Runbook

## Controls and assurance
16. Backup and Vault Access RBAC Matrix
17. MUA Protected Operations Register
18. Privileged Access Review Evidence
19. Backup Operation Monitoring and SOC Use Cases
20. Restore Test Plan and Results
21. BCDR Failover and Failback Exercise Report
22. Data Integrity / Transaction Reconciliation Record
23. Exception and Residual Risk Register

## Executive and evangelist enablement
24. Ransomware Resilience Customer Workshop
25. Immutable Backup/MUA Technical Demo Guide
26. Administrative Tiering Architecture Briefing
27. BCDR Executive Risk and Investment Case
28. Resilience Scorecard and Improvement Roadmap

### Suggested repository layout

```text
SC100-Architecture/
└── Ransomware-Resilience-Architecture/
    ├── README.md
    ├── diagrams/
    │   ├── backup-resilience.md
    │   ├── mua-authorization.md
    │   ├── access-model.md
    │   └── dc-dr-recovery.md
    ├── checklists/
    │   └── ransomware-bcdr-validation.md
    ├── workshops/
    │   └── evangelist-talk-tracks.md
    └── evidence/
        └── README.md
```

---

# 11. SC-100 Scenario Interpretation

| Exam/customer clue | Architecture response | Common misconception to avoid |
|---|---|---|
| Compromised backup admin tries to erase VM recovery points | Locked immutable vault with appropriate retention plus independent recovery copies | “Any enabled immutability setting is permanently locked” |
| Backup admin may disable soft delete or remove recovery protection | Separate Resource Guard with MUA and proper protected-operation policy | “MUA is only MFA on the same admin's account” |
| Help desk agent holds identity control permissions on web-browsing workstation | Enterprise Access Model, tiering and privileged workstation/identity separation | “Tier 0 is simply any person with an Administrator title” |
| Critical banking service needs RPO < 5 minutes and RTO 15 minutes | Application/data-tier replication + appropriate ASR and measured failover process | “ASR automatically guarantees both numbers” |
| Storage account uses GZRS/RA-GZRS | Explain geo-asynchronous replication, durability, secondary read semantics | “Geo redundancy means no data loss and active-active writes” |
| Business fears ransomware will corrupt replicas | Separate retained restore points and verified clean recovery process | “Replicated state is equivalent to independent immutable backup” |

**Architect rule:** Separate **prevention**, **recoverable copies**, **administrative isolation**, **disaster failover**, **functional verification** and **governance** in every design decision.

---

# 12. Architecture and Process Diagrams

## 12.1 Immutable backup and separated-copy concept

```mermaid
flowchart TD
    PROD[Production Workloads Region A] --> BK[Backup Policy and Jobs]
    BK --> VA[Primary Azure Backup Vault]
    VA --> LOCK[Locked Immutable Recovery Points]
    PROD --> INDEP[Separately Managed Backup Process]
    INDEP --> VB[Independent Backup Copy Region B]
    VB --> LOCK2[Independent Immutable Retention]
    G[Security Owned Resource Guard] -->|Additional Authorization| VA
    T[Isolated Restore Test] --> CHECK[Recovery and Integrity Validation]
    LOCK --> T
    LOCK2 --> T
```

> **Modeling note:** A secondary independent backup process is conceptual. Implement only through a supported workload/region backup workflow; geo replication alone does not create an independently administered second vault copy.

## 12.2 MUA authorization decision path

```mermaid
flowchart LR
    BA[Backup Admin] --> OP[Request Protected Vault Operation]
    OP --> V[Azure Backup Vault]
    V --> RG[Resource Guard Authorization Check]
    SA[Separate Security Team] --> JIT[Approved Just in Time Guard Permission]
    JIT --> RG
    RG -->|Permission Missing| DENY[Operation Denied]
    RG -->|Permission Present and Policy Allows| EXEC[Perform Authorized Operation]
    EXEC --> LOG[Audit and Monitoring]
    DENY --> LOG
```

## 12.3 Enterprise Access Model

```mermaid
flowchart TD
    USERS[Standard User Devices] --> WORK[Data and Workload Plane]
    PAW[Protected Privileged Access Workstation] --> CTRL[Control Plane: Entra and AD DS]
    PAW --> MGMT[Management Plane: Azure Operations]
    CTRL -->|Authorization and Policy| MGMT
    CTRL -->|Identity Access Controls| WORK
    MGMT -->|Manage by Approved Scope| WORK
    PIM[PIM and Conditional Access] --> PAW
    SOC[Defender and Sentinel] --> MON[Privileged Activity Review]
    CTRL --> MON
    MGMT --> MON
```

## 12.4 BCDR recovery architecture

```mermaid
flowchart TD
    A[Primary Region: App and Database] --> REP[VM and Data Tier Replication]
    REP --> B[Secondary Region: Planned Recovery Environment]
    A --> BACKUP[Independent Immutable Backups]
    DOWN[Regional Outage Declared] --> DEC[Authorized DR Decision]
    DEC --> PLAN[ASR Recovery Plan and App Dependencies]
    PLAN --> B
    B --> VERIFY[Verify Routing, Identity, App and Transactions]
    VERIFY --> METRIC[Measure Achieved RTO and RPO]
    BACKUP --> CLEAN[Clean Recovery Point Restore if Needed]
    CLEAN --> VERIFY
    METRIC --> GOV[BCDR Governance and Improvement]
```

---

# 13. Official Microsoft References

| Topic | Microsoft Learn |
|---|---|
| Azure ransomware-resilient root architecture | [Design ransomware-resilient backup architecture](https://learn.microsoft.com/en-us/azure/architecture/security/ransomware-resilient-backup-architecture/) |
| Secure Azure Backup | [Secure your Azure Backup deployment](https://learn.microsoft.com/en-us/azure/backup/secure-backup) |
| Lock immutable vault | [Manage Immutable vault operations](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-how-to-manage) |
| Immutable vault concepts and caveats | [Azure Backup immutable vault](https://learn.microsoft.com/en-us/azure/backup/backup-azure-immutable-vault-concept) |
| MUA implementation | [Configure Multi-User Authorization with Resource Guard](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization) |
| MUA protected operations | [Multiuser authorization concepts](https://learn.microsoft.com/en-us/azure/backup/multi-user-authorization-concept) |
| Modern Enterprise Access Model | [Design enterprise access architecture](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-discipline-identity-access-enterprise-model) |
| Privileged administrative pathways | [Privileged access architectural concepts](https://learn.microsoft.com/en-us/security/zero-trust/security-concept-privileged-access) |
| AD DS tiering | [AD DS tier model](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/tier-model) |
| ASR architecture and workload support | [About Azure Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-overview) |
| ASR reliability and recovery testing | [Reliability in Azure Site Recovery](https://learn.microsoft.com/en-us/azure/reliability/reliability-site-recovery) |
| ASR failover | [Run a Site Recovery failover](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-failover) |
| SQL Server DR technology selection | [Combine SQL Server DR with Site Recovery](https://learn.microsoft.com/en-us/azure/site-recovery/site-recovery-sql) |
| Storage disaster recovery | [Azure Storage disaster recovery and failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-disaster-recovery-guidance) |
| RA-GZRS secondary storage behavior | [Design for geo-redundancy](https://learn.microsoft.com/en-us/azure/storage/common/geo-redundant-design) |
| Unplanned storage failover risks | [Initiate storage account failover](https://learn.microsoft.com/en-us/azure/storage/common/storage-initiate-account-failover) |
| Microsoft ransomware recovery planning | [Back up and restore plan against ransomware](https://learn.microsoft.com/en-us/azure/security/fundamentals/backup-plan-to-protect-against-ransomware) |

**Interpretation:** Official links provide product-specific technical guidance. The fictional customer scenarios, implementation checklists, workshop scripts, suggested metrics and artifacts here are an original architecture playbook inspired by those references.

---

# 14. Final Evangelist Message

> **Immutable backups** preserve recovery points.  
> **MUA** separates destructive-operation authorization.  
> **Enterprise Access Model** protects the administrative trust boundaries.  
> **BCDR** defines and tests how business services resume after disruption.

## Portfolio execution principles

- **Know:** Explain each protective control and its limits.
- **Design:** Map copy independence, privilege boundaries, regional resilience and data integrity.
- **Implement:** Adopt supported Azure features with customer-approved operational and retention practices.
- **Prove:** Show safe negative tests, independent restores, DR exercises and achieved RTO/RPO.
- **Evangelize:** Communicate what business risks are reduced, what is still unproven and which decisions fund resilience.

**Final statement:** A successful Microsoft Security Architect does not declare ransomware protection complete because backups exist. The architect demonstrates **independent recoverability, immutable retention, separated authority, secure administration, tested failover and measurable business continuity**.

---

*Original educational guide for a Microsoft Security Architect/SC-100/Evangelist GitHub portfolio. Product names and trademarks belong to their respective owners.*
