# 🛡️ Security Operations (SecOps) & SIEM/XDR
## Comprehensive Implementation Guide for a Microsoft Cybersecurity Architect & Security Evangelist
**Aligned with SC-100 | Zero Trust | Microsoft Sentinel | Microsoft Defender XDR | Enterprise SOC Modernization**

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, SOC Leaders, Presales Consultants, MSSPs, and Security Evangelists  
**Document type:** Enterprise architecture reference, solutioning checklist, demonstration playbook, and SC-100 study guide

> **Scope note:** All customer scenarios are fictional. The recommendations are architecture practices to validate against tenant configuration, current licensing, data residency instructions, and Microsoft documentation before production rollout.

---

## 📑 Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Microsoft Sentinel: Cloud-Native SIEM and SOAR](#2-microsoft-sentinel-cloud-native-siem-and-soar)
3. [Sentinel Workspace Architecture and Azure Lighthouse](#3-sentinel-workspace-architecture-and-azure-lighthouse)
4. [Log Table Plans, Data Tiers and Retention](#4-log-table-plans-data-tiers-and-retention)
5. [Microsoft Defender XDR and Sentinel Integration](#5-microsoft-defender-xdr-and-sentinel-integration)
6. [Integrated Enterprise Financial Services Scenario](#6-integrated-enterprise-financial-services-scenario)
7. [Security Architect Master Implementation Checklist](#7-security-architect-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security KPIs, Testing and Evidence](#9-security-kpis-testing-and-evidence)
10. [Architecture Deliverables](#10-architecture-deliverables)
11. [SC-100 Scenario-Based Interpretation](#11-sc-100-scenario-based-interpretation)
12. [Mermaid Architecture and Process Diagrams](#12-mermaid-architecture-and-process-diagrams)
13. [Official Microsoft Learning References](#13-official-microsoft-learning-references)
14. [Final Security Evangelist Message](#14-final-security-evangelist-message)

---

# 1. Executive Summary

## 1.1 Why SecOps modernization matters

Enterprise attacks do not stay within one technology boundary. A malicious email may involve a compromised identity, a dangerous endpoint, a suspicious cloud-app session, and unauthorized cloud resource changes. The architect's task is to connect security telemetry with prevention, detection, investigation, response and recovery, without generating uncontrolled operational cost.

The **Microsoft Sentinel and Microsoft Defender XDR** combination enables an integrated security operations strategy:

| Capability | Primary function | Architect's decision | Evangelist's message |
|---|---|---|---|
| **Microsoft Sentinel** | Cloud-native SIEM and SOAR | What non-native and Microsoft telemetry, detection and automation should the SOC centralize? | See threats across sources and coordinate investigation. |
| **Microsoft Defender XDR** | Cross-domain prevention, detection and response | Which endpoint, identity, email and SaaS defenses are licensed and deployed? | Investigate attack stories, not disconnected alerts. |
| **Microsoft Defender portal** | Unified SecOps experience | How will teams transition workflows and unify incident management? | Reduce context switching during response. |
| **Azure Lighthouse** | Delegated management across Azure tenants | How should an MSSP access customer resources without pooling customer data? | Operate at scale while preserving clear customer boundaries. |
| **Azure Monitor Logs / tables** | Data ingestion and retention foundation | Where does each log belong, how long is it needed, and for which detections? | Retain the right evidence at a sustainable price. |

## 1.2 Five executive questions
1. What are the organization's most damaging attack scenarios?
2. Which sources provide reliable detection signals for those scenarios?
3. Which incidents need a human decision, and which repetitive tasks can be safely automated?
4. Where must logs stay physically and legally, and who may inspect them?
5. How will the SOC prove detection effectiveness and justify operational spend?

## 1.3 Distinctions every SC-100 candidate must know
- **SIEM:** Aggregates and analyzes security data across a broad environment, including third-party solutions.
- **XDR:** Correlates protection and response signals within supported security domains.
- **SOAR:** Uses orchestration rules and workflows to enrich, route and respond to incidents.
- **A workspace is not a tenant:** Workspace boundaries, role permissions, tenant restrictions and billing scopes have different implications.
- **Data plan is not the same as retention state:** Analytics, Basic and Auxiliary are table plans; analytics retention, long-term retention, and newer Defender portal data lake tiers are related but different concepts.

**Business outcome:** A measurable operating model for detecting and containing threats, protecting regulated logs, and improving analyst productivity.

---

# 2. Microsoft Sentinel: Cloud-Native SIEM and SOAR

## 2.1 Core evangelist notes

> **Speaking note:** “Sentinel is not valuable because it collects every log. It is valuable because it collects the right evidence, correlates it into meaningful detections, and connects investigations to controlled response.”

**Core capabilities:** data connectors, Content hub solutions, KQL analytics rules, incidents, entity investigation, hunting, threat intelligence, workbooks, automation rules and Azure Logic Apps playbooks.

## 2.2 Discovery and architecture requirements

Ask the customer:
1. Do you operate one SOC, regional SOCs or an MSSP model?
2. What existing SIEM, EDR, identity and ticketing systems must interoperate?
3. Which workloads are business critical and legally regulated?
4. What detections are currently missing or noisy?
5. How much log volume is generated daily by major sources?
6. Who owns resource onboarding, detection engineering, incident response and cost management?
7. What are the retention, residency, privacy and investigation requirements?
8. Which actions may be automated without business approval?

**Produce:** scope statement, source inventory, data-flow design, use-case catalog, risk assumptions and target SOC operating model.

## 2.3 Solutioning actions and technology selection

| Workstream | Architect's actions | Technologies | Validation |
|---|---|---|---|
| Data source onboarding | Prioritize Entra, Azure activity, endpoint, network, cloud and third-party signals | Sentinel connectors, AMA, DCR, diagnostic settings, CEF/Syslog where supported | Confirm expected records, timestamps and fields |
| Threat detection | Map threats to sources, define KQL analytics and incident grouping | Content hub, KQL, scheduled analytics rules | Execute synthetic benign test events and assess false positives |
| Investigation | Define severity, ownership, evidence collection and triage workflows | Defender portal, Sentinel Incidents, Workbooks, Hunting | Document who investigates and how evidence is preserved |
| Threat intelligence | Define ingestion, quality control and indicator expiry | Supported TI connectors and analytics | Verify enrichment, age and relevance |
| Automation | Start with non-destructive enrichment; add approval for disruptive actions | Automation rules, Logic Apps playbooks | Dry run, audit logs, rollback and exception handling |
| Governance | Scope RBAC, retention, data minimization and monitoring of privileged SOC roles | Azure RBAC, Defender unified RBAC where applicable, Entra PIM | Periodic access review and permission tests |
| Cost | Estimate GB/day by table and source; tune noisy streams | DCR transformations, usage reports, table plans | Compare forecast to measured bill and detection coverage |

## 2.4 Implementation sequence

**Preparation**
- [ ] Identify subscriptions, tenant boundaries and owner of each data source.
- [ ] Approve workspace region and access model.
- [ ] Establish an ingestion baseline and initial cost budget.
- [ ] Confirm requisite product plans, permissions and connector prerequisites.

**Deployment**
- [ ] Select or create a Log Analytics workspace and enable Microsoft Sentinel.
- [ ] Onboard Sentinel to the Microsoft Defender portal, following current product guidance.
- [ ] Install appropriate Content hub solutions.
- [ ] Enable essential connectors; validate ingestion before proceeding.
- [ ] Configure initial analytics rules against actual available tables.
- [ ] Define entity mapping, severity, incident grouping and triage instructions.
- [ ] Configure SOC workbooks and alert/incident ownership.
- [ ] Create approved automation rules and Logic Apps playbooks.

**Operationalization**
- [ ] Validate detection-to-incident-to-ticket-to-response workflow.
- [ ] Assign detection engineering and content-update ownership.
- [ ] Review connector health, schema drift and log latency.
- [ ] Tune noise, duplicate incidents, and expensive unneeded ingestion.
- [ ] Define retention and evidence-handling procedures.
- [ ] Schedule tabletop and purple-team validation exercises.

## 2.5 Mini lab: safe analytics validation

**Goal:** Demonstrate that expected telemetry is being collected before enabling a scheduled rule.

```kusto
// Illustrative query: inspect recent events if SigninLogs is ingested.
SigninLogs
| where TimeGenerated > ago(24h)
| summarize SignInCount=count() by ResultType
| order by SignInCount desc
```

**Lab verification:** Record the table name, connector status, first and latest event timestamps, observed query results, and any data gaps. Do not interpret missing results as proof of a healthy environment.

> **Screenshot placeholders:** `[Evidence 2A: Data connector status]` · `[Evidence 2B: Sample KQL output]` · `[Evidence 2C: Scheduled rule test]` · `[Evidence 2D: Incident triage]`.

---

# 3. Sentinel Workspace Architecture and Azure Lighthouse

## 3.1 Single workspace: preferred starting point, not a universal rule

Microsoft's workspace design guidance recommends **starting with one workspace** and adding workspaces only when justified. Centralized storage simplifies many queries and operations, but **does not guarantee lowest cost** for every organization.

**Choose a single workspace when:**
- A common region and tenant meet applicable data requirements.
- Security teams can apply sufficiently granular RBAC.
- Centralized correlation and operating simplicity are priorities.
- Separate billing and data-ownership boundaries are not mandatory.

**Benefits to explain:** simpler data collection design, fewer configurations, easier single-workspace KQL correlation and potentially better economics from consolidated usage.

**Risks to evaluate:** overbroad access, incompatible residency requirements, lack of separation between subsidiaries, ingestion management and single-workspace process concentration.

## 3.2 Multiple workspaces: defensible exceptions

**Consider separate workspaces when:**
1. Laws or contractual requirements dictate distinct data residency/geography.
2. Customer, affiliate or subsidiary ownership needs firm separation.
3. Different Microsoft Entra tenants must collect tenant-bound Microsoft SaaS logs.
4. Access restrictions cannot be satisfied at resource/table level.
5. Billing or delegated operational accountability requires separation.
6. Specific scale, operational, or business requirements outweigh consolidation benefits.

**Important nuance:** Different retention periods **alone** are generally not enough to require multiple workspaces because retention is configurable at table level. Similarly, consider resource-context or table-level access controls before multiplying workspaces just for RBAC.

| Architecture choice | Best fit | Cost / correlation tradeoff | Key validation |
|---|---|---|---|
| Single workspace | One tenant, aligned governance and region | Simpler operations and potentially consolidated billing benefits | Permissions, location, connector coverage |
| Per-region workspace | Jurisdictions with distinct residency duties | More management, cross-workspace queries | Legal requirements and data flows |
| Per-tenant/customer workspace | MSSP or separate business tenants | Customer isolation, more distributed content | Connector tenant requirements and delegation |
| Dedicated sensitive workspace | Strong data ownership or access boundary | Additional operational complexity | Whether table/resource RBAC can suffice |

## 3.3 Azure Lighthouse: MSSP operating model

**Fictional scenario:** An MSSP monitors three regulated customers. Each customer must retain ownership, costs, and residency of its own Sentinel workspace. The MSSP wants centralized analyst operations without replicating everything into its tenant.

**Recommended pattern:** customer-hosted Sentinel workspaces, delegated Azure access by **Azure Lighthouse**, least-privilege role assignments, and Microsoft Defender multitenant management where appropriate to the portal experience.

**Implementation actions**
1. Establish contractual scope and customer approval for tenant delegation.
2. Agree exact resource groups/subscriptions to delegate, and assigned roles.
3. Onboard delegated customer resources to Azure Lighthouse through approved templates/processes.
4. Ensure required Sentinel/Log Analytics providers and product prerequisites are satisfied.
5. Grant only the appropriate Sentinel Reader, Responder or Contributor rights as needed.
6. Verify an MSSP analyst can see **only** authorized customer workspaces.
7. Design standard incident classification, runbooks and customer-specific escalation.
8. Standardize queries and analytic content without accidentally exposing customer credentials or data.
9. Test customer offboarding and privilege removal.
10. Review Defender portal MSSP onboarding and any GDAP requirements for connector configuration.

**Critical limitation:** Azure Lighthouse describes Azure delegated-resource administration. It does **not** automatically grant every Microsoft 365 or Microsoft Defender cross-tenant permission. Microsoft documentation indicates that connector deployment in certain managed-workspace scenarios requires **GDAP in addition to Lighthouse**.

**Further caution:** cross-tenant **search jobs/restore** do not support Azure Lighthouse delegated access. Plan investigation access paths accordingly.

**Evangelist message:**
> “A centralized MSSP SOC does not require a centralized copy of every customer's raw security data. Azure Lighthouse can give appropriately delegated access while keeping regulated workspaces in the customer's environment.”

## 3.4 Governance and design decisions to document
- Workspace name, region, subscription, tenant and management group.
- Owner, escalation group and delegated third-party operators.
- Data source-to-workspace mapping and exception justification.
- Cross-workspace query requirements and limitations.
- Azure RBAC plus Defender unified RBAC role assignments where applicable.
- Content promotion workflow: dev/test/production or managed-as-code.
- Data processing, cross-border access, privacy and audit requirements.

**Evidence:** `[3A Workspace decision record]` `[3B Customer delegation screenshot]` `[3C RBAC testing matrix]` `[3D Tenant-isolation validation]`.

---

# 4. Log Table Plans, Data Tiers and Retention

## 4.1 Architect's key notes: use current terminology

The shorthand “Analytics / Basic / Archive logs” commonly appears in exam notes, but current documentation separates **table plans** from **retention states** and the **Defender portal data lake** experience.

| Dimension | What it means | Recommended use |
|---|---|---|
| **Analytics table plan** | High-performance queries and monitoring/analytics features | Frequent security detections and analyst investigation |
| **Basic table plan** | Lower-cost option for supported logs; query window is 30 days | Supplemental logs and troubleshooting where compatible |
| **Auxiliary table plan** | Low-touch, verbose logging with query economics/feature tradeoffs | High-volume records not required for real-time alerts |
| **Analytics retention state** | Interactive, near-real-time data access for Analytics plan | Operational detection period |
| **Long-term retention state** | Kept beyond analytics window; access method varies by plan | Investigation or compliance history |
| **Defender portal Analytics / Data Lake tiers** | Newer Sentinel/Defender table-management model | Review portal-specific eligibility, data tier and billing |

## 4.2 Retention facts to teach accurately

- **Not every Analytics table gets 90 days free.** Azure Monitor documentation says workspace tables generally default to **30 days**, with specified tables defaulting to **90 days**; billing and included retention depend on the product, offer and table.
- Analytics plan interactive retention can be configured up to **two years**; total retention can extend up to **12 years** in supported configurations.
- Basic plan data has a **30-day query window**; older retained data can be searched via **search jobs**, subject to limits.
- Current Basic and Auxiliary table queries support **full KQL** with stated scope/query-window restrictions. Therefore, “Basic = limited KQL syntax” is outdated as a blanket description.
- Auxiliary data may be queried over its configured total retention, with performance and other limitations.
- A “12-year archive” is **not** a promise of instant interactive access to all historical data.
- Microsoft documents a separate **Integrated Security Operations Center (ISOC)** included-retention benefit for eligible supported Defender data; avoid applying that entitlement to every Sentinel table.

## 4.3 Classify security data before choosing a tier

| Data class | Illustrative sources | Usage | Starting design recommendation |
|---|---|---|---|
| Primary threat-detection signals | Sign-in, incident, high-priority firewall, identity and endpoint signals | Scheduled rules / frequent hunting | Evaluate Analytics |
| Operational investigation signals | Application service troubleshooting, selected diagnostic events | Case-based investigation | Evaluate Basic if features support the use case |
| High-volume supplemental information | Verbose proxy or application debug records | Infrequent forensics and trends | Evaluate Auxiliary/Data Lake and supported retention |
| Regulated historical evidence | Approved auditable subset of relevant logs | Legally required searches | Set retention by legal requirement and test retrieval |

**No automatic tier downgrades:** First validate whether alerts, connectors, workbook queries, hunting and investigations still work after the change.

## 4.4 Practical design procedure
1. Inventory each source and table with owner and data sensitivity.
2. Determine the use case: continuous detection, troubleshooting, periodic hunting, or archival evidence.
3. Record estimated GB/day, daily variability and potential duplication.
4. Verify table eligibility for Analytics, Basic or Auxiliary and any Defender data tier.
5. Establish required interactive access and total retention separately.
6. Compare ingestion, query, data lake, search-job, restore, automation and other applicable costs.
7. Assess whether transformations could drop required forensic fields; approve data minimization intentionally.
8. Pilot the plan with representative data and real detection queries.
9. Configure table plan/retention only through currently supported management interface.
10. Confirm queries, alerting capabilities and cost reports; document the rollback strategy.

**Portal guidance:** For Defender-connected Sentinel deployments, use current **Microsoft Defender portal table-management** guidance. The newer **Setup & configuration → Data & connectors** experience is in preview and may differ by tenant or rollout. For an eligible Log Analytics workspace, table settings can also be reviewed in **Log Analytics workspaces → Tables** subject to documentation for the specific deployment mode.

### Sample validation KQL

```kusto
// Template for a known, ingested table. Replace SecurityEvent if unavailable.
SecurityEvent
| where TimeGenerated > ago(1d)
| summarize Records=count() by bin(TimeGenerated, 1h)
| order by TimeGenerated asc
```

**Check:** results exist, time bins are plausible, table is on the intended plan, and the scheduled detection feature supports the selected tier.

## 4.5 Commercial and governance considerations

| Cost driver | Architect's action |
|---|---|
| Daily ingestion (GB/day) | Profile volume by source, tenant and table |
| Workspace/commitment choice | Model consolidated versus separated billing |
| Query and scan charges | Estimate Basic/Auxiliary/Data Lake query patterns |
| Long-term data | Price total retention and retrieval workflow |
| Automation | Include Logic Apps and downstream API/service charges |
| SaaS/Defender entitlements | Check exact licensing and included-data terms |
| Variability | Define alert thresholds for unexpected log spikes |

**Evangelist message:**
> “The cheapest retention tier is not the best tier if an incident response team cannot retrieve the evidence it needs. Tiering is a security design decision and a commercial design decision.”

**Evidence:** `[4A Table plan inventory]` `[4B Retention approval matrix]` `[4C Cost forecast]` `[4D Historical retrieval test]`.

---

# 5. Microsoft Defender XDR and Sentinel Integration

## 5.1 Core architecture notes

Microsoft Defender XDR correlates signals among supported, licensed and enabled security services, including:

| Protection domain | Service | Key architect action |
|---|---|---|
| Endpoints | Defender for Endpoint | Validate onboarding, EDR coverage, action permissions and device groups |
| Email and collaboration | Defender for Office 365 | Review protection policies, investigation workflows and remediation authority |
| Hybrid identities | Defender for Identity | Verify sensor coverage, AD exposure visibility and identity alert handling |
| SaaS and cloud apps | Defender for Cloud Apps | Review app discovery, risky activity and session governance |
| Other correlated inputs | Supported Defender, Entra, Purview and cloud signals | Validate enabled licenses and documented integration scope |

**Important:** Using the unified Microsoft Defender portal does not mean every listed protection service is licensed, enabled or deployed.

## 5.2 Defender portal as the target SecOps experience

Microsoft documentation states that **after March 31, 2027**, Sentinel will no longer be supported through the Azure portal and will be available through the Microsoft Defender portal. Architects should plan migration, role permissions, incident operations and analyst training accordingly.

**Architect action plan**
- [ ] Inventory existing Azure-portal Sentinel processes and dependencies.
- [ ] Review current Defender portal onboarding prerequisites.
- [ ] Determine primary and secondary workspace layout where applicable.
- [ ] Evaluate portal feature differences and any preview limitations.
- [ ] Review Defender unified RBAC, Sentinel workspace roles and access scope.
- [ ] Rehearse incident, hunting, automation, workbooks and evidence workflows.
- [ ] Prepare updated SOC runbooks and operational communications.

## 5.3 Integrating Sentinel with Defender XDR

**Business requirement:** Correlate an identity compromise and endpoint activity with network/cloud evidence while avoiding duplicate investigation queues.

**Implementation checklist**
1. Confirm Defender services are deployed and security personnel have required permissions.
2. Ensure Sentinel workspace is onboarded to the Defender portal or follow the documented connector path for the deployment type.
3. Verify synchronization model and existing XDR connector state.
4. Test representative Defender incidents and related alerts in unified investigation views.
5. Confirm entity context, timestamps, incident ownership and lifecycle state.
6. Verify advanced hunting/event access and any data ingestion costs/limits relevant to the chosen mode.
7. Check for duplicate rules or duplicate ingestion when existing integrations are retained.
8. Validate response controls in a restricted test environment.
9. Update SOC runbooks and communication paths.

**Current connector nuance:** For Sentinel workspaces already onboarded to the Defender portal, official documentation says the Defender XDR connector is automatically enabled; avoid blindly repeating older manual-connector instructions.

**Incident synchronization nuance:** Microsoft documents bidirectional incident synchronization for the Azure portal integration pattern; the unified Defender portal places Sentinel and XDR workflows together. Test the actual tenant behavior instead of promising that every field, alert or lifecycle event is identical across all modes and configurations.

## 5.4 Detection and response design

**Recommended attack narrative for a controlled demonstration**
- A test user receives a simulated phishing email.
- A Defender product produces a sample alert in the lab environment.
- The incident shows supported linked identities, devices or email evidence.
- Sentinel or the unified portal adds authorized cloud/network context.
- An analyst follows a documented triage sequence.
- Any containment is simulated or explicitly authorized and reversible.

**SOC handling sequence**
1. Detect and open the incident.
2. Confirm affected entities, source reliability and severity.
3. Enrich with relevant identity, endpoint, email, network and cloud observations.
4. Determine scope, impact and required approvals.
5. Contain using approved product controls.
6. Preserve evidence and hand off for recovery.
7. Update analytics and prevention based on lessons learned.

## 5.5 Automation safety baseline
- Prefer **enrichment/routing** before destructive or business-disruptive workflows.
- Route critical account disablement, device isolation or application blocking through approved policy and business owner rules.
- Use service identities with least privilege and secure secrets.
- Provide an audit trail, owner and rollback path for every playbook.
- Protect automation from looping, rate limits, API failures and duplicate execution.
- Test incident closure states and ticket synchronization.

## 5.6 Zero Trust mapping

| Zero Trust principle | SecOps capability |
|---|---|
| Verify explicitly | Correlate identity, device, application and log context rather than trusting one signal |
| Use least privilege | Separate SOC analyst, responder, engineer and admin permissions |
| Assume breach | Hunt for lateral movement, validate detections, contain impact and test response |

**Evangelist message:**
> “Defender XDR supplies rich attack context across Microsoft protection domains. Sentinel extends detection and orchestration across the wider enterprise. Together, they support a more connected SOC, provided you validate your connectors, permissions and workflows.”

**Evidence:** `[5A Defender service coverage]` `[5B Incident correlation]` `[5C Synchronization test]` `[5D Playbook execution log]`.

---

# 6. Integrated Enterprise Financial Services Scenario

## 6.1 Fictional customer profile

**Customer:** Contoso Global Finance (illustrative only)  
**Environment:** Microsoft 365, hybrid Active Directory, Azure-hosted applications, selected third-party security tools, and two regulated subsidiary tenants.  
**Problem:** Analysts use fragmented consoles, receive repeated alerts, cannot correlate identity/network evidence quickly, and lack a defensible long-term retention policy.

## 6.2 Business and security objectives
- Establish a unified SOC operating model.
- Protect regulated locality and customer data boundaries.
- Correlate identity, endpoint, email and cloud alerts.
- Maintain auditable incident ownership and escalation.
- Reduce noisy ingestion while retaining investigation evidence.
- Give the MSSP delegated, revocable access only where approved.

## 6.3 Solution architecture recommendation

**Workspaces:** Start by assessing a central workspace for the main tenant and separate workspaces for subsidiary tenants subject to legal and connector boundaries. **Do not** centralize regulated raw logs without approved data-flow analysis.

**Telemetry:** Prioritize Entra sign-in/audit, Azure Activity, Defender XDR coverage and critical cloud/network logs. Add partner and custom logs only where the use case and retention design justify them.

**Operations:** Use Defender portal for unified workflows, Sentinel analytic content and automation, tickets for escalation, and Azure Lighthouse for delegated Azure administration where applicable.

**Data design:** Place alert-critical tables on a supported detection-capable plan; evaluate Basic/Auxiliary or Defender data lake choices for verbose secondary data. Allocate retention based on legal and investigation requirements.

## 6.4 Phased design and acceptance gates

| Phase | Key work | Gate/evidence |
|---|---|---|
| 1. Assess | SOC interviews, current SIEM audit, telemetry and cost baseline | Approved gap assessment |
| 2. Design | Workspace choice, data-flow map, permissions, tiering and use cases | Architecture review signoff |
| 3. Pilot | Onboard high-value connectors and enable core XDR sources | Successful data and incident tests |
| 4. Operationalize | Incident queue, playbooks, ticketing and response runbooks | Tabletop and audit trail |
| 5. Optimize | Tune rule fidelity, ingestion, retention and cost | KPI trend and budget report |
| 6. Scale | Extend subsidiaries and MSSP delegated workflows | Tenant isolation and offboarding test |

## 6.5 Architect's risks and mitigations

| Risk | Potential impact | Mitigation |
|---|---|---|
| Overcollection of verbose logs | Unexpected ingestion cost | Data classification, transformations, table plan evaluation |
| Multiple workspaces without an explicit purpose | Operational fragmentation | Written rationale and standardized content deployment |
| Excessive MSSP rights | Cross-customer exposure | Least-privilege delegation, access reviews, offboarding procedure |
| Automation with broad permissions | Business interruption | Human approval, test mode and rollback |
| False confidence in retention | Missing legal or incident evidence | Retrieval tests and table-level retention evidence |
| Duplicate/missing Defender incidents | Investigation inefficiency | Integration-mode review and representative testing |

**Evangelist executive summary:**
> “Our recommendation is not a ‘big bang’ SOC replacement. We begin with critical signals and a proven incident workflow, validate tenant boundaries, and then expand coverage by measurable risk and value.”

---

# 7. Security Architect Master Implementation Checklist

| Domain | Required action | Validation artifact |
|---|---|---|
| Strategy | Define SOC objectives, stakeholders and top attack scenarios | SOC charter |
| Architecture | Justify workspace and tenant model | Architecture decision record |
| Residency | Document location, cross-tenant access and exceptions | Data residency matrix |
| Access | Implement minimum SOC and delegated roles | RBAC assignment export |
| Telemetry | Inventory and prioritize logs | Source-to-use-case matrix |
| Detection | Create and tune supported analytics | Rule register and test results |
| Incident response | Define triage, owners, severity and escalation | Runbook and tabletop report |
| XDR | Validate product onboarding and incident context | Coverage and workflow screenshots |
| SOAR | Apply least-privilege, audited response automation | Playbook approval/version history |
| MSSP | Review Lighthouse, GDAP and multitenant requirements | Delegation and access test |
| Data economy | Choose plans and retention by value | Tier decision and cost model |
| Assurance | Test long-term retrieval and investigations | Evidence retrieval report |
| Governance | Review cost, permissions, drift and exceptions | Monthly SOC governance report |

### “Do not go live” conditions
- [ ] No assigned incident owner or emergency contact.
- [ ] High-priority detection rule cannot see its required table/data.
- [ ] Customer isolation or privileged access test failed.
- [ ] Destructive playbook lacks approval or testing.
- [ ] Log retention and recovery are unvalidated against obligations.
- [ ] No plan to monitor ingestion failures or cost spikes.

---

# 8. Security Evangelist Playbook

## 8.1 Discovery workshop essentials

**Workshop 1: SOC Maturity**  
Ask how analysts receive alerts, validate compromise, prioritize incidents and close investigations. Deliver a current-state process map and pain-point findings.

**Workshop 2: SIEM Workspace Design**  
Ask about tenant boundaries, sovereignty, regions, access, billing, volume and existing Log Analytics workspaces. Deliver a decision record and conceptual topology.

**Workshop 3: XDR Integration**  
Ask which Defender products are licensed/activated, whether sensors are healthy, and how incidents are handled. Deliver an integration and coverage matrix.

**Workshop 4: MSSP Security Operations**  
Ask about delegated privileges, contract boundaries, tenant onboarding, evidence access, SLAs and offboarding. Deliver a delegated-access design and operating model.

**Workshop 5: Cost and Retention**  
Ask which logs require immediate detection, which require occasional investigation and which have regulatory retention requirements. Deliver a tiering matrix and financial assumptions.

## 8.2 Demo storyboard for a customer presentation

| Step | What to show | What to say |
|---|---|---|
| 1 | Target architecture | “Each data flow exists for a defined threat or business requirement.” |
| 2 | Connector health | “An alert cannot exist reliably if the source is broken or delayed.” |
| 3 | KQL investigation | “We establish factual evidence before acting.” |
| 4 | XDR incident and linked alerts | “The unified investigation reveals related identity, email and endpoint context.” |
| 5 | Sentinel rule/use case | “We extend detection to other enterprise telemetry.” |
| 6 | Audit-friendly response | “Automation follows guardrails, role permissions and approval rules.” |
| 7 | Table plan/retention view | “We protect the evidence and intentionally manage the cost.” |
| 8 | KPI dashboard | “We measure operational outcomes, not just product deployment.” |

## 8.3 Audience-specific explanations

**CISO:** “We improve detection coverage and accountability while controlling regulatory exposure and operational spend.”

**SOC Manager:** “The priority is fewer unowned incidents, repeatable triage and reliable escalation.”

**Cloud Architect:** “The workspace and retention design must respect data flows, RBAC, sovereignty and workload architecture.”

**CFO / Procurement:** “Our cost model separates ingestion, queries, retention, automation and relevant subscriptions. We do not use ‘unlimited free logs’ as a design assumption.”

**MSSP leader:** “We can standardize analyst processes and content while maintaining customer-specific access and data boundaries.”

## 8.4 Objection-handling notes

- **“Why not use one workspace for everyone?”** Because tenant-bound connectors, residency, customer ownership and access boundaries may necessitate separation.
- **“Why not a workspace per subscription?”** Management and correlation complexity can increase; begin with one and split only for justified criteria.
- **“Does XDR replace all SIEM capabilities?”** No. Broad third-party and cloud data correlation, governance and SIEM/SOAR use cases may still require Sentinel.
- **“Can we keep everything at the cheapest tier?”** Not safely without validating detection/query feature compatibility and historical retrieval.
- **“Is Azure Lighthouse enough to manage all Microsoft 365 workloads?”** No. Validate Defender portal multitenant and GDAP-specific prerequisites separately.
- **“Does enabling automation mean fully autonomous response?”** No. Approval and least-privilege controls should govern high-impact actions.

---

# 9. Security KPIs, Testing and Evidence

*Suggested measurement categories, not universal Microsoft targets.* Establish a baseline and set targets according to business risk and SOC capacity.

| KPI | Measurement approach | Evidence |
|---|---|---|
| Critical source coverage | Available/required approved sources | Connector inventory |
| Source liveliness | Last event time and connector health | Ingestion status report |
| Detection coverage | Validated attack scenarios / prioritized scenarios | Use-case test matrix |
| Mean time to detect | Event to validated detection | Case timeline |
| Mean time to respond | Validated incident to approved containment | Case timeline and audit record |
| Alert quality | Triaged actionable alerts / reviewed alerts | Tuning register |
| False-positive burden | Alerts resolved as benign by reason | Analyst review report |
| Automation reliability | Successful / attempted workflows, failed actions | Logic Apps run history |
| Access governance | Reviewed entitled SOC roles / roles in scope | Access review sheet |
| Data retention compliance | Tables with approved policy / evaluated tables | Retention policy export |
| Data cost trend | Ingestion and retrieval spend versus forecast | Azure cost report |
| MSSP isolation | Successful least-privilege and offboarding checks | Isolation test report |

### Evidence checklist for GitHub portfolio
- [ ] Anonymized architecture decision and diagram.
- [ ] Source inventory with regulated fields redacted.
- [ ] KQL query and expected test results.
- [ ] Analytics rule screenshot (avoid real customer data).
- [ ] Unified XDR/Sentinel incident test screenshot.
- [ ] Automation run showing manual approval or benign action.
- [ ] Table retention/tier configuration sample.
- [ ] Workspace RBAC and delegated-access test result.
- [ ] Cost estimation assumptions.
- [ ] Executive-ready lessons learned.

> **Privacy rule:** Never publish real tenant IDs, customer names, secrets, full unredacted incident records, personally identifiable information or internal URLs in a public portfolio.

---

# 10. Architecture Deliverables

## Strategy and design
1. Security Operations Modernization Strategy
2. Current-State SOC Capability Assessment
3. Target-State SIEM/XDR/SOAR Architecture
4. Sentinel Workspace Decision Record
5. Security Data and Trust-Boundary Diagram
6. SOC Operating Model and RACI
7. Requirements Traceability Matrix
8. Threat Detection Use-Case Backlog

## Technical architecture
9. Connector and Telemetry Inventory
10. Data Source-to-Detection Mapping
11. KQL and Analytics Rule Catalog
12. Entity and Incident Correlation Design
13. Microsoft Defender XDR Integration Design
14. MSSP/Azure Lighthouse Delegation Model
15. Unified RBAC and Privileged Access Matrix
16. Sentinel Table Plan and Retention Matrix
17. Threat Hunting Guide
18. Automation / Logic Apps Playbook Specification
19. Incident Response and Escalation Runbooks
20. SOC Workbooks and Reporting Design

## Assurance and governance
21. Data Residency and Data Processing Assessment
22. Cost and Licensing Assumptions Register
23. Detection and Connector Test Plan
24. Automation Safety/Approval Design
25. Sample Incident Investigation Evidence Pack
26. Table Retention and Retrieval Test Report
27. Onboarding and Offboarding Checklist
28. Monthly SOC KPI Dashboard
29. Security Risk and Exception Register
30. Executive Security Evangelist Workshop Deck

---

# 11. SC-100 Scenario-Based Interpretation

### Scenario A: A customer demands a single global SOC but is subject to local residency rules.
**Recommended reasoning:** Evaluate separate regional/tenant Sentinel workspaces with approved centralized operation; do not assume cross-region raw-data consolidation is acceptable. Document legal boundaries, data-flow exceptions and RBAC.

### Scenario B: A company has ten subscriptions but one tenant and one unified security team.
**Recommended reasoning:** Start with a single workspace hypothesis. Do not automatically deploy ten workspaces; evaluate ownership, location, connectors, billing and access needs.

### Scenario C: An MSSP monitors separate customer tenants.
**Recommended reasoning:** Customer-owned workspaces and delegated access via Azure Lighthouse where applicable; also assess Defender multitenant and GDAP requirements. Validate customer isolation and incident escalation.

### Scenario D: Expensive verbose logs are ingested, but the SOC rarely searches them.
**Recommended reasoning:** Evaluate suitable Basic/Auxiliary or Data Lake tier options; confirm supported tables, detection incompatibilities, retention and query charges before changes.

### Scenario E: A phishing alert involves a risky device and suspicious sign-in.
**Recommended reasoning:** Use Defender XDR for correlated supported signals, Sentinel for broader telemetry analytics and governed SOAR, and verify unified incident behavior.

### Scenario F: The enterprise expects 90 days of free Analytics retention for every data source.
**Recommended reasoning:** Reject the blanket premise. Confirm the specific table, product model, included retention and current pricing. Distinguish 30-day defaults from 90-day exceptions and eligible ISOC Defender benefits.

### Scenario G: A customer wishes to keep using Azure-portal Sentinel indefinitely.
**Recommended reasoning:** Include transition planning to Microsoft Defender portal based on Microsoft's stated support cutoff after **March 31, 2027**.

**Exam memory hook:**
**Strategy → Workspace → Telemetry → Detection → Correlation → Investigation → Response → Retention → Optimization**.

---

# 12. Mermaid Architecture and Process Diagrams

## 12.1 Unified SecOps reference architecture

```mermaid
flowchart TB
    E[Endpoints and Devices] --> X[Microsoft Defender XDR]
    M[Email and Collaboration] --> X
    I[Hybrid Identity] --> X
    C[Cloud Apps] --> X
    A[Azure and Third-Party Sources] --> S[Microsoft Sentinel Workspace]
    N[Network and On-Prem Logs] --> S
    X --> P[Microsoft Defender Portal]
    S --> P
    P --> H[Analysts: Incidents and Hunting]
    H --> R[Approved SOAR and Response]
    R --> G[Audit and Continuous Improvement]
```

## 12.2 Single versus multiple workspaces

```mermaid
flowchart TB
    D{Does one tenant and region satisfy constraints?}
    D -->|Yes| R{Can access and ownership be governed together?}
    D -->|No| M[Evaluate multiple regional or tenant workspaces]
    R -->|Yes| O[Start with one Sentinel workspace]
    R -->|No| M
    O --> V[Validate cost, correlation and data connectors]
    M --> V
    V --> C[Document architecture decision and exceptions]
```

## 12.3 MSSP Azure Lighthouse delegation model

```mermaid
flowchart TB
    SOC[MSSP SOC and Managing Tenant]
    L[Azure Lighthouse Delegated Azure Access]
    SOC --> L
    L --> CA[Customer A Tenant: Sentinel Workspace]
    L --> CB[Customer B Tenant: Sentinel Workspace]
    L --> CC[Customer C Tenant: Sentinel Workspace]
    CA --> DA[Customer A Owns Data and Billing]
    CB --> DB[Customer B Owns Data and Billing]
    CC --> DC[Customer C Owns Data and Billing]
    SOC --> P[Separate Defender Multitenant / GDAP Requirements]
```

## 12.4 Detection-to-response and cost governance lifecycle

```mermaid
flowchart LR
    Q[Risk and Use-Case Definition] --> T[Source and Table Plan]
    T --> D[Data Ingestion and Health]
    D --> K[KQL and XDR Correlation]
    K --> I[Incident Triage]
    I --> A{Approved response?}
    A -->|Yes| P[Controlled Playbook or Human Action]
    A -->|No| H[Human Review]
    P --> E[Evidence and Lessons Learned]
    H --> E
    E --> O[Detection, Retention and Cost Optimization]
    O --> Q
```

> These Mermaid diagrams are conceptual teaching assets; they do not depict every required connector, data transfer or service trust relationship.

---

# 13. Official Microsoft Learning References

| Subject | Microsoft documentation |
|---|---|
| Combined SIEM/XDR use case | [Incident response with XDR and integrated SIEM](https://learn.microsoft.com/en-us/security/zero-trust/siem-xdr-overview) |
| Sentinel workspace design | [Prepare for multiple workspaces and tenants](https://learn.microsoft.com/en-us/azure/sentinel/prepare-multiple-workspaces) |
| Log Analytics workspace strategy | [Design a Log Analytics workspace architecture](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/workspace-design) |
| Azure Lighthouse management | [Manage Microsoft Sentinel workspaces at scale](https://learn.microsoft.com/en-us/azure/lighthouse/how-to/manage-sentinel-workspaces) |
| MSSP prerequisites and GDAP note | [Manage multiple tenants as an MSSP](https://learn.microsoft.com/en-us/azure/sentinel/multiple-tenants-service-providers) |
| XDR and Sentinel integration | [Defender XDR integration with Microsoft Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration) |
| Move to Defender portal | [Connect Microsoft Sentinel to the Defender portal](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-sentinel-onboard) |
| Defender XDR architecture | [What is Microsoft Defender XDR?](https://learn.microsoft.com/en-us/defender-xdr/microsoft-365-defender) |
| Sentinel analytics | [Create scheduled analytics rules](https://learn.microsoft.com/en-us/azure/sentinel/create-analytics-rules) |
| SOAR | [Automation rules and playbooks](https://learn.microsoft.com/en-us/azure/sentinel/automation/automation) |
| Sentinel table tiers | [Manage tables, tiers, and retention in Sentinel](https://learn.microsoft.com/en-us/azure/sentinel/manage-table-tiers-retention) |
| Azure Monitor table plans | [Configure a table plan](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/logs-table-plans) |
| Query Basic and Auxiliary | [Query data in Basic and Auxiliary tables](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/basic-logs-query) |
| Data retention | [Manage data retention in a workspace](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/data-retention-configure) |
| Historical log retrieval | [Search jobs](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/search-jobs) |
| Costs and pricing | [Microsoft Sentinel billing guidance](https://learn.microsoft.com/en-us/azure/sentinel/billing) |
| ISOC included-data retention | [ISOC table tiers, retention and eligibility](https://learn.microsoft.com/en-us/azure/sentinel/manage-table-tiers-retention-isoc) |

**Architecture update notes (documentation reviewed December 2026):**
- Microsoft documentation lists the Sentinel Azure portal support transition after **March 31, 2027**.
- Table plans include **Analytics, Basic and Auxiliary** in Azure Monitor, while the newer Defender portal presents additional **Analytics / Data Lake** management terminology.
- The statement “90 days free for every Analytics log” is inaccurate in general.
- Basic/Auxiliary currently support full KQL subject to specific query restrictions; not every detection capability or API is compatible.
- **Do not confuse** Defender XDR incident integration with unrestricted cross-tenant administration through Azure Lighthouse.

---

# 14. Final Security Evangelist Message

## Four practical questions for every SecOps customer

| Topic | Question to ask |
|---|---|
| Microsoft Sentinel | Which threats must we detect using telemetry from the whole estate? |
| Workspace and tenancy | Where must security data live, and who may administer or inspect it? |
| Tables and retention | Which events need rapid detection versus occasional historical retrieval? |
| Defender XDR | How will analysts correlate supported signals and take safe, accountable action? |

### Architect's responsibility

**Business risks → Threat scenarios → Data architecture → Microsoft technology selection → Detection engineering → Controlled response → Evidence management → Continuous improvement.**

### Evangelist's responsibility

Demonstrate more than product features:
1. **Explain** how SIEM, XDR and SOAR differ and complement one another.
2. **Ask** discovery questions before proposing a workspace architecture.
3. **Demonstrate** telemetry validation, a representative incident and documented triage.
4. **Make tradeoffs visible** for residency, RBAC, retention, licensing and cost.
5. **Prove** control effectiveness using safe tests and evidence.
6. **Communicate** realistic business outcomes and clear next steps.

> **Final message:** “A modern SOC is not a collection of dashboards. It is a measurable security capability that brings together visibility, context, disciplined response and reliable evidence across the enterprise.”

---

**Suggested GitHub location:** `SC100-Architecture/Security-Operations-SecOps-SIEM-XDR/README.md`  
**Prepared for:** Microsoft Security Architect · SC-100 · Microsoft Security Evangelist portfolio  
**Disclaimer:** This is an architectural learning and demonstration guide. Confirm SKU entitlements, portal functionality, supported query capabilities, regulatory obligations and current Microsoft Learn guidance before customer implementation.
