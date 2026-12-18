# 🛡️ Network Security Architecture
## Comprehensive Implementation Guide for a Microsoft Cybersecurity Architect & Security Evangelist
**Aligned with SC-100 | Azure Landing Zones | Zero Trust | Hybrid and Multicloud Networking | Enterprise Security Transformation**

**Prepared for:** Megh Nath Manjhi  
**Portfolio Repository:** [SC100-Architecture](https://github.com/manjhimeghnath/SC100-Architecture)  
**Audience:** Microsoft Security Architects, Network Architects, Presales Consultants, SOC Teams, and Security Evangelists  
**Document Type:** Architecture reference, implementation checklist, demonstration playbook, and SC-100 scenario guide.

> **Scope:** Customer scenarios below are explicitly fictional. Implementation paths and pricing/SKU availability must be checked against active Microsoft documentation and target regions. All validation exercises should use authorized, isolated test resources.

---

## 📑 Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Segmentation Strategies: Hub-and-Spoke and Azure Virtual WAN](#2-segmentation-strategies-hub-and-spoke-and-azure-virtual-wan)
3. [Perimeter Security: DDoS Protection and Web Application Firewall](#3-perimeter-security-ddos-protection-and-web-application-firewall)
4. [Securing PaaS: Private Link, Private Endpoints and Service Endpoints](#4-securing-paas-private-link-private-endpoints-and-service-endpoints)
5. [Secure Server Administration: Azure Bastion and JIT VM Access](#5-secure-server-administration-azure-bastion-and-jit-vm-access)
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

## 1.1 Why network security architecture matters

A modern enterprise has regional applications, private data services, hybrid offices, cloud users, third-party integrations, and remote administrators. A defensible network design must minimize public exposure, constrain movement between workload boundaries, authenticate administration, inspect necessary flows, and preserve network availability.

**Identity controls and network controls complement each other:** Zero Trust never relies on a trusted network location alone; segmentation reduces the potential blast radius when identity or a workload is compromised.

| Core architecture area | Key decision | Microsoft capability | Business outcome |
|---|---|---|---|
| Segmentation | Central self-managed hub vs Microsoft-managed transit | VNets, NSGs, UDRs, Azure Firewall, Virtual WAN | Contain lateral movement and simplify security operations |
| Internet perimeter | L3/L4 resilience vs L7 application protection | Azure DDoS Protection, Azure WAF | Improve resilience and reduce public-facing attack risk |
| PaaS isolation | Private endpoint vs service endpoint architecture | Azure Private Link, Private DNS, service endpoints | Restrict sensitive data-service access |
| Privileged VM access | Avoid direct internet-facing RDP/SSH | Azure Bastion, Defender for Cloud JIT, Entra PIM | Enforce scoped, time-limited administration |
| Monitoring | Which logs and network behaviors warrant detection? | Azure Monitor, Network Watcher, Defender for Cloud, Sentinel | Prove control operation and investigate anomalies |

## 1.2 Five executive discovery questions

1. Which business processes become unavailable if interregional or branch-to-cloud connectivity fails?
2. Which applications and data stores are reachable from the public internet today?
3. Can a compromised server communicate laterally with unrelated production workloads?
4. Are administrative ports and PaaS public endpoints continuously exposed?
5. Who owns routing, DNS, firewall change management, monitoring, and recovery?

## 1.3 Zero Trust mapping

- **Verify explicitly:** Entra authentication, least-trust private application access, and inspected traffic where applicable.
- **Use least privilege:** NSGs, firewall rules, scoped routes, Private Endpoints, application permissions and bounded admin roles.
- **Assume breach:** Network isolation, egress filtering, monitored east-west traffic, DDoS resiliency and incident containment playbooks.

## 1.4 Solutioning principles

- Start with a **flow matrix** before drawing the topology.
- Distinguish ingress, egress, east-west, on-premises and management traffic.
- Document **routing, NSG, firewall policy, DNS, identity and logging** together.
- Never assume VNet peering automatically forces traffic through a central firewall.
- Separate network transport security from application authorization, secrets and data protection.
- Use phased deployment and clear rollback.

> **Evangelist message:** “The best network architecture is not the one with the most devices. It is the one that makes approved flows reliable, dangerous flows difficult, and every important control explainable and testable.”

---

# 2. Segmentation Strategies: Hub-and-Spoke and Azure Virtual WAN

## 2.1 Hub-and-spoke architecture

**Key notes**

- A **hub VNet** hosts shared services such as **Azure Firewall/NVAs, DNS, VPN or ExpressRoute gateway, Azure Bastion**, and monitoring.
- **Spoke VNets** host separate production, nonproduction or application workloads.
- VNet peering uses private IP connectivity over Microsoft's backbone, but **ordinary peering is not transitive**. Route and firewall architectures must be explicit for spoke-to-spoke transit.
- Routing through a central firewall typically involves **user-defined routes (UDRs)**, appropriate peering settings, firewall rules, and return path validation.
- NSGs/ASGs enforce workload and subnet isolation even when a centralized firewall is present.
- An Azure hub is regional; for multi-region workload estates, evaluate regional hubs, route symmetry and cross-region architecture.

### Discovery questions

1. How many application spokes, subscriptions and Azure regions exist?
2. Are workloads owned by separate development, product or security teams?
3. Which traffic must be inspected between spokes and toward the internet?
4. Will on-premises sites connect through VPN or ExpressRoute?
5. Does the customer already use an NVA/third-party SD-WAN ecosystem?
6. Which DNS services resolve private workload and Private Endpoint names?
7. What are acceptable egress/inspection costs and failover patterns?

### Solutioning actions

1. Map current IP/CIDR spaces and avoid overlapping VNet and on-premises ranges.
2. Define hub subscription and central network-security ownership.
3. Design spokes by security boundary, not by arbitrary resource count.
4. Create the necessary peering connections and verify effective routes.
5. Use **Azure Firewall Policy** or approved NVAs for centralized filtering, if required.
6. Design NSGs for workload ingress, management and permitted lateral traffic.
7. Add UDRs to steer intended flows to the inspection point; verify exceptions (including Azure service traffic).
8. Design central DNS, Private DNS forwarding, and hybrid name resolution.
9. Integrate east-west and internet egress logging with the SOC.
10. Implement IaC, documented routing tests, monitoring and rollback.

### Recommended technology mapping

| Requirement | Technology | Architect's validation |
|---|---|---|
| Isolation of workload VNets | Azure Virtual Network, VNet peering | CIDRs and peering settings do not bypass boundaries |
| Subnet/VM access restrictions | NSG, ASG | Effective rules permit only approved flows |
| Network inspection | Azure Firewall with Firewall Policy or supported NVA | Expected flows actually traverse inspection path |
| Route steering | Route tables/UDRs and effective-route review | Traffic path and return path work as designed |
| Hybrid branch reachability | Azure VPN Gateway / ExpressRoute | Routing and name resolution are correct |
| Management access | Azure Bastion and Entra PIM | No direct public VM management ports |
| Network observability | Azure Monitor, Network Watcher, Sentinel | Flow, firewall and alert evidence is available |
| Repeatable VNet governance | Azure Virtual Network Manager, Azure Policy, Bicep/Terraform | Changes retain consistent connectivity/security intent |

### Scenario: production workload isolation

**Problem:** A production HR VM can reach a payment-processing application because both VNets were given permissive connectivity.

**Solution:** Separate application spokes; configure explicit routing through the central inspection point wherever required; block unauthorized east-west paths using NSGs/firewall policy; test both permitted business flows and prohibited cross-app paths.

**Evangelist message:**
> “A hub centralizes shared services, while independent spokes create workload boundaries. The architecture only inspects traffic that is deliberately routed through the firewall.”

**Evidence:** `[2A Hub/spoke IP planning]` `[2B Peering configuration]` `[2C Effective routes]` `[2D Firewall allow/deny log]` `[2E Cross-spoke isolation test]`.

## 2.2 Azure Virtual WAN: global transit architecture

**Key notes**

Azure Virtual WAN provides **Microsoft-managed virtual hubs** and integrated connectivity for **site-to-site VPN, remote-user VPN, ExpressRoute, branch/SD-WAN and VNet transit**. It is particularly relevant when many branches, regions and connected networks make self-managed routing complex.

- **Basic Virtual WAN** supports limited site-to-site VPN scenarios.
- **Standard Virtual WAN** is relevant for Enterprise transit, VNet transit, User VPN, ExpressRoute, interhub connectivity and secured hub patterns.
- **Secured virtual hubs** can integrate Azure Firewall under supported designs.
- Route tables, routing intent, traffic-policy propagation and connected VNet isolation require deliberate design. **Transit by itself is not security inspection.**
- Azure Bastion cannot be placed **inside** a Virtual WAN hub; deploy Bastion in a connected VNet/spoke while respecting supported connection patterns.

### When to select which topology

| Customer consideration | Traditional hub-and-spoke | Azure Virtual WAN |
|---|---|---|
| Small/medium number of regional workloads | Often simpler and more customizable | May add needless transit/service complexity |
| Many branches and global regions | More self-managed gateways/routes | Managed global transit can be valuable |
| Custom NVA dependencies | Stronger control of self-managed hub | Validate supported NVA/SD-WAN integration |
| Central security | Firewall/NVA in hub and customer-managed UDRs | Secured hub, compatible routing intent/policies |
| Operating team preference | Hands-on network control | Managed routing and onboarding at scale |
| Cost model | Network appliances/gateways, data processing and operations | Hub units, connectivity, data processing and security services |

### Virtual WAN implementation checklist

- [ ] Map branch locations, site-to-site, remote users, VNet connections and region distribution.
- [ ] Confirm Standard vs Basic features and planned upgrade path.
- [ ] Design region placement and connectivity hub requirements.
- [ ] Plan routes, route propagation, routing intent and traffic inspection.
- [ ] Confirm branch SD-WAN partner interoperability.
- [ ] Define segmentation between critical and lower-trust connected VNets.
- [ ] Create secured hubs only where justified and supported.
- [ ] Validate end-to-end symmetric routing and effective policy.
- [ ] Test branch-to-branch, branch-to-cloud, interregion and spoke-to-spoke flows.
- [ ] Monitor routing health, connectivity metrics, logs and subscription costs.

### Scenario: global retail chain

A multinational retailer has many offices, Azure workloads scattered across regions, and security teams struggle to maintain a large mesh of VPNs.

**Recommendation:** Assess **Standard Azure Virtual WAN** for managed hub connectivity and routing. Configure traffic inspection according to the intended flows and jurisdiction; compare TCO with self-managed hubs instead of presuming Virtual WAN is always cheaper.

**Evidence:** `[2F Virtual WAN hub topology]` `[2G Connection health]` `[2H Route tables/intents]` `[2I Branch-to-spoke verification]`.

---

# 3. Perimeter Security: DDoS Protection and Web Application Firewall

## 3.1 Layered perimeter architecture

A web application needs different security controls for different threats:

- **Azure DDoS Protection:** principally Layers **3/4**, protecting eligible network/public-IP workloads from volumetric and protocol attacks.
- **Azure WAF:** HTTP/HTTPS **Layer 7** request inspection, including managed signatures and appropriate custom rules.
- **Azure Firewall/NSG:** network access controls and inspection as specified by the topology.
- **Application controls:** authentication, API authorization, secure coding, rate controls, and observability remain necessary.

**Important:** DDoS protection and WAF are complementary, not interchangeable.

## 3.2 Azure DDoS Protection: Network vs IP

| Feature | DDoS Network Protection | DDoS IP Protection |
|---|---|---|
| Protection arrangement | Plan associated with VNets and supported public IP resources | Per eligible public IP |
| Pricing model | Shared plan, with included protected IP allowance and eventual overage rules | Per protected IP resource |
| Core L3/L4 mitigation/telemetry | Yes, for supported resources | Yes, for supported resources |
| Adaptive tuning | Yes | Yes |
| DDoS Rapid Response specialized support | Yes | Not included in IP tier |
| Cost protection | Yes, subject to current terms | Not included in IP tier |
| WAF discount | Available according to plan/terms | Not included |
| Typical buyer | Many relevant public IPs, premium support requirements | Small number of eligible public IPs |

**Baseline:** Azure also automatically includes **infrastructure-level DDoS protection**; enhanced Network/IP plans are bought for additional technical or service needs.

### Architect's DDoS assessment

1. Inventory internet-reachable public IPs with app/data criticality and region.
2. Check actual resource tier support and limitations (for example, PaaS, NAT and Virtual WAN cases).
3. Model Network plan pricing vs individual IP pricing using current Azure prices.
4. Determine need for rapid response, enhanced SLA and cost protection.
5. Integrate mitigation alerts, Azure Monitor metrics and incident escalation.
6. Review network profiles and confirm the protected IPs are the actual ingress points.
7. Validate availability testing without launching unauthorized flood traffic.

**Evangelist message:**
> “DDoS IP Protection targets selected eligible public IPs; Network Protection offers a broader plan and additional commercial/response benefits. The cheaper option depends on inventory and business criticality.”

**Evidence:** `[3A Public IP/ingress inventory]` `[3B Tier comparison/TCO]` `[3C DDoS plan association]` `[3D Telemetry alert]`.

## 3.3 Azure WAF: Application Gateway vs Front Door

| Decision | Azure Front Door + WAF | Application Gateway + WAF |
|---|---|---|
| Primary placement | Global Microsoft edge | Regional gateway in VNet |
| Ideal web pattern | Distributed users, multiregion origins, global HTTP acceleration | Regional internal/public web applications and VNet-aware ingress |
| L7 protection | Managed/custom WAF rules, supported bot/rate/geo controls | Managed/custom WAF rules, regional ingress inspection |
| Routing | Global origin routing, health probes and acceleration | Regional HTTP routing and load balancing |
| Origin integration | Public or supported private origin patterns, SKU dependent | Backend reachability from regional gateway VNet |
| Deployment test | Edge policy association, origin protection, latency/availability | Listener, rules, backend health and subnet configuration |

**Do not equate:** Azure Firewall ≠ Web Application Firewall. Azure Firewall targets network traffic/policy architecture, while WAF interprets web requests and mitigates common HTTP exploitation patterns.

### WAF implementation and tuning

- [ ] Identify public/private HTTP applications and API endpoints.
- [ ] Choose global Front Door or regional Application Gateway placement based on user reach and topology.
- [ ] Confirm suitable WAF SKU and availability of managed rules.
- [ ] Create WAF policies with clear naming and ownership.
- [ ] Begin with detection/logging mode where supported, then review false positives.
- [ ] Configure appropriate managed/default rule sets and justified exclusions.
- [ ] Add custom, rate-limiting/bot/geo rules only when supported and needed.
- [ ] Protect backend **origins** against bypassing WAF directly.
- [ ] Validate TLS/certificate strategy and end-to-end backend encryption.
- [ ] Review logs, health probes, performance and incident workflows.
- [ ] Advance to prevention mode after documented testing and approval.

### Scenario: global banking website

**Problem:** Customers across regions require resilient login and API access, while an internal transaction API must remain regional and private.

**Solution:** Evaluate Azure Front Door WAF for global public delivery and Application Gateway WAF where regional private/VNet-integrated ingress is needed. Restrict origins, validate rate rules and share detections with the SOC. WAF does not replace app authentication or code protection.

**Evidence:** `[3E WAF policy scope]` `[3F Detection-mode hits]` `[3G False-positive tuning]` `[3H Prevention test]` `[3I Backend/origin exposure check]`.

---

# 4. Securing PaaS: Private Link, Private Endpoints and Service Endpoints

## 4.1 Critical distinctions

**Azure Private Link** supports private connectivity to supported platform, partner and customer-provided services over the Microsoft backbone. An **Azure Private Endpoint** is a network interface exposing a **private IP in a selected VNet subnet** for a specific supported destination resource.

A **service endpoint** optimizes Azure subnet-to-service connectivity with the Microsoft backbone and allows service resource firewall rules, but the service still uses a **publicly routable service endpoint** rather than an IP in your VNet.

**Architectural correction:** Creating a Private Endpoint does **not by itself disable the resource's public network access**. Where supported, explicitly disable or restrict the service public endpoint, review service firewall policies, and validate DNS/name resolution.

| Capability | Private Endpoint / Private Link | Service Endpoint |
|---|---|---|
| Addressing | Private IP from local VNet | PaaS public service endpoint remains |
| Isolation granularity | Specific resource endpoint | Service-level VNet/service firewall model |
| On-premises reachability | Possible via private network + DNS architecture | Validate individual service/network model; not equivalent to PE |
| DNS strategy | Private DNS zone and hybrid forwarding often vital | Usually preserves service public naming pattern |
| Public network exposure | Can be disabled/restricted separately on supported PaaS | PaaS endpoint remains public addressable, though network ACLs can restrict |
| Commercial/design impact | Private endpoint, data processing, DNS and operational choices | Typically simpler in certain Azure-only PaaS scenarios |

**2026 product nuance:** Microsoft also describes a **standard service endpoint** model using network identifiers/Network Security Perimeter. Do not confuse it with the original service endpoint mechanism; check feature/pricing/support if evaluating newer patterns.

## 4.2 Discovery questions

1. Which PaaS services are used: Storage, SQL Database, Key Vault, App Service, Cosmos DB, others?
2. Which business apps and data classification levels require private connection?
3. Will clients originate from spokes, hub, on-premises, or other clouds?
4. Has a private DNS zone and forwarding path been established?
5. Can the service's public network endpoint be disabled safely?
6. How will cross-region failover and primary/secondary endpoints work?
7. Does a shared consumption model create cross-team access exposure?
8. Which Private Endpoint / service endpoint settings are supported per resource type?

## 4.3 Private Endpoint implementation plan

- [ ] Inventory in-scope PaaS resources and identify required subresources/endpoint groups.
- [ ] Choose VNet, subnet, region, private IP strategy and ownership.
- [ ] Create a supported Private Endpoint with approved target service.
- [ ] Configure Private DNS zones/zone groups and required DNS record resolution.
- [ ] Link zones to appropriate VNets and build hybrid forwarding if needed.
- [ ] Verify DNS FQDN maps to the expected private IP from each client location.
- [ ] Validate NSGs/UDRs and private endpoint network policy support in subnet configuration.
- [ ] Restrict or disable public network access on the target service where supported.
- [ ] Test application authentication, firewall authorization and private data connectivity.
- [ ] Test denial from unauthorized segments and internet exposure assessment.
- [ ] Retest after automatic failover, resource recreation or endpoint replacement.

### Scenario: Azure SQL data exposure

A finance application connects to an Azure SQL Database with a broad public network allowlist because an internal service cannot resolve the private endpoint name.

**Solution:** Correct the application and hybrid DNS resolution path; implement Private Endpoint to the SQL resource, restrict public connectivity, validate corporate permitted routes and identity permissions. Do not solve name-resolution failures by reopening broad public access.

**Evidence:** `[4A Private Endpoint NIC/subnet]` `[4B FQDN resolves to private IP]` `[4C Public access restricted]` `[4D Allowed/denied connection test]`.

## 4.4 Service Endpoint implementation model

- [ ] Confirm the PaaS service supports the intended service endpoint type.
- [ ] Enable the supported service endpoint on authorized subnets.
- [ ] Apply corresponding VNet/subnet access controls on service resource firewalls.
- [ ] Verify service public endpoint behavior and access restrictions.
- [ ] Assess data exfiltration safeguards and whether a Private Endpoint provides stronger resource-level isolation.
- [ ] Validate correct connectivity and log events.

**Evangelist message:**
> “Private Link brings an approved service connection into the VNet through a private IP. Service Endpoints secure access from authorized subnets to a service's publicly routed endpoint. Neither option replaces authentication and service authorization.”

---

# 5. Secure Server Administration: Azure Bastion and JIT VM Access

## 5.1 Azure Bastion

Azure Bastion is a **managed PaaS RDP/SSH gateway**. Administrators can connect over a **TLS session on port 443** without assigning public IP addresses directly to VMs. Bastion can support local and appropriately peered VNet targets, with features dependent on SKU.

### SKU and architecture considerations

| SKU/model | Suitable design consideration | Guardrail |
|---|---|---|
| Developer | Limited development/test connectivity in eligible regions | Shared service limitations; not production default |
| Basic | Dedicated base service for moderate requirements | Verify capacity and connection features |
| Standard | Scaling, native client and advanced connectivity options | Validate required configuration and monitoring |
| Premium | Advanced capabilities such as session recording and private-only deployment | Review cost, privacy/retention obligations and support |

**Subnet note:** Dedicated Basic-or-higher deployments involve the required **AzureBastionSubnet**, whose documented minimum size is **/26**. Check requirements for the intended SKU and region.

### Implementation sequence

1. Identify authorized VM administrators and central access pattern.
2. Confirm no direct public IP is needed on protected workload VMs.
3. Select compatible Bastion SKU and regional/peering topology.
4. Deploy Bastion in the dedicated required subnet or approved private-only architecture.
5. Configure and verify requisite NSG/data-plane ports between Bastion and target VM subnets.
6. Apply Entra identities, least-privilege Azure RBAC and Conditional Access controls as appropriate.
7. Test RDP/SSH from an authorized admin and denied access from an unauthorized user.
8. Verify connection activity and, when appropriately licensed, session recording controls.
9. Document access revocation, escalation and service continuity planning.

### Scenario: VM public RDP exposure

**Problem:** A support engineer connects to production Windows VMs over internet-exposed remote desktop ports.

**Solution:** Remove VM public IP/direct 3389 exposure, use Bastion entrance with planned NSG paths, scoped admin rights and monitored access. Check whether private-only Bastion architecture is justified to remove public management ingress on Bastion itself.

**Evidence:** `[5A VM without public IP]` `[5B Bastion SKU/subnet]` `[5C Admin session test]` `[5D Effective NSG rule]`.

## 5.2 Defender for Cloud Just-In-Time (JIT) VM access

**JIT** limits when management ports are made reachable, from which approved source IP addresses and for what duration. Supported Defender for Cloud JIT relies on specified cloud-network security controls such as NSGs or Azure Firewall arrangements.

**Important prerequisite:** Microsoft currently documents **Defender for Servers Plan 2** as required for the JIT feature. VM support and firewall-manager scenarios have limitations. Do not describe JIT as a free universal NSG timer.

### JIT checklist

- [ ] Confirm supported VM/Defender plan, cloud and firewall deployment model.
- [ ] Define default-closed management-port posture.
- [ ] Limit permitted management ports (RDP/SSH or controlled alternates).
- [ ] Configure request duration and source IP restrictions.
- [ ] Restrict requests to an appropriately scoped role.
- [ ] Require privileged activation/approval when business risk warrants it.
- [ ] Demonstrate no access before the allowed window.
- [ ] Request a short authorized JIT window and verify connectivity only from allowed source.
- [ ] Verify expiration/reclosure of port and audit record.
- [ ] Track support team operations and emergency service access design.

## 5.3 Bastion vs JIT: not substitutes

| Capability | Azure Bastion | Defender for Cloud JIT |
|---|---|---|
| Core function | Managed RDP/SSH connectivity path | Time-limited network accessibility |
| VM public IP needed | No | Depends on architecture/security controls |
| Administration pathway | Bastion service through TLS | Approved path and temporary NSG/firewall authorization |
| Main assurance | Avoid direct public VM management exposure | Eliminate permanent management-port access |
| Can combine? | Yes, with validated routing/port behavior | Yes, in supported architectures |

### Joint Zero Trust privileged-access pattern

**Entra sign-in → Conditional Access → PIM eligible Azure RBAC activation → authorized JIT request if needed → Bastion access → session/audit events → expiry and review**.

**Critical caution:** In some Bastion architectures, a network JIT rule is unnecessary because RDP/SSH is already restricted to Bastion's private subnet. Do not blindly turn on JIT if it interferes with the service-to-VM flow: document the actual threat model and required ports.

**Evangelist message:**
> “Bastion secures the route into a VM; JIT controls the time window in which a management port is reachable. Privileged identity controls determine which person is allowed to request and use that access.”

**Evidence:** `[5E JIT policy]` `[5F Pre-window denied]` `[5G Approved window]` `[5H Port closes and audit]`.

---

# 6. Integrated Enterprise Financial Services Scenario

## 6.1 Fictional customer profile

**Customer:** Contoso Digital Banking Group (fictional)  
**Estate:** Azure banking portal, regional transaction APIs, Azure SQL and Key Vault, active data-center connectivity, company branches, and private Windows/Linux VMs.  
**Business drivers:** Resilience for online customer transactions, low public exposure, segmentation of operational environments, auditable administrator access.

## 6.2 Architecture choices

1. **Segmentation:** Start with regional self-managed hubs and workload-specific spokes, but assess Virtual WAN if branch count/regions and SD-WAN transit needs justify it.
2. **Inspection:** Use NSGs and Azure Firewall with explicitly tested UDRs for required egress/inter-spoke traffic.
3. **Public web entry:** Choose Front Door WAF for multiregion customer-facing sites; use Application Gateway WAF where regional VNet integration is more important.
4. **Availability:** Inventory public IPs and compare DDoS Network Protection vs IP Protection using current commercial constraints.
5. **Data access:** Use Private Endpoints and correct private/hybrid DNS to reach supported PaaS assets; restrict public access separately.
6. **Administration:** Use Bastion for VM access and JIT only where added network time-bounding delivers an independently tested benefit.
7. **SOC:** Aggregate WAF, firewall, DDoS, access and Private Endpoint-related telemetry as supported; build incident ownership and alert testing.

## 6.3 Phased migration and acceptance gates

| Phase | Key activities | Required output |
|---|---|---|
| 1. Discover | Source/destination flows, DNS, public IPs, topology and security owners | Current-state inventory and risk register |
| 2. Design | Hub/Virtual WAN decision, isolation boundaries, route and cost model | HLD, NSG/firewall matrix, BOM |
| 3. Network foundation | Private addressing, VNet/peering or VWAN connections | Topology and effective-route tests |
| 4. Perimeter | DDoS tier and WAF setup, detection and tuning | Protected ingress and test results |
| 5. PaaS isolation | Private Endpoint/DNS and public endpoint restrictions | Allowed/denied data access results |
| 6. Privileged access | Bastion, RBAC, optional JIT policy | Admin-access evidence |
| 7. Operate | Monitoring, SOC, incident response, change and rollback | Runbooks, KPI dashboard, evidence pack |

## 6.4 Risks, assumptions and exclusions

| Risk | Potential impact | Mitigation |
|---|---|---|
| Incorrect network routes | Uninspected flow or outage | Validate effective routes and return symmetry |
| Broad NSG access | Increased blast radius | Default-deny, application-specific exceptions |
| WAF false positives | Legitimate customer traffic blocked | Detection-mode study before prevention |
| DDoS SKU misfit | Underprotection or unnecessary expense | IP inventory and verified tier comparison |
| Private Endpoint without DNS | App cannot connect or still resolves public service | Private DNS and hybrid resolution testing |
| PE plus unmodified public endpoint | Unexpected public access remains | Disable/restrict public network where supported |
| VM ports exposed | Increased management attack surface | Bastion, PIM/RBAC and JIT as warranted |
| No telemetry | Incident investigation blind spots | Diagnostic and SOC integration |

## 6.5 Executive pitch

> “We will prevent direct access to sensitive application and administrative surfaces, introduce consistent inspection where justified, and validate resilience and business functionality before enforcing network restrictions at enterprise scale.”

---

# 7. Security Architect Master Implementation Checklist

| Domain | Required action | Evidence |
|---|---|---|
| Business | Map critical apps, branches and availability goals | Requirements and risk register |
| Networking | Inventory CIDR and overlapping ranges | IP addressing plan |
| Topology | Compare self-managed hub with managed Virtual WAN | Architecture decision record |
| VNet isolation | Define spokes/subnets/NSGs and ownership | Segmentation matrix |
| Routing | Design egress/east-west UDRs and gateway transparency | Route test/diagram |
| Inspection | Define Firewall/NVA policies and logging | Firewall policy/test logs |
| DDoS | Inventory protected IPs and choose tier | Protection decision and cost model |
| WAF | Select Front Door or Application Gateway, tune policy | WAF rule and test report |
| PaaS | Create and validate Private Endpoints/DNS | Private FQDN and access tests |
| Service endpoints | Document allowed use only where sufficient | ACL and route assessment |
| Administration | Remove direct public VM management | Bastion/VM configuration proof |
| JIT | Implement supported short-lived access where useful | Policy and request evidence |
| IAM | Use scoped Azure RBAC/PIM/CA | Authorized/denied admin test |
| Monitoring | Collect firewall/WAF/access findings | SOC incident and alert proof |
| Governance | Apply Azure Policy/MCSB controls | Compliance report |
| Commercial | Estimate network, egress, Premium services and logs | BOM and financial assumptions |

### Production-readiness blockers

- [ ] Traffic can bypass shared inspection contrary to architecture policy.
- [ ] Sensitive backend is internet-addressable unexpectedly.
- [ ] Private Endpoint DNS resolves incorrectly for required clients.
- [ ] Admin VM still has unnecessary public RDP/SSH exposure.
- [ ] Deny production rollout lacks impact/rollback testing.
- [ ] Network/resource monitoring is missing for critical security controls.

---

# 8. Security Evangelist Playbook

## 8.1 Five workshops

| Workshop | Discussion | Takeaway |
|---|---|---|
| Enterprise Network Segmentation | Workload boundaries, inspection and regional strategy | Hub/VWAN decision architecture |
| Branch and Hybrid Connectivity | Sites, SD-WAN, VPN/ExpressRoute, DNS and transit | Connectivity and routing model |
| Internet Perimeter and Resilience | Public IPs, DDoS tiers, web/API attack risks | DDoS and WAF selection matrix |
| Private PaaS Modernization | Sensitive PaaS, data exfiltration and DNS | Private Endpoint design standard |
| Privileged Server Administration | VM access, role activation and evidence | Bastion/JIT operations roadmap |

## 8.2 Demo storyboard

1. Show fictional customer's **business risk and attack surface map**.
2. Present **hub/spoke segmentation** and demonstrate an unauthorized cross-spoke flow denied.
3. Review a firewall decision and route table as evidence of centralized inspection.
4. Show **WAF detection** rule result and explain controlled transition to prevention.
5. Explain DDoS Network/IP option using a **nonbinding cost model**.
6. Resolve a PaaS FQDN to the **Private Endpoint IP** and verify public access restriction.
7. Connect to a test VM through **Azure Bastion** without assigning public VM IP.
8. Show a time-bound JIT request where it adds value and is supported.
9. Present evidence, KPI outcomes, risk exceptions and customer next steps.

## 8.3 Messages by stakeholder

**CISO:** “Segmentation and private access reduce the blast radius of compromise and enable defensible security accountability.”

**Network Architect:** “The route table, effective NSG, DNS and traffic symmetry determine whether the intended security architecture actually works.”

**Application Owner:** “Your workload gets required connectivity while unrelated traffic and public access are minimized.”

**SOC Manager:** “Firewalls, WAF, DDoS and VM admin activity become useful security context only when telemetry is reliably enabled.”

**Finance/Procurement:** “The design compares fixed and consumption costs, including hub transit, Firewall, Front Door, DDoS, Private Endpoints and log retention.”

**Operations Engineer:** “A documented access path, change window and rollback are part of network security, not an afterthought.”

## 8.4 Objection handling

- **“Does hub-spoke automatically inspect all traffic?”** No. Explicit routing and inspection rules are required.
- **“Is Virtual WAN mandatory for enterprise Azure networking?”** No; choose based on complexity, scale, operational control and cost.
- **“Will Azure DDoS Protection stop web exploits?”** L3/L4 DDoS and L7 WAF are distinct controls.
- **“Do service endpoints remove public service IPs?”** No, not in the basic service endpoint model.
- **“Does Private Endpoint alone disable the public service entry?”** No. Restrict/disable it separately.
- **“Can Bastion and JIT be used together?”** Yes in supported designs, but only if the additional JIT security benefit and port path are validated.

---

# 9. Security KPIs, Testing and Evidence

*Suggested enterprise metrics, not universal Microsoft targets.* Establish realistic baselines based on the workload risk and operating model.

| Measurement | KPI concept | Example evidence |
|---|---|---|
| Exposure reduction | Number/rate of VMs without unnecessary public IPs | Resource inventory |
| Network segmentation | Approved cross-segment flows tested | Test matrix and flow log |
| Routing correctness | Flows traversing intended inspection zones | Effective routes and firewall logs |
| Firewall coverage | Critical policies with owners and review dates | Firewall policy register |
| WAF enforcement | Detection to prevention validated for priority apps | WAF test report |
| DDoS readiness | Eligible public IPs protected per business policy | DDoS inventory |
| Private PaaS access | Sensitive PaaS using validated private paths | DNS and connectivity tests |
| Public PaaS exposure | In-scope services with public access removed/restricted | Service network configuration |
| Admin security | Privileged sessions using approved Bastion path | VM access report |
| JIT governance | Approved/expired requests and port reclosure | Defender for Cloud JIT audit |
| Availability | Route/failover scenarios meeting agreed objectives | Exercise report |
| Operational cost | Forecast versus actual security-network consumption | Azure cost analysis |

## 9.1 Evidence placeholder bundle

- [ ] Azure network topology diagram with fictional CIDRs.
- [ ] Hub/spoke and Virtual WAN decision matrix.
- [ ] Route/NSG/firewall packet-flow validation.
- [ ] DDoS tier comparison and protected IP list.
- [ ] WAF detection/false-positive tuning evidence.
- [ ] Private Link DNS query and Azure PaaS access control test.
- [ ] Bastion connection screenshot with VM public IP removed.
- [ ] JIT time-bound access and closure proof, where applicable.
- [ ] Monthly operations and security KPI summary.

**GitHub privacy:** Redact real public IPs, tenant and management IDs, customer firewall rules, credential material, circuit details and internal secrets. Use synthetic hostnames and sample logs.

---

# 10. Architecture Deliverables

## Strategy and topology
1. Enterprise Network Security Strategy
2. Current-State Network Risk Assessment
3. Application and Network Flow Inventory
4. Azure Address/CIDR Allocation Plan
5. Hub-and-Spoke Target Architecture
6. Azure Virtual WAN Decision Record
7. Network Segmentation and Trust Boundary Matrix
8. Network Threat Model

## Detailed technical design
9. High-Level Design (HLD)
10. Low-Level Network Security Design (LLD)
11. VNet/Subnet/Peering Design
12. NSG and Application Security Group Matrix
13. UDR/Effective Route Matrix
14. Azure Firewall or NVA Policy Design
15. Hybrid VPN/ExpressRoute/SD-WAN Connectivity Design
16. DNS and Private Resolver Architecture
17. Internet Egress and Ingress Design
18. DDoS Protection SKU and Cost Decision
19. WAF Front Door vs Application Gateway Model
20. Azure PaaS Private Endpoint & Public Access Standard

## Administration, assurance and evangelism
21. Service Endpoint Exception Assessment
22. Azure Bastion Deployment and Access Model
23. Defender for Cloud JIT Policy and Supportability Matrix
24. Entra RBAC/PIM Administrative Access Model
25. Network Telemetry and Sentinel Integration Plan
26. Network Resilience and Failover Test Plan
27. Governance and Compliance Control Matrix
28. Techno-Commercial BOM/TCO Register
29. Security Validation/Evidence Package
30. Executive Security Architecture Workshop Deck

---

# 11. SC-100 Scenario-Based Interpretation

### Scenario 1: Regional application teams need centrally inspected traffic
**Architecture reasoning:** Self-managed hub-and-spoke, Azure Firewall/NVA, peering and explicit UDRs with NSG segmentation.

### Scenario 2: Many remote branches require global managed transit
**Architecture reasoning:** Evaluate Standard Azure Virtual WAN and secured hubs with validated routing intent.

### Scenario 3: A web API receives suspicious HTTP requests
**Architecture reasoning:** WAF on Front Door or Application Gateway based on global versus regional placement; do not rely on DDoS alone for L7 threats.

### Scenario 4: One eligible public IP needs extra DDoS protection
**Architecture reasoning:** Compare IP Protection per-IP economics with Network Protection features; verify needed SLA/rapid response/cost protection.

### Scenario 5: A financial database must have no public network access
**Architecture reasoning:** Private Endpoint + Private DNS and explicit service-side public access restriction; confirm authentication.

### Scenario 6: A development subnet needs optimized access to a supported PaaS service
**Architecture reasoning:** Evaluate service endpoint subject to approved security requirements; understand that service remains on public IP.

### Scenario 7: Administrators require RDP/SSH but VMs must not have public IPs
**Architecture reasoning:** Azure Bastion with least-privileged roles and robust conditional access.

### Scenario 8: Management connectivity must be limited to approved time windows
**Architecture reasoning:** Defender for Cloud JIT (supported Plan 2/VM scenario) plus identity controls; optional combination with Bastion if it actually adds protection.

**Exam memory hook:** **Segment → Route/Inspect → Protect Ingress → Private PaaS → Secure Admin → Monitor → Validate.**

---

# 12. Mermaid Architecture and Process Diagrams

## 12.1 Hub-and-spoke security architecture

```mermaid
flowchart TB
  ON[Corporate Data Center and Branches] --> HY[VPN or ExpressRoute Gateway]
  HY --> HUB[Hub VNet]
  HUB --> FW[Azure Firewall / NVA]
  HUB --> BA[Azure Bastion]
  FW -->|Approved routes| SPA[Production Spoke VNet]
  FW -->|Approved routes| SPB[Nonproduction Spoke VNet]
  SPA --> NSGA[NSGs and Workload Subnets]
  SPB --> NSGB[NSGs and Workload Subnets]
  FW --> LOG[Azure Monitor and Sentinel]
```

## 12.2 Global Virtual WAN / secured transit solution

```mermaid
flowchart TB
  BS[Branch and SD-WAN Sites] --> VWA[Virtual WAN Hub Region A]
  REM[Remote Users] --> VWA
  VWA <-->|Managed inter-hub transit| VWB[Virtual WAN Hub Region B]
  VWA --> SG1[Workload VNet A]
  VWB --> SG2[Workload VNet B]
  VWA --> POL[Routing Intent and Secured Hub Inspection]
  VWB --> POL
  POL --> SOC[Monitoring and Security Operations]
```

## 12.3 Defense-in-depth and private PaaS path

```mermaid
flowchart LR
  U[Public Web User] --> FD[Azure Front Door WAF / Application Gateway WAF]
  FD --> W[Approved Web Backend]
  W --> PE[Private Endpoint in Workload VNet]
  PE --> DB[Supported PaaS Database or Storage]
  DNS[Private DNS and Hybrid Resolver] --> PE
  DD[DDoS Protection on Eligible Public IP Entry] --> FD
  DB --> MON[Monitor Service Access and Security Events]
```

## 12.4 Privileged VM access with optional JIT

```mermaid
flowchart TB
  A[Administrator] --> CA[Entra Sign-in and Conditional Access]
  CA --> PIM[Scoped Azure RBAC and Optional PIM Activation]
  PIM --> J{Is JIT Required and Supported?}
  J -->|Yes| T[Approved Time-Bound JIT Network Access]
  J -->|No| B[Azure Bastion]
  T --> B
  B --> VM[Private IP Azure VM]
  VM --> AUD[Session / NSG / JIT Audit Evidence]
  AUD --> R[Access Review and Expiry]
```

> These Mermaid diagrams are conceptual architecture visuals. Real implementation must validate all effective routes, service-level flows, DNS, associated SKU and access controls.

---

# 13. Official Microsoft Learning References

| Subject | Microsoft Learn |
|---|---|
| Hub-spoke architecture | [Hub-spoke reference architecture](https://learn.microsoft.com/en-us/azure/architecture/networking/architecture/hub-spoke) |
| Network design | [Hub-and-spoke network design](https://learn.microsoft.com/en-us/azure/networking/design-guide/hub-spoke) |
| Firewall routing | [Azure Firewall in multi-hub/spoke](https://learn.microsoft.com/en-us/azure/firewall/firewall-multi-hub-spoke) |
| Networking transit | [What is Azure Virtual WAN?](https://learn.microsoft.com/en-us/azure/virtual-wan/virtual-wan-about) |
| Virtual WAN security | [Secure your Virtual WAN](https://learn.microsoft.com/en-us/azure/virtual-wan/secure-virtual-wan) |
| VWAN topology comparison | [Virtual WAN network topology](https://learn.microsoft.com/en-us/azure/networking/design-guide/virtual-wan) |
| DDoS tier comparison | [DDoS Protection SKU Comparison](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-protection-sku-comparison) |
| DDoS pricing architecture | [Compare DDoS pricing options](https://learn.microsoft.com/en-us/azure/ddos-protection/ddos-pricing-guide) |
| WAF deployment selection | [WAF design guide](https://learn.microsoft.com/en-us/azure/networking/design-guide/web-application-firewall) |
| Front Door/Application Gateway | [App delivery and load balancing](https://learn.microsoft.com/en-us/azure/networking/design-guide/app-delivery) |
| Private PaaS | [Private PaaS architecture](https://learn.microsoft.com/en-us/azure/networking/design-guide/private-platform-as-a-service) |
| Endpoint comparison | [Private Link FAQ](https://learn.microsoft.com/en-us/azure/private-link/private-link-faq) |
| Private Link overview | [What is Azure Private Link?](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) |
| Standard service endpoints | [Service Endpoint design update](https://learn.microsoft.com/en-us/azure/private-link/service-endpoint-standard-overview) |
| Azure Bastion | [What is Azure Bastion?](https://learn.microsoft.com/en-us/azure/bastion/bastion-overview) |
| Bastion security | [Secure Bastion deployment](https://learn.microsoft.com/en-us/azure/bastion/secure-bastion) |
| VM Access JIT | [Enable JIT access in Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/enable-just-in-time-access) |
| VM multilayer protection | [Multilayered VM access protection](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/multilayered-protection-azure-vm) |

## Technical accuracy notes

- VNet **peering alone is not transitive**, and it does not guarantee central inspection.
- DDoS **Network** and **IP** tiers both provide L3/L4 protection; premium service differences and pricing need explicit comparison.
- WAF provides **HTTP L7** protection; it is not interchangeable with Azure Firewall or L3/L4 DDoS mitigation.
- A **Private Endpoint** is a private IP for one supported target; public exposure must be restricted **separately**.
- A traditional **Service Endpoint** still connects to a service with a **publicly routable endpoint**.
- Bastion licensing/SKU affects features including **private-only** and **session recording**.
- Defender JIT needs supported Defender for Servers Plan 2 and a compatible VM/network setup.

---

# 14. Final Security Evangelist Message

## Four critical customer questions

| Area | Evangelist question |
|---|---|
| Segmentation and transit | How do we constrain workload connectivity and prove that required inspection occurs? |
| Perimeter | Which public IPs and web requests need L3/L4 and L7 protection? |
| Private PaaS | Which data services can be reached without exposing their public endpoints? |
| Server administration | Can administrators manage VMs without permanent public RDP/SSH access? |

### Architect's responsibilities

**Business Requirements → Network/Flow Discovery → Trust Boundaries → Topology → Inspection and Perimeter → Private Data Paths → Secure Administration → Verification → Continuous Improvement.**

### Evangelist commitments

1. Explain complex network tradeoffs in terms of business exposure and resilience.
2. Validate routing, DNS and security enforcement rather than relying on diagram assumptions.
3. Compare Microsoft options responsibly, including features, licensing and operating cost.
4. Use safe demonstrations of NSG denial, WAF policy, Private Endpoint DNS and Bastion access.
5. Document what remains out of scope and why.
6. Capture evidence, help the SOC operationalize alerts, and assess improvements regularly.

> **Final message:** “A secure network makes permitted business communication predictable and unauthorized communication limited, observed and accountable. Its design is only complete when the intended traffic paths, access controls and recovery procedures have been tested.”

---

**Recommended GitHub location:** `SC100-Architecture/Network-Security-Architecture/README.md`  
**Portfolio status:** Microsoft Security Architect · SC-100 · Security Evangelist reference, suitable for customer workshops and test-lab portfolios.  
**Caution:** Validate current Azure service capabilities, regional availability, support matrices, regulations and commercial terms before production deployment.
