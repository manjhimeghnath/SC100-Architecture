# 🛡️ Endpoint & OT/IoT Security Architecture

> **Microsoft Security Architect | SC-100 Expert Preparation | Security Evangelist Portfolio**  
> **Core technologies:** Microsoft Intune, Microsoft Defender for Endpoint, Microsoft Defender XDR, Microsoft Defender for IoT, Microsoft Entra Conditional Access  
> **Focus areas:** Endpoint control, MDM/MAM, compliance, patch orchestration, EDR, ASR, vulnerability management, passive OT/ICS/SCADA monitoring  
> **Recommended GitHub path:** `SC100-Architecture/Endpoint-OT-IoT-Security-Architecture/README.md`  
> **Use case:** Enterprise consulting, architecture workshops, SC-100 preparation, customer demonstrations, and portfolio evidence

> [!IMPORTANT]
> This guide includes a **fictional financial and industrial enterprise scenario**. Treat architecture workflows as implementation patterns, not as substitutes for a site-specific safety review, change approval, or current Microsoft product prerequisites. For OT environments, **preserve production availability and safety**: do not run intrusive scanning, active probes, blocking exercises, or endpoint agent deployments on controllers without explicit authorization from process owners and engineering teams.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Microsoft Intune: Endpoint Management and Compliance](#2-microsoft-intune-endpoint-management-and-compliance)
3. [Microsoft Defender for Endpoint: EDR, ASR and Vulnerability Management](#3-microsoft-defender-for-endpoint-edr-asr-and-vulnerability-management)
4. [Microsoft Defender for IoT: OT/ICS/SCADA Architecture](#4-microsoft-defender-for-iot-otics-scada-architecture)
5. [Integrated Endpoint and OT/IoT Security Solutioning](#5-integrated-endpoint-and-otiot-security-solutioning)
6. [Integrated Enterprise Financial and Industrial Scenario](#6-integrated-enterprise-financial-and-industrial-scenario)
7. [Security Architect Master Implementation Checklist](#7-security-architect-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security KPIs, Testing and Evidence](#9-security-kpis-testing-and-evidence)
10. [30 Architecture Deliverables](#10-30-architecture-deliverables)
11. [SC-100 Scenario-Based Interpretation](#11-sc-100-scenario-based-interpretation)
12. [Four Mermaid Architecture and Process Diagrams](#12-four-mermaid-architecture-and-process-diagrams)
13. [Official Microsoft Learn References](#13-official-microsoft-learn-references)
14. [Final Security Evangelist Message](#14-final-security-evangelist-message)

---

## 1. Executive Summary

### 1.1 Business problem

The modern enterprise operates two very different populations of connected assets:

1. **IT endpoints:** employee laptops, desktops, mobile devices, and eligible servers that access organizational apps and data.
2. **OT and IoT assets:** industrial control systems (ICS), SCADA systems, programmable logic controllers (PLCs), human-machine interfaces (HMIs), engineering workstations, sensors, industrial gateways, and enterprise smart devices.

These populations have different availability requirements, device lifecycles, network protocols, ownership models, and acceptable security interventions. A one-size-fits-all endpoint agent strategy is inappropriate for industrial controllers.

### 1.2 Architect's central decision

| Control plane | Primary Microsoft service | Main purpose |
|---|---|---|
| Device management | Microsoft Intune | Enrollment, configuration, compliance, MDM/MAM, managed update policies |
| Endpoint detection and response | Microsoft Defender for Endpoint | Endpoint telemetry, detections, investigation, response and supported vulnerability insights |
| Conditional access | Microsoft Entra ID | Evaluate identity, device compliance and other supported signals before granting access |
| Enterprise IoT visibility | Microsoft Defender for IoT: Enterprise IoT | Identify and assess eligible network-attached enterprise IoT devices |
| OT visibility and detection | Microsoft Defender for IoT: OT network sensors | Agentless passive monitoring of industrial networks |
| Security operations | Microsoft Defender / Microsoft Sentinel, as integrated and licensed | Investigation, triage, workflows and governed response |

**Key distinction:** Intune manages and configures eligible endpoints; Defender for Endpoint detects endpoint threats; Defender for IoT OT sensors observe industrial network traffic without requiring agents installed on monitored controllers.

### 1.3 Security architecture objectives

- Establish an accurate inventory of managed, unmanaged, IoT and industrial assets.
- Base conditional access decisions on trust signals from supported endpoints.
- Reduce endpoint attack surfaces while minimizing application disruption.
- Prioritize vulnerability remediation using asset criticality and exploitability.
- Detect threats on eligible endpoints with a defined incident response workflow.
- Discover OT devices and communications, using **passive** network inspection.
- Protect process safety and availability, especially for legacy industrial assets.
- Make evidence, detection coverage and exceptions visible to governance stakeholders.

### 1.4 Evangelist's executive introduction

> “A corporate laptop can normally be managed, patched and isolated through coordinated endpoint controls. A production PLC cannot be treated the same way. The architecture must combine strong endpoint prevention and response with passive OT visibility, safe segmentation and engineering-led incident decisions.”

---

## 2. Microsoft Intune: Endpoint Management and Compliance

### 2.1 Key evangelist notes

**Microsoft Intune** provides device management, security policy and application protection capabilities to reduce data exposure. Depending on the platform, enrollment type and licensing, it can enforce security configuration and compliance, deploy apps, manage update policies and integrate with Microsoft Entra Conditional Access.

Documentation: [Protect data and devices with Intune](https://learn.microsoft.com/en-us/intune/device-security/overview).

### 2.2 MDM versus MAM

| Capability | MDM: Mobile Device Management | MAM: Mobile Application Management |
|---|---|---|
| Management target | Enrolled organization-owned and eligible BYOD devices | Supported organizational apps and protected corporate data |
| Typical policies | Device profiles, compliance, encryption, configuration and updates | App PIN, data transfer restrictions, selective app-data removal |
| Enrollment | Typically required for device-wide management | Supported app protection can operate without full device enrollment |
| User privacy | Controls applied to device depending on enrollment model | Concentrates protection on organizational app data |
| Example | Corporate laptop must be encrypted and compliant | Personal mobile phone accesses approved work apps with controlled copy/paste |

**Architecture decision:** For personally owned devices, identify whether full enrollment is appropriate or app-only protection satisfies the business requirement. Verify supported capabilities per operating system and app.

### 2.3 Device compliance and Conditional Access

**Reference flow:** Device health + configured compliance rules → Intune compliance result → Microsoft Entra Conditional Access evaluation → Grant, require required controls, or block protected resource access.

**Typical compliance controls:** minimum OS requirement, device encryption, password/PIN posture, platform integrity and supported Defender for Endpoint device risk signals.

> [!CAUTION]
> **Intune compliance policies do not directly make every app inaccessible.** Integrated Conditional Access policies are needed to enforce compliant-device access requirements on targeted cloud resources, and the outcome depends on policy scope, resource and device support.

### 2.4 Customer scenario: lost or unmanaged laptop

**Scenario:** A remote employee using a personal, unmanaged laptop tries to download confidential customer records.

**Business risk:** Sensitive data leaves organizational protection boundaries; device posture cannot be trusted.

**Solution architecture:**

1. Classify the data and identify protected applications.
2. Define approved corporate device enrollment and compliance standards.
3. Configure Microsoft Entra Conditional Access policies for the intended applications.
4. Require compliant device access where appropriate, or present suitable restricted/application-based access approved by data owners.
5. Apply Intune application protection policies where supported.
6. Review sign-in outcomes, exclusions, and user impact before broad enforcement.

**Validation:** Test a compliant corporate device, an unmanaged device and a deliberately noncompliant test device. Capture actual sign-in results; avoid relying on policy assignments alone.

**Evangelist speaking note:** “Access should reflect both *who* is accessing data and *how trustworthy the device is*.”

### 2.5 Security baselines and endpoint policy

- Assess Microsoft-recommended security baselines against business applications.
- Use endpoint security policies for antivirus, firewall, disk encryption, attack surface reduction and EDR onboarding as applicable.
- Avoid conflicting Group Policy, Configuration Manager and Intune settings.
- Pilot on representative user groups and record compatibility exceptions.
- Attach acceptance tests before moving sensitive enforcement policies to production.

### 2.6 Patch and update governance

**Architect notes:**

- Intune can manage supported Windows update policies and update rings; other platforms have different management features.
- Define rings, deployment windows, deadlines, user notifications and exception handling according to platform and service support.
- Coordinate critical application validation, help-desk notifications and rollback/recovery operations.
- Integrate vulnerability findings from Defender for Endpoint with patch prioritization.
- Treat unmanaged and industrial systems as separate lifecycle categories, not automatically eligible for corporate patch rings.

**Scenario:** An urgent workstation vulnerability exists, but a trading application may be incompatible with the update.

**Design outcome:** Use preproduction testing, risk-ranked staging, documented exceptions and a controlled deployment strategy. Coordinate compensating controls for unavoidable delays.

### 2.7 Implementation checklist

- [ ] Confirm Intune tenant, supported platforms, ownership model and licenses.
- [ ] Define enrollment versus app-only protection strategy.
- [ ] Configure least-privileged Intune administrative RBAC and scope tags.
- [ ] Create device compliance policies and noncompliance actions.
- [ ] Design Conditional Access with emergency-access safeguards.
- [ ] Deploy baseline settings to a pilot group.
- [ ] Apply application protection policies for eligible mobile workflows.
- [ ] Configure endpoint security and update profiles for supported devices.
- [ ] Validate user experience and rollback handling.
- [ ] Export pilot evidence, exceptions and support guide.

### 2.8 Architecture validation evidence

`[SCREENSHOT: Intune compliance overview]`  
`[SCREENSHOT: Endpoint security policy assignment and status]`  
`[SCREENSHOT: Conditional Access test outcome]`  
`[SCREENSHOT: Update ring and compliance report]`

---

## 3. Microsoft Defender for Endpoint: EDR, ASR and Vulnerability Management

### 3.1 Key evangelist notes

**Microsoft Defender for Endpoint** provides supported endpoint security capabilities that include endpoint detection and response (EDR), attack surface reduction, investigation, response and vulnerability management. Entitlements depend on plan and environment; confirm which capabilities are available with the selected subscription.

**Architect interpretation:**

- **Prevention** reduces opportunities for compromise.
- **EDR/XDR** helps investigate and respond to suspicious activity.
- **Exposure/vulnerability management** informs remediation priorities.
- **Intune integration** helps standardize supported configurations and carry out device-management workflows.

### 3.2 EDR and XDR operating model

| Layer | Example activity | Expected deliverable |
|---|---|---|
| Configuration | Onboard eligible devices and apply protections | Onboarding and sensor-health register |
| Telemetry | Collect relevant endpoint activity and alerts | Signal coverage matrix |
| Investigation | Review processes, devices, identities and related detections | Incident timeline and evidence |
| Response | Use authorized containment and remediation actions | Incident response approval and action log |
| Recovery | Reimage/repair devices and restore trusted operation where necessary | Recovery and post-incident review |

**Note:** Microsoft Defender XDR extends cross-domain correlation where products are integrated and licensed. EDR enrollment by itself does not guarantee every cross-domain signal is present.

### 3.3 Attack Surface Reduction (ASR)

**Key notes:** ASR rules target supported risky behaviors commonly associated with malware and exploitation. Microsoft recommends testing many nonstandard rules in **Audit mode** before moving to **Block** or **Warn** to limit disruption. See [ASR deployment guidance](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-deployment).

**Solutioning practice:**

1. Inventory supported Windows systems and business-critical applications.
2. Select ASR rules using threat and application risk assessment.
3. Check Microsoft Defender Antivirus and platform prerequisites.
4. Deploy into a controlled pilot with Audit mode where advised.
5. Review legitimate business process events and tune exclusions sparingly.
6. Expand to Block/Warn after change approval and functional testing.
7. Track coverage, policy conflicts and any user-support impact.

**Common ASR-related controls:** risky script/executable behaviors, controlled folder access, network protection, device control and exploit protection, within their supported configurations. These are distinct features with distinct prerequisites.

### 3.4 Customer scenario: malicious attachment on finance workstation

**Scenario:** A finance user receives a malicious attachment that attempts to launch unexpected scripting behavior.

**Business risk:** Credential theft, ransomware or data loss may spread from a user endpoint.

**Architecture response:**

- Deploy standardized endpoint security protections and approved ASR rules.
- Ensure Defender for Endpoint sensor and antivirus state are healthy.
- Correlate supported endpoint events in Defender security operations.
- Define approval-based device isolation and user communication procedures.
- Use safe, vendor-supported attack-simulation/testing methods in a nonproduction lab.
- Review initial infection route and strengthen mail, identity and app controls.

**Validation:** Show rule assignment, sensor health, an approved benign test or supported historical alert, SOC ticket lifecycle and remediation proof.

**Evangelist talk track:** “Blocking dangerous behavior is one layer; detecting and containing behavior that gets through is another.”

### 3.5 Defender Vulnerability Management

**Key notes:** Prioritize remediation by combining vulnerability findings with asset criticality, exposure and update feasibility. Verify which advanced Defender Vulnerability Management capabilities require specific licensing.

**Example remediation workflow:**

1. Export exposure and recommendation findings for eligible devices.
2. Group them by exploited-risk context and business criticality.
3. Check patch availability and compatibility with application owners.
4. Raise a remediation task; select patch, mitigation or approved exception.
5. Configure and stage eligible endpoint updates through the management process.
6. Reassess device exposure after completion.
7. Escalate overdue high-impact findings.

**Scenario:** Several remote PCs are reporting outdated software. Use supported device vulnerability insights, staged patch rollout, application testing and a clear exception approval process.

### 3.6 Intune + Defender for Endpoint integration

| Intune | Defender for Endpoint | Joint outcome |
|---|---|---|
| Device enrollment/compliance | Device risk signals | Stronger access decision context with Entra Conditional Access |
| Endpoint configuration | EDR onboarding | Standardized deployment and health visibility |
| ASR/antivirus policy | Detection and threat telemetry | Prevention plus response |
| Update orchestration | Vulnerability prioritization | More directed remediation |
| RBAC / policy assignment | SOC investigation and remediation tasks | Separated operational responsibilities |

### 3.7 Implementation checklist

- [ ] Inventory in-scope and supported endpoints.
- [ ] Check Defender for Endpoint plan and relevant feature entitlements.
- [ ] Select onboarding method for Intune-enrolled and other supported devices.
- [ ] Verify sensor health and alert delivery.
- [ ] Configure antivirus/EDR policies and security baselines where applicable.
- [ ] Test ASR Audit mode and document application compatibility.
- [ ] Approve controlled transition to enforcement.
- [ ] Review vulnerability findings, assets and remediation priorities.
- [ ] Document incident response and device-isolation authority.
- [ ] Exercise an authorized, benign validation workflow.

### 3.8 Common mistakes

- Treating enrollment as evidence of a healthy endpoint sensor.
- Enforcing all ASR rules without application compatibility review.
- Confusing Intune policy success with a verified threat detection.
- Ignoring Windows/Android/iOS/macOS feature differences.
- Applying workstation response actions to safety-critical OT hosts.

---

## 4. Microsoft Defender for IoT: OT/ICS/SCADA Architecture

### 4.1 Key evangelist notes

**Microsoft Defender for IoT** supports agentless monitoring for industrial networks. Its OT network sensors observe mirrored traffic through supported SPAN/TAP approaches, use OT-aware analytics and deep packet inspection, and identify assets, communications and potential threats without installing software on each PLC or industrial device. OT sensor observations are passive with respect to the monitored industrial network when properly deployed. See [OT architecture](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/architecture).

**Non-negotiable design principle:** Protect **safety, availability and engineering control** before optimizing security convenience.

### 4.2 OT versus Enterprise IoT

| Dimension | OT / ICS / SCADA | Enterprise IoT |
|---|---|---|
| Sample assets | PLCs, HMIs, industrial network gateways, process controllers | Printers, cameras, conferencing devices, smart TVs |
| Primary mission | Control physical/industrial processes safely | Enable workplace functions |
| Typical security method | Passive network monitoring and industrial segmentation | Discovery/risk recommendations integrated with enterprise security workflows |
| Monitoring plane | Defender for IoT OT network sensors, supported Azure/on-premises options | Enterprise IoT capabilities in Microsoft Defender, with eligibility requirements |
| Sensitivity to intervention | Often very high; changes require plant/engineering approval | Device-dependent |
| Licensing | OT site-based plan | Enterprise IoT licensing/qualifications differ |

**Important:** Defender for IoT's OT site license is not automatically included in Microsoft 365 E5/E5 Security. Verify deployment and licensing separately. See [OT licensing](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/license-and-trial-license-extention).

### 4.3 Passive network sensor design

**Logical flow:** ICS/SCADA network device traffic → Switch mirror (SPAN/RSPAN/ERSPAN as supported) or network TAP → Defender for IoT OT sensor → Local analysis and, for connected deployments, relevant security insights to Azure/SOC integration.

**Architecture conditions:**

- Use approved physical or virtual sensor sizing and placement.
- Capture representative OT network segments and industrial protocols.
- Verify mirror capacity, source interfaces and monitor-port settings.
- Place the sensor where it can see the required Layer 2 and industrial protocol traffic.
- Select cloud-connected or locally managed architecture based on site restrictions.
- Separate sensor management interfaces and protect administrative credentials.
- Ensure monitoring workflows do not interfere with critical control traffic.

**Caution:** A passive sensor does not itself enforce segmentation, patch PLCs or automatically block malicious traffic. Pair it with approved network, identity, remote-access and process controls.

### 4.4 OT architecture scenario: suspicious SCADA communications

**Fictional scenario:** A manufacturing plant observes an unfamiliar engineering-station connection toward industrial controllers outside the established maintenance window.

**Business risk:** Process integrity, safety and plant availability could be affected by unauthorized industrial access.

**Architecture solution:**

1. Document production zones, inter-zone connections and expected device communications.
2. Obtain plant engineering approval for mirror port/TAP placement.
3. Deploy an eligible Defender for IoT OT network sensor in passive mode.
4. Baseline approved industrial protocols, asset inventory and normal communication patterns.
5. Investigate anomalies with the plant owner and OT incident commander.
6. Use approved firewall/remote-access restrictions if needed, with safety impact review.
7. Preserve evidence and retest sensor visibility after any network changes.

**Validation:** Confirm representative assets are discovered, observed protocols match the site inventory, sensor health is stable, alert triage reaches the OT owner and no process interruptions are recorded.

**Evangelist speaking note:** “On the factory floor, visibility should not come at the price of availability. Passive inspection supports discovery and detection while engineers remain in control of operational changes.”

### 4.5 OT traffic mirroring choices

| Technique | General architectural use | Watch-outs |
|---|---|---|
| Switch SPAN | Local switch-port duplication | Source selection and mirror oversubscription |
| RSPAN / ERSPAN | Appropriate distributed or encapsulated mirroring | Switch/network support and traffic path requirements |
| Network TAP | Dedicated physical duplication of traffic | Site cabling, maintenance procedures and deployment safety |
| Virtual switch mirroring | Supported virtualized OT test environments | Hypervisor and mirror-configuration details |

For traffic capture and sensor placement, use [Microsoft traffic mirroring guidance](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/best-practices/traffic-mirroring-methods) and [sensor placement validation](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/traffic-mirroring/set-up-traffic-mirroring).

### 4.6 OT segmentation and remote-access governance

- Map industrial zones and conduits and document trust boundaries.
- Separate corporate IT, OT DMZ, production networks and sensitive controller segments.
- Require approved remote access with appropriate MFA, role restrictions and monitoring.
- Limit engineering station access and vendor maintenance windows.
- Document safe incident response: who may block traffic or disconnect assets, and when.
- Coordinate with industrial safety, electrical/automation engineers and business continuity teams.
- Treat segmentation controls as separate from passive network observation.

### 4.7 Cloud-connected versus locally managed OT sensors

| Consideration | Cloud connected | Local / disconnected management |
|---|---|---|
| Security operations | Supports eligible cloud visibility and integrations | Focuses local monitoring and onsite management |
| Network dependency | Requires approved secured management connectivity | Suits highly restricted sites |
| Update / intelligence operations | Follow supported cloud-connected processes | Plan controlled offline servicing and governance |
| Key decision | Regulatory/network policy and SOC integration | Site isolation and approved operations model |

### 4.8 OT implementation checklist

- [ ] Obtain sponsorship from the OT/plant asset owner.
- [ ] Complete safety, uptime and change-control review.
- [ ] Inventory sites, zones, subnets, industrial protocols and known devices.
- [ ] Validate OT sensor license and supported management model.
- [ ] Select appliance or virtual sensor and supported network capacity.
- [ ] Design SPAN/TAP placement and traffic capture points.
- [ ] Confirm monitoring traffic can be observed without touching controller endpoints.
- [ ] Test visibility in an approved lab or engineering maintenance window.
- [ ] Baseline device inventory and traffic patterns.
- [ ] Formalize alert ownership, safety escalation and incident playbook.
- [ ] Integrate approved security events with enterprise SecOps where supported.
- [ ] Document blind spots and remaining unmanaged segments.

### 4.9 OT evidence and validation

`[SCREENSHOT: OT sites and zones]`  
`[SCREENSHOT: Sensor health and passive monitoring interface]`  
`[SCREENSHOT: Discovered industrial device inventory]`  
`[SCREENSHOT: Protocol visibility and a safely observed anomaly]`  
`[SCREENSHOT: OT alert routed to an approved incident workflow]`

> [!WARNING]
> Do not perform offensive tests, broad network scans, packet injection, blocking demonstrations or industrial controller configuration changes in a production OT environment. Demonstrate with synthetic traffic, vendor-approved lab conditions or preapproved historical observations.

---

## 5. Integrated Endpoint and OT/IoT Security Solutioning

### 5.1 Zero Trust reference approach

| Zero Trust principle | Enterprise endpoints | OT/IoT environments |
|---|---|---|
| Verify explicitly | Entra Conditional Access, device compliance and supported risk signals | Approved identities for engineering access, asset identity where applicable, monitored zone crossings |
| Least privilege | Intune RBAC, local admin minimization, app access controls | Restricted remote maintenance, service identities, engineering workstation access |
| Assume breach | EDR containment, ASR, encryption, recovery | Segmentation, passive anomaly detection, controlled incident procedures |

### 5.2 Integrated architecture layers

1. **Governance:** asset taxonomy, lifecycle, policies, exception register and responsibility assignments.
2. **Identity:** Entra role boundaries, secure administrator access and authentication controls.
3. **Endpoint management:** Intune MDM/MAM, compliance, security profiles and update policies.
4. **Endpoint protection:** Defender for Endpoint EDR/ASR, alerts, investigation and vulnerability insights.
5. **OT observability:** Defender for IoT sensors, sites/zones, protocol visibility, industrial threat monitoring.
6. **Segmentation:** firewalls, OT DMZ and remote access boundaries from approved network designs.
7. **SecOps:** differentiated IT and OT escalation, safe investigative procedures and reporting.

### 5.3 Discovery questions for solution architects

**Endpoint and identity**

- How many devices exist by OS, ownership, user group and location?
- Which workloads and mobile app scenarios involve personally owned devices?
- What percentage of devices are already enrolled and reporting healthy telemetry?
- Which critical line-of-business apps make ASR/patch changes risky?
- What are current incident detection, investigation and containment responsibilities?

**OT and IoT**

- Which plants, sites and process networks are in scope?
- Who holds ultimate accountability for process safety and availability?
- Do network diagrams identify switch ports, VLANs and industrial protocols?
- Which PLCs, HMIs and industrial gateways are managed or unsupported by agents?
- Can mirrored traffic be delivered safely to passive sensors?
- Are sites air-gapped, cloud-connected or subject to restrictive data movement requirements?
- Who can authorize remote-access rule changes and OT isolation?

**Commercial and operational**

- Which Intune, Defender for Endpoint and IoT licenses already exist?
- Is the OT license sized by individual site and device count?
- What hardware, hosting, sensor management and SOC integration costs apply?
- Which service-level objectives govern incident escalation and change windows?

### 5.4 Product-to-control mapping

| Risk | Control recommendation | Microsoft component | Verification |
|---|---|---|---|
| Unmanaged laptop access | Compliant-device or approved app-policy access | Intune + Entra | Controlled access test |
| Missing endpoint defenses | EDR/antivirus onboarding and health | Defender for Endpoint | Device health export |
| Risky user process execution | Tested ASR policy | Intune + Defender | Audit then enforcement evidence |
| Outdated endpoint software | Vulnerability-informed update governance | Defender for Endpoint + Intune | Patch and exposure reassessment |
| Unknown corporate IoT devices | Enterprise device discovery review | Defender for IoT Enterprise IoT | Supported asset inventory |
| Unknown PLC communications | Passive zone monitoring | Defender for IoT OT sensor | Device/protocol visibility |
| Unsafe IT-to-OT access | Defined firewall and maintenance access controls | Existing approved network controls + identity platform | Connection-policy review |
| Slow OT anomaly escalation | OT-specific incident owner and playbook | Defender for IoT + SOC workflow | Tabletop and ticket evidence |

### 5.5 Techno-commercial assumptions and exclusions

**Consider:** number and type of managed endpoints, eligible EDR seats, vulnerability plan entitlements, OS platform differences, OT sites, OT device counts, sensor hardware/virtualization, network mirror design, management connectivity, SOC integrations and partner labor.

**Exclude unless explicitly scoped:** procurement of industrial switches/TAPs, plant process redesign, PLC firmware upgrades, safety-system changes, intrusive pentests and full OT incident response retainer.

---

## 6. Integrated Enterprise Financial and Industrial Scenario

> **Fictional customer:** Meridian Industrial Finance operates regional offices, remote financial service teams and two manufacturing facilities with legacy ICS/SCADA systems. The firm needs stronger endpoint security and industrial asset visibility without interrupting plants.

### 6.1 Current-state challenges

| Domain | Challenge | Impact |
|---|---|---|
| Corporate laptops | Inconsistent enrollment and device encryption | Endpoint and data risks |
| BYOD mobile | Unclear corporate/personal data boundary | Confidentiality concerns |
| Endpoint response | Partial EDR onboarding and weak alert triage | Incident delay |
| Vulnerability management | Patches not aligned to actual risk | Exposure persists |
| Industrial control networks | Limited asset and communications visibility | Unknown security blind spots |
| OT maintenance | Remote access relies on ad hoc approvals | Governance and lateral-movement concerns |
| SOC workflow | Standard IT playbook used on industrial assets | Potential operational disruption |

### 6.2 Target-state architecture recommendations

**Corporate IT workstream**

1. Normalize the supported device inventory and ownership.
2. Select MDM and app protection enrollment models based on risk and privacy.
3. Establish compliance rules and Conditional Access for sensitive systems.
4. Pilot endpoint baselines and ASR rules in a controlled deployment ring.
5. Verify Defender for Endpoint onboarding, alerts and remediation processes.
6. Tie vulnerability findings to controlled patch rollout and exception tracking.

**OT workstream**

1. Inventory production sites, zones and industrial traffic paths.
2. Obtain explicit operations and safety engineering approvals.
3. Size and license passive Defender for IoT OT sensors for each approved site.
4. Configure monitored traffic mirroring without production controller change.
5. Confirm asset and protocol visibility and calibrate anomalous activity alerts.
6. Establish dedicated OT incident escalation with engineering sign-off.

**Cross-domain workstream**

- Control remote IT-to-OT access through defined policies and zone boundaries.
- Route IT and OT alerts into coordinated but differentiated SOC workflows.
- Maintain separate response authority: normal IT device isolation is not a blanket authorization to disconnect production assets.
- Provide an executive posture report with exceptions and risk owners.

### 6.3 Phased delivery plan (illustrative)

**Phase A: Baseline and readiness**

- Scope devices, sites, applications and industrial zones.
- Review licensing, safety constraints and current security gaps.
- Establish success criteria and nominated owners.

**Phase B: Controlled endpoint modernization**

- Pilot Intune and Conditional Access compliance.
- Onboard eligible endpoints to Defender for Endpoint.
- Introduce ASR and update controls in measured rings.

**Phase C: Passive OT observability**

- Complete OT visibility design and site approvals.
- Configure approved passive sensors and mirror points.
- Establish industrial baseline and anomaly triage.

**Phase D: Operational integration**

- Validate evidence and SOC/OT escalation.
- Review accepted risk, licensing and operating cost.
- Schedule future maturity reviews based on business approvals.

### 6.4 Acceptance criteria

- [ ] In-scope endpoint inventory is reconciled with management coverage.
- [ ] Compliance rules and Conditional Access are proven using test accounts/devices.
- [ ] Defender for Endpoint sensors report correctly for eligible systems.
- [ ] ASR deployment has documented application validation and rollback.
- [ ] Endpoint vulnerability findings have assigned owners.
- [ ] OT site owners approve sensor placement and monitoring scope.
- [ ] OT sensors provide representative traffic and asset visibility.
- [ ] No unapproved disruption to monitored industrial processes occurred.
- [ ] A tabletop exercise validates IT/OT incident handoff and authority.
- [ ] Operating costs, residual gaps and controls are documented.

---

## 7. Security Architect Master Implementation Checklist

### 7.1 Prerequisites

- [ ] Confirm engagement boundaries, security roles and asset ownership.
- [ ] Record endpoint OS types, supported enrollment methods and licenses.
- [ ] Assess legacy endpoint management dependencies.
- [ ] Review OT change-control, safety and uptime constraints.
- [ ] Obtain network topology and industrial protocol inventory.
- [ ] Confirm sensor sizing, procurement and OT site licenses.
- [ ] Agree rollback steps and incident escalation ownership.

### 7.2 Intune and identity

- [ ] Configure device ownership and enrollment profiles.
- [ ] Set baseline configuration and encryption policies.
- [ ] Create device compliance rules and evaluate affected populations.
- [ ] Integrate Conditional Access for supported resource access.
- [ ] Pilot app protection policies for eligible mobile apps.
- [ ] Configure update rings / patch governance for eligible devices.
- [ ] Check policy conflicts and exception handling.

### 7.3 Defender for Endpoint

- [ ] Confirm selected license entitlement and feature support.
- [ ] Onboard eligible devices and validate sensor health.
- [ ] Configure appropriate endpoint security policies.
- [ ] Use ASR Audit mode as required for application compatibility.
- [ ] Move to enforcement under formal change controls.
- [ ] Review vulnerability and exposure management posture.
- [ ] Establish alert investigation and device response permissions.
- [ ] Validate an approved harmless test event.

### 7.4 Defender for IoT

- [ ] Review OT sensor deployment and network safety prerequisites.
- [ ] Confirm physical/virtual sensor architecture and network paths.
- [ ] Establish site/zone structure and proposed mirror interfaces.
- [ ] Ensure passive monitoring path is approved by engineering.
- [ ] Validate representative L2 and industrial protocol observations.
- [ ] Onboard sensors and check status in the supported management mode.
- [ ] Review asset inventory, baseline and alerts.
- [ ] Define OT threat-triage escalation and safe containment governance.
- [ ] Review integrations supported in the chosen deployment.

### 7.5 Governance and launch

- [ ] Capture risk register, control owners and exceptions.
- [ ] Validate access controls and administrative roles.
- [ ] Export screenshots and testing evidence with sensitive fields redacted.
- [ ] Document handover, operations runbooks and alert ownership.
- [ ] Secure stakeholder approval for production transition.

---

## 8. Security Evangelist Playbook

### 8.1 Boardroom-ready storyline

**Opening:** “Our security strategy has to protect both people and production. We need to make employee endpoints safe enough to access sensitive information and make industrial networks visible without disrupting the equipment they control.”

**Message 1: Protect access**  
“Intune and Conditional Access help make device trust part of information access decisions.”

**Message 2: Reduce compromise opportunity**  
“Defender for Endpoint combines prevention, EDR and vulnerability-centered remediation.”

**Message 3: Respect operational technology**  
“Defender for IoT uses passive industrial monitoring so visibility does not require installing agents on PLCs.”

**Message 4: Join security to operations**  
“Signals only have value when a responsible team can investigate, decide and respond safely.”

### 8.2 Customer-facing workshop agenda

| Session | Topic | Output |
|---|---|---|
| 1 | Business risks and asset criticality | Risk and priority matrix |
| 2 | Intune enrollment, MAM and compliance | Target endpoint policy design |
| 3 | Defender for Endpoint EDR, ASR and vulnerabilities | Endpoint protection plan |
| 4 | OT/IoT inventory and industrial topology | Sensor placement concept |
| 5 | OT safety, monitoring and SOC integration | OT governance/response model |
| 6 | Validation, metrics and commercials | PoV acceptance and cost model |

### 8.3 Demonstration plan: endpoint

**Demo 1: Device trust**

1. Show an authorized test device and its Intune compliance status.
2. Display a Conditional Access resource decision in a controlled test.
3. Explain how device risk and supported app policies contribute.
4. Capture evidence of expected and observed behavior.

**Demo 2: ASR prevention**

1. Show pilot ASR policy in Audit mode.
2. Review non-sensitive sample audit events and application impacts.
3. Explain controlled change approval before entering Block.
4. Demonstrate a documented policy/response report.

**Demo 3: Vulnerability to remediation**

1. Review a supported sample vulnerability recommendation.
2. Explain risk ranking and patch feasibility.
3. Associate a remediation and approval decision.
4. Validate change and update the governance tracker.

### 8.4 Demonstration plan: OT

**Demo 4: Passive visibility (lab or previously approved production evidence only)**

1. Explain an illustrative industrial topology and mirrored traffic path.
2. Show sensor health and a sanitized asset inventory.
3. Review supported industrial protocol metadata and non-sensitive communication history.
4. Explain a sample anomaly triage, without initiating harmful traffic.
5. Identify which actions require formal OT owner approval.

### 8.5 Executive questions with concise answers

**Q: Can we enforce one endpoint management policy on every device?**  
**A:** No. Platform, ownership, safety and support constraints determine the applicable controls.

**Q: Does Intune replace EDR?**  
**A:** No. Intune is primarily a management and policy service; Defender for Endpoint provides supported threat detection and response.

**Q: Does installing an OT sensor alter PLC software?**  
**A:** The passive monitoring design does not require installing agents on monitored PLCs; network mirroring and deployment still require engineering review.

**Q: Does Defender for IoT automatically stop OT threats?**  
**A:** Passive monitoring provides inventory, analytics and alerts. Enforcement requires separately designed and approved controls.

**Q: What is the first modernization priority?**  
**A:** Agree on assets and criticality, establish endpoint trust and EDR health, and perform a safety-approved OT visibility assessment.

### 8.6 Three reusable evangelist talk tracks

**30-second pitch:** “Endpoints and industrial assets cannot be managed identically. Microsoft Intune establishes supported device trust, Defender for Endpoint provides prevention and response, and Defender for IoT gives passive visibility into industrial communications. The architecture integrates these capabilities through Zero Trust and business-owned incident response.”

**Technical pitch:** “Intune controls managed-device compliance, MAM and configuration; Defender for Endpoint supplies EDR, ASR and eligible vulnerability signals. OT sensors analyze mirrored traffic through approved passive SPAN/TAP designs, while segmentation, remote access and process safety remain separately governed.”

**Executive pitch:** “A secure outcome is reached when sensitive access is controlled, endpoints are protected, critical OT assets are visible, and response mechanisms respect production safety.”

---

## 9. Security KPIs, Testing and Evidence

### 9.1 KPI catalog

| KPI | Measurement concept | Evidence |
|---|---|---|
| Endpoint enrollment coverage | Enrolled eligible endpoints / expected eligible endpoints | Device inventory reconciliation |
| Device compliance rate | Compliant enrolled endpoints / assessed endpoints | Intune reports |
| Defender sensor coverage | Healthy protected devices / in-scope defensible devices | MDE onboarding and health |
| ASR policy coverage | Eligible devices with approved enforced configurations | Policy/device status and exception record |
| Update compliance | Updated eligible endpoints against approved deployment plan | Update reports and tickets |
| High-risk vulnerability age | Open time of critical approved findings | Exposure and remediation records |
| Endpoint triage responsiveness | Measured time from detection to assignment | SOC incident timestamps |
| OT site visibility | Approved monitored sites / scoped sites | OT sensor/site inventory |
| OT asset discovery reconciliation | Observed assets / authoritative site asset register | Engineer-reviewed inventory |
| Industrial protocol visibility | Planned segments with verified representative telemetry | Mirror test and sensor evidence |
| OT response governance | Exercises with designated engineering approval and safe actions | Tabletop reports |
| Security exception backlog | Approved exceptions with owners and review dates | Risk register |

### 9.2 Validation test matrix

| Control under test | Safe test method | Acceptance evidence |
|---|---|---|
| Device compliance | Use approved compliant/noncompliant test endpoints | Expected compliance results |
| Conditional Access | Controlled resource-access scenarios | Actual grant/block outcome |
| MAM app protection | Approved managed app test on eligible device | Organizational data handling observation |
| Endpoint onboarding | Device/sensor health review | Defender portal health record |
| ASR policies | Audit-mode telemetry and harmless validation | Audit entries and exception outcome |
| Vulnerability remediation | Nonproduction supported update and retest | Before/after exposure status |
| OT sensor capture | Approved passive mirrored test traffic | Verified traffic and asset visibility |
| ICS/SCADA alert handoff | Tabletop or previously captured benign event | Ticket routing and escalation proof |
| OT safety | Site-owner review of passive change and maintenance record | Signed operational approval |

### 9.3 Evidence and screenshot placeholders

- [ ] `EVIDENCE-01` Device enrollment overview.
- [ ] `EVIDENCE-02` Intune compliance settings and reporting.
- [ ] `EVIDENCE-03` Conditional Access expected/observed result.
- [ ] `EVIDENCE-04` MAM app protection test.
- [ ] `EVIDENCE-05` Endpoint security baseline or encryption settings.
- [ ] `EVIDENCE-06` Managed update policy deployment.
- [ ] `EVIDENCE-07` Defender onboarding coverage.
- [ ] `EVIDENCE-08` ASR audit and policy assignment.
- [ ] `EVIDENCE-09` Sample supported endpoint detection.
- [ ] `EVIDENCE-10` Vulnerability management remediation proof.
- [ ] `EVIDENCE-11` OT site and zone design/capture approval.
- [ ] `EVIDENCE-12` Passive sensor deployment health.
- [ ] `EVIDENCE-13` Sanitized industrial asset inventory.
- [ ] `EVIDENCE-14` OT network protocol monitoring evidence.
- [ ] `EVIDENCE-15` IT/OT escalation tabletop results.
- [ ] `EVIDENCE-16` Licensing and cost assumptions.

> **Public GitHub caution:** Never publish real industrial topology, credentials, live corporate device IDs, OT IP addresses, PLC model/firmware details, sensitive packet captures, tenant identifiers or unredacted incident records.

---

## 10. 30 Architecture Deliverables

| # | Deliverable | Purpose |
|---|---|---|
| 01 | Executive security architecture brief | State business goals |
| 02 | Current-state endpoint and OT assessment | Define starting risks |
| 03 | Asset criticality classification | Prioritize protections |
| 04 | IT/OT business ownership RACI | Separate authority |
| 05 | Endpoint fleet/OS inventory | Understand coverage |
| 06 | Device enrollment architecture | Define MDM scope |
| 07 | Mobile application protection design | Control BYOD data |
| 08 | Intune compliance baseline | Establish device trust |
| 09 | Conditional Access control map | Enforce access outcomes |
| 10 | Security baseline design | Harden eligible endpoints |
| 11 | Windows update deployment plan | Manage patches |
| 12 | Defender for Endpoint onboarding plan | Extend EDR coverage |
| 13 | ASR rule pilot and exception matrix | Prevent conflicts |
| 14 | Vulnerability risk backlog | Prioritize remediation |
| 15 | Endpoint incident response runbook | Operationalize response |
| 16 | OT site inventory and classification | Define industrial scope |
| 17 | OT network zones and conduits diagram | Visualize trust boundaries |
| 18 | Industrial protocol/traffic flow register | Identify monitoring needs |
| 19 | OT sensor placement design | Define passive visibility |
| 20 | SPAN/TAP method and capacity worksheet | Validate mirroring |
| 21 | OT licensing and site sizing matrix | Support commercial design |
| 22 | OT management connectivity design | Protect telemetry management |
| 23 | OT alert triage and safety runbook | Coordinate safe response |
| 24 | Enterprise IoT coverage assessment | Identify non-OT IoT risks |
| 25 | IT/OT integration and handoff diagram | Define incident flow |
| 26 | Security controls and compliance map | Link requirements to evidence |
| 27 | Lab/POV validation plan | Prove capabilities safely |
| 28 | Exception, risk and rollback register | Manage change impact |
| 29 | TCO/operational cost assumptions | Quantify investment |
| 30 | Security Evangelist presentation | Communicate benefits |

---

## 11. SC-100 Scenario-Based Interpretation

### 11.1 Architecture decision patterns

| Exam-style requirement | Appropriate architectural focus | Avoid this misconception |
|---|---|---|
| Require healthy corporate devices to access apps | Intune compliance + Entra Conditional Access | Intune compliance alone blocks every app |
| Protect enterprise data in apps on eligible personal phones | Intune app protection / MAM | Full MDM is always required |
| Detect suspicious endpoint behavior | Defender for Endpoint EDR/XDR integration | Intune substitutes for threat detection |
| Reduce dangerous Office/script behavior | Tested ASR rules | All ASR rules can be blocked without review |
| Prioritize exposed endpoint software | Defender Vulnerability Management + patch/change process | Vulnerability finding automatically patches devices |
| Discover unmanaged industrial devices | Defender for IoT OT passive sensors | Install Defender for Endpoint on every PLC |
| Observe Modbus/industrial communications | OT sensor on monitored industrial traffic | Corporate endpoint inventory provides the same detail |
| Industrial plant has no cloud connectivity | Supported local OT management architecture | Force unmanaged external connectivity |
| Central SOC handles IT and industrial alerts | Controlled integration + OT-specialist escalation | Enterprise device isolation is always safe for OT |
| Monitor printers and smart TVs | Evaluate Enterprise IoT security | Treat all enterprise IoT devices as SCADA devices |

### 11.2 Scenario A: Remote workforce

**Question:** A remote employee's noncompliant device must not access confidential apps.  
**Model answer:** Define device compliance using Intune, enforce appropriate access through Microsoft Entra Conditional Access, and use supported MAM controls for approved app scenarios. Validate behavior on compliant/noncompliant test devices.

### 11.3 Scenario B: Ransomware prevention

**Question:** The SOC requests reduction of ransomware-related endpoint behaviors without disrupting payroll applications.  
**Model answer:** Combine Defender for Endpoint protection with Intune-managed ASR, test relevant rules in Audit mode, confirm compatibility, then phase enforcement and monitor detection/exception outcomes.

### 11.4 Scenario C: Legacy OT manufacturing site

**Question:** The customer needs visibility into PLC and HMI traffic without agents or unsafe changes.  
**Model answer:** Design passive OT sensors with approved SPAN/TAP monitoring, verify protocol visibility, document site zones, and involve engineering in incident escalation.

### 11.5 Scenario D: Cross-domain suspicious activity

**Question:** SOC analysts need coordinated endpoint and OT indicators.  
**Model answer:** Integrate supported alerts with enterprise tools while retaining separate IT and OT action authorizations; validate the handoff through a tabletop exercise.

### 11.6 SC-100 rapid revision cues

- **Intune =** configure, enroll, secure apps, evaluate device compliance and orchestrate eligible updates.
- **Defender for Endpoint =** prevent, detect, investigate, respond and prioritize eligible vulnerabilities.
- **Defender for IoT OT =** agentless, passive network observation and industrial asset visibility.
- **Enterprise IoT != OT SCADA =** different assets, deployment models and licenses.
- **Zero Trust =** explicit verification, least privilege and assume-breach controls.
- **OT safety first =** monitoring and response cannot ignore production operation.

---

## 12. Four Mermaid Architecture and Process Diagrams

### 12.1 Integrated endpoint and industrial monitoring architecture

```mermaid
flowchart TB
  STAFF[Corporate laptops and mobile devices] --> INTUNE[Microsoft Intune]
  STAFF --> MDE[Microsoft Defender for Endpoint]
  INTUNE --> CA[Microsoft Entra Conditional Access]
  MDE --> SOC[Enterprise Security Operations]
  OT[ICS SCADA PLC and HMI Networks] --> MIRROR[Approved Switch Mirror or TAP]
  MIRROR --> SENSOR[Defender for IoT OT Network Sensor]
  SENSOR --> OTTEAM[OT Security and Engineering Triage]
  SENSOR --> SOC
  CA --> APPS[Protected Cloud Applications]
  OTTEAM --> SAFE[Approved Safe OT Response Decisions]
```

### 12.2 Device trust and Endpoint security flow

```mermaid
flowchart LR
  DEVICE[Endpoint] --> ENROLL[Eligible Intune Enrollment or App Protection]
  ENROLL --> ASSESS[Compliance and Security Posture]
  ASSESS --> CA{Conditional Access Evaluation}
  CA -->|Policy satisfied| ALLOW[Grant Approved Access]
  CA -->|Policy not satisfied| DENY[Block or Controlled Restriction]
  DEVICE --> MDE[Defender EDR and Vulnerability Signals]
  MDE --> ASSESS
  MDE --> SOC[Detection Investigation and Response]
```

### 12.3 Passive OT traffic and alert process

```mermaid
flowchart TD
  ZONE[Industrial Network Zone] --> SPAN[SPAN or TAP Mirrored Traffic]
  SPAN --> SENSOR[Passive OT Network Sensor]
  SENSOR --> DISCOVER[Asset and Protocol Discovery]
  SENSOR --> ALERT[Anomaly or Threat Alert]
  ALERT --> TRIAGE[OT Owner and SOC Triage]
  TRIAGE --> REVIEW{Engineering and Safety Approval}
  REVIEW -->|Approved| ACTION[Controlled Containment or Remediation]
  REVIEW -->|Not Approved| MONITOR[Continue Observation and Escalation]
  ACTION --> VERIFY[Verify Process Health and Evidence]
  MONITOR --> VERIFY
```

### 12.4 Security architect delivery lifecycle

```mermaid
flowchart LR
  DISC[Discover IT and OT Assets] --> DESIGN[Analyze Business and Safety Risk]
  DESIGN --> MAP[Map Policies Sensors and Telemetry]
  MAP --> PILOT[Execute Approved Pilots]
  PILOT --> VALIDATE[Validate Security and Availability]
  VALIDATE --> OPERATE[Operationalize IT and OT Response]
  OPERATE --> IMPROVE[Report and Improve]
  IMPROVE --> DISC
```

**Interpretation:** These are logical reference architectures, not literal network wiring or authorization to change industrial segments. Refine them to match hardware support, OT safety sign-off and current product integration capabilities.

---

## 13. Official Microsoft Learn References

### 13.1 Intune and device trust

1. [Intune device security overview](https://learn.microsoft.com/en-us/intune/device-security/)
2. [Protect data and devices with Microsoft Intune](https://learn.microsoft.com/en-us/intune/device-security/overview)
3. [Manage endpoint security policies in Intune](https://learn.microsoft.com/en-us/intune/device-security/endpoint-security-policies)
4. [Windows device management deployment guide](https://learn.microsoft.com/en-us/intune/fundamentals/platform-guide-windows)
5. [Intune Windows security baselines](https://learn.microsoft.com/en-us/intune/device-security/security-baselines/overview)

### 13.2 Defender for Endpoint

6. [Attack surface reduction capabilities](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-overview)
7. [ASR policy and exclusions](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-configure)
8. [ASR deployment guidance](https://learn.microsoft.com/en-us/defender-endpoint/attack-surface-reduction-rules-deployment)
9. [Manage ASR policies with Intune](https://learn.microsoft.com/en-us/intune/device-configuration/endpoint-security/attack-surface-reduction)
10. [Microsoft Defender for Endpoint documentation](https://learn.microsoft.com/en-us/defender-endpoint/)

### 13.3 Defender for IoT and OT

11. [Defender for IoT overview](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/overview)
12. [OT architecture and components](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/architecture)
13. [OT deployment path](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/ot-deploy/ot-deploy-path)
14. [Prepare an OT site deployment](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/best-practices/plan-prepare-deploy)
15. [Choose OT traffic mirroring](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/best-practices/traffic-mirroring-methods)
16. [Set up and validate OT traffic mirroring](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/traffic-mirroring/set-up-traffic-mirroring)
17. [OT plan and license management](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/how-to-manage-subscriptions)
18. [OT license overview](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/license-and-trial-license-extention)
19. [Enterprise IoT security overview](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/concept-enterprise)
20. [Enterprise IoT onboarding in Defender portal (preview)](https://learn.microsoft.com/en-us/defender-for-iot/enterprise-iot-get-started)

> [!NOTE]
> Product capabilities, portal experiences and licensing may change. For example, some Defender for IoT experiences in the Microsoft Defender portal are marked **Preview** in Microsoft's documentation. Confirm general availability and suitability before promising customer production use.

---

## 14. Final Security Evangelist Message

> **“The modern security architect protects both endpoints and the enterprise's physical operations. Manage what can be managed, detect what must be detected, observe sensitive industrial networks passively, and respond through the right business and safety authority.”**

### Final architecture sign-off questions

- **Visibility:** Do we know the actual managed and unmanaged devices and industrial zones?
- **Prevention:** Are device compliance, ASR and suitable security baselines deployed safely?
- **Detection:** Is eligible EDR and network-monitoring telemetry healthy and assigned to analysts?
- **Response:** Are containment actions authorized and safe for each device class?
- **Operational safety:** Have engineering owners approved sensor placement and OT escalation?
- **Governance:** Are asset owners, exceptions, patch windows and licenses recorded?
- **Evidence:** Can we demonstrate accurate controls, not just configured dashboards?

### Portfolio statement

This document presents an enterprise **Microsoft Security Architect / SC-100 / Security Evangelist** approach to **Microsoft Intune + Microsoft Defender for Endpoint + Microsoft Defender for IoT**, integrating endpoint security, identity-based access, IT/OT segmentation principles, passive industrial monitoring, incident response and governance.

**Suggested portfolio companion artifacts:** a clean lab topology, sanitized Intune compliance evidence, Defender for Endpoint ASR pilot screenshots, OT passive sensor design notes, a safe tabletop exercise and a customer-ready executive briefing.

---

*Educational architecture material. All customer deployments require current Microsoft documentation, target-platform validation, change approval and OT engineering safety review.*
