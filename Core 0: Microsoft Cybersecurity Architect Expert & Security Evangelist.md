# Microsoft Cybersecurity Architect Expert & Security Evangelist
## 80 Advanced Real-World Scenario Questions, Model Answers, and Solution Approaches
**Purpose:** SC-100-aligned, architect- and evangelist-level case study workbook for portfolio interviews, design reviews, tabletop exercises, and executive storytelling. **This is an independent learning resource, not an official Microsoft examination or a description of real customer incidents.**

> **Scenario accuracy:** Every organization, person, incident, amount and operational metric in this workbook is fictional. Technical approaches are proposed architectures, not assertions that a specific product/license supports every environment. Validate feature availability, licensing, region, cloud, customer policy, and governing law before production deployment.

### Table of contents
- [1. Design Solutions That Align with Security Best Practices and Priorities](#section-1)
- [2. Design Security Operations, Identity, and Compliance Capabilities](#section-2)
- [3. Design Security Solutions for Infrastructure](#section-3)
- [4. Design Security Solutions for Applications and Data](#section-4)
- [Architecture blueprint](#architecture-blueprint)
- [Evaluation rubric and interview use](#evaluation-rubric-and-interview-use)
- [Microsoft documentation and reference links](#microsoft-documentation-and-reference-links)

## Fictional Enterprise: Asterion Global Industries (AGI)
AGI is a fictional multinational manufacturer and digital-services provider. Its automotive components plants, digital-commerce storefront, engineering IP platform and financial operations operate across India, France, Germany and the United States. It is integrating a newly acquired business called Northstar Components and plans a partial divestiture. Leadership must modernize infrastructure while preserving safety, privacy, and resilience.

**Illustrative scale, not market statistics:** 24,000 employees; 3,000 external partners; 18 manufacturing sites; 40 branches; two principal Azure regions; an additional AWS footprint; Microsoft 365; hybrid Active Directory; Azure subscriptions with AKS, Azure SQL, Azure App Service, storage, API Management and Functions; GitHub plus Azure DevOps; OT controllers; and third-party SaaS/SD-WAN. These invented values keep scenarios internally consistent.

| Fictional stakeholder | Responsibility | Success criterion |
|---|---|---|
| Anika Rao | CISO / executive risk sponsor | Risk accepted consciously, not hidden in technical scores |
| Marc Dubois | CIO / transformation sponsor | Stable services and controlled modernization |
| Priya Nair | Cloud security architect | Reusable secure landing-zone patterns |
| Daniel Weber | SOC director | Reliable detections, measurable response and efficient ingestion |
| Sofia Martin | Privacy and compliance counsel | Lawful collection, retention, evidence and cross-border handling |
| Ravi Menon | OT engineering director | Plant safety and operational availability |
| Elena Brooks | Identity governance lead | Least privilege throughout workforce and workload lifecycle |
| Jonah Reed | Platform engineering director | Secure releases with usable developer workflows |
| Maya Chen | Business continuity director | Verified service-level recovery |

**Enterprise processes:** Architecture Review Board (ARB); Risk and Exception Committee; Security Operations Center (SOC); Incident Command; Change Advisory Board (CAB); joiner-mover-leaver (JML); third-party access; DevSecOps release gates; data classification; read-only OT monitoring and safety approvals; business impact analysis (BIA); disaster recovery and evidence preservation.

### Architectural assumptions & guardrails
- Adopt **verify explicitly**, **least privilege**, and **assume breach** across identity, endpoints, apps, data, network, infrastructure and operations.
- Treat the business service as the unit of risk and recovery; distinguish control coverage, detection, containment and recoverability.
- Make changes through pilot, measured enforcement, approved exception, owner, rollback, and ongoing validation.
- **Safety override:** OT containment requires plant engineering authorization under predefined safety procedures. **Privacy override:** legal counsel validates jurisdiction-specific retention and monitoring.
- **Licensing/cost check:** Entra ID P2/Governance, Defender suites, Purview features, Sentinel ingestion, Defender for Cloud plans, and network services may incur separate charges.

## Architecture blueprint
```mermaid
flowchart TB
    Users[Employees and Partners] --> Entra[Microsoft Entra ID: Conditional Access / PIM / Governance]
    Entra --> Apps[Business Apps / SaaS / APIs]
    Apps --> Cloud[Azure and AWS Workloads]
    Dev[GitHub and Azure DevOps] --> Scan[DevSecOps and Defender for Cloud] --> Cloud
    Cloud --> Data[Classified Data / Key Vault / Managed HSM]
    Apps --> Data
    Cloud --> Network[Hub-Spoke / Azure Firewall / WAF / Private Link]
    Plants[OT Plants and Controllers] --> Passive[Defender for IoT Passive Sensors]
    Devices[Managed Endpoints] --> MDE[Defender for Endpoint / Intune]
    Entra --> XDR[Microsoft Defender XDR]
    MDE --> XDR
    Passive --> Sentinel[Microsoft Sentinel SIEM/SOAR]
    Cloud --> Sentinel
    XDR <--> Sentinel
    Data --> Purview[Microsoft Purview Classification / DLP / Compliance]
    Cloud --> Recovery[Isolated Immutable Backups / Recovery Tests]
    Sentinel --> IR[Incident Command / Risk and Security Governance]
```
**Design note:** Arrows convey conceptual control/data relationships, not a guaranteed product integration, exhaustive traffic map, or auto-enabled connector. Validate support and ingest direction during solution design.

### Answer method used throughout
Each answer separates the architectural recommendation, a prioritized implementation sequence, a trade-off or failure mode, and evidence of a successful outcome. In an interview, start with business impact and trust boundaries, not a product catalog.

<a id="section-1"></a>
## Section 1. Design Solutions That Align with Security Best Practices and Priorities
### Core Microsoft Frameworks & Methodologies (7 scenarios)
**Relevant Microsoft architecture guidance:** [SAF and MCRA](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model) · [Additional guidance](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture).

#### Q01. Board-level security investment conflict
**Scenario (AGI):** The CFO proposes a tool refresh while the CISO cites unresolved crown-jewel exposure; the organization has no shared risk register.
**Architectural question:** How should an architect build a defensible three-year investment decision?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use Microsoft Security Adoption Framework (SAF) to connect business scenarios to security disciplines, technologies, owners, and measurable outcomes.
2. **Implement the first control layer:** Map workloads and trust boundaries against Microsoft Cybersecurity Reference Architectures (MCRA).
3. **Integrate technical and operational protection:** Rank initiatives by business impact, exploitability, dependencies, and residual risk.
4. **Prove readiness and institutionalize:** Agree funded waves and exception owners with the executive risk committee.
- **Trade-off / decision boundary:** Prioritize verified exposures before score cosmetics; do not treat a framework assessment as proof of compliance.
- **Acceptance evidence:** CISO-approved risk register, accountable owners, funded roadmap, and quarter-by-quarter reduction in high-risk attack paths.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q02. Competing NIST and Microsoft baselines
**Scenario (AGI):** A banking partner requires NIST CSF and NIST SP 800-207, while Azure teams use CAF and Microsoft Zero Trust terminology.
**Architectural question:** What architecture mapping avoids duplicate control programs?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Build a single control catalog with regulatory source, risk statement, technical pattern, and evidence owner.
2. **Implement the first control layer:** Use SAF as the delivery operating model and MCRA as reference patterns rather than replacements for NIST.
3. **Integrate technical and operational protection:** Map identity, data, network, device, application, infrastructure, and visibility controls to reference requirements.
4. **Prove readiness and institutionalize:** Publish exception and evidence links in the GRC repository.
- **Trade-off / decision boundary:** Control mappings support audits but do not certify compliance.
- **Acceptance evidence:** Auditor can trace each critical requirement to an implemented control, evidence artifact, owner, and test result.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q03. Security during acquisition
**Scenario (AGI):** Newly acquired Northstar Components uses a separate identity tenant, unmanaged endpoints, and legacy VPNs; integration has a six-month commercial deadline.
**Architectural question:** Should IT immediately consolidate everything into one tenant?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use an isolation-first merger design with asset inventory, identity trust boundaries, and risk-ranked connectivity.
2. **Implement the first control layer:** Put restricted collaboration behind Entra cross-tenant access and approved policies where supported.
3. **Integrate technical and operational protection:** Establish separate privileged administration and data-sharing agreements before migrations.
4. **Prove readiness and institutionalize:** Consolidate only after dependency and incident-response testing.
- **Trade-off / decision boundary:** Fast tenant merging creates transitive trust risks; federation is not equivalent to tenant isolation.
- **Acceptance evidence:** No unintended cross-company administrator access; tested access revocation and controlled migration sequence.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q04. AI program outruns governance
**Scenario (AGI):** Product teams deploy enterprise copilots and custom agents while the data governance team lacks an approved inventory.
**Architectural question:** How does an architect govern AI without halting value creation?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Extend SAF business scenarios and MCRA threat modeling to agents, identities, prompts, grounding data, and tool permissions.
2. **Implement the first control layer:** Inventory agents with accountable owners and approval gates.
3. **Integrate technical and operational protection:** Apply Entra identities, least-privilege tool access, Purview labels/DLP where supported, and application-level logging.
4. **Prove readiness and institutionalize:** Red-team prompt injection and unapproved data retrieval before production.
- **Trade-off / decision boundary:** Microsoft security controls mitigate risk but cannot guarantee immunity from model manipulation.
- **Acceptance evidence:** Approved agent register, denied unauthorized retrievals in adversarial tests, complete reviewable audit trail.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q05. Legacy exceptions overwhelm standards
**Scenario (AGI):** Factory historians cannot meet a universal endpoint baseline, and 800 exceptions are renewed without review.
**Architectural question:** How should architects stop exception debt growing?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Derive minimum control objectives from risk appetite and operational constraints.
2. **Implement the first control layer:** Group noncompliant assets by compensating controls such as segmentation, jump access, and monitoring.
3. **Integrate technical and operational protection:** Assign each exception a business owner, expiry, and treatment plan.
4. **Prove readiness and institutionalize:** Report exception age and criticality to security governance.
- **Trade-off / decision boundary:** Documented exceptions do not remove liability or make unsafe assets safe.
- **Acceptance evidence:** Zero orphan exceptions and evidence of compensating control testing.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q06. Architecture review board is a bottleneck
**Scenario (AGI):** Cloud teams wait six weeks for reviews and deploy shadow resources to meet release deadlines.
**Architectural question:** How should design authority shift left?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Publish approved Azure landing-zone and Zero Trust reference patterns as machine-readable policies.
2. **Implement the first control layer:** Use Azure Policy, IaC templates, Defender for Cloud findings, and pipeline gates for repeatable controls.
3. **Integrate technical and operational protection:** Reserve human review for novel trust boundaries and accepted high risks.
4. **Prove readiness and institutionalize:** Establish expedited waiver with expiry and post-deployment verification.
- **Trade-off / decision boundary:** Automation cannot decide ambiguous business risk by itself.
- **Acceptance evidence:** Lead time for approved standard patterns decreases while unauthorized deployments and critical findings fall.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q07. Quantifying program success
**Scenario (AGI):** The CISO presents Secure Score as the sole measure of whether spending worked.
**Architectural question:** What balanced scorecard should replace it?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define leading indicators for strong authentication, privileged access, telemetry coverage, and backup tests.
2. **Implement the first control layer:** Define outcomes for material incident loss, containment, service restoration, and attack-path reduction.
3. **Integrate technical and operational protection:** Segment by critical business services rather than tenant averages.
4. **Prove readiness and institutionalize:** Independently test data completeness and set explicit baselines.
- **Trade-off / decision boundary:** Secure Score is an optimization signal, not a financial-risk probability or compliance certificate.
- **Acceptance evidence:** Executive dashboard shows control coverage, operational testing, and service-level risk trends.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Zero Trust Principles & Rapid Modernization Plan (RaMP) (7 scenarios)
**Relevant Microsoft architecture guidance:** [RaMP Zero Trust checklist](https://learn.microsoft.com/en-us/security/zero-trust/user-access-productivity-validate-trust) · [Additional guidance](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model).

#### Q08. Phishing-resistant access under business pressure
**Scenario (AGI):** A field-sales group relies on passwords and SMS MFA, while high-value approval systems are accessible on personal laptops.
**Architectural question:** What first-wave RaMP intervention limits risk without disrupting sales?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory privileged and high-impact applications and define authentication-strength requirements.
2. **Implement the first control layer:** Pilot phishing-resistant authentication and Conditional Access in report-only mode before enforcement.
3. **Integrate technical and operational protection:** Require compliant managed devices for sensitive workflows and separately handle approved exceptions.
4. **Prove readiness and institutionalize:** Establish break-glass accounts, monitoring, and rollback plans.
- **Trade-off / decision boundary:** Do not block all users at once or treat every MFA factor as equal.
- **Acceptance evidence:** Positive pilot sign-ins, tested emergency access, and declining high-risk legacy sign-ins.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q09. Hybrid identity with legacy protocols
**Scenario (AGI):** Critical ERP connectors use legacy authentication on an on-premises AD estate that also synchronizes to Microsoft Entra ID.
**Architectural question:** How do you modernize without breaking the supply chain?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Identify protocol and service-account dependencies from sign-in and AD telemetry.
2. **Implement the first control layer:** Disable legacy authentication for capable users first and replace affected integrations with modern supported methods.
3. **Integrate technical and operational protection:** Protect Tier-0/identity infrastructure and monitor sync and privileged events.
4. **Prove readiness and institutionalize:** Use formally approved, time-boxed exclusions for dependencies that cannot yet migrate.
- **Trade-off / decision boundary:** Blocking legacy authentication before inventory can cause production outages.
- **Acceptance evidence:** Reduced legacy-auth usage with all ERP purchase flows passing acceptance tests.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q10. Contractor access across vendors
**Scenario (AGI):** Three engineering suppliers need intermittent access to drawings, Teams, and customer portals.
**Architectural question:** How can Zero Trust support collaboration without permanent internal accounts?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define per-supplier trust, data classification, and sponsor ownership.
2. **Implement the first control layer:** Govern B2B collaboration using Entra External ID, access packages and access reviews where licenses permit.
3. **Integrate technical and operational protection:** Apply Conditional Access and session restrictions according to app sensitivity.
4. **Prove readiness and institutionalize:** Automatically remove access at contract expiry and review downloads through Purview/Defender.
- **Trade-off / decision boundary:** External identities remain subject to contractual and jurisdictional rules.
- **Acceptance evidence:** Expiry and offboarding tests succeed; no unowned active guests in critical groups.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q11. High-risk sign-in during payroll
**Scenario (AGI):** An executive has an unfamiliar sign-in while payroll approval is due and security fears account takeover.
**Architectural question:** What continuous verification decision is appropriate?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Combine Entra ID Protection risk and Conditional Access rather than relying solely on geography.
2. **Implement the first control layer:** Require stronger authentication or block access according to tested risk rules.
3. **Integrate technical and operational protection:** Correlate mailbox, device, and payment-workflow activity in Defender XDR and Sentinel.
4. **Prove readiness and institutionalize:** Use an out-of-band business approval route to keep payroll moving securely.
- **Trade-off / decision boundary:** Risk scores can have false positives; avoid ad hoc bypass of fraud controls.
- **Acceptance evidence:** Confirmed safe payroll completion and auditable resolution of the risky session.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q12. Private application migration from VPN
**Scenario (AGI):** An inherited VPN offers broad network reach for one internal quality-control web application.
**Architectural question:** How should the team modernize per-application access?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory app dependencies, authentication method, and user cohorts.
2. **Implement the first control layer:** Evaluate Microsoft Entra Private Access with Global Secure Access for supported access paths.
3. **Integrate technical and operational protection:** Use identity/device-aware conditional policies and restrict backend connectivity.
4. **Prove readiness and institutionalize:** Pilot latency, DNS, and fallback before removing broad VPN reach.
- **Trade-off / decision boundary:** A private-access product does not automatically microsegment all east-west traffic.
- **Acceptance evidence:** Users access only the authorized app and lateral movement tests fail.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q13. Device trust contradiction
**Scenario (AGI):** Remote developers use Intune-compliant laptops that lack current endpoint threat intelligence; access owners assume compliance means healthy.
**Architectural question:** How should device trust be evaluated?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Treat compliance, Defender for Endpoint device risk, and user risk as separate signals.
2. **Implement the first control layer:** Establish device health and compliance policy dependencies.
3. **Integrate technical and operational protection:** Enforce sensitive-app access based on evaluated signals and exception criteria.
4. **Prove readiness and institutionalize:** Test stale data, offline devices, and emergency scenarios.
- **Trade-off / decision boundary:** Compliance is not proof of absence of compromise.
- **Acceptance evidence:** Conditional decisions behave as designed across healthy, risky, and unmanaged test devices.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q14. RaMP prioritization after a breach
**Scenario (AGI):** The response team wants to deploy every Zero Trust product simultaneously two weeks after a phishing incident.
**Architectural question:** Which modernization sequence makes architectural sense?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Apply RaMP to prioritize privileged access, identity verification, endpoint protection, critical app access, logging, and data safeguards.
2. **Implement the first control layer:** Use attack-path analysis and dependencies to choose the first controls.
3. **Integrate technical and operational protection:** Define quick containment measures separately from sustainable architecture change.
4. **Prove readiness and institutionalize:** Sequence pilots with service owners and measurable exit gates.
- **Trade-off / decision boundary:** A checklist describes priority actions but cannot substitute for a threat-informed migration plan.
- **Acceptance evidence:** Demonstrable reduction in the incident's original attack path and stable critical-business transactions.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Ransomware & Resilience Architecture (6 scenarios)
**Relevant Microsoft architecture guidance:** [Ransomware resilience](https://learn.microsoft.com/en-us/azure/architecture/security/ransomware-resilient-backup-architecture/) · [Additional guidance](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture).

#### Q15. Backup administrator compromise
**Scenario (AGI):** An attacker obtains production subscription Owner rights and attempts to wipe recovery data for Azure-hosted order systems.
**Architectural question:** What recovery architecture survives control-plane compromise?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Separate backup administration from production using independent subscriptions and security governance.
2. **Implement the first control layer:** Enable supported vault immutability, soft delete, Multi-User Authorization/Resource Guard and cross-region or isolated recovery copies as required.
3. **Integrate technical and operational protection:** Enforce privileged access and monitor destructive operations.
4. **Prove readiness and institutionalize:** Execute an isolated restore exercise using clean identities and infrastructure.
- **Trade-off / decision boundary:** Standard snapshots or same-admin backups are not sufficient isolation; supported protections vary by workload.
- **Acceptance evidence:** Restore succeeds despite simulated production-admin compromise, within agreed RPO and RTO.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q16. Ransomware in hybrid ERP
**Scenario (AGI):** Encrypted Windows servers support both Azure infrastructure and on-premises manufacturing ERP.
**Architectural question:** How do you restore safely with identity as a dependency?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Declare the business-service recovery order and protect offline/isolated identity recovery procedures.
2. **Implement the first control layer:** Contain affected endpoints and credentials with Defender tools while preserving evidence.
3. **Integrate technical and operational protection:** Rebuild trusted domain services and clean network segments before app restoration.
4. **Prove readiness and institutionalize:** Verify database consistency and business transactions before reconnecting plants.
- **Trade-off / decision boundary:** Restoring infected images without root-cause control can reinfect operations.
- **Acceptance evidence:** Identity, ERP, and production transactions recover in the planned sequence without malicious persistence.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q17. Immutable retention versus privacy erasure
**Scenario (AGI):** Legal requests to erase records conflict with long-lived immutable backups required by the board.
**Architectural question:** How should architects reconcile competing obligations?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Document statutory retention, data-subject rights, and exceptions with counsel.
2. **Implement the first control layer:** Separate operational backups from recordkeeping retention architecture.
3. **Integrate technical and operational protection:** Use classification, lifecycle policy, encryption and restricted restore access to limit exposure.
4. **Prove readiness and institutionalize:** Build lawful deletion and reintroduced-data handling into restoration runbooks.
- **Trade-off / decision boundary:** Do not promise individual object deletion from an immutable recovery point.
- **Acceptance evidence:** Approved legal decision tree and exercised selective data handling after restore.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q18. Recovery region lacks dependencies
**Scenario (AGI):** A disaster-recovery drill finds application backups in a second Azure region but no DNS plan, private endpoints, keys, or tenant access.
**Architectural question:** What is missing from the resilience design?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Map end-to-end dependencies including identity, DNS, connectivity, secrets, certificates, and partner endpoints.
2. **Implement the first control layer:** Provision recovery landing zone and documented key recovery approach.
3. **Integrate technical and operational protection:** Automate tested infrastructure rebuild and data restore steps.
4. **Prove readiness and institutionalize:** Conduct application-owner acceptance tests from simulated regional isolation.
- **Trade-off / decision boundary:** Cross-region data copies alone do not deliver disaster recovery.
- **Acceptance evidence:** Full transaction-level recovery passes without using production-region dependencies.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q19. Supply-chain ransomware entry
**Scenario (AGI):** A vendor's remote-support identity is used during a maintenance window shortly before file encryption spreads to peers.
**Architectural question:** What design prevents a supplier event becoming enterprise-wide?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use separate vendor identities, time-limited access packages and highly scoped privileged activation.
2. **Implement the first control layer:** Isolate management planes and segment sensitive servers.
3. **Integrate technical and operational protection:** Correlate identity sessions, endpoint behavior, and remote-access events.
4. **Prove readiness and institutionalize:** Exercise vendor revocation and coordinated incident communications.
- **Trade-off / decision boundary:** Vendor trust cannot depend only on contractual security attestations.
- **Acceptance evidence:** Vendor access can be terminated promptly without disabling legitimate factory operations.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q20. Backup capacity versus RPO
**Scenario (AGI):** Finance sets a two-hour RPO for order data while infrastructure proposes a daily backup to control costs.
**Architectural question:** How should the architect resolve the contradiction?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Classify business transactions and determine tolerable data loss with finance and operations.
2. **Implement the first control layer:** Select supported backup cadence and database log protection aligned to RPO.
3. **Integrate technical and operational protection:** Model storage, network, and recovery economics under normal and compromised conditions.
4. **Prove readiness and institutionalize:** Test restore points and document exceptions approved by risk owners.
- **Trade-off / decision boundary:** Retention duration and RPO describe different objectives; cheapest backup may violate risk appetite.
- **Acceptance evidence:** Recovered dataset meets signed-off recovery point and cost envelope during an exercise.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

**Section 1 coverage: 20 detailed scenarios.**

<a id="section-2"></a>
## Section 2. Design Security Operations, Identity, and Compliance Capabilities
### Security Operations (SecOps) & SIEM/XDR (7 scenarios)
**Relevant Microsoft architecture guidance:** [SIEM/XDR integration](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration) · [Additional guidance](https://learn.microsoft.com/en-us/security/zero-trust/siem-xdr-overview).

#### Q21. Alert flood across tools
**Scenario (AGI):** Analysts triage duplicate phishing, endpoint, and cloud alerts in separate consoles and miss multi-stage incidents.
**Architectural question:** How should the SOC unify detection and response?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use Defender XDR for correlated Microsoft-domain incidents and Microsoft Sentinel for broader SIEM/SOAR coverage.
2. **Implement the first control layer:** Onboard supported sources with clear ingestion and routing ownership.
3. **Integrate technical and operational protection:** Define incident entity enrichment, severity policy, and case assignment.
4. **Prove readiness and institutionalize:** Measure duplicate reduction and close gaps with adversary emulation.
- **Trade-off / decision boundary:** Avoid blindly duplicating every raw event and incident stream; model ingestion costs.
- **Acceptance evidence:** One traceable case links identity, mail, endpoint and cloud activity, with lower duplicate workload.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q22. Third-party firewall data spend
**Scenario (AGI):** A global firewall estate produces high-volume benign logs and threatens the annual Sentinel budget.
**Architectural question:** How can the architect retain security value?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Identify detections, investigations, audit needs, and raw-event retention obligations by source.
2. **Implement the first control layer:** Optimize connector scope, transformations and data tiers where applicable.
3. **Integrate technical and operational protection:** Maintain high-fidelity events for critical use cases and archive other eligible data.
4. **Prove readiness and institutionalize:** Measure cost per actionable detection and replay missed-attack tests.
- **Trade-off / decision boundary:** Suppressing logs purely to save money may eliminate evidence.
- **Acceptance evidence:** Ingestion budget meets target with zero test-case detection regressions.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q23. Impossible-travel detection misses real attack
**Scenario (AGI):** A stolen session token is used without a new password sign-in while a standard geo alert remains quiet.
**Architectural question:** What analytic linkage closes the gap?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Correlate Entra sign-ins, token/session indicators where available, device health, cloud-app access and audit events.
2. **Implement the first control layer:** Create bounded multi-signal hunting hypotheses in Defender XDR/Sentinel.
3. **Integrate technical and operational protection:** Revoke sessions or contain devices only after validated triage criteria.
4. **Prove readiness and institutionalize:** Tune detections using known travel, proxies and automation.
- **Trade-off / decision boundary:** No single alert or location heuristic proves token theft.
- **Acceptance evidence:** Attack simulation produces a high-quality correlated incident and documented analyst action.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q24. SOAR playbook cuts off payroll
**Scenario (AGI):** A Sentinel playbook automatically disables users on low-confidence finance alerts, causing business disruption.
**Architectural question:** How should response automation be redesigned?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Classify actions by reversibility and business criticality.
2. **Implement the first control layer:** Automate enrichment and evidence capture freely but gate disruptive actions on confidence, approvals, and business context.
3. **Integrate technical and operational protection:** Implement monitored managed identities and tightly scoped access for Logic Apps.
4. **Prove readiness and institutionalize:** Exercise false-positive rollbacks and audit every action.
- **Trade-off / decision boundary:** Fast automation without guardrails increases operational risk.
- **Acceptance evidence:** False-positive drill enriches but does not disable payroll access; true-positive drill contains within policy.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q25. Tiered SOC for global operations
**Scenario (AGI):** The SOC hands off incidents across India, Europe, and the US; handoffs drop context and breach response targets.
**Architectural question:** How do you design a follow-the-sun operating model?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define severity tiers, ownership transfer and required case fields.
2. **Implement the first control layer:** Standardize Defender/Sentinel workbooks, incident notes, evidence chain and escalation authority.
3. **Integrate technical and operational protection:** Create region-aware data handling and paging procedures.
4. **Prove readiness and institutionalize:** Rehearse cross-time-zone incident command with after-action improvements.
- **Trade-off / decision boundary:** A shared portal does not replace process governance.
- **Acceptance evidence:** Every shift receives sufficient case context and priority incidents meet contractual response SLOs.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q26. Detection-as-code with failing analytics
**Scenario (AGI):** A newly deployed scheduled KQL rule creates thousands of incidents after a schema update.
**Architectural question:** What engineering discipline prevents regression?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Store analytics rules, required schemas and test datasets in version control.
2. **Implement the first control layer:** Validate queries against representative datasets and test edge cases before release.
3. **Integrate technical and operational protection:** Deploy through staged CI/CD with rollback and alert-volume gates.
4. **Prove readiness and institutionalize:** Report detection coverage against threat hypotheses and telemetry freshness.
- **Trade-off / decision boundary:** Query syntax validity alone does not prove detection quality.
- **Acceptance evidence:** Canary detects schema drift and prevents noisy rollout; true attack samples still alert.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q27. Cloud breach crossing boundaries
**Scenario (AGI):** A stolen deployment credential is used in Azure while exfiltration lands in a non-Microsoft SaaS provider.
**Architectural question:** How should the SOC build cross-domain visibility?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Ingest Defender for Cloud findings, Entra audit activity, workload logs and authorized SaaS telemetry into SIEM as supported.
2. **Implement the first control layer:** Join data through stable identities, resource IDs and time windows.
3. **Integrate technical and operational protection:** Build investigation and containment runbooks across cloud and SaaS owners.
4. **Prove readiness and institutionalize:** Retain explicit escalation for third-party provider evidence.
- **Trade-off / decision boundary:** Do not assume all third-party SaaS controls are natively available in Defender XDR.
- **Acceptance evidence:** Tabletop traces the attack end to end and identifies accountable containment owners.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Identity & Access Management (Microsoft Entra) (7 scenarios)
**Relevant Microsoft architecture guidance:** [Privileged identities](https://learn.microsoft.com/en-us/entra/architecture/governance-deployment-privileged-identities) · [Additional guidance](https://learn.microsoft.com/en-us/entra/architecture/security-operations-privileged-identity-management).

#### Q28. Global Administrator sprawl
**Scenario (AGI):** Twenty administrators retain standing Global Administrator privileges despite limited operational duties.
**Architectural question:** How should privileged access be redesigned?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory true role tasks and remove standing broad assignments.
2. **Implement the first control layer:** Apply Entra PIM eligible roles, approval, ticketing and authentication-strength requirements as appropriate.
3. **Integrate technical and operational protection:** Separate admin identities and devices from daily productivity.
4. **Prove readiness and institutionalize:** Test monitored emergency access and review activation logs.
- **Trade-off / decision boundary:** PIM protects eligible role activation but does not repair all overbroad application permissions.
- **Acceptance evidence:** Standing privilege drops to approved minimum and emergency administration passes a drill.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q29. Joiner-mover-leaver failures
**Scenario (AGI):** A departed procurement manager remains in finance groups while a new role inherits unrelated entitlements.
**Architectural question:** How can lifecycle governance be made reliable?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Establish an authoritative HR event feed and role/attribute decision model.
2. **Implement the first control layer:** Use Entra lifecycle workflows, entitlement management and access reviews where supported.
3. **Integrate technical and operational protection:** Govern app provisioning/deprovisioning and shared-account exceptions.
4. **Prove readiness and institutionalize:** Reconcile access across both connected and disconnected systems.
- **Trade-off / decision boundary:** Lifecycle automation only covers systems connected and configured for provisioning.
- **Acceptance evidence:** Termination and transfer test cases remove inappropriate access within contractual targets.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q30. Service principals with dangerous permissions
**Scenario (AGI):** Automation across subscriptions uses a long-lived client secret and broad Microsoft Graph application permissions.
**Architectural question:** What is the preferred machine-identity model?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory service principals, app owners, OAuth consent and permissions.
2. **Implement the first control layer:** Replace credentials with managed identities or workload identity federation where supported.
3. **Integrate technical and operational protection:** Scope resource and Graph permissions to the minimum and govern admin consent.
4. **Prove readiness and institutionalize:** Monitor sign-ins and rotate or revoke residual secrets.
- **Trade-off / decision boundary:** Managed identities are not interchangeable with arbitrary external workloads.
- **Acceptance evidence:** No unmanaged long-lived privileged secret remains and automation completes least-privilege tests.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q31. Identity separation in a divestiture
**Scenario (AGI):** A sold business unit must retain limited shared services for ninety days without administrative crossover.
**Architectural question:** What target state and transition minimize exposure?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define tenant and domain ownership, data flows, and separation milestones.
2. **Implement the first control layer:** Isolate privileged identities and break transitive group access.
3. **Integrate technical and operational protection:** Use time-bound B2B/cross-tenant collaboration with approved restrictions.
4. **Prove readiness and institutionalize:** Test offboarding, data export and recovery ownership before final cutover.
- **Trade-off / decision boundary:** Cross-tenant synchronization does not substitute for a legal data-sharing boundary.
- **Acceptance evidence:** No residual privileged or data access remains after the agreed separation date.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q32. Break-glass account lockout
**Scenario (AGI):** A Conditional Access misconfiguration locks privileged staff out during a major incident.
**Architectural question:** What resilience controls should have existed?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Maintain at least two separately protected emergency identities with tightly controlled credentials and monitoring.
2. **Implement the first control layer:** Exclude them from policies that could cause total administrative lockout per vetted design.
3. **Integrate technical and operational protection:** Perform scheduled sign-in testing and secure review of changes.
4. **Prove readiness and institutionalize:** Protect emergency use with alerting and post-use credential reset.
- **Trade-off / decision boundary:** Emergency access must be narrowly restricted and never used for routine administration.
- **Acceptance evidence:** Recovery from simulated policy lockout succeeds and creates immediate high-priority audit alerts.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q33. Customer identities and workforce overlap
**Scenario (AGI):** A consumer portal uses the workforce tenant and assigns application roles through ad hoc employee-created groups.
**Architectural question:** How should identity boundaries be redesigned?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Separate workforce administration from customer identity business requirements.
2. **Implement the first control layer:** Evaluate Microsoft Entra External ID customer identity architecture and application federation.
3. **Integrate technical and operational protection:** Put API authorization in the application and enforce least privilege server-side.
4. **Prove readiness and institutionalize:** Plan migration, consent/privacy, monitoring and rollback.
- **Trade-off / decision boundary:** External ID capabilities and tenant design depend on supported scenario and licensing.
- **Acceptance evidence:** Customer access isolation and privilege-escalation tests pass with no employee admin crossover.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q34. Identity threats in on-premises AD
**Scenario (AGI):** Legacy NTLM use and lateral movement remain invisible to cloud sign-in monitoring.
**Architectural question:** How should a hybrid identity defense be layered?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Deploy supported Defender for Identity sensors and map domain controller coverage.
2. **Implement the first control layer:** Harden high-value identity servers, service accounts and authentication paths.
3. **Integrate technical and operational protection:** Correlate identity alerts with Defender XDR/Entra signals.
4. **Prove readiness and institutionalize:** Stage protocol retirement and validate line-of-business dependencies.
- **Trade-off / decision boundary:** Cloud-only identity controls do not protect all Active Directory attack paths.
- **Acceptance evidence:** Hybrid identity attack exercise is detected with documented containment steps.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Regulatory Compliance & Governance (6 scenarios)
**Relevant Microsoft architecture guidance:** [Purview compliance](https://learn.microsoft.com/en-us/purview/purview-compliance) · [Additional guidance](https://learn.microsoft.com/en-us/purview/retention).

#### Q35. Cross-border records dispute
**Scenario (AGI):** Legal teams in France and India disagree on residency, retention, and employee access for customer contracts.
**Architectural question:** How do you design a lawful policy model?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Have legal counsel classify applicable jurisdiction, purpose, records schedule and transfer obligations.
2. **Implement the first control layer:** Map data locations and cross-border processing flows.
3. **Integrate technical and operational protection:** Use Purview classification, retention and DLP controls where supported.
4. **Prove readiness and institutionalize:** Preserve evidence, exception approval and periodic jurisdiction review.
- **Trade-off / decision boundary:** Technical geolocation settings alone cannot determine legal compliance.
- **Acceptance evidence:** Approved record-of-processing and retention decisions align to verified data flows.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q36. Sensitive documents escape via Teams
**Scenario (AGI):** Sales staff share confidential design files in Teams with external guests because folders lack classification.
**Architectural question:** What control architecture combines usability and protection?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define sensitivity label taxonomy with business owners.
2. **Implement the first control layer:** Pilot labeling and encryption for the relevant file and collaboration workloads.
3. **Integrate technical and operational protection:** Enforce suitable Purview DLP and sharing policies with justified exceptions.
4. **Prove readiness and institutionalize:** Monitor false positives and train users using real workflow examples.
- **Trade-off / decision boundary:** Labels and DLP need correct scope, permissions, and education.
- **Acceptance evidence:** Test files block prohibited sharing without blocking approved partner collaboration.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q37. Legal hold versus deletion policy
**Scenario (AGI):** A litigation hold begins after a procurement retention schedule would otherwise delete messages.
**Architectural question:** How should the team prevent spoliation?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Require counsel-led case and custodian identification.
2. **Implement the first control layer:** Use Purview eDiscovery, holds and audit with scoped permissions.
3. **Integrate technical and operational protection:** Validate retention/hold precedence and record chain of custody.
4. **Prove readiness and institutionalize:** Release holds through formal legal approval and reassess ordinary lifecycle policies.
- **Trade-off / decision boundary:** Retention rules are not a substitute for case-specific preservation.
- **Acceptance evidence:** Legal can retrieve preserved test material with a defensible evidence trail.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q38. Insider data theft suspicion
**Scenario (AGI):** An employee copies research to cloud storage shortly before resigning, but HR requests a discreet review.
**Architectural question:** What privacy-preserving response is appropriate?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Create an HR/legal-approved investigation charter and need-to-know roles.
2. **Implement the first control layer:** Use supported Purview insider risk signals and DLP/audit within notice and jurisdiction constraints.
3. **Integrate technical and operational protection:** Separate triage from personnel decision-making and corroborate evidence.
4. **Prove readiness and institutionalize:** Maintain case access logs, retention and disposition rules.
- **Trade-off / decision boundary:** Risk indicators are not proof of misconduct.
- **Acceptance evidence:** Review is documented, access-controlled and legally reviewed before action.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q39. Compliance score board misunderstanding
**Scenario (AGI):** Management demands a 100 percent Compliance Manager score and treats it as audit sign-off.
**Architectural question:** What should the architect explain?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use Compliance Manager improvement actions as control-management inputs.
2. **Implement the first control layer:** Identify shared-responsibility and customer-action items.
3. **Integrate technical and operational protection:** Map each requirement to independently verified evidence and accountable owner.
4. **Prove readiness and institutionalize:** Communicate substantive control deficiencies and residual risk to auditors.
- **Trade-off / decision boundary:** A compliance score is not a guarantee of regulatory certification.
- **Acceptance evidence:** Evidence package substantiates the actual control state regardless of score.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q40. Audit logging gaps
**Scenario (AGI):** A regulator asks who opened a restricted document, but audit retention and licensing assumptions were untested.
**Architectural question:** How should auditability be designed in advance?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Identify required event types, evidentiary detail, jurisdiction and retention periods.
2. **Implement the first control layer:** Verify Purview Audit configuration and license-dependent records before relying on them.
3. **Integrate technical and operational protection:** Enforce privileged audit access and export/preservation controls.
4. **Prove readiness and institutionalize:** Run periodic retrieval and integrity drills.
- **Trade-off / decision boundary:** Not all activity types and retention periods are universally available.
- **Acceptance evidence:** Sample investigation retrieves expected events within the agreed evidence window.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

**Section 2 coverage: 20 detailed scenarios.**

<a id="section-3"></a>
## Section 3. Design Security Solutions for Infrastructure
### SaaS, PaaS, and IaaS Security Posture (CNAPP) (7 scenarios)
**Relevant Microsoft architecture guidance:** [Defender for Cloud CNAPP](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction) · [Additional guidance](https://learn.microsoft.com/en-us/azure/defender-for-cloud/api-security-posture-overview).

#### Q41. AWS and Azure risk blind spots
**Scenario (AGI):** An AWS S3 bucket exposes designs while teams review only Azure Secure Score.
**Architectural question:** How should a multicloud posture program operate?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Connect eligible AWS accounts and Azure subscriptions to Microsoft Defender for Cloud with least-privilege onboarding.
2. **Implement the first control layer:** Establish cloud asset ownership and criticality tags.
3. **Integrate technical and operational protection:** Use CSPM attack-path context and remediation tracking rather than raw finding count.
4. **Prove readiness and institutionalize:** Validate changes using independent cloud-native configuration and access tests.
- **Trade-off / decision boundary:** Connector and plan coverage differs by cloud and workload.
- **Acceptance evidence:** Critical public-access path is closed and both clouds appear in exception-owned posture reports.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q42. Kubernetes drift after deployment
**Scenario (AGI):** AKS configurations look compliant in IaC but developers manually create privileged pods in production.
**Architectural question:** What control stack handles desired and actual state?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Run repository/IaC and container scanning before merge.
2. **Implement the first control layer:** Apply cluster policy, Kubernetes RBAC, admission enforcement and workload identity.
3. **Integrate technical and operational protection:** Deploy supported Defender for Containers/Defender for Cloud runtime monitoring.
4. **Prove readiness and institutionalize:** Continuously reconcile drift and test policy-deny scenarios.
- **Trade-off / decision boundary:** Static scans cannot guarantee runtime compliance.
- **Acceptance evidence:** Unauthorized privileged workload is rejected and drift generates an assigned finding.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q43. PaaS database public exposure
**Scenario (AGI):** An Azure SQL service has a permissive network rule and sensitive customer data; business reports no known intrusion.
**Architectural question:** What is the best containment and modernization path?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Assess actual exposure, identity permissions, logs, and dependencies before change.
2. **Implement the first control layer:** Move to private connectivity where supported with private DNS and trusted application identities.
3. **Integrate technical and operational protection:** Enable relevant Defender for SQL threat detection and audit.
4. **Prove readiness and institutionalize:** Test failover, connectivity and denied public access.
- **Trade-off / decision boundary:** Private endpoints do not fix excessive SQL permissions or application vulnerabilities.
- **Acceptance evidence:** Public access is blocked and authorized application transactions remain successful.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q44. Orphaned cloud subscriptions
**Scenario (AGI):** Past experiments leave unowned VMs, disks, storage accounts and service principals outside formal landing zones.
**Architectural question:** How should the architect eliminate unknown risk?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Build Azure Resource Graph and Defender for Cloud inventory with owner and environment metadata.
2. **Implement the first control layer:** Triage internet exposure, sensitive data, credentials and spend.
3. **Integrate technical and operational protection:** Quarantine or retire unused assets through change control.
4. **Prove readiness and institutionalize:** Enforce subscription vending, policies and expiration tags.
- **Trade-off / decision boundary:** Automatic deletion of unowned assets can destroy live dependencies.
- **Acceptance evidence:** All critical resources have owners and decommissioning has verified rollback/evidence.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q45. Risk ranking for cloud attack paths
**Scenario (AGI):** The dashboard has 5,000 medium alerts, but one publicly reachable VM can reach a production database.
**Architectural question:** What should be remediated first?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use Defender CSPM attack-path and exposure context to prioritize reachability, privilege and data impact.
2. **Implement the first control layer:** Verify each risky relationship and exploit preconditions.
3. **Integrate technical and operational protection:** Isolate exposure, reduce permissions and patch the reachable entry point.
4. **Prove readiness and institutionalize:** Track closure using repeatable attack-path validation.
- **Trade-off / decision boundary:** Severity labels alone do not express full business impact.
- **Acceptance evidence:** The production database is unreachable from the formerly exposed path.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q46. SaaS shadow IT
**Scenario (AGI):** Employees authorize unsanctioned SaaS tools through OAuth, placing customer documents outside approved controls.
**Architectural question:** What discovery, prevention, and response approach works?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory cloud apps with Defender for Cloud Apps and available traffic/app integrations.
2. **Implement the first control layer:** Assess OAuth grants, data sensitivity and business ownership.
3. **Integrate technical and operational protection:** Use app governance, conditional policies and DLP/session controls where applicable.
4. **Prove readiness and institutionalize:** Revoke dangerous grants and provide approved alternatives.
- **Trade-off / decision boundary:** Do not imply visibility into every SaaS if traffic or integrations are absent.
- **Acceptance evidence:** Unknown high-risk grants decrease while approved collaboration succeeds.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q47. Serverless app storage compromise
**Scenario (AGI):** A Function App uses a storage connection string with account-wide privileges, and its code repository is public.
**Architectural question:** How should a CNAPP-led remediation proceed?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use Defender for Cloud findings and code scanning to discover exposure.
2. **Implement the first control layer:** Replace persistent credentials with managed identity and scoped resource authorization.
3. **Integrate technical and operational protection:** Secure storage/network access and application inputs.
4. **Prove readiness and institutionalize:** Monitor serverless events, restore from controlled secrets and test generated attack paths.
- **Trade-off / decision boundary:** Network controls alone do not mitigate secret leakage already present in git history.
- **Acceptance evidence:** Exposed credential revoked and function operates with narrowly scoped access.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Network Security Architecture (7 scenarios)
**Relevant Microsoft architecture guidance:** [Azure network security](https://learn.microsoft.com/en-us/azure/networking/cross-service-scenarios/design-secure-hub-spoke-network) · [Additional guidance](https://learn.microsoft.com/en-us/azure/networking/security/network-security).

#### Q48. Hub-spoke routing design conflict
**Scenario (AGI):** Three Azure teams want direct spoke peering for speed while the security team requires east-west inspection.
**Architectural question:** What architecture best balances performance and control?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define trust zones and traffic flows per service.
2. **Implement the first control layer:** Adopt approved hub-spoke/Virtual WAN topology with Azure Firewall where inspection is required and NSGs at subnet boundaries.
3. **Integrate technical and operational protection:** Validate UDR, DNS, private endpoint and asymmetric routing behavior.
4. **Prove readiness and institutionalize:** Automate network policy testing and cost/latency baselines.
- **Trade-off / decision boundary:** Not every packet requires central inspection; requirements depend on risk and feasibility.
- **Acceptance evidence:** Forbidden spoke-to-spoke flows fail, authorized paths meet latency targets.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q49. Public web storefront under attack
**Scenario (AGI):** A retail API faces application-layer abuse and volumetric bursts during a major campaign.
**Architectural question:** How do you layer multiple mitigations?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Put an appropriate Azure Front Door or Application Gateway WAF pattern before authorized origins.
2. **Implement the first control layer:** Configure app-layer web rules and rate limits with safe tuning.
3. **Integrate technical and operational protection:** Evaluate Azure DDoS Protection for qualifying public-IP architecture.
4. **Prove readiness and institutionalize:** Integrate telemetry, runbooks and backend capacity protection.
- **Trade-off / decision boundary:** WAF, network DDoS and application authentication solve different threat types.
- **Acceptance evidence:** Authorized customer traffic works during load tests and blocked test requests are logged.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q50. Private endpoints with broken DNS
**Scenario (AGI):** Storage private endpoints are deployed but customer apps still resolve the public endpoint during failover.
**Architectural question:** What should be designed end-to-end?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Plan private DNS zones, VNet links, resolvers and on-premises forwarding across regions.
2. **Implement the first control layer:** Limit public network access according to tested dependency needs.
3. **Integrate technical and operational protection:** Validate endpoint and name-resolution behavior for primary and recovery sites.
4. **Prove readiness and institutionalize:** Alert on public-resolution regressions and unexpected egress.
- **Trade-off / decision boundary:** Private Link is not a substitute for correct DNS or IAM.
- **Acceptance evidence:** Name resolution points to approved private addresses across test failover paths.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q51. Branch SD-WAN to cloud
**Scenario (AGI):** A manufacturer connects forty branches to Azure with different WAN providers and inconsistent inspection policies.
**Architectural question:** How should a secure hybrid transport strategy be selected?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Classify application latency and resilience needs.
2. **Implement the first control layer:** Choose tested site-to-site VPN, ExpressRoute or Virtual WAN connectivity patterns by site tier.
3. **Integrate technical and operational protection:** Apply hub inspection, network policy and secure admin segmentation.
4. **Prove readiness and institutionalize:** Design routing failover and operational visibility with carriers.
- **Trade-off / decision boundary:** Dedicated connectivity is not automatically encrypted or threat-inspected end to end.
- **Acceptance evidence:** Branch outage simulation preserves critical app access without opening unrestricted routes.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q52. Remote administration exposed to internet
**Scenario (AGI):** Cloud VMs expose RDP and SSH through ad hoc public security-group rules.
**Architectural question:** What migration path hardens management-plane access?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory the exposed ports, admin identities and automation dependencies.
2. **Implement the first control layer:** Remove unnecessary public management paths and use Azure Bastion or approved private access/jump host design.
3. **Integrate technical and operational protection:** Enforce PIM, JIT access and logging where supported.
4. **Prove readiness and institutionalize:** Validate emergency administration without uncontrolled public exposure.
- **Trade-off / decision boundary:** Changing rules without testing automation can block recovery.
- **Acceptance evidence:** External port scans find no unauthorized management exposure; admin workflow is audited.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q53. DNS-based exfiltration blind spot
**Scenario (AGI):** Researchers suspect a compromised application is tunneling data through outbound DNS queries.
**Architectural question:** How should network and SOC controls collaborate?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Centralize permitted DNS resolution and log relevant DNS and firewall telemetry.
2. **Implement the first control layer:** Set egress allow rules and monitor anomalous domain/query patterns.
3. **Integrate technical and operational protection:** Correlate host behavior with Defender for Endpoint and Sentinel investigations.
4. **Prove readiness and institutionalize:** Isolate affected systems through incident governance and tune false positives.
- **Trade-off / decision boundary:** DNS analytics alone cannot conclusively label malicious content.
- **Acceptance evidence:** Controlled simulation triggers investigation with clear endpoint attribution.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q54. Multi-region firewall single point of failure
**Scenario (AGI):** A regional hub houses all egress filtering; an outage takes down customer operations in other regions.
**Architectural question:** How do you remove architectural concentration risk?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define regional failure domains and independent egress control planes.
2. **Implement the first control layer:** Deploy redundant per-region connectivity and firewall policies with infrastructure as code.
3. **Integrate technical and operational protection:** Reconcile shared policy plus region-specific exceptions.
4. **Prove readiness and institutionalize:** Test failover, routing convergence and logging continuity.
- **Trade-off / decision boundary:** Central governance does not require one centralized physical choke point.
- **Acceptance evidence:** Regional hub failure does not prevent unrelated regions serving transactions.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Endpoint & OT/IoT Security (6 scenarios)
**Relevant Microsoft architecture guidance:** [Defender for IoT](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/architecture) · [Additional guidance](https://learn.microsoft.com/en-us/defender-xdr/protect-against-iot-ot-threats).

#### Q55. Ransomware on unmanaged laptops
**Scenario (AGI):** Third-party repair engineers connect unmanaged laptops to production support networks and introduce malware.
**Architectural question:** How should endpoint and access controls interact?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Require managed or approved vendor access paths with minimum necessary application reach.
2. **Implement the first control layer:** Onboard supported workstations to Defender for Endpoint and Intune compliance where applicable.
3. **Integrate technical and operational protection:** Segment support access from plant control networks and monitor anomalies.
4. **Prove readiness and institutionalize:** Maintain vendor incident escalation and device quarantine procedures.
- **Trade-off / decision boundary:** Agent installation may be impossible on supplier-owned or OT devices.
- **Acceptance evidence:** Unmanaged endpoints cannot reach control zones directly; containment drill works.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q56. OT sensor alerts vs plant safety
**Scenario (AGI):** Defender for IoT detects an unauthorized control command but immediate network isolation could halt a production line.
**Architectural question:** What is the correct response architecture?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Deploy passive OT sensors through SPAN/TAP with site-specific baselines.
2. **Implement the first control layer:** Triage alerts with engineering and site-safety leadership before disruptive control.
3. **Integrate technical and operational protection:** Isolate at predefined safe boundaries and use tested incident runbooks.
4. **Prove readiness and institutionalize:** Retain local monitoring and manual fallback for disconnected plants.
- **Trade-off / decision boundary:** Never treat IT-style automatic isolation as inherently safe for PLC networks.
- **Acceptance evidence:** Simulated alert reaches safety owner and containment sequence preserves physical safety.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q57. Unpatchable medical-like controllers
**Scenario (AGI):** The factory uses certified controllers whose vendor forbids operating-system agents and unscheduled patching.
**Architectural question:** How can residual risk be reduced?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Build an OT asset inventory, vulnerability and allowed-communications profile with Defender for IoT as applicable.
2. **Implement the first control layer:** Enforce industrial zones and conduits and controlled jump access.
3. **Integrate technical and operational protection:** Plan vendor-approved maintenance windows and compensating monitoring.
4. **Prove readiness and institutionalize:** Register exceptions with equipment owners and expiry.
- **Trade-off / decision boundary:** Unsupported software agents or unauthorized patches could affect safety and certification.
- **Acceptance evidence:** Unauthorized flows fail and monitoring detects test deviation without disrupting controllers.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q58. Endpoint tampering by local admin
**Scenario (AGI):** Developers routinely use local admin permissions and can change antivirus settings during tests.
**Architectural question:** What endpoint governance is workable?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Apply Intune endpoint security baselines, least-privilege workstation models and supported Defender for Endpoint tamper protections.
2. **Implement the first control layer:** Distinguish approved development exceptions from daily access.
3. **Integrate technical and operational protection:** Monitor policy drift and privileged elevation.
4. **Prove readiness and institutionalize:** Pilot developer tooling to avoid unnecessary productivity disruption.
- **Trade-off / decision boundary:** One restrictive baseline cannot cover all build tools without validation.
- **Acceptance evidence:** Tamper test fails and developers retain approved workflows without standing excess rights.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q59. Unmanaged IP cameras and printers
**Scenario (AGI):** Facilities IoT devices are on the corporate LAN, absent from CMDB, and cannot run EDR agents.
**Architectural question:** How should they be discovered and isolated?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use supported Defender for Endpoint device discovery and enterprise IoT capabilities.
2. **Implement the first control layer:** Reconcile with DHCP, network and physical inventories.
3. **Integrate technical and operational protection:** Isolate IoT VLANs and apply outbound destination controls.
4. **Prove readiness and institutionalize:** Require firmware ownership and retirement plans.
- **Trade-off / decision boundary:** Discovery uses network visibility and may not see every isolated segment.
- **Acceptance evidence:** All critical facility devices are inventoried and prohibited lateral connectivity fails.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q60. Remote plant with poor connectivity
**Scenario (AGI):** An isolated production site has intermittent WAN and cannot depend on cloud-based detection for every event.
**Architectural question:** What resilient security architecture fits?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Prioritize local OT sensing, safe network segmentation and documented offline incident decisions.
2. **Implement the first control layer:** Choose cloud-connected or locally managed Defender for IoT sensors to match connectivity and operational needs.
3. **Integrate technical and operational protection:** Buffer/forward supported telemetry according to data handling policies.
4. **Prove readiness and institutionalize:** Rehearse returning-to-service after prolonged disconnection.
- **Trade-off / decision boundary:** Cloud analytics may lag when the WAN fails; local plant safety remains primary.
- **Acceptance evidence:** Isolation drill preserves critical monitoring and synchronizes investigation evidence when link returns.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

**Section 3 coverage: 20 detailed scenarios.**

<a id="section-4"></a>
## Section 4. Design Security Solutions for Applications and Data
### DevSecOps & Application Security (10 scenarios)
**Relevant Microsoft architecture guidance:** [Code-to-cloud/app security](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-devops-introduction) · [Additional guidance](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction).

#### Q61. Critical flaw arrives at release freeze
**Scenario (AGI):** A high-impact dependency vulnerability is discovered hours before the e-commerce release and executives demand shipment.
**Architectural question:** Who accepts risk and what is the secure decision?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Determine exploitability in the deployed package and actual reachability using SBOM, code and Defender for Cloud context.
2. **Implement the first control layer:** Block release if the vulnerable path crosses defined risk threshold.
3. **Integrate technical and operational protection:** Offer patched component feature isolation or verified compensating controls.
4. **Prove readiness and institutionalize:** Record time-bound business risk acceptance only within governance authority.
- **Trade-off / decision boundary:** A severity score alone is not proof of exploitability; deadlines are not risk approval.
- **Acceptance evidence:** Release gate evidence includes dependency version, exception decision and regression test.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q62. CI pipeline leaked credential
**Scenario (AGI):** A developer accidentally commits an Azure service-principal secret in a public GitHub repository.
**Architectural question:** What full incident response goes beyond deleting the commit?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Revoke credential and investigate access/usage before rewriting history.
2. **Implement the first control layer:** Search related repositories, build artifacts and logs for propagation.
3. **Integrate technical and operational protection:** Replace the secret with workload identity federation or managed identity where supported.
4. **Prove readiness and institutionalize:** Enable secret scanning, protected branches and privileged deploy approvals.
- **Trade-off / decision boundary:** Removing the file from the latest commit does not neutralize leaked credentials.
- **Acceptance evidence:** Old credential denies access and pipeline succeeds without a long-lived secret.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q63. API authorization bypass
**Scenario (AGI):** Customers can change an account ID in a REST request and retrieve another customer's invoice.
**Architectural question:** Which layered architecture solves broken object-level authorization?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Enforce resource-level authorization in API code based on authenticated principal and ownership.
2. **Implement the first control layer:** Use Entra authentication and scopes as identity inputs, not proof of object ownership.
3. **Integrate technical and operational protection:** Add API Management gateway policy, throttling and applicable Defender for APIs monitoring.
4. **Prove readiness and institutionalize:** Run cross-tenant negative tests in CI with audit correlation.
- **Trade-off / decision boundary:** WAF and OAuth alone do not cure application business-logic flaws.
- **Acceptance evidence:** Cross-customer invoice requests return denial and are logged without leaking data.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q64. Malicious container in build chain
**Scenario (AGI):** A third-party base image is compromised and reaches AKS through a trusted build workflow.
**Architectural question:** How should code-to-production provenance be enforced?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory dependencies and generate SBOMs.
2. **Implement the first control layer:** Scan images and IaC using supported Defender for Cloud/DevOps integrations plus pipeline security tooling.
3. **Integrate technical and operational protection:** Require trusted registries, signed artifacts and policy validation in admission controls.
4. **Prove readiness and institutionalize:** Isolate deployment identities and maintain rapid rollback and rebuild procedures.
- **Trade-off / decision boundary:** Image scanning cannot reliably detect every backdoor.
- **Acceptance evidence:** Unapproved image cannot deploy; known-good deployment can be rebuilt from trusted sources.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q65. IaC deploys wildcard privilege
**Scenario (AGI):** A highly reused Bicep module grants Contributor at subscription scope for a single-app pipeline.
**Architectural question:** How should architectural guardrails respond?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Refactor reusable modules to scoped roles and resource-specific permissions.
2. **Implement the first control layer:** Check IaC for broad RBAC, public exposure and unsafe defaults before merge.
3. **Integrate technical and operational protection:** Enforce Azure Policy where applicable and lock production approvals.
4. **Prove readiness and institutionalize:** Test that required deployments still succeed at minimal privileges.
- **Trade-off / decision boundary:** Scanning recommendations need enforcement and ownership, not only dashboards.
- **Acceptance evidence:** Overbroad access assignment is rejected while approved deployment passes.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q66. Threat modeling a new AI agent
**Scenario (AGI):** A custom purchasing agent can read SharePoint quotes and invoke an ERP purchasing API.
**Architectural question:** How should an architect model prompt and tool abuse?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Draw agent-to-tool-to-data trust boundaries and catalog untrusted inputs.
2. **Implement the first control layer:** Enforce app-level authorization, least-privilege tool identities, approval for financial transactions and data labels.
3. **Integrate technical and operational protection:** Test prompt injection, retrieval poisoning and overpermission with defensive red-team cases.
4. **Prove readiness and institutionalize:** Record decisions and monitor anomalous tool calls.
- **Trade-off / decision boundary:** Prompt security filters alone cannot replace deterministic authorization.
- **Acceptance evidence:** Agent cannot submit unapproved purchases or retrieve restricted quotes in tests.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q67. GitHub and Azure DevOps split ownership
**Scenario (AGI):** Two teams use different repository platforms with inconsistent pull-request approval and secrets scanning.
**Architectural question:** What scalable security operating model works?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Define a shared policy for branch protection, code review, secret scanning and dependency management.
2. **Implement the first control layer:** Connect supported DevOps platforms to Defender for Cloud and ownership workflows.
3. **Integrate technical and operational protection:** Map findings to application/service owners and apply severity-based release criteria.
4. **Prove readiness and institutionalize:** Standardize exception forms while retaining platform-specific integrations.
- **Trade-off / decision boundary:** Feature and licensing parity across platforms needs validation.
- **Acceptance evidence:** Equivalent test flaws are caught and assigned in both pipeline environments.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q68. API abuse with unexpected traffic
**Scenario (AGI):** A payment service's public API faces credential stuffing and bursty requests that evade a simple WAF signature.
**Architectural question:** What defense-in-depth approach is appropriate?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Apply strong customer authentication and per-account authorization.
2. **Implement the first control layer:** Use API Management rate/quota policies plus appropriate Front Door/Application Gateway WAF and bot controls.
3. **Integrate technical and operational protection:** Add Defender for APIs and application behavior monitoring where supported.
4. **Prove readiness and institutionalize:** Tune responses with fraud, availability and false-positive owners.
- **Trade-off / decision boundary:** Rate limiting can impair legitimate integrations if keys and customer tiers are poorly scoped.
- **Acceptance evidence:** Abuse load is constrained while documented partner transaction SLOs remain intact.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q69. Production hotfix requires elevated access
**Scenario (AGI):** The release engineer requests permanent Owner access to bypass pipeline failures in a major incident.
**Architectural question:** How can controlled emergency change work?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use PIM/JIT elevation with explicit incident approval and narrow resource scopes.
2. **Implement the first control layer:** Enforce protected deployment pipeline and separate approver/deployer roles.
3. **Integrate technical and operational protection:** Log artifact provenance, access grants and rollback plan.
4. **Prove readiness and institutionalize:** Review and remove temporary permissions immediately after verification.
- **Trade-off / decision boundary:** Emergency speed is not a justification for permanent broad privileges.
- **Acceptance evidence:** Hotfix succeeds with an audited time-boxed elevation and verified post-change state.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q70. Third-party application dependency breach
**Scenario (AGI):** A contracted vendor's SDK sends unexpected customer telemetry to a new destination after an update.
**Architectural question:** How should supply-chain risk and privacy controls intersect?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Pause deployment and validate code and network behavior against the vendor contract.
2. **Implement the first control layer:** Use SBOM, dependency pinning and application egress rules.
3. **Integrate technical and operational protection:** Classify affected personal data and coordinate legal/incident notification assessment.
4. **Prove readiness and institutionalize:** Approve a remediated version only after independent tests.
- **Trade-off / decision boundary:** A vendor attestation alone is insufficient for a high-impact dependency change.
- **Acceptance evidence:** Unapproved destination blocked and approved telemetry contract tests pass.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

### Cryptographic & Secret Management (10 scenarios)
**Relevant Microsoft architecture guidance:** [Managed HSM](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/overview) · [Additional guidance](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/key-rotation).

#### Q71. Key access concentrated in one admin
**Scenario (AGI):** A global platform admin can alter production encryption keys and recover encrypted records alone.
**Architectural question:** What separation-of-duties model is defensible?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Classify key sensitivity and evaluate Key Vault versus Managed HSM needs.
2. **Implement the first control layer:** Separate key administration from cryptographic use with scoped RBAC and approval.
3. **Integrate technical and operational protection:** Enable private connectivity, logging, purge protection and recovery procedures.
4. **Prove readiness and institutionalize:** Conduct privilege-abuse and restoration exercises.
- **Trade-off / decision boundary:** Encryption at rest does not help if administrators have unrestricted key and data access.
- **Acceptance evidence:** No single routine admin can both alter high-value keys and access protected plaintext through normal roles.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q72. Key rotation threatens availability
**Scenario (AGI):** A customer-managed key protects production storage, but security requests immediate rotation without testing dependent applications.
**Architectural question:** How should rotation be engineered?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory key consumers, caching, version pinning and service support for automatic key rotation.
2. **Implement the first control layer:** Test new key versions and rollback in nonproduction.
3. **Integrate technical and operational protection:** Apply Key Vault/Managed HSM rotation policies with staged rollout and alerting.
4. **Prove readiness and institutionalize:** Keep access to needed historic versions for decrypting retained data.
- **Trade-off / decision boundary:** Deleting old key versions prematurely can make data unrecoverable.
- **Acceptance evidence:** Applications read old and new encrypted test objects and rotation alerts are monitored.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q73. Secrets dispersed across repositories
**Scenario (AGI):** Database passwords are hardcoded into five services and shared in chat by weekend support.
**Architectural question:** What migration minimizes outages and credential exposure?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory and classify secrets, owners and dependent runtime versions.
2. **Implement the first control layer:** Centralize residual secrets in Azure Key Vault with workload identity access, private endpoints and monitored RBAC.
3. **Integrate technical and operational protection:** Migrate one consumer at a time with overlap and rollback, then revoke exposed credentials.
4. **Prove readiness and institutionalize:** Automate discovery and rotation policy where supported.
- **Trade-off / decision boundary:** Vaulting a secret does not remove copies already committed or stored in logs.
- **Acceptance evidence:** All services authenticate after revocation of old credentials; secret-scanning baseline is clean.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q74. Cross-cloud build authentication
**Scenario (AGI):** GitHub Actions deploys to Azure and currently stores a long-lived Azure client secret as a repository secret.
**Architectural question:** What identity architecture reduces secret handling?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Use workload identity federation based on tightly scoped repository/branch/environment trust.
2. **Implement the first control layer:** Create minimal role assignments for deployment identities.
3. **Integrate technical and operational protection:** Protect approvals, branch policies and production environments.
4. **Prove readiness and institutionalize:** Inspect Entra workload sign-ins and test rejection from untrusted workflows.
- **Trade-off / decision boundary:** Federated trust still requires strong CI governance and accurate claims.
- **Acceptance evidence:** Authorized production workflow succeeds and a forked/untrusted workflow is denied.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q75. Certificate expires during peak trading
**Scenario (AGI):** A public API certificate expires unexpectedly and partner integrations fail despite valid application code.
**Architectural question:** What certificate lifecycle architecture prevents repeats?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Create a certificate ownership and dependency inventory including partner trust and CA requirements.
2. **Implement the first control layer:** Manage supported certificates through Key Vault and approved automation.
3. **Integrate technical and operational protection:** Alert well before expiry and exercise rotation under load.
4. **Prove readiness and institutionalize:** Document rollback, key custody and emergency issuance.
- **Trade-off / decision boundary:** Automatic renewal is not guaranteed for every certificate authority or consumer.
- **Acceptance evidence:** No expired production endpoint and staged rollovers preserve partner TLS connections.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q76. Compromised signing key
**Scenario (AGI):** Security finds that a build signing credential was used on an unapproved workstation.
**Architectural question:** What response restores artifact confidence?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Treat key compromise as a supply-chain incident and freeze affected releases.
2. **Implement the first control layer:** Revoke or retire key trust as supported, inventory signed artifacts and investigate provenance.
3. **Integrate technical and operational protection:** Establish HSM-backed or otherwise hardened signing with limited identities and approvals.
4. **Prove readiness and institutionalize:** Reissue trusted artifacts and communicate downstream verification requirements.
- **Trade-off / decision boundary:** Deleting the key does not automatically invalidate already-trusted signed binaries.
- **Acceptance evidence:** Known-good artifacts have verifiable provenance and untrusted signatures raise policy alerts.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q77. Multi-region Key Vault dependency
**Scenario (AGI):** The recovery app can fail over to a secondary region but still relies on a primary-region secrets endpoint.
**Architectural question:** How should secrets resilience be engineered?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Inventory supported vault replication/availability characteristics and app identity dependencies.
2. **Implement the first control layer:** Design approved secondary-region secrets/keys strategy with controlled synchronization where needed.
3. **Integrate technical and operational protection:** Test vault, identity, DNS and network failure together.
4. **Prove readiness and institutionalize:** Protect against inconsistent versions with change control and secure recovery artifacts.
- **Trade-off / decision boundary:** Do not assume all keys, secrets and HSM features replicate identically across architectures.
- **Acceptance evidence:** Regional outage drill restores app access to intended secrets without unauthorized sharing.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q78. Customer-managed key versus platform key
**Scenario (AGI):** A business sponsor demands CMK for every database without identifying a customer, contractual or threat-model need.
**Architectural question:** How should an architect choose keys rationally?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Map data sensitivity, regulatory mandates, revocation/control needs, service support and operational cost.
2. **Implement the first control layer:** Distinguish Microsoft-managed encryption from CMK and HSM-backed protection.
3. **Integrate technical and operational protection:** Use CMK for justified datasets with defined key ownership and recovery.
4. **Prove readiness and institutionalize:** Explicitly accept added availability and rotation responsibilities.
- **Trade-off / decision boundary:** CMK is not universally more secure if key operations are weak.
- **Acceptance evidence:** Formal decision record documents justified CMK scope and tested key-loss recovery.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q79. Secrets exposed in CI logs
**Scenario (AGI):** Debug logging prints access tokens during a failed deployment, and the team assumes the logs are private.
**Architectural question:** How should detection and prevention be layered?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Revoke leaked tokens and review log readership and retention.
2. **Implement the first control layer:** Redact sensitive runtime outputs and restrict diagnostic verbosity.
3. **Integrate technical and operational protection:** Use secret scanners plus secure artifact storage and access controls.
4. **Prove readiness and institutionalize:** Write pipeline tests verifying no secret-shaped values appear in logs.
- **Trade-off / decision boundary:** Log masking is not a substitute for least-privilege token scopes and fast revocation.
- **Acceptance evidence:** Synthetic test secrets never appear in retrievable logs; incident access review is complete.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

#### Q80. Quorum required for sovereign cryptography
**Scenario (AGI):** A regulated workload requires dedicated HSM-controlled keys, tightly separated operators, and independent recovery.
**Architectural question:** When should Managed HSM be considered?

**Recommended answer and optimal solution approach**
1. **Establish the risk and target design:** Validate the precise regulatory and cryptographic needs against supported Managed HSM capabilities.
2. **Implement the first control layer:** Design local RBAC roles, security-domain governance, quorum procedures and secure backup/restore ownership.
3. **Integrate technical and operational protection:** Use controlled private connectivity and audit export.
4. **Prove readiness and institutionalize:** Conduct administrator-loss and disaster-recovery exercises before adoption.
- **Trade-off / decision boundary:** HSM assurance does not cover application authorization or business data governance.
- **Acceptance evidence:** Documented HSM recovery and least-privilege tests satisfy the approved control objectives.
- **Evangelist message:** Lead with why this preserves AGI's customer trust and business continuity; explain the Microsoft control as one part of accountable people, processes, and technology.

**Section 4 coverage: 20 detailed scenarios.**

## Evaluation rubric and interview use
| Criterion | What an expert answer demonstrates | Weight |
|---|---|---|
| Business framing | Identifies crown jewels, business impact, constraints, and risk owner | 20% |
| Target architecture | Explains trust boundaries, integration, identity, data paths, and defense in depth | 25% |
| Implementation strategy | Sequences discovery, pilots, prerequisites, change control, fallback and operational ownership | 20% |
| Threat and risk judgment | Challenges assumptions, identifies failure modes, and states residual risk | 20% |
| Measurable proof and evangelism | Defines validation, communicates options clearly to executives and engineers | 15% |

**Suggested use:** Read each fictional scenario; answer without looking; draw your target-state trust boundaries; list a phased plan, what could go wrong, and how you would prove success; then compare with the proposed answer. Reconcile product applicability with current Microsoft Learn documentation before presenting a customer solution.

### Cross-cutting solution design checklist
- [ ] Identify revenue/safety/privacy criticality and incoming threat assumptions.
- [ ] Inventory people, workload identities, endpoints, data stores, external providers, OT and telemetry.
- [ ] Define target Zero Trust boundaries and approved exception owners.
- [ ] Build architecture decision records including alternatives, licensing and costs.
- [ ] Design identity and key recovery before disruptive control changes.
- [ ] Pilot under representative peak, offline, failure and incident conditions.
- [ ] Document evidence retention and jurisdiction with counsel.
- [ ] Measure user impact, ransomware blast radius, detection quality, response and restore performance.
- [ ] Revalidate continuously after mergers, feature changes and new AI agents.

## Microsoft documentation and reference links
The links below are official Microsoft Learn reference starting points. Product features and release status change; verify the relevant page before implementation.
- **Core Microsoft Frameworks & Methodologies:** [SAF and MCRA](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model), [supplementary reference](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture)
- **Zero Trust Principles & Rapid Modernization Plan (RaMP):** [RaMP Zero Trust checklist](https://learn.microsoft.com/en-us/security/zero-trust/user-access-productivity-validate-trust), [supplementary reference](https://learn.microsoft.com/en-us/security/zero-trust/security-adoption-model)
- **Ransomware & Resilience Architecture:** [Ransomware resilience](https://learn.microsoft.com/en-us/azure/architecture/security/ransomware-resilient-backup-architecture/), [supplementary reference](https://learn.microsoft.com/en-us/security/zero-trust/microsoft-reference-architecture)
- **Security Operations (SecOps) & SIEM/XDR:** [SIEM/XDR integration](https://learn.microsoft.com/en-us/azure/sentinel/microsoft-365-defender-sentinel-integration), [supplementary reference](https://learn.microsoft.com/en-us/security/zero-trust/siem-xdr-overview)
- **Identity & Access Management (Microsoft Entra):** [Privileged identities](https://learn.microsoft.com/en-us/entra/architecture/governance-deployment-privileged-identities), [supplementary reference](https://learn.microsoft.com/en-us/entra/architecture/security-operations-privileged-identity-management)
- **Regulatory Compliance & Governance:** [Purview compliance](https://learn.microsoft.com/en-us/purview/purview-compliance), [supplementary reference](https://learn.microsoft.com/en-us/purview/retention)
- **SaaS, PaaS, and IaaS Security Posture (CNAPP):** [Defender for Cloud CNAPP](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-cloud-introduction), [supplementary reference](https://learn.microsoft.com/en-us/azure/defender-for-cloud/api-security-posture-overview)
- **Network Security Architecture:** [Azure network security](https://learn.microsoft.com/en-us/azure/networking/cross-service-scenarios/design-secure-hub-spoke-network), [supplementary reference](https://learn.microsoft.com/en-us/azure/networking/security/network-security)
- **Endpoint & OT/IoT Security:** [Defender for IoT](https://learn.microsoft.com/en-us/azure/defender-for-iot/organizations/architecture), [supplementary reference](https://learn.microsoft.com/en-us/defender-xdr/protect-against-iot-ot-threats)
- **DevSecOps & Application Security:** [Code-to-cloud/app security](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-devops-introduction), [supplementary reference](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction)
- **Cryptographic & Secret Management:** [Managed HSM](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/overview), [supplementary reference](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/key-rotation)
- [Microsoft security standards and framework alignment](https://learn.microsoft.com/en-us/security/zero-trust/security-standards-and-frameworks)
- [Security posture and DevOps support/prerequisites](https://learn.microsoft.com/en-us/azure/defender-for-cloud/devops-support)
- [Azure Storage customer-managed keys in Managed HSM](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-configure-key-vault-hsm)

---
**Portfolio note:** Designed as proposed sample architecture for a fictional company. It does not claim the author deployed these controls in production. Use for architecture reasoning, controlled demonstrations and executive/security-evangelist storytelling. © 2026 educational original content.
