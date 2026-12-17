# 🛡️ Zero Trust Principles & Rapid Modernization Plan (RaMP)

> **Microsoft Security Evangelist & Cybersecurity Architect Implementation Guide** | SC-100 | Zero Trust | Security Solutioning | Microsoft Entra | Microsoft Defender | Microsoft Sentinel

**Prepared for:** Megh Nath Manjhi  
**Portfolio:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Evangelists, Cybersecurity Architects, consultants, presales teams, CISOs, and SC-100 learners  
**Document type:** GitHub README, scenario-driven architecture guide, implementation checklist, customer workshop and executive talk-track reference

> **Scope note:** The scenarios are fictional. The recommendations are architecture and security solutioning practices, not a guarantee that every named feature is included in every Microsoft license. Test changes in a lab or authorized tenant. Confirm feature support, licensing, permissions and customer-specific requirements before implementation.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Zero Trust: Verify Explicitly](#2-zero-trust-verify-explicitly)
3. [Zero Trust: Use Least Privilege Access](#3-zero-trust-use-least-privilege-access)
4. [Zero Trust: Assume Breach](#4-zero-trust-assume-breach)
5. [Rapid Modernization Plan (RaMP)](#5-rapid-modernization-plan-ramp)
6. [Integrated Enterprise Zero Trust Scenario](#6-integrated-enterprise-zero-trust-scenario)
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

## 1.1 Why Zero Trust matters

Zero Trust is a security strategy, **not a single product or a synonym for MFA**. It replaces implicit trust in a network location, user, application or device with explicit decisions backed by risk-relevant context. Microsoft's three enduring principles are **Verify explicitly**, **Use least privilege access**, and **Assume breach**. Recent Microsoft guidance also uses **“assume compromise”** to emphasize detection, containment and recovery.

| Principle / Plan | Architect's question | Objective | Primary Microsoft capabilities | Key evidence |
|---|---|---|---|---|
| **Verify Explicitly** | Should this identity, in this context, access this resource now? | Context-aware, risk-based authorization | Entra ID, Conditional Access, Intune, ID Protection, Defender for Cloud Apps | Sign-in logs, CA evaluation, device compliance |
| **Least Privilege** | Does this actor need these rights, at this scope, for this duration? | Eliminate over-privilege and standing access | Entra PIM, Azure RBAC, Entra ID Governance, managed identities | Eligible assignments, approval, activation and review logs |
| **Assume Breach** | If one control fails, how far can compromise spread and how quickly can we respond? | Contain, detect, investigate and recover | NSGs, Azure Firewall, Defender for Cloud, Defender XDR, Sentinel, Azure Backup | Segmentation tests, telemetry, IR drill results |
| **RaMP** | Which actions reduce risk fastest without jeopardizing the business? | Sequence high-impact modernization | Zero Trust assessment, Entra, Intune, Defender, Sentinel, Purview, Azure Policy | Prioritized roadmap, owners, risk trend and verification |

## 1.2 Universal solutioning method

1. **Discover:** Business processes, crown jewels, identities, devices, applications, networks, data, assets and constraints.
2. **Assess:** Attack surface, permissions, controls, current telemetry and operational readiness.
3. **Design:** Relevant trust boundaries, least-privilege roles and protective controls.
4. **Implement:** Test-approved policies and integrations in logical phases.
5. **Validate:** Demonstrate expected allowed/blocked outcomes and response/recovery.
6. **Operate:** Measure posture, review exceptions and continually refine controls.
7. **Evangelize:** Explain the business concern, design choice, demo result and quantified improvement.

**Key architect distinction:** Authentication proves something about an identity; authorization decides what that identity can do. Risk/context-aware access, privilege reduction and breach containment must work **together**.

---

# 2. Zero Trust: Verify Explicitly

## 2.1 Objective and key notes

**Principle:** Authenticate and authorize using relevant identity, location, device posture, workload, resource, behavior and risk signals. No user, device or service becomes trusted merely because it was previously authorized or is on an internal network.

**Security Evangelist explanation:** “We do not simply ask *who is signing in?* We ask *who, from which device and context, to access what, under what level of risk?*”

## 2.2 Fictional customer scenario

**Situation:** A remote employee attempts to download confidential HR files using an unmanaged personal laptop while signing in from a country not previously associated with the account.

**Risks:** Unauthorized data exposure, credential theft, potentially noncompliant endpoint, unusual sign-in context and uncontrolled local copies.

**Required outcome:** Protect the HR repository while enabling legitimate employees to use approved access paths.

### Important architectural nuance

- A **new country** is an investigative signal, not automatic proof of compromise.
- **MFA alone does not make an unmanaged device compliant.** If the business requires a compliant device, configure that separate grant requirement.
- Conditional Access works at the supported application/resource and sign-in/session level. **File-specific download restrictions** call for complementary session controls and data protection, such as supported Defender for Cloud Apps session policies and Purview classification/DLP.
- A policy that blocks all access is different from one that permits browser-only access while restricting downloads. Choose deliberately.

## 2.3 Discovery questions for solutioning

- [ ] Where are the HR files stored: SharePoint/OneDrive, a SaaS app or a custom application?
- [ ] Are they classified/labeled as confidential; how are HR staff and external partners distinguished?
- [ ] Is the user's device enrolled in Intune and reporting compliant?
- [ ] What identity and sign-in risk signals and licenses are available?
- [ ] Is browser access acceptable on unmanaged devices, or is managed-device-only mandatory?
- [ ] Which countries/locations are expected, and how will legitimate travelers be handled?
- [ ] Are applications supported for the intended Conditional Access and session controls?
- [ ] What must be logged and retained for security investigations and privacy requirements?

## 2.4 Recommended control architecture

| Layer | Responsibility | Illustrative technology |
|---|---|---|
| Identity | Authenticate, evaluate sign-in risk | Microsoft Entra ID, ID Protection |
| Policy decision | Apply conditional access based on user/device/location/risk | Entra Conditional Access |
| Device trust | Assess enrollment, compliance and device health | Microsoft Intune, Defender for Endpoint |
| Session protection | Limit sensitive file downloads from unmanaged endpoints where supported | Defender for Cloud Apps, Conditional Access App Control |
| Data protection | Classify and apply sensitivity/DLP controls | Microsoft Purview |
| Detection and investigation | Investigate unusual sign-ins and downloads | Entra sign-in logs, Defender XDR, Sentinel |

## 2.5 Solution implementation checklist

### A. Identity and device readiness
- [ ] Define protected HR app/resource and target user group.
- [ ] Establish Intune device compliance requirements before using compliant-device policies.
- [ ] Confirm identity-risk policy eligibility and how risk is evaluated.
- [ ] Plan protected emergency-access accounts and exclusions to avoid accidental tenant lockout.
- [ ] Confirm any service/workload identities are addressed through applicable separate controls.

### B. Conditional Access policy design
- [ ] Create a clearly named policy scoped to HR users and the intended application/resource.
- [ ] Consider contextual conditions such as location, device state and risk (as supported).
- [ ] Decide whether to **block access**, **require phishing-resistant MFA**, **require a compliant device**, or combine conditions.
- [ ] Understand **require all** versus **require one** selected grant controls; do not accidentally let MFA substitute for device compliance.
- [ ] Start in **report-only**, then inspect results and use the What If tool before enforcement.
- [ ] Roll out to a controlled pilot, document exceptions, then broaden appropriately.

**Portal reference:** Microsoft Entra admin center → **Entra ID → Conditional Access → Policies**. Interface labels can change.

### C. Sensitive download protection
- [ ] Apply appropriate Purview labels to HR data and validate labeling coverage.
- [ ] For a supported app, evaluate Defender for Cloud Apps Conditional Access App Control session policies.
- [ ] Consider **block downloads from unmanaged devices**, rather than blanket denial when read-only access is acceptable.
- [ ] Review unsupported client types and possible bypass paths before claiming full control.
- [ ] Test download, view, print/copy and authorized managed-device scenarios according to supported policy behavior.

### D. Detection and evidence
- [ ] Inspect Entra sign-in and Conditional Access evaluation logs.
- [ ] Verify Intune compliance status is presented correctly.
- [ ] Confirm policy outcomes for managed and unmanaged test devices.
- [ ] Record Defender for Cloud Apps session decisions where applicable.
- [ ] Document incident escalation for unexpected high-risk behavior.

## 2.6 Expected demo validation

| Approved test | Expected result |
|---|---|
| Authorized HR user + compliant managed device + satisfied sign-in controls | Access allowed according to policy |
| HR user + unmanaged device + strict compliant-device requirement | Access denied if requirement cannot be met |
| HR user + unmanaged browser + permitted limited session | Sensitive download blocked if supported session policy applies |
| HR user + unexpected location / elevated detected risk | Applicable risk policy enforces its configured result; investigate alert |
| Emergency access account tested via documented recovery procedure | Recovery access preserved and monitored |

**Do not assume:** Entra automatically recognizes all “new country” scenarios as high risk, or that a Conditional Access policy by itself knows an individual file's label.

## 2.7 Evangelist talk track

> “The goal is not to distrust employees. It is to protect confidential information using conditions that reflect the current risk of an access request. We can allow collaboration while preventing uncontrolled downloads to personal devices.”

**Customer deliverables:** Conditional Access policy matrix, device trust standard, protected app inventory, DLP/session policy design, pilot report and sanitized screenshots.

---

# 3. Zero Trust: Use Least Privilege Access

## 3.1 Objective and key notes

**Principle:** Give each user, developer, service and agent **only the permissions required**, at the **smallest feasible scope**, for **the shortest necessary duration**.

- **JIT:** Just-in-Time access. Make privileged roles available temporarily when needed.
- **JEA:** Just-Enough-Administration. Restrict which actions can be performed; do not confuse this with PIM. JEA is also the name of a Windows PowerShell security technology; in Azure, apply least privilege primarily through appropriately scoped RBAC and identity design.
- **PIM:** Privileged Identity Management. Manages eligible privileged assignments and configurable role activation controls.
- **RBAC:** Role-based access control. Determines who can perform which actions at a given Azure scope.

## 3.2 Fictional customer scenario

**Situation:** Developers have standing **Owner** permissions across production subscriptions.

**Business risk:** Excessive permissions, unauthorized changes, accidental service disruption, privilege abuse, inconsistent accountability and increased blast radius if an account is compromised.

**Required outcome:** Preserve essential developer operations without permanent broad privileges.

## 3.3 Discovery questions

- [ ] Which developers truly need production write or access-administration rights?
- [ ] Which tasks are routine/read-only versus emergency/high-impact?
- [ ] Which scopes are necessary: management group, subscription, resource group or individual resource?
- [ ] Can built-in narrow roles meet the requirement before creating a custom role?
- [ ] Are deployments performed by pipelines or personal accounts?
- [ ] What approval workflow, change ticket and access duration are required?
- [ ] What is the emergency access strategy if PIM/Entra processes are unavailable?
- [ ] How will privileged activities and role assignments be audited?

## 3.4 Target security design

| Risk | Architecture decision | Technology |
|---|---|---|
| Permanent Owner access | Replace with eligible role assignment and timed activation where supported | Entra PIM for Azure resources |
| Excessive scope | Assign only required resource group/resource scope | Azure RBAC |
| Excessive actions | Prefer narrow built-in role; use custom role when justified | Azure custom RBAC roles |
| Unreviewed elevation | Approval, MFA/authentication, justification and limits | PIM role settings |
| Credential-heavy automation | Prefer managed/federated workload identities | Entra managed identities/workload federation |
| Account misuse | Monitor privilege activations and resource changes | Entra audit logs, Azure Activity Log, Sentinel |

## 3.5 Implementation checklist

### A. Access inventory
- [ ] Export and review current **Owner**, **Contributor**, **User Access Administrator** and custom role assignments.
- [ ] Identify standing assignments, inherited roles, service principals and unused roles.
- [ ] Separate **control-plane** permissions from **data-plane** permissions.
- [ ] Classify roles as read-only, standard change, high privilege or emergency.

### B. Role and scope engineering
- [ ] Remove unjustified broad production permissions through approved change control.
- [ ] Prefer exact built-in roles; create custom roles only when narrowly tailored actions are required.
- [ ] Assign at the lowest practical scope.
- [ ] Separate platform administration from application deployment and approvals.
- [ ] Validate actual workflows under the new role before removing old entitlements.

### C. PIM controls
- [ ] Onboard applicable Azure resource roles into privileged access governance.
- [ ] Convert appropriate standing active assignments to **eligible** assignments.
- [ ] Configure activation duration, justification, authentication, approval and notifications as appropriate.
- [ ] Select delegated approvers and define escalation/exception processes.
- [ ] Evaluate periodic access review and inactive entitlements.
- [ ] Restrict emergency elevation; monitor and test recovery access separately.

**Portal reference:** Microsoft Entra admin center → **ID Governance → Privileged Identity Management → Azure resources**.

**Important nuance:** PIM settings are defined **per resource and per role**; hierarchically higher settings aren't automatically inherited to a lower resource. Check every relevant scope. Role deactivation can also take time to reflect within an application due to caching.

### D. Validation
- [ ] Developer without active elevation cannot perform prohibited production actions.
- [ ] Eligible developer submits activation justification.
- [ ] Approval, authentication and duration behave as configured.
- [ ] Authorized task succeeds only after activation.
- [ ] Access expires / deactivates and audit trail is retained.
- [ ] Unapproved request is not granted elevation.
- [ ] Deployment automation continues through intentionally scoped identities.

## 3.6 Illustrative permission redesign

| Persona | Legacy state | Recommended target example |
|---|---|---|
| Developer | Standing Owner on production subscription | Reader by default; eligible narrow deployment role only if justified |
| Production operator | Broad Contributor | Eligible Contributor at required resource group or narrower custom role |
| Access administrator | Permanent User Access Administrator | Eligible, approval-controlled Azure resource role |
| CI/CD pipeline | Long-lived credential with subscription Owner | Managed or federated identity with minimum required deployment scope |
| Security auditor | Broad administrative access | Security Reader / Reader as appropriate |

## 3.7 Evangelist talk track

> “Our developers should still be productive. Least privilege changes *how much access they have*, *where they have it*, and *for how long*. PIM governs temporary elevation, while Azure RBAC defines the permitted actions and scope.”

**Customer deliverables:** Privileged role inventory, Azure RBAC matrix, PIM role settings, elevation workflow, access review schedule, change and rollback plan, validation evidence.

---

# 4. Zero Trust: Assume Breach

## 4.1 Objective and key notes

**Principle:** Architect for the possibility that a user, endpoint, application, VM, identity or network segment is compromised. **Limit what the attacker can reach, collect relevant evidence quickly, contain the incident, and restore operations.**

**Evangelist framing:** “Prevention is necessary but cannot be our only line of defense. Design so a local incident does not automatically become an enterprise-wide outage.”

## 4.2 Fictional customer scenario

**Situation:** A production web server VM is compromised because of an unpatched vulnerability. Other application and database servers are reachable inside the same VNet.

**Business risks:** Lateral movement, data compromise, privilege escalation, destructive activity and service downtime.

**Required outcome:** Limit the blast radius, detect abnormal behavior, enable authorized incident containment and recover safely.

## 4.3 Discovery questions

- [ ] Which applications and data share the affected VNet/subnets?
- [ ] Are connectivity flows documented, or are broad east-west rules permitted?
- [ ] Are management ports internet-accessible?
- [ ] Are VM service identities overprivileged? Where are secrets stored?
- [ ] Are Defender for Servers/Endpoint/Cloud protections enabled and healthy?
- [ ] Which host, network, platform, identity and app logs are available?
- [ ] What are business RTO/RPO, backup immutability needs and incident roles?

## 4.4 Reference control design

| Layer | Required defense | Microsoft solutions |
|---|---|---|
| Network | Separate web, app and data tiers; control east-west and egress | NSGs, ASGs, Azure Firewall, Azure Virtual Network Manager |
| Administrative access | Restrict RDP/SSH paths and elevated roles | Azure Bastion, Entra PIM, Azure RBAC |
| Host security | Detect malware/exploitation, harden and patch | Defender for Servers, Defender for Endpoint, Azure Update Manager |
| Cloud posture | Exposed-resource and configuration assessment | Microsoft Defender for Cloud, Azure Policy |
| Secrets/data | Restrict credentials, encryption, database permissions | Managed identities, Key Vault, service encryption |
| Detection | Correlate cross-domain evidence and investigate | Defender XDR, Microsoft Sentinel, Azure Monitor |
| Recovery | Rebuild trusted workloads and restore verified backups | Azure Backup, Azure Site Recovery and customer recovery processes |

## 4.5 Security implementation checklist

### A. Minimize blast radius
- [ ] Document approved web-to-app and app-to-data flows.
- [ ] Separate high-trust and low-trust workloads into suitable subnets/segments.
- [ ] Use **deny-by-default** NSG/ASG rules with justified exceptions.
- [ ] Use Azure Firewall and centralized policies for flows requiring central inspection.
- [ ] Restrict unnecessary public IPs, RDP, SSH and management paths.
- [ ] Constrain service identities and resource permissions.
- [ ] Confirm allowed traffic still supports application function.

### B. Harden and protect infrastructure
- [ ] Establish VM lifecycle, patching, vulnerability and configuration baselines.
- [ ] Enable appropriate supported Defender plans and endpoint protections.
- [ ] Store secrets in Key Vault rather than VM files or scripts.
- [ ] Use secure TLS connections and supported encryption at rest.
- [ ] Define monitored backups and recovery testing requirements.

### C. Detect and investigate
- [ ] Collect relevant Azure Activity, firewall/network, VM security and application logs.
- [ ] Connect appropriate workloads and detectors to Defender and Sentinel.
- [ ] Write detection use cases for suspicious cross-segment access and privilege changes.
- [ ] Correlate events across endpoint, identity, network and cloud telemetry.
- [ ] Define escalation, evidence retention, threat-hunting and triage responsibilities.

### D. Contain and recover
- [ ] Preapprove incident actions for isolation, credential revocation and resource recovery.
- [ ] Validate that isolation measures can be applied by authorized responders.
- [ ] Use clean rebuild/recovery approaches rather than trusting an unverified compromised VM.
- [ ] Test restoration of application/data and required service dependencies.
- [ ] Document lessons learned and remediate the exploited weakness.

## 4.6 Validation matrix

| Authorized test | Expected security outcome |
|---|---|
| Web tier accesses required app endpoint | Allowed only for approved ports/flows |
| Web tier attempts unrelated database/admin connection | Blocked by effective network rules |
| Administrator tries direct public RDP/SSH where prohibited | Not reachable |
| Supported endpoint/VM detection raises a safe test alert | Incident/alert visible to designated responder |
| Containment tabletop exercise | Named approvers, clear escalation and communication |
| Restoration drill | Demonstrably recovers within customer-defined objectives |

**Limitations:** NSGs and Azure Firewall are segmentation/traffic controls; they do not guarantee elimination of all lateral movement. Likewise, encryption does not make a compromised authorized identity harmless. Layer controls, secure identities, reduce privilege and continuously validate.

## 4.7 Evangelist talk track

> “Assume breach does not mean accepting compromise. It means making sure that when a server is breached, we have limited reachability, rapid visibility, clear response authority and a recoverable service.”

**Customer deliverables:** Network trust-boundary diagram, approved traffic matrix, detection coverage map, incident runbooks, backup/recovery test evidence, residual risk summary.

---

# 5. Rapid Modernization Plan (RaMP)

## 5.1 Purpose and important version distinction

**RaMP is a method of rapidly prioritizing and implementing security improvements** rather than attempting every Zero Trust change at once.

There are related Microsoft RaMP materials with different emphases:

1. **Zero Trust RaMP access checklists:** Identity, endpoints, applications and network trust validation.
2. **Privileged Access RaMP:** Privileged identities, credential management and secured administration.
3. **Security RaMP for AI-enabled attacks (December 2026 guidance):** **Ten prioritized cross-team steps**, beginning with collaboration, continuity and response, and then critical prevention controls.

**Do not present a fictional “identity first, then endpoint” order as Microsoft's universal current top-ten RaMP.** Identity/device controls are excellent foundational workstreams, but Microsoft’s December 2026 Security RaMP prioritizes resilience and coordinated action as well.

## 5.2 Fictional executive scenario

**Situation:** Leadership asks for a pragmatic Zero Trust modernization roadmap, with near-term risk reduction and no “boil the ocean” transformation program.

**Architect's response:** Identify the company's critical services and known weaknesses, select high-impact controls, fund continuity and response, assign delivery owners, and prove progress through specific measurable outcomes.

## 5.3 Current Microsoft Security RaMP: ten priority actions

The following ten headings reflect Microsoft's December 2026 high-priority plan. Specific technical products and deliverables below are recommended **solutioning examples**.

| # | Microsoft priority | Focus | Recommended architect / evangelist action |
|---|---|---|---|
| **1** | Build and refine cross-team process | Collaborate | Establish business/security/IT decision rights, incident escalation, reporting responsibilities and governance cadence |
| **2** | Build and refine an agentic operating model | Collaborate | Inventory security and business AI agents; assign owners, approval rules, activity logs, stop/override processes |
| **3** | Define your minimum viable company | Recover | Identify which business services, people, data and suppliers must continue during severe disruption |
| **4** | Define critical systems | Recover | Map critical apps, identity systems, backups, data stores and dependencies; threat-model their exposure |
| **5** | Harden critical systems | Recover | Protect privileged identities and app identities; secure exposed services; segment critical infrastructure |
| **6** | Take and validate backups | Recover | Protect backups, separate permissions, conduct restoration tests, validate RTO/RPO |
| **7** | Acquire incident response retainer and surge capacity | Respond | Agree on specialist response resources, decision authority and emergency contacts |
| **8** | Build process and run exercises | Respond | Conduct ransomware/admin-compromise tabletop scenarios and recovery drills |
| **9** | Require phishing-resistant MFA | Prevent | Prioritize administrators and critical identities, define passkeys/FIDO2/Windows Hello for Business strategy as applicable |
| **10** | Fund continuous remediation | Prevent | Maintain asset exposure, vulnerability intake, approved patch windows and recurring funding |

**Sequencing nuance:** Microsoft recommends collaboration first and places recovery/response before prevention in this RaMP because no preventive control is perfect. Adapt the order to specific customer risks and run activities in parallel when practical.

## 5.4 Supporting technical modernization workstreams

These pillar workstreams support the strategic plan; they are **not a substitute for the top ten steps**.

### Identity
- [ ] Inventory high-impact accounts and apps.
- [ ] Enforce suitable strong/phishing-resistant authentication.
- [ ] Implement Conditional Access with tested exclusions.
- [ ] Adopt PIM/JIT, least-privilege RBAC and identity lifecycle governance.
- [ ] Protect on-premises AD/identity bridges and workload identities.

### Devices / endpoints
- [ ] Establish device inventory, enrollment and compliance state.
- [ ] Connect Microsoft Intune and Defender for Endpoint where supported.
- [ ] Configure endpoint security baselines, EDR, vulnerability remediation and ASR.
- [ ] Require appropriate device trust for critical application access.

### Applications and workloads
- [ ] Inventory critical business apps and authentication methods.
- [ ] Replace unnecessary legacy authentication.
- [ ] Secure service identities, API permissions and application secrets.
- [ ] Apply DevSecOps testing and infrastructure baselines.

### Data
- [ ] Identify and classify regulated/confidential information.
- [ ] Apply sensitivity labels, DLP, encryption and secure sharing controls.
- [ ] Monitor anomalous access and data transfers.

### Infrastructure and networks
- [ ] Discover public-facing and high-priority assets.
- [ ] Reduce elevated privileges and vulnerable exposures.
- [ ] Implement segmentation and privileged administrative access restrictions.
- [ ] Apply Azure Policy/MCSB controls, supported workload protection and patch governance.

### SecOps, response, resilience
- [ ] Onboard high-priority telemetry to supported Defender/Sentinel workflows.
- [ ] Create incident taxonomy, playbooks, response authority and exercises.
- [ ] Protect backup platform, validate restoration and trend unresolved risk.

### AI governance
- [ ] Inventory agents, permissions, actions and business sponsors.
- [ ] Define human approval for consequential operations.
- [ ] Monitor agent activity and rehearse stop/containment procedures.

## 5.5 RaMP solutioning approach by phase

> **Illustrative execution phases, not official delivery-duration commitments.**

| Phase | Key questions | Lead outputs |
|---|---|---|
| **Discover** | What business must survive? What is exposed? Who owns it? | Crown-jewel map, dependency diagram, risk inventory |
| **Prioritize** | Which gaps expose the largest business impact? | Quick-win shortlist, funding decision, risk acceptance |
| **Pilot** | Does the proposed control work without accidental disruption? | Test scenarios, report-only assessments, rollback plan |
| **Deploy** | Can we execute repeatably with accountable owners? | Approved configurations, privileged workflows, log onboarding |
| **Validate** | Can we demonstrate prevented, limited and detected risk? | Test records, remediation evidence, tabletop outputs |
| **Sustain** | Who reviews drift, residual risk and emerging threats? | KPI dashboard, monthly backlog, exception reviews |

## 5.6 Priority scoring model (recommended consulting heuristic)

For each proposed initiative, score **business impact, observed exposure, likelihood/exploitability, control gap and operational urgency** and consider implementation effort/dependency. Do not assign invented weights without a customer risk methodology. Separate prerequisites needed to prevent lockout or service interruption from actions that are merely convenient.

### Example backlog

| Initiative | Why now? | Owner | Validation |
|---|---|---|---|
| Secure emergency administrative access | Prevent dangerous lockout while enforcing policies | Identity lead | Recovery-account exercise |
| Phishing-resistant admin authentication | Protect powerful identities | Identity lead | Auth-strength policy results |
| Remove standing production Owner assignments | Reduce blast radius of stolen developer credentials | Cloud platform lead | PIM / RBAC evidence |
| Protect critical VM/application networks | Contain lateral movement | Network lead | Approved/denied flow tests |
| Verify backups for crown-jewel systems | Reduce business downtime | Recovery lead | Restore completion evidence |
| Improve high-impact detections | Detect cross-domain compromise | SOC lead | Alert and escalation tests |
| Govern AI agents | Reduce over-privileged automation risk | AI governance lead | Agent inventory/approval records |

## 5.7 RaMP evangelist talk track

> “Rapid modernization is not about installing everything at once. Together we will identify what the business cannot afford to lose, establish recovery and incident readiness, strengthen critical preventive controls and use evidence to show improvement.”

**Executive deliverables:** One-page risk heatmap, priority initiative register, named responsibilities, agreed sequencing/dependencies, security outcome metrics, budget assumptions and decision log.

---

# 6. Integrated Enterprise Zero Trust Scenario

**Fictional customer:** A financial-services enterprise with remote employees, a production Azure application, developers with broad permissions and a leadership-driven modernization program.

| Stage | Finding | Zero Trust / RaMP response | Success evidence |
|---|---|---|---|
| 1 | Unmanaged laptop attempts confidential HR download | Verify explicitly with Entra CA, device compliance, supported session/DLP controls | Blocked access/download and relevant logs |
| 2 | Developers hold standing production Owner | Least privilege with PIM and scoped RBAC | Eligible assignments, controlled elevation, no permanent unjustified Owner |
| 3 | Production web VM is compromised | Assume breach through segmentation, EDR, Defender, Sentinel and practiced recovery | Restricted network paths, alert workflow and restoration test |
| 4 | Executives need fast transformation | RaMP: recognize critical business, fund and sequence cross-team resilience, response and prevention | Executive-approved roadmap and tracked evidence |

### Unified demonstration storyline
1. **Business:** Explain the HR confidentiality and financial-service availability risk.
2. **Identity:** Show a Conditional Access report-only/pilot decision.
3. **Privilege:** Show eligible PIM elevation with limited scope and duration.
4. **Infrastructure:** Explain permitted versus denied access across web/app/data tiers.
5. **SOC:** Review a lab-generated incident and related response runbook.
6. **Executive:** Show prioritized RaMP initiatives, ownership, results and remaining gaps.

---

# 7. Master Implementation Checklist

| Area | Required actions | Tools |
|---|---|---|
| [ ] Context-aware authentication | Strong MFA, user/device risk, CA pilot and exclusions | Entra ID, Conditional Access, ID Protection |
| [ ] Device trust | Enrollment, compliance, threat signal | Intune, Defender for Endpoint |
| [ ] Data / session protection | Confidentiality labels, download limits and DLP | Purview, Defender for Cloud Apps |
| [ ] Access minimization | Scope permissions, remove Owner standing access | Azure RBAC, Entra PIM |
| [ ] Workload identities | Restrict app/pipeline privileges, secure secrets | Managed identities, Key Vault |
| [ ] Network containment | NSG/ASG restrictions, firewall and private access | Azure Firewall, VNets, NSGs, Private Link |
| [ ] VM hardening | Patching, vulnerability and EDR controls | Defender for Cloud/Endpoint, Update Manager |
| [ ] Unified SecOps | Telemetry, alerts, investigation, playbooks | Defender XDR, Sentinel, Logic Apps |
| [ ] Continuity | Verified backups, RTO/RPO and response exercises | Azure Backup, Site Recovery |
| [ ] Modernization | Risk discovery, owner, funding, phased backlog | RaMP, security adoption governance |
| [ ] AI agent accountability | Inventory, permissions, approvals, monitoring | Entra, Purview, supported agent management tools |

---

# 8. Security Evangelist Playbook

## 8.1 Required advisory skills

- [ ] Distinguish identity **authentication** from authorization and adaptive access.
- [ ] Explain why MFA does not guarantee a compliant endpoint or prevent all data downloads.
- [ ] Explain **JIT versus JEA versus RBAC versus PIM** accurately.
- [ ] Show segmentation as breach-containment, not infallible protection.
- [ ] Explain executive recovery priorities when prevention fails.
- [ ] Map technical architecture decisions to business impact, licensing and operational constraints.
- [ ] Disclose coverage limits and avoid promising automation not enabled by the tenant.

## 8.2 Customer workshop portfolio

| Workshop | Customer question | Practical demo | Deliverable |
|---|---|---|---|
| Verify Explicitly | How do we protect sensitive HR content from risky access? | Entra CA + managed/unmanaged device outcomes | Access-policy matrix |
| Least Privilege | How can developers get production access without standing Owner? | PIM activation + narrow RBAC | Privileged-access blueprint |
| Assume Breach | Can a web server incident spread to databases? | NSG effective-rule tests + monitoring | Segmentation/incident architecture |
| Security RaMP | What should we do first? | Crown-jewel and priority backlog workshop | Executive roadmap and metrics |

## 8.3 Standard 7-part demo structure

1. **Customer pain:** What business process is at risk?
2. **Threat scenario:** What could go wrong?
3. **Zero Trust principle:** Why does the suggested control address it?
4. **Architecture:** Show trust boundaries, decisions and telemetry.
5. **Configuration:** Explain the Microsoft services and deployment prerequisites.
6. **Validation:** Demonstrate approved positive and negative test cases.
7. **Executive outcome:** Translate technical evidence into risk reduction and next actions.

## 8.4 Reusable speaking notes

> **For a CISO:** “We reduce the likelihood and impact of compromise through context-aware access, temporary privileges, segmented systems and rehearsed recovery.”

> **For IT administration:** “We will test before enforcement, assign owners and preserve emergency recovery paths so security controls do not unintentionally take critical services offline.”

> **For developers:** “Temporary, scoped access lets you do necessary production work without keeping unrestricted permissions around the clock.”

> **For a board or business leader:** “RaMP establishes a risk-prioritized program with named owners, proven improvements and a plan to continue operating when defenses fail.”

## 8.5 Demo safety and capability boundaries

- Use **fictional accounts, data and resources** in an isolated lab.
- Do not run live exploitation against production systems.
- Never publish credentials, full tenant identifiers, sensitive telemetry or real employee data.
- Avoid claiming a policy has prevented all exfiltration or lateral movement; demonstrate the **specific validated scenario**.
- Record prerequisites, license/feature assumptions, test scope, results and limitations.

---

# 9. Security Metrics and Evidence

These are recommended KPI categories; set numerical targets using customer baselines and risk appetite.

| Measure | Evidence or calculation idea |
|---|---|
| Strong sign-in protection | Applicable users/admins with phishing-resistant MFA and CA protection |
| Managed device access | Proportion of critical-app access from compliant devices |
| Sensitive download restrictions | Authorized/blocked downloads under relevant session controls |
| Overprivilege reduction | Permanent high-privilege assignment count over time |
| JIT governance | PIM activations approved, time-limited and reviewed |
| Privileged role scope | Unnecessary subscription-level privileged assignments eliminated |
| Segmentation | Approved network flows versus prohibited flows validated |
| Endpoint protection | Critical VMs with healthy monitoring and timely patching |
| SOC readiness | Detection coverage, exercise outcomes, MTTD/MTTR as appropriate |
| Recovery assurance | Tested recovery against approved RTO/RPO |
| RaMP completion | Verified controls and outcomes, not tasks merely marked complete |
| AI governance | In-scope agents inventoried and reviewed for permissions/ownership |

### Portfolio evidence placeholders

- `evidence/01-conditional-access-policy-report-only.png` — CA pilot settings/outcome
- `evidence/02-compliant-vs-unmanaged-access.png` — separate allowed/denied tests
- `evidence/03-defender-cloud-apps-download-control.png` — protected session evidence
- `evidence/04-pim-eligible-role.png` — no permanent Owner; eligible role
- `evidence/05-pim-approval-activation.png` — approved time-limited elevation
- `evidence/06-nsg-segmentation.png` — effective rules permitted/denied
- `evidence/07-defender-sentinel-incident.png` — sanitized investigation
- `evidence/08-recovery-exercise.png` — restore test record
- `evidence/09-ramp-backlog.png` — ranked and owned modernization plan

---

# 10. Architecture Deliverables

## Strategy and discovery
1. Business Risk and Crown-Jewel Assessment
2. Zero Trust Maturity / Current-State Assessment
3. Current-State Trust and Access Map
4. Critical Application/Dependency Inventory
5. RaMP Initiative Register and Prioritized Roadmap

## Solution architecture
6. Zero Trust Target-State Architecture
7. Conditional Access and Device Trust Matrix
8. Sensitive Data Protection and Download Control Design
9. Azure RBAC Role/Scope Matrix
10. PIM Activation and Approval Model
11. Production Network Segmentation Architecture
12. Identity/Endpoint/Cloud SOC Integration Diagram
13. Backup, Response and Recovery Architecture
14. AI Agent Governance and Access Model

## Assurance and governance
15. Security Control Validation Plan
16. Role/Permission Review Report
17. Conditional Access Pilot/Impact Report
18. Network Rule and Connectivity Test Report
19. Detection and Incident Routing Evidence
20. Recovery Exercise Report
21. Exception and Residual Risk Register
22. KPI and Executive Progress Dashboard

## Customer engagement
23. Zero Trust Workshop Pack
24. Three Principle Demo Scripts
25. RaMP Executive Briefing
26. Transformation Business Case and Decision Log

### Suggested repository layout

```text
SC100-Architecture/
└── Zero-Trust-Principles-RaMP/
    ├── README.md
    ├── diagrams/
    │   ├── explicit-verification.md
    │   ├── least-privilege.md
    │   └── breach-containment.md
    ├── checklists/
    │   └── zero-trust-implementation-checklist.md
    ├── workshops/
    │   └── evangelist-talk-tracks.md
    └── evidence/
        └── README.md
```

---

# 11. SC-100 Scenario Interpretation

| Exam/customer clue | Best design response | Avoid this misconception |
|---|---|---|
| Remote employee, unknown device, confidential documents | CA + device compliance + supported session/data controls | “MFA alone blocks downloading confidential files” |
| Developer has standing Owner access | PIM eligibility and narrowly scoped RBAC | “PIM automatically reduces an Owner role’s permissions” |
| Compromised web VM in flat network | Trusted segmentation, monitoring, response and recovery | “Defender XDR alone creates network segmentation” |
| CISO demands urgent Zero Trust plan | RaMP critical-business + recovery + response + prevention priorities | “Buy every security product first” |
| Highly sensitive AI agent accesses HR and admin tools | Least privilege, data policies, agent monitoring and human oversight | “Agents cannot create identity exposure” |

**Architect decision rule:** Identify the **threat, resource, trust boundary, smallest required authorization, fallback controls and evidence** before selecting a product.

---

# 12. Architecture and Process Diagrams

## 12.1 Zero Trust control architecture

```mermaid
flowchart TD
    U[User, Device or Workload] --> S[Request Access]
    S --> E[Entra Identity and Context Evaluation]
    E --> CA[Conditional Access and Authorization]
    D[Intune Device Compliance] --> CA
    R[Risk Signals] --> CA
    CA -->|Required conditions satisfied| A[Authorized App or Resource]
    CA -->|Conditions not met| B[Block or Remediate Access]
    A --> P[Data Classification and Session Controls]
    P --> L[Telemetry and Incident Monitoring]
    L --> M[Defender XDR and Sentinel]
```

## 12.2 Least privilege activation

```mermaid
flowchart LR
    DEV[Developer with Eligible Role] --> REQ[Request Time-Bound Access]
    REQ --> CHECK[Justification, Authentication and Approval]
    CHECK -->|Approved| PIM[PIM Role Activation]
    CHECK -->|Denied| STOP[No Elevation]
    PIM --> RBAC[Scoped Azure RBAC Role]
    RBAC --> WORK[Authorized Production Task]
    WORK --> END[Deactivate or Expire]
    END --> AUDIT[Audit Review]
```

## 12.3 Assume breach layering

```mermaid
flowchart TD
    WEB[Internet Facing Web Tier] -->|Explicitly Allowed| APP[Application Tier]
    APP -->|Explicitly Allowed| DB[(Data Tier)]
    WEB -.->|Denied Direct Access| DB
    NSG[NSG and Segmentation Policies] --> WEB
    NSG --> APP
    FW[Azure Firewall and Central Inspection] --> NSG
    EDR[Defender for Cloud and Endpoint] --> DET[Defender XDR and Sentinel]
    WEB --> EDR
    DET --> IR[Incident Response and Containment]
    IR --> REC[Verified Backup and Recovery]
```

## 12.4 RaMP modernization governance

```mermaid
flowchart TD
    B[Business Impact and Critical Services] --> T[Cross-Team Leaders and Owners]
    T --> R[RaMP Prioritized Workstreams]
    R --> REC[Recovery and Backup Assurance]
    R --> RESP[Incident Response Readiness]
    R --> PREV[Identity, Endpoint and Infrastructure Protection]
    R --> AI[AI Agent Governance]
    REC --> V[Validate and Capture Evidence]
    RESP --> V
    PREV --> V
    AI --> V
    V --> K[KPIs, Risk Review and Improvement]
    K --> T
```

---

# 13. Official Microsoft References

| Topic | Microsoft Learn |
|---|---|
| Zero Trust foundation and principles | [Zero Trust Overview](https://learn.microsoft.com/en-us/security/zero-trust/zero-trust-overview) |
| Azure Zero Trust implementation | [Zero Trust Security in Azure](https://learn.microsoft.com/en-us/azure/security/fundamentals/zero-trust) |
| Entra Conditional Access policy structure | [Build Conditional Access policies](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-policies) |
| Conditional Access testing | [Analyze policy impact and report-only mode](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-report-only) |
| Device-compliance policy | [Require compliant device](https://learn.microsoft.com/en-us/entra/identity/conditional-access/policy-all-users-device-compliance) |
| CA grant controls | [Conditional Access grant controls](https://learn.microsoft.com/en-us/entra/identity/conditional-access/concept-conditional-access-grant) |
| Unmanaged-device download restrictions | [Defender for Cloud Apps session policies](https://learn.microsoft.com/en-us/defender-cloud-apps/session-policy-aad) |
| Block sensitive downloads | [Block downloads with Conditional Access App Control](https://learn.microsoft.com/en-us/defender-cloud-apps/use-case-proxy-block-session-aad) |
| PIM deployment | [Plan a PIM deployment](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-deployment-plan) |
| Azure role settings in PIM | [Configure Azure resource role settings](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-configure-role-settings) |
| Assign PIM resource roles | [Assign Azure resource roles in PIM](https://learn.microsoft.com/en-us/entra/id-governance/privileged-identity-management/pim-resource-roles-assign-roles) |
| Azure networking | [Segment Azure-based network communication](https://learn.microsoft.com/en-us/security/zero-trust/azure-networking-segmentation) |
| Detection and response | [Zero Trust with Defender XDR](https://learn.microsoft.com/en-us/defender-xdr/zero-trust-with-microsoft-365-defender) |
| Traditional Zero Trust RaMP | [Verify trust for all access requests](https://learn.microsoft.com/en-us/security/zero-trust/user-access-productivity-validate-trust) |
| Privileged Access RaMP | [Security rapid modernization plan for privileged access](https://learn.microsoft.com/en-us/security/privileged-access-workstations/security-rapid-modernization-plan) |
| **Security RaMP Top Ten (Dec 2026)** | [Prepare for AI-enabled attacks: Security RaMP](https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-prepare) |
| Critical tactical security controls | [Quick basic defenses against AI-enabled attacks](https://learn.microsoft.com/en-us/security/saf/scenarios/minimize-damage/ai-enabled-attacks-tactical) |
| MCRA (includes updated Security RaMP) | [Microsoft Cybersecurity Reference Architectures](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture) |

**Source interpretation:** Official references establish product capabilities and Microsoft's recommended principles. The fictional scenarios, architecture records, demo plans and prioritization techniques in this README are original practitioner recommendations based on those sources.

---

# 14. Final Evangelist Message

> **Verify Explicitly** means a credible, context-sensitive access decision.  
> **Use Least Privilege** means minimal permissions at minimal scope for minimal duration.  
> **Assume Breach** means limited blast radius, visible incidents and tested recovery.  
> **RaMP** means mobilize business, security and technology leaders to deliver high-impact, verified improvements in the right order.

## Portfolio execution principles

- **Know:** State the principle and business risk in plain language.
- **Design:** Translate the principle to trust boundaries, controls and integration.
- **Implement:** Use realistic but fictional lab workloads and appropriate Microsoft technologies.
- **Prove:** Test both allowed and denied behaviors, collect sanitized evidence and disclose limitations.
- **Evangelize:** Present the solution, tradeoffs, ownership, measurable outcome and next action.

**Final message:** A Microsoft Security Architect does not merely deploy MFA, PIM or a firewall. The architect orchestrates **explicit trust decisions, minimum privileges, compartmentalized architecture, resilient operations and continuous modernization** to achieve measurable enterprise security outcomes.

---

*Original educational guide for architecture and evangelist portfolio use. Microsoft product names and trademarks remain the property of their respective owners.*
