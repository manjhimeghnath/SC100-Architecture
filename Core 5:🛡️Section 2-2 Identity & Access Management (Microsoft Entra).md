# 🛡️ Identity & Access Management (Microsoft Entra)
## Comprehensive Implementation Guide for a Microsoft Cybersecurity Architect & Security Evangelist
**Aligned with SC-100 | Zero Trust | Hybrid Identity | Conditional Access | Privileged Access | Identity Governance | Multicloud CIEM**

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, IAM/IGA Engineers, Enterprise Security Consultants and Security Evangelists  
**Purpose:** Customer solutioning reference, hands-on validation checklist, SC-100 study notes and executive workshop playbook.

> **Scope:** All customer examples are fictional. Validate current prerequisites, license entitlements, tenant support, regulatory requirements and Microsoft documentation before implementing in production.

---

## 📑 Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Hybrid Identity: Connect Sync, Cloud Sync and Authentication](#2-hybrid-identity-connect-sync-cloud-sync-and-authentication)
3. [Microsoft Entra Conditional Access](#3-microsoft-entra-conditional-access)
4. [Privileged Identity Management (PIM)](#4-privileged-identity-management-pim)
5. [Identity Governance and Multicloud CIEM](#5-identity-governance-and-multicloud-ciem)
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

## 1.1 Identity as the security control plane

Enterprise resources are accessed by employees, administrators, contractors, guests, applications, service principals and cloud workload identities. Strong identity architecture must control **who or what gets access, under which conditions, with what privileges, for how long, and with what evidence**.

| Core capability | Security purpose | Architect responsibility | Evangelist message |
|---|---|---|---|
| Hybrid identity | Connect on-premises AD DS identities to Microsoft Entra ID | Choose synchronization model and sign-in architecture | Simplify identity without introducing brittle dependencies |
| Conditional Access | Assess identity, device, application, network and risk signals | Design enforceable Zero Trust access policies | Access decisions should reflect context, not just a password |
| Privileged Identity Management | Reduce standing high-risk administrative permissions | Implement eligible roles, JIT activation and audit | Privilege should be temporary and accountable |
| Identity Governance | Govern access requests, assignments, reviews and expiry | Design joiner/mover/leaver and external access lifecycles | Access should have an owner, purpose and end date |
| CIEM in Defender for Cloud | Investigate excessive permissions across Azure/AWS/GCP | Assess human and workload identities in multicloud environments | Cloud privileges need continuous right-sizing |

## 1.2 Five executive questions
1. Which identities control critical services, financial transactions and sensitive information?
2. How dependent is cloud sign-in on the health of on-premises infrastructure?
3. Could an unmanaged or compromised device access sensitive enterprise applications?
4. How many people retain powerful roles when no task requires them?
5. Who approves access, reviews continued need and removes obsolete permissions?

## 1.3 Security outcomes
- Fewer identity-related attack paths and less standing privilege.
- Resilient hybrid authentication and consistent identity provisioning.
- More reliable control over external collaboration.
- Measurable access recertification and administrator audit trails.
- A safer transition to cloud-first and multicloud operating models.

## 1.4 Critical portfolio update: Microsoft Entra Permissions Management

**Do not propose the retired standalone Microsoft Entra Permissions Management service as a new deployment.** Microsoft documentation states that it stopped being sold on **April 1, 2025** and was retired on **November 1, 2025**. Current guidance directs architects toward **native CIEM capabilities within the Microsoft Defender for Cloud Defender CSPM plan**, which cover identity and entitlement risks across Azure, AWS and GCP. Existing Defender for Cloud CIEM capabilities were not retired with the standalone product.

**Architect action:** If a customer asks for “Entra Permissions Management,” clarify whether the requirement is an existing historical design or current multicloud permission governance, then assess supported Defender for Cloud CIEM functionality, licensing and migration requirements.

---

# 2. Hybrid Identity: Connect Sync, Cloud Sync and Authentication

## 2.1 Core notes and discovery

**Goal:** Consistent directory identity across AD DS and Entra with a documented source of authority, reliable synchronization and resilient sign-in.

**Discovery questions**
1. How many AD forests/domains exist, and are they trusted or disconnected?
2. Is there an M&A, carve-out, divestiture or tenant separation requirement?
3. Which user, group, contact and computer-object scenarios must synchronize?
4. Are Exchange hybrid, attribute filtering or custom sync rules required?
5. Does cloud authentication need to succeed when on-premises AD is unavailable?
6. Do password policy or regulatory requirements insist on on-premises validation?
7. Who administers provisioning agents, sync scopes and connector credentials?
8. What is the rollback plan for authentication or synchronization migration?

## 2.2 Connect Sync vs Cloud Sync: architectural comparison

| Criteria | Microsoft Entra Connect Sync | Microsoft Entra Cloud Sync |
|---|---|---|
| Architecture | Full on-premises sync engine/server | Lightweight provisioning agents plus cloud-managed orchestration |
| Administration | More server-centric configuration and maintenance | Configuration and monitoring centered in Entra |
| Resilience | Plan staging/failover and server recovery | Supports multiple active provisioning agents |
| Disconnected forests | Evaluate topology and complexity carefully | Strong scenario support for disconnected forests and M&A |
| Synchronization flexibility | May be necessary for specialized legacy/custom scenarios | Recommended direction for many newer hybrid designs, within support matrix |
| Device, Exchange, advanced scenarios | Check supported Connect Sync capabilities | Support has evolved; validate **current** Cloud Sync decision matrix, not old assumptions |
| Migration | Existing mature platform | Choose guided/manual migration only for supported scenarios |

**Important nuance:** Synchronization technology and **sign-in authentication method are separate decisions**. Cloud Sync does not automatically imply PHS or eliminate authentication architecture choices.

**Microsoft Learn decision process**
1. Inventory required object types and sync features.
2. Compare support matrices for both technologies, including device and hybrid features.
3. Validate disconnected forest boundaries and scope filters.
4. Confirm agent/server availability and secure outbound connectivity.
5. Test identity matching, duplicate objects and source-of-authority behavior.
6. Choose documented migration guidance with rollback and pilot users.

## 2.3 Cloud Sync implementation checklist

- [ ] Review the latest support and migration decision guide.
- [ ] Identify each forest's domain controllers and bind/permission requirements.
- [ ] Deploy eligible lightweight provisioning agents in approved locations.
- [ ] Consider multiple agents for availability where supported.
- [ ] Configure cloud-managed synchronization scope and mappings.
- [ ] Test a small, clearly scoped pilot group.
- [ ] Verify create, update, disable and deprovisioning events.
- [ ] Monitor agent health, provisioning failures and duplicate identities.
- [ ] Validate rollback and boundary cases before extending to more forests.

**Evidence:** `[2A Source forest inventory]` `[2B Provisioning topology]` `[2C Healthy agent status]` `[2D Pilot object synchronization]`.

## 2.4 Authentication choices: PHS, PTA and federation

| Method | Authentication path | Strengths | Tradeoffs / decision trigger |
|---|---|---|---|
| **Password Hash Synchronization (PHS)** | Credentials validated by Entra cloud authentication; synchronized password hash-derived data | Resilient to on-premises sign-in infrastructure outage; reduced on-prem dependencies | Review security/compliance acceptance of synchronized hash-derived credential data |
| **Pass-Through Authentication (PTA)** | Entra passes password validation to on-premises AD via PTA agents | Supports direct on-prem password validation requirements | Sign-in depends on PTA agents, AD reachability and network availability |
| **Federation / AD FS** | Authentication redirects to trusted external/AD FS identity provider | Supports specific federation, policy and protocol integration requirements | More infrastructure, certificates, availability and operational work |

**Recommended interpretation:** PHS is Microsoft's recommended cloud sign-in choice for most organizations and is especially useful for resilience. PTA is for genuine on-premises validation requirements; federation is a deliberate exception for specific dependencies, **not merely the existence of a legacy application**. Evaluate app modernization before retaining AD FS for compatibility assumptions.

## 2.5 Authentication solutioning process
1. Define sign-in security and availability requirements.
2. Document existing AD FS trusts, third-party IdPs, certificates and applications.
3. Select PHS/PTA/federation using documented Microsoft decision guidance.
4. Plan phishing-resistant authentication and Conditional Access independently.
5. Verify user principal names, domains and seamless SSO expectations.
6. Set up sign-in monitoring and meaningful failure alerts.
7. Pilot with users, devices, apps and network scenarios.
8. Confirm authentication during an authorized simulated on-prem outage.
9. Plan staged migration and recoverability if changing existing authentication.

### Architect's scenario
**Situation:** A global manufacturer has three disconnected AD forests following acquisitions and wants a unified Entra identity model, with low operational overhead.

**Recommendation:** Evaluate Cloud Sync per forest with independent agent availability and carefully scoped object matching; validate exact advanced attribute/device/Exchange requirements before choosing. Favor a resilient cloud authentication method when allowed.

**Evangelist message:**
> “Hybrid identity is not just copying accounts into the cloud. It is the deliberate design of identity authority, synchronization scope, availability and secure authentication.”

---

# 3. Microsoft Entra Conditional Access

## 3.1 Core Zero Trust principle

**Evaluate signals → Make access decision → Enforce applicable policies.**

Conditional Access is evaluated after first-factor authentication. Common signals include designated user/group, user or sign-in risk (when licensed), location/network, device platform or state, targeted application and client conditions.

**Sample decisions:** block access, require an authentication strength/MFA, require a compliant device, and apply supported session controls. Multiple applicable policies must be met; one legitimate grant does not override another policy's block.

## 3.2 Policy design matrix

| Risk scenario | Signals | Example control | Validation |
|---|---|---|---|
| Privileged administrator sign-in | Admin role, protected app, device | Strong authentication; compliant admin device as appropriate | Report-only and test sign-in |
| Sensitive HR system on personal laptop | User, app, device compliance | Block or require compliant device | Managed vs unmanaged test |
| Suspicious new-location session | Risk signals and location | Risk-based remediation / stronger verification as supported | Test signal interpretation |
| Legacy client authentication | Client app/protocol | Block legacy authentication where supported | Validate business app dependencies |
| External partner collaboration | Guest identity, targeted app and access risk | Require cross-tenant appropriate controls | Guest policy test |
| High-sensitivity action | Authentication context and protected action | Strong authentication requirement | Test target action |

> **Data-classification nuance:** Conditional Access does not inherently inspect all file classifications and dynamically decide on every file download. Combine CA with supported **Microsoft Purview sensitivity labels/DLP** and **Defender for Cloud Apps session controls** for data-level requirements. Check licensing and session-control support.

## 3.3 Emergency access (“break-glass”) architecture

Microsoft recommends **two or more emergency access accounts**. They should be cloud-only where feasible, independent of fragile normal admin dependencies, strongly secured, monitored, and available under documented emergency procedures.

**Critical distinction:** Excluding break-glass accounts from **Conditional Access policies** avoids configuration-based lockout. It does **not** automatically exempt them from separate Microsoft-enforced authentication requirements. Review current mandatory MFA and emergency authentication guidance.

**Required controls**
- [ ] Design at least two separately held emergency identities.
- [ ] Keep them outside routine user sign-in, automation and administration.
- [ ] Exclude the emergency accounts from CA policies that could lock out tenant access; document each exclusion.
- [ ] Use independent, durable, appropriately strong authentication arrangements.
- [ ] Protect and separately store credentials/recovery factors with dual-control access as appropriate.
- [ ] Alert immediately on account sign-in and role changes.
- [ ] Periodically test emergency access and review evidence.
- [ ] Document owner, retrieval authorization and post-use credential rotation.

## 3.4 Step-by-step policy creation model

1. Identify secure access requirement and target app/users.
2. Create a policy naming/versioning convention.
3. Define inclusion/exclusion, including emergency accounts.
4. Configure conditions: risk, device, location and app as required.
5. Configure grant controls and any appropriately supported session controls.
6. Use **What If** simulation with representative identities and conditions.
7. Deploy in **Report-only** mode and review sign-in impact.
8. Pilot actual sign-ins, including unsupported device/client cases.
9. Enable with controlled change management.
10. Monitor sign-in logs, exceptions and unexpected user impact.
11. Revalidate after app onboarding or identity topology changes.

**Portal navigation reference:** Microsoft Entra admin center → **Entra ID → Conditional Access → Policies** (confirm UI naming for your tenant).

### Scenario
**Problem:** A remote employee attempts to access confidential HR data using a personal device in an unfamiliar location.

**Recommended solutioning:** Match HR app access to strong authentication, risk evaluation and device-compliance controls. If web download restrictions or file sensitivity decisions are needed, assess Defender for Cloud Apps session controls and Purview instead of attributing all enforcement to CA alone.

**Evidence:** `[3A CA policy scope]` `[3B Emergency exclusion]` `[3C What If output]` `[3D Report-only results]` `[3E Managed/unmanaged test]`.

**Evangelist message:**
> “Conditional Access replaces blanket network trust with context-aware access decisions. Its safety depends just as much on exclusions, simulation and monitoring as on the grant rule itself.”

---

# 4. Privileged Identity Management (PIM)

## 4.1 Core purpose

PIM enables eligible, as-needed privileged assignments and time-bound activations for supported Microsoft Entra roles, Azure resource roles, and PIM for Groups. It includes configurable approval, justification, MFA/authentication conditions, notifications, access reviews and audit history. License and feature requirements vary.

**Differentiate:**
- **Eligible assignment:** user may request/activate a role under policy.
- **Active assignment:** permissions are currently available.
- **Time-bound eligible assignment:** eligibility may itself expire.
- **Role activation:** temporary use of permissions subject to settings.
- **PIM for Groups:** just-in-time membership/ownership control, distinct from pure directory role PIM.

## 4.2 Discovery checklist

1. Which privileged roles are permanently assigned?
2. Who can approve critical production changes and admin activations?
3. Are Azure Owner/Contributor roles scoped at the smallest practicable level?
4. Which service principals or automation identities need separate non-human governance?
5. Are privileged access workstations or compliant admin devices required?
6. Does the customer need ticket numbers, business justification and escalation?
7. How do emergency access accounts function if approvers are unavailable?
8. What history and evidence does the auditor expect?

## 4.3 PIM implementation actions

- [ ] Inventory Entra directory roles and Azure RBAC assignments.
- [ ] Identify active assignments suitable for conversion to eligibility.
- [ ] Separate administrative identities from daily-use identities where needed.
- [ ] Configure role settings per critical role.
- [ ] Enable activation duration, justification and ticket fields as needed.
- [ ] Configure approval for sensitive roles and resilient alternate approvers.
- [ ] Require strong authentication at activation, with supported authentication context if needed.
- [ ] Grant eligible assignments with appropriate expiry and scope.
- [ ] Set notifications for role activation and risky administrative changes.
- [ ] Create access reviews for privileged roles.
- [ ] Test expiration, denial, revocation and emergency access.
- [ ] Integrate privileged audit signals with SOC investigation workflows.

**Portal reference:** Entra admin center → **ID Governance → Privileged Identity Management → Microsoft Entra roles / Azure resources** (depending on role scope).

## 4.4 Production developer scenario

**Problem:** Developers hold standing Azure **Owner** permissions at production subscription scope.

**Recommended architecture:**
1. Capture actual development and release tasks.
2. Replace inherited standing Owner permissions with appropriately scoped **Azure RBAC** assignments.
3. Use custom roles only when built-ins are insufficient; verify permissions carefully.
4. Require PIM activation for sensitive jobs, with approval and expiry as justified.
5. Route production deployments through approved CI/CD identities and change controls.
6. Review active privilege and audit activity after each high-sensitivity event.

**Caution:** PIM does not replace Azure RBAC planning, approval workflows for deployments, or authorization design for workload identities.

## 4.5 Validation checklist

| Test | Expected evidence |
|---|---|
| Eligible user without activation | Role not active outside assignment |
| Request JIT role | Justification or ticket, where configured |
| Require approval | Authorized approver's decision recorded |
| Role activation | Correct scope and expiry |
| Role expiration | Permissions end as designed |
| Denied/revoked activation | No unintended privileged operation permitted |
| Quarterly or risk-based review | Recertification result and applied outcome |
| Emergency scenario | Recovery path remains usable |

**Evidence:** `[4A Role baseline]` `[4B PIM policy]` `[4C Approval audit]` `[4D Activation/expiry]` `[4E Access review]`.

**Evangelist message:**
> “Least privilege is not simply assigning fewer permissions. It also means granting elevated permissions **only when needed**, with accountable activation, safe scope and automatic expiry.”

---

# 5. Identity Governance and Multicloud CIEM

## 5.1 Identity Governance architecture

**Objective:** Govern the full access lifecycle: **request → approve → provision → use → review → renew/remove → audit**.

**Applicable capabilities:** Entitlement Management, access packages, catalogs, access reviews, lifecycle workflows and provisioning, with supported Microsoft Entra ID Governance licensing.

## 5.2 Entitlement Management: access packages

**What is an access package?** A policy-governed bundle of access to supported groups, applications, Teams and SharePoint resources, made available through approval and assignment rules for internal and external users.

**Implementation actions**
1. Identify business service/resource owners and data sensitivity.
2. Create logically owned resource catalogs.
3. Define business-friendly access packages mapped to job/project tasks.
4. Specify who can request access: internal teams, eligible guests or approved external organizations.
5. Define one or more approval stages, notifications and fallback approvers.
6. Set a justified access expiration and review policy.
7. Configure external identity collaboration with supported B2B settings.
8. Verify request, approval, assignment and expiry using test accounts.
9. Test revocation and what happens when the last external access package expires.
10. Track approvals and assignments as governance evidence.

### Scenario: external auditor onboarding
A regulated firm grants external auditors temporary access to a SharePoint evidence site and limited collaboration group.

**Solution:** A dedicated access package with internal sponsor approval, expiration, review and the minimum required resource roles; test external guest lifecycle and removal process.

**Products:** Entra ID Governance, Entitlement Management, Entra External ID/B2B collaboration, SharePoint, Teams as relevant.

## 5.3 Access Reviews: continuous recertification

**Core principles**
- Review group membership, application assignments, access packages and supported privileged assignments.
- Appoint reviewers who understand business need, not only technology configuration.
- Define recurrence based on role sensitivity and regulatory obligations.
- Set default reviewer actions and escalation for non-response deliberately.
- Apply decisions and verify actual permission removal.
- Maintain an auditable record of campaign, decision, exceptions and remediation.

**Checklist**
- [ ] Identify high-risk resources and review owners.
- [ ] Choose users, guests, group owners or managers as appropriate reviewers.
- [ ] Configure review scope, schedule, reminders and decision helpers.
- [ ] Ensure access recommendations are reviewed, not blindly accepted.
- [ ] Validate nested group limitations and downstream application provisioning behavior.
- [ ] Check access removal after denied decisions.
- [ ] Publish exceptions and remediation register.

**Demonstration:** Show one valid external user reapproved, one expired request removed, and the audit report, all in a test tenant.

## 5.4 Lifecycle governance beyond access packages

An IAM architect should align joiner/mover/leaver events, HR identity attributes, enterprise app provisioning, guest sponsorship, SSPR, strong authentication and privileged lifecycle controls. Track authoritative identity source, assignment owner and data retention obligations for each step.

**Practical governance matrix**

| Lifecycle event | Identity control | Validation |
|---|---|---|
| Joiner | Provision minimum required group/app access | Right access available, no extra roles |
| Mover | Remove previous entitlements and grant new ones | No toxic accumulated access |
| Leaver | Disable access and deprovision connected resources | Termination reflected downstream |
| Contractor expiry | Expiring access package and sponsor review | Access removed after project |
| Role change | PIM and access review reassessment | Eligibility matches business function |

## 5.5 CIEM: current Microsoft-supported direction

**Important lifecycle correction:** The product previously called **Microsoft Entra Permissions Management** is retired. Design current multicloud permission-risk use cases with **CIEM capabilities in Microsoft Defender for Cloud's Defender CSPM plan** and evaluate the precise available feature set.

### CIEM security problem
Cloud providers have users, groups, roles, service principals, service accounts and highly privileged non-human identities. Even unused permissions can create material exposure when identities are compromised.

### CIEM architect actions
- [ ] Inventory Azure subscriptions, AWS accounts and GCP projects in scope.
- [ ] Review eligibility and supported Defender CSPM plans/connectors.
- [ ] Connect each in-scope cloud platform through approved onboarding.
- [ ] Discover identities and effective permissions.
- [ ] Identify excess, unused, inactive, guest and overprovisioned access.
- [ ] Prioritize by sensitive resource exposure and attack path analysis.
- [ ] Remediate roles through cloud-native IAM/RBAC change approval.
- [ ] Validate least-privilege applications still function after reductions.
- [ ] Monitor permission drift and new high-risk identities.
- [ ] Record ownership, remediation exception and audit evidence.

**Tools:** Microsoft Defender for Cloud, **Defender CSPM**, Cloud Security Explorer, attack path analysis, Azure RBAC, Entra PIM, AWS IAM, Google Cloud IAM and supported cloud-native audit logs.

**Security caution:** Findings and recommendations do not automatically authorize deletion or replacement of customer IAM roles. CIEM is a discovery, prioritization and governance capability; use tested cloud-specific remediation procedures.

### Scenario: multicloud service account
An application team has broad production permissions in Azure and AWS, while an unused GCP service account has access to restricted resources.

**Architecture:** Use Defender for Cloud CIEM posture insights to locate and prioritize unneeded permissions, then assign the cloud owners to right-size roles, rotate credentials when required and validate workloads.

**Evangelist message:**
> “In a multicloud estate, the question is not only who can sign in. It is also which human and machine identities can reach sensitive resources, and whether their permissions are genuinely necessary.”

**Evidence:** `[5A Access package catalog]` `[5B Approval and expiration]` `[5C Access review decisions]` `[5D Multicloud CIEM findings]` `[5E Remediation verification]`.

---

# 6. Integrated Enterprise Financial Services Scenario

## 6.1 Fictional customer

**Customer:** Contoso Regional Banking Group  
**Landscape:** Two disconnected AD forests from an acquisition, Microsoft 365, Azure production applications, external audit collaborators and selected AWS/GCP services.  
**Risk:** Hybrid identity fragility, overbroad production roles, unmanaged external access, and inconsistent multicloud permission visibility.

## 6.2 Business requirements
- Reduce dependency on on-premises authentication infrastructure where possible.
- Prevent risky access to banking and HR applications.
- Replace perpetual production administrative permissions.
- Provide approved and expiring partner access.
- Establish repeatable audits of identity and entitlement decisions.
- Identify dangerous multicloud resource permissions.

## 6.3 Solution design mapping

| Requirement | Microsoft architecture | Evidence |
|---|---|---|
| Disconnected AD forests | Evaluate Cloud Sync provisioning agents and matching | Agent health, object lifecycle |
| Authentication resilience | Evaluate PHS against legitimate PTA/federation constraints | Approved authentication decision |
| Risk-based app access | Conditional Access + compliant device and MFA controls | Report-only/test sign-ins |
| Tenant recovery | Independently secured emergency accounts | Recovery tabletop |
| Production privileged access | PIM + scoped Azure RBAC | Activation and expiry |
| Contractor/auditor access | Access packages and access reviews | Approvals and removal |
| AWS/GCP/Azure entitlement exposure | Defender for Cloud CIEM / Defender CSPM | Risks and remediation register |

## 6.4 Phased transformation plan

**Phase 1: Discovery**  
Account inventory, forest topology, app dependencies, access risks, cloud permission exposure, roles and licenses.

**Phase 2: Foundation**  
Emergency access accounts, identity governance ownership, stronger authentication strategy and monitored synchronization pilot.

**Phase 3: Zero Trust Access**  
Conditional Access report-only policy deployment, authentication strength and endpoint compliance testing.

**Phase 4: Least Privilege**  
Baseline privileged roles, implement PIM and control high-risk Azure RBAC assignments.

**Phase 5: Lifecycle Governance**  
Introduce access packages and reviews for sensitive applications and external partners.

**Phase 6: Multicloud Risk Reduction**  
Review Defender CSPM CIEM findings, prioritize attack paths and validate remediations.

## 6.5 Risks and guardrails

| Risk | Potential impact | Mitigation |
|---|---|---|
| Incorrect sync scope | Duplicate or wrong logon identities | Pilot scope and source-authority validation |
| Malconfigured CA | Tenant-wide lockout | Emergency accounts, What If and report-only |
| Incomplete federation migration | Legacy application disruption | App inventory and staged testing |
| Excessive automation privileges | Unauthorized access changes | Scoped identity and change control |
| PIM approval outage | Business-critical admin delay | Alternate approvers and emergency strategy |
| Access reviews do not remove permissions | Stale privileges remain | Verify final entitlement state |
| CIEM remediation breaks workloads | Cloud outage | Owner approval and tested rollback |

**Executive evangelist message:**
> “We will modernize identity by securing the path from provisioning to sign-in, privileged action and eventual removal. Every stage is piloted and measured before we expand the change.”

---

# 7. Security Architect Master Implementation Checklist

| Domain | Key action | Evidence |
|---|---|---|
| Identity inventory | Map human and workload identities | Source-of-authority register |
| Hybrid sync | Compare Connect Sync vs Cloud Sync | Migration decision record |
| Sign-in | Choose PHS/PTA/federation intentionally | Authentication design |
| Availability | Test agent/server outage responses | Resilience test |
| Access policy | Build scoped Conditional Access policies | CA matrix |
| Recovery | Implement at least two emergency identities | Access recovery evidence |
| Privilege | Convert standing roles to PIM eligibility where suitable | Eligible role export |
| Least privilege | Limit Azure RBAC scope and custom role permissions | Role assignment baseline |
| Access requests | Design catalogs and packages | Catalog approval/design |
| Recertification | Schedule reviews, apply outcomes | Review report |
| External identities | Control sponsor, lifetime and removal | Guest lifecycle evidence |
| Multicloud CIEM | Assess Defender CSPM permission risk | Risk/remediation register |
| Operations | Monitor audit/sign-in/sync alerts | SOC workbook or report |
| Commercial | Verify Entra and Defender licenses | Bill of materials |

### Go-live acceptance criteria
- [ ] Authentication and synchronization tests succeeded for supported scope.
- [ ] Break-glass accounts are recoverable, monitored and auth requirements validated.
- [ ] Critical Conditional Access scenarios pass pilot and negative testing.
- [ ] High-risk PIM approvals and expirations work as designed.
- [ ] External access removal is confirmed in downstream resources.
- [ ] Multicloud permission remediation has accountable resource owners.
- [ ] Exceptions, support ownership and rollback are documented.

---

# 8. Security Evangelist Playbook

## 8.1 Five customer workshops

| Workshop | Discovery topic | Takeaway |
|---|---|---|
| Hybrid Identity Readiness | Forests, applications, dependencies, sync features | Hybrid identity decision tree |
| Zero Trust Access | Risk, user experience, devices, break-glass | Conditional Access policy matrix |
| Privileged Identity | Permanent admin rights, approvals, scope | PIM transition roadmap |
| Access Governance | Contractors, app owners, joiners/movers/leavers | Catalogs, packages and review plan |
| Multicloud Privilege Risk | Azure/AWS/GCP roles, services and workload identities | Defender CSPM CIEM risk backlog |

## 8.2 Customer demonstration storyboard

1. **Problem:** An employee/contractor uses an unmanaged device to reach a sensitive app.
2. **Architecture:** Show identity source, Entra control plane, CA evaluation and target resource.
3. **Demonstration:** Show What If impact and report-only CA evaluation.
4. **PIM:** Show how a test administrator requests, receives and expires role access.
5. **Governance:** Show a time-limited access package request/approval and review.
6. **CIEM:** Show a benign/sample excessive-role recommendation in a test cloud account.
7. **Evidence:** Display audit records and exception handling.
8. **Value proposition:** Connect outcomes to decreased standing privilege and faster audit response.

## 8.3 Audience-tailored messages

**CISO:** “We are reducing identity attack paths and the risk of unrecovered or excessive privilege.”

**IAM Architect:** “Design source authority, sync object boundaries and sign-in dependencies separately.”

**SOC Lead:** “Identity risk, PIM activation and emergency sign-ins should generate actionable monitoring signals.”

**Compliance Officer:** “Every entitlement must have an owner, a business reason and an auditable review outcome.”

**Operations Leader:** “Secure access must remain available during infrastructure outages and emergency administrative incidents.”

**CFO:** “We phase licensing and deployment by risk, while documenting high-availability and administrative operating costs.”

## 8.4 Objection-handling notes

- **“Cloud Sync is newer, so should everyone leave Connect immediately?”** No. Check current coverage, dependencies, migration eligibility and rollback.
- **“AD FS is required for every old app, correct?”** No. Validate genuine technical requirements and modern authentication alternatives.
- **“CA protects every file download?”** Not by itself; combine supported app/session and data-protection controls.
- **“Excluding break-glass accounts from CA removes MFA?”** Not necessarily; platform-enforced MFA and strong recovery methods must be evaluated separately.
- **“PIM makes Azure Owner safe to assign everywhere?”** No. Scope the role to actual tasks and use least privilege.
- **“Does an access review guarantee all access is gone?”** Verify outcomes, nested groups and downstream provisioning behavior.
- **“Can we buy Entra Permissions Management for CIEM?”** The standalone product was retired; assess Defender for Cloud's native CIEM capabilities.

---

# 9. Security KPIs, Testing and Evidence

*Suggested measures, not universal vendor targets.* Record baseline, scope, owner and data source for each measure.

| KPI | Measurement | Evidence |
|---|---|---|
| Sync health | Healthy agents and actionable sync errors | Provisioning/health report |
| Sign-in resilience | Authorized outage tests passed | Test report |
| Strong authentication | Users/apps within approved MFA/strength scope | Authentication report |
| CA enforcement coverage | Priority apps covered and tested | CA policy register |
| CA exception hygiene | Approved exceptions with review dates | Exception register |
| Emergency account readiness | Successful controlled tests | Emergency access audit |
| Privileged standing roles | Number of high-risk permanent active assignments | PIM baseline and trend |
| PIM policy adoption | Sensitive roles governed by desired activation policy | PIM settings report |
| Stale external identities | Partners without current access need | Guest review findings |
| Access review completion | Campaigns completed and effective removals | Review report |
| CIEM risk | High-risk unused/excessive permissions and closures | Defender CSPM findings |
| Governance effectiveness | Changes verified in target applications | Downstream access assessment |

### Evidence to include in a public GitHub portfolio
- [ ] Fictional hybrid AD-to-Entra architecture.
- [ ] Sync selection matrix and authentication choice record.
- [ ] Redacted CA configuration and What If result.
- [ ] Emergency account policy and test procedure (no secrets).
- [ ] PIM role activation and approval screenshots (test tenant).
- [ ] Access package and review output (sample identities only).
- [ ] Representative Defender for Cloud CIEM risk and remediation plan.
- [ ] Security metrics dashboard and executive risk summary.

**Privacy:** Never publish secrets, live emergency-account identifiers, tenant IDs, actual user sign-in records or customer-specific role membership in your portfolio.

---

# 10. Architecture Deliverables

## Strategy and foundation
1. Enterprise Identity Security Strategy
2. Current-State IAM Maturity Assessment
3. Hybrid Identity Requirements Register
4. Source-of-Authority Matrix
5. Connect Sync versus Cloud Sync Decision Record
6. Authentication Resilience Architecture
7. Identity Migration and Rollback Roadmap
8. Identity Threat/Risk Register

## Control architecture
9. Conditional Access Policy Matrix
10. Authentication Strength and MFA Design
11. Emergency Access Recovery Plan
12. Admin Device and Privileged Session Strategy
13. PIM Role Inventory and Eligibility Matrix
14. Privileged Activation Approval Workflow
15. Azure RBAC Scope/Custom Role Design
16. Role Review and Retention Policy
17. Identity Provisioning Architecture
18. External Identity Collaboration Model
19. Access Package Catalog/Policy Model
20. Joiner-Mover-Leaver Process Design

## Governance and assurance
21. Access Review Campaign Design
22. Governance Exception Register
23. Multicloud CIEM Assessment
24. Defender CSPM Remediation Backlog
25. Identity Audit and SIEM Requirements
26. Licensing and Commercial Assumptions
27. Identity Implementation Test Plan
28. Emergency Access Tabletop Record
29. Security KPI and Evidence Dashboard
30. Executive Zero Trust Identity Workshop Deck

---

# 11. SC-100 Scenario-Based Interpretation

### Scenario 1: Disconnected forests after a merger
**Interpretation:** Evaluate Cloud Sync for disconnected forests and centralized orchestration, while checking current advanced feature support.

### Scenario 2: Cloud sign-in must survive an AD outage
**Interpretation:** Favor PHS resilience where permitted; PTA and federation introduce live on-prem dependency.

### Scenario 3: A remote user requests HR data from an unknown laptop
**Interpretation:** Use Conditional Access risk/device signals for app access; add supported Purview/Defender for Cloud Apps controls for sensitive data/session restrictions.

### Scenario 4: A CA change blocks every administrator
**Interpretation:** Ensure monitored cloud emergency accounts, safe exclusions, report-only testing, and authentication contingency.

### Scenario 5: Developers permanently hold production Azure Owner
**Interpretation:** Redesign Azure RBAC scope, use PIM eligible access, require justified activation and review roles.

### Scenario 6: Guest auditors retain SharePoint access after the audit
**Interpretation:** Access package expiration, sponsor approval and recurring reviews; verify actual removal.

### Scenario 7: Unused service principal permissions create multicloud exposure
**Interpretation:** Assess Defender for Cloud Defender CSPM CIEM recommendations and cloud-specific role remediation, not a new Entra Permissions Management purchase.

**Exam memory hook:** **Synchronize → Authenticate → Authorize → Elevate Temporarily → Review → Revoke → Monitor.**

---

# 12. Mermaid Architecture and Process Diagrams

## 12.1 Hybrid identity and authentication architecture

```mermaid
flowchart TB
  AD1[AD Forest East] --> AG1[Provisioning Agent / Sync Engine]
  AD2[Disconnected AD Forest West] --> AG2[Provisioning Agent]
  AG1 --> E[Microsoft Entra ID]
  AG2 --> E
  E --> CA[Conditional Access]
  CA --> AP[Enterprise Applications]
  E --> A[PHS Cloud Authentication]
  E -. When selected .-> B[PTA / Federation Dependency]
  B --> AD1
```

## 12.2 Conditional Access decision and emergency design

```mermaid
flowchart LR
 S[User, Risk, Device, Location, App] --> C[Conditional Access Policy Evaluation]
 C --> D{Policy Decision}
 D -->|Block| X[Reject Access]
 D -->|Conditions required| M[MFA / Authentication Strength / Compliance]
 M --> G[Grant When All Applicable Controls Pass]
 EA[Emergency Access Accounts] --> EX[Documented CA Exclusion]
 EX --> MON[Strong Independent Security and Alerting]
```

## 12.3 PIM activation and governance flow

```mermaid
flowchart LR
 U[Eligible Administrator] --> R[Request Privileged Role]
 R --> J[Justification, MFA, Ticket Conditions]
 J --> A{Approval Required?}
 A -->|Yes| P[Authorized Approver]
 A -->|No| T[Activate in Approved Scope]
 P --> T
 T --> E[Time-Limited Access]
 E --> V[Expiry and Audit]
 V --> Q[Recurring Access Review]
```

## 12.4 Access governance and multicloud permissions

```mermaid
flowchart TB
 O[Business Resource Owner] --> C[Catalog and Access Package]
 U[Employee or External Partner] --> R[Access Request]
 R --> C
 C --> A[Approval and Expiration Policy]
 A --> G[Group, Application or Site Access]
 G --> V[Access Review]
 V --> X[Renew or Remove]
 AZ[Azure IAM] --> M[Defender for Cloud CIEM]
 AWS[AWS IAM] --> M
 GCP[Google Cloud IAM] --> M
 M --> P[Permission Risk and Attack Path Findings]
 P --> F[Cloud Owner: Least-Privilege Remediation]
```

> Mermaid diagrams are conceptual architecture aids, not exhaustive protocols, identity trust boundaries, or product deployment requirements.

---

# 13. Official Microsoft Learning References

| Topic | Microsoft Learn documentation |
|---|---|
| Cloud Sync migration decision | [Cloud Sync decision guide](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/connect-to-cloud-sync-decision-guide) |
| Cloud Sync architecture | [What is Microsoft Entra Cloud Sync?](https://learn.microsoft.com/en-us/entra/identity/hybrid/cloud-sync/what-is-cloud-sync) |
| Sync tooling comparison | [Synchronization tools](https://learn.microsoft.com/en-us/entra/identity/hybrid/sync-tools) |
| Supported scenarios | [Common hybrid scenarios](https://learn.microsoft.com/en-us/entra/identity/hybrid/common-scenarios) |
| Auth selection | [Choose hybrid authentication](https://learn.microsoft.com/en-us/entra/identity/hybrid/connect/choose-ad-authn) |
| Hybrid auth resilience | [Build resilient hybrid identity](https://learn.microsoft.com/en-us/entra/architecture/resilience-in-hybrid) |
| Conditional Access | [Conditional Access overview](https://learn.microsoft.com/en-us/entra/identity/conditional-access/overview) |
| CA conditions | [Conditional Access conditions](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-conditions) |
| CA evaluation | [What If tool](https://learn.microsoft.com/en-us/entra/identity/conditional-access/what-if-tool) |
| CA rollout | [Analyze report-only impact](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) |
| Emergency accounts | [Manage emergency access accounts](https://learn.microsoft.com/en-us/entra/identity/role-based-access-control/security-emergency-access) |
| PIM deployment | [Plan a PIM deployment](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-deployment-plan) |
| PIM role policy | [Configure role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-how-to-change-default-settings) |
| Entitlement management | [What is entitlement management?](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-overview) |
| External access | [Govern access for external users](https://learn.microsoft.com/en-us/entra/id-governance/entitlement-management-external-users) |
| Recertification | [What are access reviews?](https://learn.microsoft.com/en-us/entra/id-governance/access-reviews-overview) |
| Review deployment | [Plan access reviews](https://learn.microsoft.com/en-us/entra/id-governance/deploy-access-reviews) |
| Multicloud CIEM | [CIEM in Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/permissions-management) |
| CIEM enablement / retirement | [Enable CIEM in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-permissions-management) |

**Technical currency notes (reviewed December 2026)**
- Cloud Sync is Microsoft's strategic direction for many hybrid scenarios; the supported combination of features must still be validated.
- Hybrid **sync mechanism ≠ authentication method**.
- Good emergency account design must consider mandatory MFA independently of CA exceptions.
- **Microsoft Entra Permissions Management is retired**; native **Defender for Cloud CIEM** remains applicable.
- PIM, risk-based CA and governance capabilities require appropriate entitlement/licensing.

---

# 14. Final Security Evangelist Message

## Five identity architecture questions

| Domain | Key evangelist question |
|---|---|
| Hybrid Identity | How will identities stay synchronized and cloud sign-in remain robust? |
| Conditional Access | How is risk, device posture and app sensitivity reflected in access decisions? |
| Privileged Access | Can critical privileged tasks be completed without permanent broad permissions? |
| Identity Governance | How do we know access is approved, current and removed when no longer needed? |
| Multicloud CIEM | Which person or workload can reach sensitive cloud resources with excess permissions? |

### The architect's operating sequence

**Business requirements → Identity discovery → Hybrid design → Modern authentication → Conditional Access → PIM → Access Governance → CIEM → Validation → Continuous improvement.**

### The evangelist's commitment
1. Explain identity architecture in the language of business risk.
2. Design for both security **and continuing availability**.
3. Demonstrate real access decisions using safe test identities and controlled policies.
4. Show approval, expiry, review and audit evidence, not merely screenshots of settings.
5. Recognize lifecycle changes and product retirement before recommending a solution.
6. Develop measured, phased modernization guidance suitable for enterprise stakeholders.

> **Final message:** “Identity is not secured when an account is created. It is secured when every access is appropriately verified, every privilege is limited, every entitlement is governed, and every exception remains recoverable and auditable.”

---

**Suggested repository location:** `SC100-Architecture/Identity-Access-Management-Microsoft-Entra/README.md`  
**Document status:** Portfolio reference guide; implementation steps are recommendations and should be checked against active Microsoft Learn articles and customer-specific requirements.  
**Public-portfolio warning:** Use fictional users, redacted screenshots and nonproduction environments.
