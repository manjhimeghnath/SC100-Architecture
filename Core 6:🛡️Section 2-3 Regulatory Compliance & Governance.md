# 🛡️ Regulatory Compliance & Governance
## Comprehensive Implementation Guide for a Microsoft Cybersecurity Architect & Security Evangelist
**Aligned with SC-100 | Microsoft Purview | Azure Policy | Zero Trust | Security Governance | Regulatory Assurance**

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, Compliance & Risk Leaders, Cloud Architects, Data Protection Specialists, Auditors and Security Evangelists  
**Purpose:** Customer solutioning guide, architecture checklist, lab/evidence plan, executive workshop playbook and SC-100 study reference.

> **Scope:** All customer scenarios are fictional. Licensing, supported locations, jurisdictional obligations and service features must be validated before implementing customer controls. This guide is not a legal opinion or certification of compliance.

---

## 📑 Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Microsoft Purview Compliance Manager](#2-microsoft-purview-compliance-manager)
3. [Microsoft Purview Sensitivity Labels](#3-microsoft-purview-sensitivity-labels)
4. [Microsoft Purview Data Loss Prevention (DLP)](#4-microsoft-purview-data-loss-prevention-dlp)
5. [Azure Policy for Cloud Governance](#5-azure-policy-for-cloud-governance)
6. [Integrated Enterprise Financial Services Scenario](#6-integrated-enterprise-financial-services-scenario)
7. [Security Architect Master Implementation Checklist](#7-security-architect-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security KPIs, Validation and Evidence](#9-security-kpis-validation-and-evidence)
10. [Architecture Deliverables](#10-architecture-deliverables)
11. [SC-100 Scenario-Based Interpretation](#11-sc-100-scenario-based-interpretation)
12. [Mermaid Architecture and Process Diagrams](#12-mermaid-architecture-and-process-diagrams)
13. [Official Microsoft Learning References](#13-official-microsoft-learning-references)
14. [Final Security Evangelist Message](#14-final-security-evangelist-message)

---

# 1. Executive Summary

## 1.1 Why compliance requires architecture, not just dashboards

Every regulated enterprise must translate legal, contractual and internal governance obligations into reliable technical controls, accountable human processes and independently verifiable evidence. The architect must distinguish **policies, operational control effectiveness and audit assurance** rather than treating them as interchangeable.

| Platform / capability | Primary purpose | Architect responsibility | Evangelist message |
|---|---|---|---|
| **Purview Compliance Manager** | Track risk-based improvement actions and assessments against selected standards | Map obligations to accountable technical and organizational actions | A score is a management indicator, not a certificate of compliance |
| **Purview sensitivity labels** | Classify and protect supported information assets | Build a data taxonomy, protection settings and publication model | Protect the information wherever supported, not only its storage location |
| **Purview DLP** | Detect and control specified sensitive-data sharing/handling activity | Define locations, sensitive information, conditions, actions and exceptions | Prevent risky sharing in ways that users and investigators can understand |
| **Azure Policy** | Audit, deny and remediate Azure resource configurations at scale | Design initiatives, assignments, effects, exclusions and remediation | Governance should be built into provisioning, not left to manual reviews |
| **Defender for Cloud integration** | Assess cloud-security and regulatory posture | Reconcile cloud control findings with compliance programs | Cloud posture findings become one input to enterprise assurance |

## 1.2 Important framework distinctions

- **Regulation / standard:** GDPR, ISO/IEC 27001, HIPAA or NIST guidance establishes distinct obligations or control expectations. Applicable clauses depend on the customer's jurisdiction, sector, role and scope.
- **Compliance Manager assessment:** Tracks improvement actions and evidence; it **does not certify legal/regulatory compliance**.
- **Sensitivity label:** Classification plus configured item/container protection; labels alone are not a complete leakage-prevention system.
- **DLP rule:** Detects matching data/activity at supported locations and applies actions like audit, warn or block, where available.
- **Azure Policy:** Azure-resource governance engine; it does not govern every Microsoft 365 data action or replace Purview DLP.
- **Security baseline vs formal audit:** Passing automated technical checks cannot demonstrate all policy, training, contractual and procedural controls.

## 1.3 Security and business outcomes

1. Identify regulated information and the control owners responsible for it.
2. Link high-risk obligations to measurable protection controls.
3. Reduce accidental sharing and inappropriate external exposure.
4. Prevent insecure Azure resource configurations before deployment.
5. Close governance exceptions through a documented remediation lifecycle.
6. Collect credible evidence for management and independent audits.
7. Demonstrate risk reduction to CISO, legal, privacy and business stakeholders.

> **Executive message:** “Compliance becomes sustainable when business requirements translate into technical controls, responsible owners, tested outcomes and retrievable evidence.”

---

# 2. Microsoft Purview Compliance Manager

## 2.1 Core notes

**Microsoft Purview Compliance Manager** provides assessment templates, control mappings, improvement actions, implementation/test workflows, evidence tracking and a risk-based **compliance score**. Template availability and features depend on licensing and deployment environment.

**Critical interpretation:** The score measures progress against improvement actions, not a legal determination or certification. Controls may involve Microsoft-managed, customer-managed and shared-responsibility activities. Always validate the scope and tests.

## 2.2 Discovery questions

1. Which laws, standards and contracts are actually applicable, and who interprets them?
2. Which business processes and data types are in regulated scope?
3. What has already been certified or audited, and what evidence is missing?
4. Which obligations are technical, organizational, contractual or legal?
5. Who owns each corrective action and approves completion evidence?
6. Are there existing GRC platforms, risk assessment registers or audit processes?
7. How frequently must controls be tested and exceptions reviewed?
8. Which Microsoft 365, Azure and multicloud services are included?

## 2.3 Solutioning actions and architecture checklist

- [ ] Identify in-scope entities, jurisdictions, workloads and record categories.
- [ ] Confirm legal/compliance owner approval of selected regulatory mapping.
- [ ] Establish an assessment baseline and select available templates.
- [ ] Map obligations to technical, procedural and shared controls.
- [ ] Assign improvement actions to named business/IT owners.
- [ ] Distinguish automatic evidence from manually uploaded evidence.
- [ ] Capture control implementation detail, test date and test owner.
- [ ] Prioritize by exposure, criticality, contractual duty and audit finding.
- [ ] Define exception acceptance, compensating control and expiry.
- [ ] Export assessment results and maintain an external audit trail where required.
- [ ] Review the scoring trend and verify actual control effectiveness.

## 2.4 Example regulation-to-control mapping

*The following is an illustrative architecture planning matrix, not an authoritative mapping of individual legal articles or certification clauses.*

| Relevant domain | Possible operational objective | Example Microsoft implementation | Evidence |
|---|---|---|---|
| GDPR-related privacy obligations | Limit inappropriate access and sharing of personal data | Purview labels, DLP, Entra access rules, data lifecycle controls | Data classification, sharing policy tests |
| ISO/IEC 27001-style ISMS controls | Show repeatable control operation and risk treatment | Compliance Manager improvement action + Azure Policy governance | Risk register, test record and management review |
| HIPAA-related protection requirements | Protect regulated health information and audit handling | Supported DLP/SIT rules, labels, logging and access controls | DLP activity, access review and procedural evidence |
| NIST risk/control guidance | Assess vs selected NIST framework profile/control catalog | Assessment template, cloud posture controls and incident governance | Control matrix, validation and remediation |

**Best practice:** Do not accept a regulation mapping just because a template references the standard. Verify each relevant clause with qualified compliance/legal staff.

## 2.5 Implementation workflow

1. Open **Microsoft Purview portal** and identify **Compliance Manager**.
2. Review initial compliance score and Microsoft 365 data-protection baseline.
3. Select the applicable **assessment template**, confirming licensing.
4. Set assessment scope and link control actions to owners.
5. Review improvement actions, implementation guidance and testing status.
6. Upload or attach authorized evidence, notes and ownership decisions.
7. Validate status changes against actual configurations and business process tests.
8. Analyze overdue, high-risk and unowned items.
9. Export the allowed reports and review them with audit and legal teams.
10. Retest changed controls, and keep evidence under governed retention.

### Fictional customer scenario

A financial institution reports a rising compliance score, but the auditor cannot find proof that staff are blocked from externally sharing customer records.

**Solution:** Separate score progress from verified outcomes. Implement and test Purview DLP, designate control owner, retain redacted event results, and update the matching improvement action with credible evidence.

### Evangelist speaking notes

> “Compliance Manager helps coordinate where we are and what remains to be performed. It does not declare that the customer has fulfilled every legal obligation. Evidence and accountable human review are indispensable.”

**Screenshot/evidence placeholders:** `[2A Assessment overview]` `[2B Improvement action ownership]` `[2C Test record]` `[2D Evidence register]` `[2E Remediation status]`.

---

# 3. Microsoft Purview Sensitivity Labels

## 3.1 Core notes and supported protection models

Sensitivity labels can classify files and emails and, when appropriately configured and supported, apply **encryption** and **content markings** such as watermarks, headers or footers. Labels can also configure protection settings for supported **containers** such as Teams, Microsoft 365 groups and SharePoint sites.

**Important distinction:** A **container-level label does not automatically label or encrypt every file inside it**. Item-level policy, SharePoint/OneDrive configuration and supported auto/default labeling must be considered separately.

**Azure data-asset nuance:** Microsoft documents expansion of labeling to certain Azure/data-governance assets, but feature availability, preview/GA state and enforcement differ by asset type. Do not assume every Azure SQL database, storage blob or schema will honor Office-file encryption/watermark behavior.

## 3.2 Design a classification taxonomy

| Example label | Business meaning | Illustrative protection |
|---|---|---|
| **Public** | Approved for public disclosure | Management classification; minimal restrictions |
| **General / Internal** | Routine company information | Internal sharing defaults and user guidance |
| **Confidential** | Sensitive business, customer or employee information | Restrict external access; optional encryption/markings |
| **Highly Confidential** | Restricted regulated data and critical intellectual property | Strong access restrictions, encryption where supported, monitoring and exception approval |

**Do not over-label:** The taxonomy must be understandable to users and map to real business value; confirm whether encryption interferes with coauthoring, external collaboration, automation or eDiscovery processes.

## 3.3 Solution architecture practices

1. Build a data inventory with information owners and processing locations.
2. Agree classification levels and examples with legal/privacy and business teams.
3. Map each class to justified content protection, sharing restrictions and retention policies.
4. Separate **file/email labels** from **site/group/container labels**.
5. Identify workloads supporting each label setting and encryption capability.
6. Design label publishing policies and assigned user groups.
7. Pilot manual labeling; evaluate recommended/automatic labeling where licensed.
8. Test external recipient access, offline rights and user experience.
9. Validate integration with DLP, audit and sensitive-asset discovery.
10. Train employees using recognizable examples and exception workflow.

## 3.4 Implementation checklist

- [ ] Verify supported Purview licensing, admin roles and tenant prerequisites.
- [ ] Define the sensitivity label hierarchy and scoped description/tooltips.
- [ ] Configure appropriate encryption rights and content markings for supported items.
- [ ] Design publication for a small pilot population before company-wide rollout.
- [ ] Enable supported SharePoint/OneDrive labeling prerequisites where necessary.
- [ ] Define container settings such as privacy, external sharing and unmanaged-device restrictions.
- [ ] Validate Conditional Access dependency for label-based site restrictions.
- [ ] Test Office clients, browser collaboration and guest access.
- [ ] Plan exception handling, labeling analytics and changes to existing content.
- [ ] Review label impact on applications, service accounts and workflows.

## 3.5 Scenario: confidential board documents

**Problem:** A board report containing acquisition financials is forwarded outside the organization, and its SharePoint team site permits broadly scoped guest collaboration.

**Solutioning:** Apply an appropriately published **Highly Confidential** item label with encryption and permitted recipients, and a compatible **container label** controlling site sharing and access. Validate both protection strategies independently. Add DLP for attempted data movement not fully addressed by encryption alone.

**Tools:** Microsoft Purview Information Protection, Entra ID, SharePoint/OneDrive, supported Microsoft 365 apps, DLP and audit.

## 3.6 Testing and acceptance

| Validation | Expected evidence |
|---|---|
| Labeled Office file | Visible label in a supported client |
| Encryption | Unauthorized test recipient cannot access content |
| Watermark/header | Markings appear on supported item/client |
| Container restrictions | Correct SharePoint/Teams external sharing and privacy behavior |
| File in labeled site | Item protection evaluated separately, not presumed inherited |
| Guest collaboration | Approved guests can use only intended scope |
| Revocation/exception | Controlled business process and audit trail |

**Evangelist message:**
> “Labels give information a business-defined identity. Protection happens only when the matching policy is correctly configured, supported by the workload and tested in actual collaboration scenarios.”

**Evidence:** `[3A Label taxonomy]` `[3B Publication policy]` `[3C Encryption test]` `[3D Container setup]` `[3E User guide]`.

---

# 4. Microsoft Purview Data Loss Prevention (DLP)

## 4.1 Core purpose

Microsoft Purview DLP defines policies to **identify**, **monitor** and **protect** designated sensitive information against inappropriate handling or sharing. Supported locations include **Exchange, SharePoint, OneDrive, Teams chats/channels and endpoints**, with varied actions, prerequisites and licensing by location.

**Important nuance:** A Teams **message** DLP use case and a Teams **file** DLP use case are not identical: shared documents generally rely on their SharePoint/OneDrive storage locations for file DLP protection. Always test the precise channel/message/attachment scenario.

## 4.2 Customer discovery questions

1. Which sensitive information types are highest risk (customer ID, banking records, health records, intellectual property)?
2. Which sharing channels and devices are in scope?
3. Which operations must be blocked versus warned or audited?
4. Do sanctioned partner disclosures need a documented override?
5. How should incident triage and escalation be assigned?
6. Can the customer tolerate false positives and what productivity impact is acceptable?
7. Are endpoints fully onboarded for the expected DLP capabilities?
8. Are support, notice, labor privacy and employee monitoring obligations covered?

## 4.3 Core technology options

| Control dimension | Supported design pattern | Architect's concern |
|---|---|---|
| Sensitive information recognition | Built-in/custom sensitive information types, labels, supported classifiers | Accuracy, confidence, false positives |
| Exchange DLP | Detect sensitive email/attachments and apply policy actions | Internal/external recipient scope; encryption interaction |
| SharePoint/OneDrive DLP | Assess supported documents and sharing actions | Site/account scope and files in Teams |
| Teams DLP | Control selected sensitive chat/channel messages | Message vs attachment differences; collaboration boundaries |
| Endpoint DLP | Monitor/control supported file actions (USB, clipboard, printing, upload) | Device onboarding, OS and browser compatibility |
| Incident and education | Policy tips, rules, incidents/activity explorer | User experience, investigator permissions, retention |
| Advanced/other locations | Supported cloud apps, browsers or specialized data platforms | Plan/license and version-specific behavior |

## 4.4 Implementation checklist

- [ ] Establish clear DLP intent statements per sensitive data category.
- [ ] Define locations and target groups with minimal unnecessary scope.
- [ ] Choose built-in or custom sensitive information types and sensitivity labels as conditions.
- [ ] Set occurrence thresholds/confidence as appropriate and test with harmless synthetic samples.
- [ ] Map rules to **audit**, **notify**, **block**, or **override** choices where supported.
- [ ] Configure policy tips and appropriate escalation channels.
- [ ] Begin with simulation/monitoring per current Purview deployment guidance.
- [ ] Review false positives, user experience and investigation samples.
- [ ] Pilot enforcement on a controlled user/data group.
- [ ] Expand only when detection and business workflows are validated.
- [ ] Set incident ownership, exception handling and post-implementation reviews.

## 4.5 Typical DLP scenarios

### Scenario A: external banking-data email
A user attempts to send a sample file containing simulated customer account information to an external address.

**Architecture:** Exchange DLP policy combining an approved sensitive information type and external recipient conditions; test warn/block/report behavior using synthetic content only.

### Scenario B: sensitive information in Teams
An employee posts fictitious sensitive client records in a Teams chat with an external participant.

**Architecture:** Teams message DLP for the message scenario. For file attachments, validate SharePoint/OneDrive DLP policies and corresponding sharing controls.

### Scenario C: unmanaged removable storage
A managed Windows device tries to copy a fictional confidential document to a removable drive.

**Architecture:** Endpoint DLP policy where supported, with proper device onboarding, role permissions, auditing and a controlled business exception.

## 4.6 Testing matrix

| Test | Expected result | Evidence |
|---|---|---|
| Labeled internal email | Allowed if policy permits | Message and audit result |
| Sensitive external email | Action matches rule (warn/block) | Policy match and user tip |
| Teams chat containing synthetic sensitive identifier | Supported message rule triggers | DLP alert/event |
| Sensitive Teams attachment | SharePoint/OneDrive policy assessed | Sharing test |
| Confidential endpoint file to USB | Expected audit or block | Device activity evidence |
| Approved override | Justification captured where supported | Exception record |
| False positive sample | Tuned rule avoids undue blocking | Test and policy revision |

**Evangelist message:**
> “DLP works when it is risk-based, explainable and validated. We should warn and educate where possible, block where necessary, and document legitimate exceptions without undermining policy.”

**Evidence:** `[4A DLP intent and scope]` `[4B Simulation result]` `[4C Teams/email test]` `[4D Endpoint test]` `[4E Incident and override]`.

---

# 5. Azure Policy for Cloud Governance

## 5.1 Core architect notes

Azure Policy evaluates Azure resources against policy definitions. Organizations assign individual definitions or **initiatives** (collections of policies) at supported Azure scopes, such as **management groups, subscriptions and resource groups**, subject to exclusions and policy behavior.

**Core distinction:** Azure Policy is about **Azure Resource Manager resource compliance**. Entra authentication governance and Microsoft 365 document DLP are separate protection planes.

## 5.2 Five classic effects: what they actually do

| Effect | Primary purpose | Practical example | Architect's caution |
|---|---|---|---|
| **Audit** | Mark matching noncompliant resources / generate audit information | Report storage accounts permitting public access | Audit does not prevent deployment |
| **Deny** | Reject nonconforming create/update requests | Block deployment into unauthorized regions | Can interrupt app or platform operations |
| **Append** | Add requested resource properties/fields where supported | Append a required property during provisioning | Validate Resource Manager mode and supported aliases |
| **DeployIfNotExists (DINE)** | Initiate a related deployment when required resource/configuration is absent | Deploy diagnostic settings/extension when supported | Requires correct managed identity permissions and remediation handling |
| **Modify** | Change supported request properties; assist existing resource remediation | Add/alter required tags through supported aliases | Check patch semantics, role definitions and modify compatibility |

**Additional supported effects:** Azure Policy documentation also lists `auditIfNotExists`, `denyAction`, `disabled`, `manual` and others. Do not reduce the platform to only the five shown above.

**Design truth:** `deny` normally blocks new/updated requests; it does **not automatically repair existing noncompliant resources**. DINE and Modify need appropriate remediation design, identities and operational testing.

## 5.3 Governance operating model

**Define hierarchy**
1. Establish cloud governance principles and a management-group structure.
2. Identify platform/security subscription responsibilities.
3. Decide which standards should inherit from management groups.
4. Constrain narrowly scoped exceptions and owner responsibilities.
5. Create policy assignments and initiatives using version control.
6. Define impact testing, remediation, rollback and change approvals.

**Common Azure controls**
- Allowed regions and resource types.
- Mandatory cost center/data owner tags.
- Restriction of exposed network endpoints where supported.
- Encryption/configuration settings for in-scope resource types.
- Diagnostic logging and monitoring requirements.
- Secure storage/network configurations.
- Baseline security assessments and approved exceptions.

## 5.4 Implementation sequence

- [ ] Inventory management groups, subscriptions, environments and resource owners.
- [ ] Identify desired standards and overlapping policy assignments.
- [ ] Reuse supported built-in policy definitions where fit-for-purpose.
- [ ] Group related definitions in initiatives with appropriate parameters.
- [ ] Define the assignment scope, not-scope exclusions and enforcement mode.
- [ ] Start non-disruptive testing in a lower-risk environment.
- [ ] For policies supporting effects, use audit-style evaluation prior to Deny/Modify/DINE.
- [ ] Compare compliant and expected-noncompliant resources; investigate false positives.
- [ ] Confirm assigned managed identity and least-privilege role for remediation effects.
- [ ] Test the policy against realistic resource deployment pipelines.
- [ ] Apply progressive rollout with approved enforcement changes.
- [ ] Run required remediation tasks for existing resources where supported.
- [ ] Review compliance results and maintain exception records.

## 5.5 Safe deployment and remediation best practices

- Use **policy-as-code** with Bicep, Terraform or approved delivery methods to maintain reviewable changes.
- Keep an architecture decision record for broad-scoped or disruptive policies.
- Evaluate **audit vs deny** behavior independently.
- Use **ARM what-if** when reviewing relevant DINE deployments or infrastructure changes.
- Avoid assigning untested Deny policies tenant-wide or to production-critical subscriptions.
- Review conflicts across inherited policies and overlapping scopes.
- Ensure required remediation permissions do not become excessive administrative privilege.
- Verify policy compliance refresh and actual resource behavior, not just assignment success.
- Put approved exemptions on a time-bound review cycle where possible.

## 5.6 Fictional customer scenario

A regulated bank enforces approved Azure regions and requires diagnostic logs on specified storage resources. A developer creates an account in a prohibited location and another account lacks logging.

**Solutioning:** Use a **Deny** policy for disallowed deployment regions after testing; use a supported **DeployIfNotExists** policy for diagnostic settings where feasible, with assigned managed identity and an explicit remediation job for existing accounts.

**Validate:** New disallowed-region deployment is blocked; diagnostic settings appear on supported target resources; SOC receives the intended log data; exceptions are approved.

**Evidence:** `[5A Management group scope]` `[5B Initiative definition]` `[5C Audit baseline]` `[5D Deny test]` `[5E DINE remediation success]` `[5F Compliance and exception report]`.

**Evangelist message:**
> “Azure Policy lets architecture standards become repeatable deployment guardrails. The right effect depends on whether we need to observe, block, transform or remediate, and every effect needs controlled validation.”

---

# 6. Integrated Enterprise Financial Services Scenario

## 6.1 Fictional customer context

**Organization:** Contoso Financial Services Group  
**Workloads:** Microsoft 365 collaboration, remote Windows endpoints, Azure web and data platforms, hybrid identity and third-party financial reporting partners.  
**Drivers:** Internal ISO/IEC 27001-aligned assurance program, privacy obligations for regulated customer data and cloud provisioning inconsistencies.

**Risks**
- Sensitive customer documents shared to personal email or unauthorized Teams channels.
- Incorrect classification of confidential audit files.
- Production cloud services deployed with inadequate network/logging configurations.
- Audit teams receive dashboards but cannot verify control operation.

## 6.2 Target solution components

| Business requirement | Proposed Microsoft capability | Control evidence |
|---|---|---|
| Governance obligations | Purview Compliance Manager assessments | Owner, assessment, test and evidence |
| Data classification | Purview sensitivity labels | Label, published policy, access behavior |
| Data movement | Purview DLP | Rule match, action, incident and override records |
| Azure deployment guardrails | Azure Policy initiatives | Assignment, noncompliance, deny and remediation results |
| Cloud security benchmark status | Defender for Cloud Regulatory compliance | Findings and action history |
| Identity/endpoint context | Entra/Intune and supported Purview endpoint signals | Authorized device and user test |

## 6.3 Phased delivery plan

| Phase | Key actions | Acceptance gate |
|---|---|---|
| 1. Discover | Map regulations, processing activities, data owners, resource inventory | Approved regulatory scope and data inventory |
| 2. Assess | Configure relevant Compliance Manager assessments | Action owner and gap register |
| 3. Classify | Publish pilot labels, test files/sites | Label tests and owner acceptance |
| 4. Protect | Simulate DLP, tune and deploy selected blocks | Positive and negative DLP tests |
| 5. Govern cloud | Assign/validate policies and initiatives in audit; stage enforcement | False-positive and deployment-impact review |
| 6. Remediate | Execute approved DINE/Modify tasks and control exceptions | Configuration and log verification |
| 7. Assure | Collect evidence, review score and control effectiveness | Auditor-ready evidence pack |

## 6.4 Architecture risks and mitigations

| Risk | Business impact | Design mitigation |
|---|---|---|
| Compliance score treated as certification | Audit failure / false confidence | Independent evidence and compliance owner validation |
| Incorrect labeling hierarchy | Data exposure or blocked collaboration | Stakeholder-approved taxonomy and pilot |
| Container label assumed to encrypt files | Sensitive files not protected as expected | Separate file-level validation |
| Broad DLP blocking | Business operations disrupted | Simulation, tuning and approved overrides |
| Azure Deny applied too widely | Deployment outage | Policy impact tests and staged rollout |
| DINE lacking remediation identity | Control remains unmet | Managed identity/RBAC and remediation verification |
| Licensing assumptions not checked | Deployment gaps and cost overrun | Entitlement/BOM review by capability |

## 6.5 Executive evangelist narrative

> “The project will not end with a compliance score. We will show protected sample data, blocked insecure Azure deployments, tested audit evidence, accountable owners and a process for continuous remediation.”

---

# 7. Security Architect Master Implementation Checklist

| Area | Required action | Validation artifact |
|---|---|---|
| Regulatory strategy | Confirm actual laws, standards and contracts | Scope/obligation register |
| Accountability | Assign control owners and assessors | RACI |
| Assessment | Select Purview assessment and improvement actions | Compliance Manager baseline |
| Data inventory | Map regulated repositories | Data classification register |
| Labeling | Design and publish user/item labels | Label decision record |
| Container governance | Configure approved group/site labeling | Site sharing test |
| DLP | Map sensitive information to locations/actions | Policy and test matrix |
| Endpoints | Confirm enrollment and support for Endpoint DLP | Endpoint test |
| Azure cloud hierarchy | Review management groups and subscriptions | Hierarchy diagram |
| Azure Policy | Assign initiatives and proper effects | Definition/assignment exports |
| Safe enforcement | Pilot audit before disruptive controls | Impact acceptance record |
| Remediation | Test DINE/Modify permissions and outputs | Remediation task log |
| Cloud compliance | Assess Defender for Cloud findings | Regulatory compliance evidence |
| Exceptions | Approve, expire and review exceptions | Exception register |
| Privacy/audit | Retain/redact evidence correctly | Audit evidence manifest |
| Cost/licensing | Check Purview and Azure scope entitlement | Solution BOM |

### Go-live blockers
- [ ] No owner assigned to a critical compliance action.
- [ ] Sensitive document sample does not follow intended protection policy.
- [ ] DLP blocks valid approved business operations without a tested exception route.
- [ ] Deny policy produces false-positive blocks on vital infrastructure.
- [ ] DINE remediation uses excessive rights or fails without monitoring.
- [ ] Compliance evidence is incomplete, untrustworthy or excessively exposed.

---

# 8. Security Evangelist Playbook

## 8.1 Five recommended workshops

| Workshop | Discussion focus | Output |
|---|---|---|
| Executive Regulatory Strategy | Business scope, risks, framework accountability | Compliance transformation charter |
| Data Classification | What is sensitive and who can share it? | Taxonomy and label matrix |
| Data Protection | SharePoint, Teams, email, device leakage scenarios | DLP use-case backlog |
| Azure Governance | Management groups, exemptions, safe effects | Azure Policy baseline roadmap |
| Audit Assurance | Score, evidence, gap remediation and reporting | KPI dashboard and evidence plan |

## 8.2 Demo storyboard for customer meeting

1. **Explain** a fictional data-leak/regulatory risk and its probable business consequence.
2. **Show** an approved sensitivity label on a confidential test document.
3. **Demonstrate** supported encryption or markings and an authorized vs unauthorized access test.
4. **Simulate** DLP behavior for an external email, Teams chat or endpoint action.
5. **Open** the related DLP event, owner and investigation metadata.
6. **Demonstrate** Azure Policy Audit reporting followed by a controlled Deny test.
7. **Show** a tested DINE/Modify remediation outcome using a safe resource.
8. **Connect** evidence and improvement tasks to Compliance Manager.
9. **Present** cost/licensing assumptions, rollout sequence and exception handling.

## 8.3 Speaker notes by stakeholder

**CISO:** “We translate cyber risk into repeatable controls and evidence that can be reviewed independently.”

**Chief Compliance Officer:** “A high score is useful, but the key measure is whether relevant obligations have implemented and testable controls.”

**Data Privacy Officer:** “Our design protects sensitive information through classification, restriction, minimum necessary sharing and monitored exceptions.”

**Cloud Platform Lead:** “Azure Policy provides scalable guardrails; we stage enforcement to avoid interrupting critical workloads.”

**SOC Manager:** “DLP and resource-compliance alerts must have investigative ownership and documented response procedures.”

**CFO / Procurement:** “Licensing, remediation cost, cloud operations and reporting effort are included in our commercial architecture assumptions.”

## 8.4 Objection handling

- **“Does a 100% compliance score mean we are legally compliant?”** No; legal applicability, procedural controls and independent validation remain necessary.
- **“Can one label encrypt every Azure data source?”** No; support, protection mechanism and feature availability differ by workload.
- **“If a Teams file is shared, does Teams DLP alone protect it?”** Test SharePoint/OneDrive file DLP as distinct from Teams message DLP.
- **“Can we just enable Deny everywhere?”** No; conduct impact assessment and staged rollout.
- **“Does DeployIfNotExists automatically fix all old resources?”** Existing resources may need remediation tasks, permitted identity and successful deployment validation.
- **“Is logging a compliance finding enough?”** No; remediation and tested effectiveness must also be demonstrated.

---

# 9. Security KPIs, Validation and Evidence

*Suggested measurement categories, not Microsoft-prescribed universal targets.* Establish realistic baselines, scopes, owners and review frequencies.

| KPI | Measurement | Evidence |
|---|---|---|
| Compliance action accountability | Critical improvement actions with named owners | Action ownership export |
| Assessment trend | Movement in score alongside validated control completions | Assessment timeline |
| Regulated repositories classified | In-scope data locations with inventory/taxonomy | Data classification register |
| Labeling adoption | Supported pilot files/sites labeled appropriately | Activity/validation report |
| Encryption assurance | Protected samples passing access tests | Security test results |
| DLP coverage | Priority data-sharing scenarios with active tested policies | Use-case matrix |
| False-positive impact | Legitimate workflows affected by DLP | Tuning register |
| Incident resolution | Data-policy alerts assigned and resolved | Incident records |
| Azure resource policy coverage | Eligible resources under required assignments | Compliance export |
| Noncompliance remediation | Findings corrected and verified within agreed objectives | Remediation register |
| Exception hygiene | Exceptions with owner, rationale and review date | Exception report |
| Audit readiness | Control evidence packages accepted by assessors | Audit readiness tracker |

## 9.1 Recommended test cases

**Purview:** label visibility, restricted recipient access, site privacy settings, sensitive email, Teams message, SharePoint file sharing, endpoint copy and benign false positive.

**Azure Policy:** compliant deployment, noncompliant deployment, correctly blocked Deny, Append/Modify field updates where supported, DINE deployment, existing-resource remediation and explicit exception.

**Compliance Manager:** control owner assignment, manual evidence upload, automated signal verification, improvement-action completion and evidence export.

## 9.2 Public GitHub evidence checklist

- [ ] Fictional regulatory/control traceability sheet.
- [ ] Redacted Compliance Manager assessment and improvement action.
- [ ] Sensitivity label taxonomy and published policy view.
- [ ] Synthetic confidential file/email with visible label.
- [ ] DLP event using fabricated test values.
- [ ] Azure Policy definition, initiative and assignment (without identifiers).
- [ ] Deny, Audit and DINE/Modify lab results.
- [ ] Exception and remediation decision record.
- [ ] Executive/security-evangelist workshop summary.

> **Never publish** real customer records, health information, financial identifiers, secrets, tenant IDs, actual audit evidence containing personal data or production resource names in public repositories.

---

# 10. Architecture Deliverables

## Strategy and compliance management
1. Regulatory and Contractual Requirement Register
2. Enterprise Compliance Governance Charter
3. Current-State Compliance Capability Assessment
4. Control Ownership and RACI Matrix
5. Compliance Manager Assessment Strategy
6. Regulation-to-Control Traceability Matrix
7. Compliance Gap and Risk Register
8. Improvement Action Remediation Roadmap

## Data protection design
9. Information Classification Standard
10. Data Asset/Repository Inventory
11. Sensitivity Label Taxonomy
12. Sensitivity Label Publishing Architecture
13. File/Email Encryption and Marking Design
14. Team/Site/Container Governance Matrix
15. Sensitive Information Type Detection Design
16. DLP Use-Case and Policy Matrix
17. DLP Investigation and Exception Procedure
18. Endpoint Data Protection Architecture
19. External Sharing Control Design
20. User Adoption and Awareness Plan

## Azure governance and assurance
21. Azure Management Group Policy Hierarchy
22. Azure Policy Initiative Baseline
23. Policy Definition/Effect Decision Register
24. Policy Impact and Safe Rollout Test Report
25. DINE/Modify Remediation and Identity Design
26. Resource Policy Exemption Register
27. Defender for Cloud Compliance Integration Design
28. Licensing and Cost Assumptions Register
29. Audit Evidence and KPI Dashboard
30. Executive Security Evangelist Demonstration Deck

---

# 11. SC-100 Scenario-Based Interpretation

### Scenario 1: Leadership requests an ISO 27001 audit dashboard
**Approach:** Configure applicable Compliance Manager assessments and assign improvement actions; independently validate the organization's actual audit scope and evidence.

### Scenario 2: Sensitive HR documents require classification and encryption
**Approach:** Purview sensitivity labels for supported files/emails, appropriate rights and markings, and tested sharing behavior.

### Scenario 3: A labeled Team site also contains unlabeled files
**Approach:** Remember container labels do not automatically label/encrypt every item. Deploy suitable file labeling and protection separately.

### Scenario 4: Prevent sharing customer details through external emails
**Approach:** Purview DLP with accurate sensitive information types/labels, external recipient conditions and tested block/warn actions.

### Scenario 5: Confidential files are transmitted in Teams
**Approach:** Differentiate chat/channel messages from SharePoint/OneDrive attachments. Test the proper DLP locations.

### Scenario 6: A development team deploys Azure storage outside approved regions
**Approach:** Azure Policy **Deny** after Audit/impact validation; do not assume existing resources are automatically moved or remediated.

### Scenario 7: Azure resources need diagnostic settings without manual effort
**Approach:** Supported Azure Policy **DeployIfNotExists**, assigned managed identity and reviewed remediation tasks.

### Scenario 8: Automated dashboards show all checks passed, but external auditor disputes the certification
**Approach:** Automated technical assessment is only part of compliance; produce organizational, procedural and legally relevant evidence.

**Exam memory hook:** **Obligation → Control Mapping → Classification → Protection → Enforcement → Evidence → Review → Improvement.**

---

# 12. Mermaid Architecture and Process Diagrams

## 12.1 End-to-end regulatory governance architecture

```mermaid
flowchart TB
  B[Business and Regulatory Obligations] --> G[Compliance Framework and Control Owners]
  G --> CM[Microsoft Purview Compliance Manager]
  G --> DC[Data Classification and Protection]
  G --> AP[Azure Policy Governance]
  DC --> L[Sensitivity Labels]
  DC --> D[Data Loss Prevention]
  AP --> DF[Defender for Cloud Regulatory Assessments]
  L --> E[Test Results and Audit Evidence]
  D --> E
  DF --> E
  CM --> E
  E --> R[Assurance Review and Remediation]
  R --> G
```

## 12.2 Sensitivity labels and DLP enforcement flow

```mermaid
flowchart LR
  I[Inventory Sensitive Data] --> T[Define Classifications]
  T --> L[Publish Supported Sensitivity Labels]
  L --> P[Files, Emails or Containers]
  P --> D[DLP Policy Conditions and Scope]
  D --> X{Action Required?}
  X -->|Audit| A[Record Activity]
  X -->|Warn| W[Policy Tip or Justified Override]
  X -->|Block| B[Prevent Supported Action]
  A --> M[Review Alerts and Exceptions]
  W --> M
  B --> M
  M --> O[Improve Policy Accuracy]
```

## 12.3 Azure Policy assignment and remediation lifecycle

```mermaid
flowchart TB
  MG[Management Group] --> SUB[Subscriptions]
  SUB --> RG[Resource Groups]
  DEF[Policy Definitions and Initiatives] --> AS[Assignments and Parameters]
  AS --> RG
  RG --> EV[Resource Evaluation]
  EV --> AU[Audit]
  EV --> DN[Deny]
  EV --> MOD[Append or Modify]
  EV --> DI[DeployIfNotExists]
  DI --> REM[Managed Identity and Remediation Task]
  AU --> REP[Compliance Reporting]
  DN --> REP
  MOD --> REP
  REM --> REP
```

## 12.4 Compliance improvement and evidence workflow

```mermaid
flowchart LR
  R[Identify Applicable Requirements] --> M[Map Controls and Responsible Owners]
  M --> B[Baseline and Assess]
  B --> T[Test Technical and Procedural Controls]
  T --> G{Meets Requirement?}
  G -->|No| F[Remediate or Approve Compensating Control]
  F --> T
  G -->|Yes| E[Record Evidence and Sign Off]
  E --> A[Internal or Independent Audit]
  A --> C[Continuous Monitoring and Reassessment]
  C --> B
```

> These Mermaid diagrams are conceptual aids for architecture workshops and portfolio study; each service may have additional prerequisites and integration constraints.

---

# 13. Official Microsoft Learning References

| Topic | Microsoft Learn documentation |
|---|---|
| Compliance Manager overview | [Microsoft Purview Compliance Manager](https://learn.microsoft.com/en-us/purview/compliance-manager) |
| Scoring and limitation | [Compliance Manager scoring](https://learn.microsoft.com/en-us/purview/compliance-manager-scoring) |
| Improvement action operation | [Working with improvement actions](https://learn.microsoft.com/en-us/purview/compliance-manager-improvement-actions) |
| Assessment limitations | [Compliance Manager FAQ](https://learn.microsoft.com/en-us/purview/compliance-manager-faq) |
| Labels overview | [Learn about sensitivity labels](https://learn.microsoft.com/en-us/purview/sensitivity-labels) |
| Labels deployment | [Get started with sensitivity labels](https://learn.microsoft.com/en-us/purview/get-started-with-sensitivity-labels) |
| Container labeling | [Protect collaborative workspaces](https://learn.microsoft.com/en-us/purview/sensitivity-labels-teams-groups-sites) |
| Purview DLP | [Learn about data loss prevention](https://learn.microsoft.com/en-us/purview/dlp-learn-about-dlp) |
| DLP policy design | [DLP policy reference](https://learn.microsoft.com/en-us/purview/dlp-policy-reference) |
| Teams DLP | [DLP and Microsoft Teams](https://learn.microsoft.com/en-us/purview/dlp-microsoft-teams) |
| Endpoint DLP deployment | [Expand protection to endpoints](https://learn.microsoft.com/en-us/purview/deploymentmodels/depmod-lightweight-dlp-step2) |
| Azure Policy effects | [Effect basics](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/effect-basics) |
| Azure Policy impact assessment | [Evaluate the impact](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/evaluate-impact) |
| Safe policy rollout | [Safe deployment practices](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/policy-safe-deployment-practices) |
| Regulatory policy initiatives | [Azure Policy regulatory compliance](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/regulatory-compliance) |
| Cloud compliance in Defender | [Regulatory compliance dashboard](https://learn.microsoft.com/en-us/azure/defender-for-cloud/regulatory-compliance-dashboard) |
| MCSB in Defender for Cloud | [Microsoft cloud security benchmark](https://learn.microsoft.com/en-us/azure/defender-for-cloud/concept-regulatory-compliance) |
| Security governance learning | [Enforce security governance and regulatory compliance](https://learn.microsoft.com/en-us/training/paths/security-governance-compliance/) |

## Important technical clarifications

1. **Compliance score is not a legal compliance guarantee**, and not all obligations can be assessed automatically.
2. **Sensitivity labels differ by object**: file/email encryption and container configuration must be designed separately.
3. **Azure asset labeling is capability-specific**; validate current supported data sources and feature release state.
4. **Teams chat DLP differs from Teams document DLP**, which commonly depends on SharePoint/OneDrive.
5. **Azure Policy effects are not interchangeable**, and Deny is not a general fix for existing resources.
6. **DINE and Modify remediation** require permissions, testing and evidence that desired changes actually happened.
7. **Microsoft Purview and Defender for Cloud** provide complementary enterprise and cloud compliance insights, not automatic certification.

---

# 14. Final Security Evangelist Message

## Four critical customer questions

| Core topic | Security Evangelist question |
|---|---|
| Compliance Manager | Which obligations and control gaps are we managing, and what evidence proves improvement? |
| Sensitivity labels | What makes this data sensitive, and what protection should follow its use? |
| DLP | Which channels create leakage risk, and how do we test allowed, warned and blocked activities? |
| Azure Policy | Which cloud configurations should be observed, prevented or automatically remediated? |

### Architect's responsibilities

**Regulatory Requirements → Business Risks → Governance Standards → Data Classification → Protection Policies → Azure Controls → Evidence Validation → Continuous Improvement.**

### Evangelist's commitments

1. Explain regulatory risk through real business handling scenarios.
2. Clarify the difference between enabling a tool and demonstrating an effective control.
3. Build customer workshops that conclude with actionable, owned next steps.
4. Show secure, fictional demos covering labels, DLP, Azure Policy and assessment evidence.
5. Communicate commercial, licensing and operating implications transparently.
6. Reinforce safe deployment, privacy safeguards, review and accountability.

> **Final message:** “Compliance is not a checkbox, a product license or a single score. It is an ongoing commitment to controls that are correctly designed, practically enforced, independently testable and improved as business risks change.”

---

**Suggested portfolio location:** `SC100-Architecture/Regulatory-Compliance-Governance/README.md`  
**Document status:** SC-100 and Security Evangelist portfolio reference; validate real tenant capabilities, applicable laws, technical requirements, licensing and customer authorizations before deployment.  
**Public portfolio:** Only fabricated data and redacted evidence should be published.
