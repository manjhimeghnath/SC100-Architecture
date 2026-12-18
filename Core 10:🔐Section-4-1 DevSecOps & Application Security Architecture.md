# 🔐 DevSecOps & Application Security Architecture

> **Microsoft Security Architect | SC-100 Expert Preparation | Security Evangelist Portfolio**  
> **Coverage:** Shift-left security, SAST/DAST/SCA/secret scanning, GitHub security, GitHub Actions/Azure DevOps, ACR/AKS, Azure Policy, Key Vault CSI, API Management, Defender for APIs  
> **Recommended GitHub path:** `SC100-Architecture/DevSecOps-Application-Security-Architecture/README.md`  
> **Purpose:** Security architecture, presales solutioning, implementation playbook, validation, executive evangelism and SC-100 scenario preparation

> [!IMPORTANT]
> This guide uses a **fictional financial-services case study** and safe demonstration patterns. Features, licenses, supported API types, cloud regions and portal names change. Validate with the linked official documentation before customer implementation. Policy examples are design patterns, not production-ready configurations.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Shift-Left Security and CI/CD Pipeline Architecture](#2-shift-left-security-and-cicd-pipeline-architecture)
3. [GitHub Advanced Security and Software Supply Chain](#3-github-advanced-security-and-software-supply-chain)
4. [Container and AKS Security Architecture](#4-container-and-aks-security-architecture)
5. [API Security with API Management and Defender for APIs](#5-api-security-with-api-management-and-defender-for-apis)
6. [Integrated Enterprise Financial Services Scenario](#6-integrated-enterprise-financial-services-scenario)
7. [Security Architect Master Implementation Checklist](#7-security-architect-master-implementation-checklist)
8. [Security Evangelist Playbook](#8-security-evangelist-playbook)
9. [Security KPIs, Testing and Evidence](#9-security-kpis-testing-and-evidence)
10. [30 Architecture Deliverables](#10-30-architecture-deliverables)
11. [SC-100 Scenario-Based Interpretation](#11-sc-100-scenario-based-interpretation)
12. [Four Mermaid Architecture and Process Diagrams](#12-four-mermaid-architecture-and-process-diagrams)
13. [Official Microsoft and GitHub References](#13-official-microsoft-and-github-references)
14. [Final Security Evangelist Message](#14-final-security-evangelist-message)

---

## 1. Executive Summary

### 1.1 Why DevSecOps matters

Software teams deliver continuously. Traditional end-of-project penetration tests cannot alone manage expanding application, dependency, container and API risks. A security architect embeds **preventive code checks**, **secure build provenance**, **image assessment**, **deployment policy**, **secret protection**, **runtime detection** and **API gateway controls** into the development lifecycle.

**Desired outcome:** Developers receive actionable feedback before release; security teams maintain accountable risk gates; operations validate that protections persist in production.

### 1.2 Architecture design principles

| Principle | Architecture implication | Business value |
|---|---|---|
| Shift left | Scan in IDE, pull request and CI stages | Find more defects before production |
| Shift everywhere | Continue validating registry, deployment and runtime | Address issues missed before release |
| Least privilege | Short-lived pipeline identity, scoped registry and vault roles | Lower supply-chain blast radius |
| Trusted software supply chain | Protect branches, actions, dependencies and build artifacts | Reduce tampering risk |
| Policy as code | Encode predictable admission rules and audit decisions | Repeatable compliance |
| Secrets outside code | Vault-backed identities and CSI-mounted pod secrets | Reduce stored credentials |
| Defense in depth for APIs | Authentication, authorization, limits, networking and monitoring | Protect app and data services |
| Evidence-driven governance | Link findings, exceptions, workflow runs and owners | Demonstrate assurance |

### 1.3 Security controls by lifecycle

| Lifecycle stage | Threat | Recommended pattern |
|---|---|---|
| Design | Missing threat model, flawed data flows | Threat modeling and architecture review |
| Code & pull request | Insecure coding, leaked token | SAST/CodeQL, secret scanning, review |
| Dependency selection | Vulnerable or malicious package | SCA, dependency alerts and update PRs |
| Build | Pipeline privilege or artifact manipulation | Hardened runners, permissions, trusted references |
| Test | Business logic or runtime endpoint weakness | Authorized DAST and API tests |
| Registry | Vulnerable or untrusted image | ACR controls and Defender image assessment |
| Deployment | Privileged pods or unapproved image | Azure Policy/Gatekeeper admission controls |
| Runtime | Container or API abuse | Defender for Containers, Defender for APIs, SecOps |
| Recovery | Repeated defects and unresolved incidents | Feedback-to-backlog and lessons learned |

### 1.4 Evangelist's one-liner

> **“Shift-left security is not simply adding scanners to CI/CD. It is giving developers early evidence, preventing unsafe releases, and retaining protection from repository to production.”**

---

## 2. Shift-Left Security and CI/CD Pipeline Architecture

### 2.1 Key evangelist notes

**SAST** analyzes source or intermediate code without exercising a running application. **DAST** assesses behavior of an authorized running test instance. **SCA** examines dependencies, package advisories and software composition. **Secret scanning** identifies known supported credential patterns in source and repository history. These controls overlap, but none replaces the others.

### 2.2 Recommended control mapping

| Method | Primary target | When to run | Typical output | Limitation |
|---|---|---|---|---|
| SAST | First-party application code | PR and protected default branch | Source findings | May miss runtime/business logic issues |
| DAST | Deployed test endpoints | Staging and approved post-deploy test | Dynamic issues | Requires safe test target and scope |
| SCA | Third-party libraries | PR, build, scheduled reassessment | Vulnerable dependencies/SBOM | Not a full application exploitability proof |
| Secret scanning | Token/key patterns | Pre-push, PR, repository monitoring | Secret exposure finding | Depends on supported/custom patterns |
| IaC scanning | Templates/manifest configuration | PR and build | Misconfiguration findings | Does not prove actual runtime state |
| Container scanning | Image OS/language packages | Registry evaluation and runtime coverage | Image vulnerability findings | Not equivalent to runtime intrusion detection |

### 2.3 GitHub Actions / Azure DevOps pattern

**Proposed pipeline phases:**

1. Pull request opened with protected branch review rules.
2. Static/CodeQL checks and dependency review run.
3. Secret scanning and supported push protection evaluate repository changes.
4. Tests validate code behavior, including authorized security regression tests.
5. Approved build runs with minimum permissions and trusted dependencies.
6. Image is published to a controlled ACR repository.
7. Defender findings and organization release rules are evaluated.
8. Application deploys through approved environment boundaries.
9. AKS admission controls check eligible manifest and workload policies.
10. Runtime telemetry and API monitoring return findings to owners.

**Architect caution:** Automated Defender registry assessments may be asynchronous. For a **synchronous release gate**, integrate an explicitly approved pipeline scanner or verification mechanism with deterministic results; do not assume a just-pushed image already has a completed Defender result.

### 2.4 Pipeline identity and build governance

- Prefer federated identity/OIDC or workload identity over long-lived deployment secrets where supported.
- Restrict pipeline permissions to the repository, environment and resource scope required.
- Protect release environments and branches with reviews appropriate to production risk.
- Pin or otherwise govern third-party actions and build dependencies.
- Separate developer, build, approval and production administration duties.
- Mask sensitive logs; never print credentials or OAuth tokens for diagnostics.
- Rebuild compromised artifacts rather than promoting uncontrolled binaries.

### 2.5 Customer scenario: security checks added too late

**Scenario:** A payment application passes functional testing, then a final audit discovers a vulnerable open-source library and an embedded token immediately before release.

**Business risk:** Urgent release delays, supply-chain exposure and high-cost rework.

**Solutioning:**

1. Introduce pull request SAST, SCA and secret scanning in a pilot repository.
2. Establish severity, exploitability and data-sensitivity-based release criteria.
3. Enable protective repository features (later section).
4. Assign findings to development owners and govern exceptions.
5. Add authorized DAST in a controlled staging environment.
6. Validate policy behavior using harmless demonstration findings.

**Validation:** Confirm issue detection, blocked/approved release behavior, developer remediation and evidence of successful rerun.

**Evangelist message:** “The earlier we detect costly defects, the less we need to rely on emergency production fixes.”

### 2.6 Implementation checklist

- [ ] Identify repositories, branching strategy and application owners.
- [ ] Draw dependency, data and deployment flows.
- [ ] Set safe CI/CD identities and environment permissions.
- [ ] Select SAST, SCA, IaC, secret and DAST coverage.
- [ ] Verify licenses and feature support per GitHub or Azure DevOps organization.
- [ ] Define production versus nonproduction security thresholds.
- [ ] Configure safe test targets for DAST; exclude unauthorized systems.
- [ ] Map findings to tickets, owners and exception approvals.
- [ ] Validate test failures, permitted exceptions and rollback cases.

---

## 3. GitHub Advanced Security and Software Supply Chain

### 3.1 Key evangelist notes

**GitHub Advanced Security (GHAS)** capabilities are currently packaged through **GitHub Code Security** and **GitHub Secret Protection**, with other features such as dependency graph and standard Dependabot alerts available according to GitHub plan and repository visibility. Some public-repository protections are available without purchasing private-repository entitlements. Always check [GitHub's licensing and feature matrix](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security).

### 3.2 GitHub feature comparison

| Control | Purpose | Important distinction |
|---|---|---|
| Code scanning (CodeQL) | Find eligible code weaknesses | Language and query coverage vary; findings require triage |
| Secret scanning | Identify supported credentials that entered repository content | Detection is not credential invalidation |
| Push protection | Block pushes containing supported secret patterns | Coverage and bypass governance must be understood |
| Dependabot alerts | Notify on known vulnerable dependencies | Advisories/resolution depend on supported ecosystems |
| Dependabot security updates | Propose dependency update PRs where supported | PRs still require testing and approval |
| Dependency review | Inspect dependency changes in pull requests | Subject to availability/licensing |
| Security overview/campaigns | Coordinate security debt | Feature entitlement and organization context matter |

### 3.3 CodeQL architecture and Code Scanning

**Scenario:** A developer introduces an insecure database query construction pattern.

**Solution design:**

- Enable CodeQL analysis for the repository's supported code languages.
- Run scans in protected branch/PR workflows using appropriate permissions.
- Configure code scanning alerts and review ownership.
- Adopt a documented blocking policy for high-confidence critical findings.
- Validate alert detection against an intentionally vulnerable disposable test project, not production code.

**Evidence placeholders:** `CodeQL analysis completed`, `test alert created`, `fix PR reviewed`, `alert resolved`.

**Architect caveat:** Static findings do not establish actual exploitability without context; use threat model, reachability and runtime exposure when prioritizing.

### 3.4 Secret scanning and push protection

**Scenario:** A developer inadvertently attempts to commit an API token.

**Correct action sequence:**

1. Reject or interrupt the supported push using push protection.
2. Remove the credential from source and replace with managed identity/vault access.
3. If a real secret was already exposed, rotate/revoke it immediately through approved procedures.
4. Review potential logs and downstream usage; record an incident where required.
5. Limit any bypass to governed, accountable, documented situations.

**Critical distinction:** Removing a secret from Git history does **not** make the already exposed credential safe. Rotation/revocation is essential.

### 3.5 Dependabot and SCA

**Scenario:** A banking API depends on an outdated library with a published vulnerability.

**Solution:** Enable appropriate dependency graph, alerts and update-PR workflows; assess direct/transitive dependencies; test compatible patches in CI; review SBOM and release impacts before merge.

**Architect notes:**

- Dependabot-generated PRs are proposals for code change, not proof of safe upgrade.
- Resolve breaking-change and testing risks through application ownership.
- Supplement library findings with first-party code and deployment testing.
- Consider the software bill of materials and provenance artifacts as auditable supply-chain deliverables.

### 3.6 GitHub versus Azure DevOps solutioning

| Requirement | GitHub approach | Azure DevOps approach |
|---|---|---|
| Repository security | GHAS Code Security/Secret Protection where entitled | GHAS for Azure DevOps or supported native/partner controls |
| Secure pipeline gates | GitHub Actions/jobs, protected branches and environments | Azure Pipelines, approvals and security tasks |
| Secret handling | Repository/environment controls, federated access | Secure integrations, service connections, Key Vault use |
| Governance view | GitHub security overview and alerts | Azure DevOps organization/project reporting and integrations |
| Defender Cloud integration | Supported GitHub connector | Supported Azure DevOps connector |

**Do not assume** a GitHub.com license activates identically named Azure DevOps features automatically. Confirm separate product and billing terms.

### 3.7 Code-to-cloud contextual security

Where supported and licensed, Defender for Cloud's DevOps integration can help relate repository findings and deployed cloud risks. Code-to-runtime context is useful when deciding **which defect matters in production**, but requires actual connector, plan, asset mapping and feature prerequisites.

### 3.8 Implementation checklist

- [ ] Confirm repository visibility, GitHub plan and feature entitlement.
- [ ] Enable eligible code scanning and select CodeQL languages.
- [ ] Enable available secret scanning and push protection policies.
- [ ] Verify Dependabot alerts/security updates and ownership.
- [ ] Review branch protection, code owners and environments.
- [ ] Identify scan false-positive/exception process.
- [ ] Integrate issues, pull requests and developer reporting.
- [ ] Assess Defender for Cloud DevOps connector if business value justifies it.
- [ ] Preserve redacted evidence; never publish actual credentials.

---

## 4. Container and AKS Security Architecture

### 4.1 Key evangelist notes

Container security must span **source → image build → registry → admission → runtime**. ACR provides a managed registry, but **ACR storage alone does not equal vulnerability assessment**. Microsoft Defender for Cloud performs eligible image vulnerability assessment with supported Defender for Containers or Defender CSPM capabilities and enabled prerequisites. Refer to [container vulnerability management](https://learn.microsoft.com/en-us/azure/defender-for-cloud/agentless-vulnerability-assessment-azure).

### 4.2 Container layers and controls

| Layer | Main risk | Core control | Validation |
|---|---|---|---|
| Dockerfile/build | Root permissions, unnecessary components | Harden base image, remove build secrets, least privilege | Build review |
| Dependency chain | Known vulnerable OS/language packages | SCA and Defender registry assessment | Findings and remediation records |
| Registry | Uncontrolled image modification/pull | ACR access, network controls, trusted identities | Authorized pull/push test |
| Kubernetes admission | Unapproved projects or risky pod settings | Azure Policy for AKS / Gatekeeper constraints | Audit/deny test |
| Workload identity | Embedded static credentials | Entra Workload ID/managed identity | Key Vault authorization test |
| Secrets | Exposed database passwords in manifests | Key Vault + Secrets Store CSI driver | Mount and rotation validation |
| Kubernetes runtime | Unusual host/container activity | Defender for Containers where eligible | Sensor health and alerts |

### 4.3 ACR and Defender image scanning scenario

**Scenario:** An e-commerce container image inherits vulnerabilities from its base image before it is promoted to production.

**Architecture response:**

1. Publish built images to a suitably protected ACR.
2. Configure relevant Defender plan and registry access/supported assessment prerequisites.
3. Review vulnerability recommendations for the repository/image digest.
4. Trace affected deployed workloads where supported.
5. Update packages/base image and rebuild.
6. Compare new digest and findings before promotion.
7. Record scan freshness and outstanding exceptions.

**Important:** Not every image or registry event is immediately reflected in Defender for Cloud; checks must account for documented assessment timings and coverage.

### 4.4 Azure Policy for AKS: OPA/Gatekeeper

Azure Policy extends **OPA Gatekeeper** through the supported AKS add-on, allowing audit or enforcement of eligible Kubernetes policy definitions. See [Azure Policy for Kubernetes](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-for-kubernetes).

**Examples of policies to evaluate:**

- Restrict privileged containers and escalated capabilities.
- Limit allowed registries to approved sources.
- Require selected labels/resource settings on supported resources.
- Define permitted host namespace/volume patterns where supported.

**Implementation pattern:**

1. Install/validate supported Azure Policy AKS add-on.
2. Select appropriate built-in definitions or supported custom policies.
3. Test assignments in **Audit** mode.
4. Review cluster workloads, exceptions and conflict risk.
5. Move approved targeted policy to **Deny** when organization is ready.
6. Test a safe, deliberately noncompliant manifest in a nonproduction namespace.
7. Observe compliance and roll back appropriately if a legitimate deployment is affected.

**Do not imply** that Gatekeeper detects runtime malware. It governs admission/configuration decisions; separate runtime protection is required.

### 4.5 Azure Key Vault + CSI Driver

**Scenario:** A microservice currently embeds a database password in a YAML deployment manifest.

**Target state:** Store the secret in **Azure Key Vault**, use supported **Secrets Store CSI Driver** with least-privileged identity, and mount relevant secret content into the pod without hardcoding the secret value into images or repository manifests.

**Architecture checklist:**

- [ ] Confirm supported AKS Key Vault provider/CSI add-on.
- [ ] Choose managed identity, Workload ID or another supported identity arrangement.
- [ ] Grant only the necessary vault permissions.
- [ ] Create a `SecretProviderClass` referencing vault object names, not secret values.
- [ ] Mount secret volume through the workload pod specification.
- [ ] Verify application reads the mounted file securely.
- [ ] Validate rotation/reload behavior and applicable limitations.
- [ ] Protect audit logs and disable unneeded secret sync to Kubernetes Secret resources.

**Caution:** Mounted secrets can still be exposed by compromised applications or overly broad permissions. CSI is a safer handling pattern, not a complete replacement for workload isolation and secret lifecycle management.

### 4.6 Runtime security and incident handling

- Enable Defender for Containers detection features on supported AKS clusters.
- Validate sensor/extensions, logs, workload identity and network access prerequisites.
- Correlate image vulnerabilities with running workloads where possible.
- Investigate runtime alerts without assuming images are fully scanned.
- Define restart, rollback, cluster isolation and incident response ownership.
- Keep an inventory of images, deployments, namespaces and app owners.

### 4.7 Implementation checklist

- [ ] Inventory images, registries, clusters and business service owners.
- [ ] Build ACR access and network design.
- [ ] Review Defender plan licensing and registry scanning eligibility.
- [ ] Verify image digest and vulnerability recommendations.
- [ ] Enable approved Azure Policy add-on on test AKS cluster.
- [ ] Pilot Audit/Deny admission outcomes without impacting production.
- [ ] Implement Key Vault plus supported CSI authentication.
- [ ] Test pod secret mount/rotation and RBAC.
- [ ] Validate runtime detection coverage and SOC response.

---

## 5. API Security with API Management and Defender for APIs

### 5.1 Key evangelist notes

**Azure API Management (APIM)** is a gateway and management service for supported API deployments. It can enforce policy-based JWT/token validation, client restrictions, rate limits and other controls. **Defender for APIs** extends monitoring and insights for **onboarded supported REST APIs published through Azure API Management**. It is **not** a universal internet-wide shadow API scanner. See [Defender for APIs overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction) and [limitations](https://learn.microsoft.com/en-us/azure/api-management/protect-with-defender-for-apis).

### 5.2 API control matrix

| Layer | Control | Example business outcome |
|---|---|---|
| Identity | OAuth 2.0 authorization flow with capable identity provider | Standard client authorization model |
| Token validation | Validate JWT/Entra token issuer, audience, expiry and required claims | Reject invalid bearer tokens |
| Traffic control | Rate limits, quotas, throttling | Restrict excessive calls |
| Network | IP filters, private connectivity where applicable | Reduce exposure |
| Backend trust | HTTPS/mTLS where supported | Protect gateway-to-backend channel |
| Sensitive data | Data minimization and approved logs | Avoid leaking personal data |
| Detection | Defender for APIs on properly onboarded APIs | Surface supported posture/anomaly findings |
| Operations | Owner, versioning, inventory and response procedures | Govern API lifecycle |

### 5.3 APIM customer scenario: brute-force or excessive traffic

**Scenario:** An account lookup API receives bursts of automated requests from untrusted clients.

**Solutioning practices:**

1. Place eligible APIs behind APIM with supported service tier and network architecture.
2. Configure correct token validation and authorization for intended callers.
3. Apply appropriate rate limits/quotas and IP rules based on current policy support.
4. Harden backend and prevent direct bypass of gateway restrictions.
5. Test expected legitimate traffic and allowed error responses.
6. Monitor APIM telemetry and onboard eligible REST APIs to Defender for APIs.

**Validation:** Authorized token receives approved response; invalid token is rejected; excessive calls are throttled according to policy; backend cannot be unexpectedly accessed outside the intended path.

### 5.4 Defender for APIs discovery coverage

**Important coverage distinction:**

- Can surface **external, unused or unauthenticated** API findings within **supported onboarded APIM APIs**.
- Provides eligible traffic anomaly/threat detection, including OWASP API Top 10-aligned threats.
- Does **not** automatically discover every unmanaged API deployed elsewhere in an organization or internet-exposed API outside its supported onboarding scope.
- Current Microsoft guidance identifies limitations for self-hosted gateways, APIM workspaces and API types. Check active support matrix before committing to a customer deliverable.

**Shadow API strategy:** First build an API inventory using network, gateway, code repository and asset discovery sources; then migrate/manage eligible APIs in APIM and onboard supported ones to Defender for APIs. Document remaining unmanaged API blind spots explicitly.

### 5.5 Defender for APIs licensing and activation

1. Confirm APIM tier, supported region, Azure subscription, API type and required roles.
2. Enable the relevant Defender for APIs plan at the supported subscription scope.
3. **Separately onboard** intended APIs from APIM to Defender for APIs.
4. Review expected API call volume and chosen traffic billing entitlement.
5. Pilot incrementally when APIM capacity constraints warrant it.
6. Track API coverage and analyze supported security posture/alerts.

**Architect caution:** A Defender for APIs subscription plan being enabled is not proof that every API is onboarded. The service adds processing overhead to APIM; monitor capacity and cost assumptions.

### 5.6 Customer scenario: forgotten test API

**Scenario:** A deprecated test endpoint is still reachable through an APIM instance and appears unused by the product team.

**Business risk:** Unowned endpoints create unnecessary exposure and weak accountability.

**Solution:** Review API inventory, validate actual APIM traffic/usage and owner; assess authentication and sensitivity with Defender for APIs where onboarded; then retire or restrict the endpoint under controlled approval. Reassess external reachability.

### 5.7 API security implementation checklist

- [ ] Inventory APIs, versions, owners, authentication and sensitivity.
- [ ] Identify direct-to-backend bypass paths.
- [ ] Select appropriate APIM tier/network deployment.
- [ ] Design OAuth/JWT and audience/issuer claims validation.
- [ ] Design rate limits, allowed client/IP scope and quotas.
- [ ] Validate TLS/mTLS backend connectivity requirements.
- [ ] Confirm Defender for APIs type/region/tier eligibility.
- [ ] Onboard APIs separately after enabling a subscription plan.
- [ ] Test expected behaviors only on approved sandbox endpoints.
- [ ] Document unsupported unmanaged APIs and alternate discovery controls.

---

## 6. Integrated Enterprise Financial Services Scenario

> **Fictional organization:** Meridian Digital Bank uses GitHub repositories and Azure Pipelines to deliver payment apps on AKS behind APIM. Developers build images in ACR. A rushed feature release has revealed leaked test credentials, outdated dependencies, overly privileged pod settings and inconsistent API authorization.

### 6.1 Current-state architecture issues

| Domain | Gap | Business risk |
|---|---|---|
| Repository code | Limited pull request scanning | Insecure code reaches build |
| Secrets | Token accidentally committed | Potential unauthorized access |
| Dependencies | Old transitive library versions | Known vulnerability exposure |
| CI/CD | Overly broad production service identity | Supply-chain blast radius |
| ACR | No documented image scan coverage | Vulnerable base images promoted |
| AKS | No consistent admission guardrails | Privileged or untrusted member workloads |
| Pod secrets | Credentials embedded in manifests | Secret disclosure |
| APIs | Inconsistent JWT validation, rate controls | Unauthorized/excessive requests |
| SOC | Weak code-to-runtime ownership | Slow remediation |

### 6.2 Target-state solution

| Layer | Technical control | Accountable owner |
|---|---|---|
| Repository | CodeQL, secret scanning, supported push protection, Dependabot | App engineering |
| Pipeline | Least-privilege identities and controlled security gates | DevOps platform team |
| Test | SAST/SCA/DAST and approved regression exercises | AppSec |
| Image | ACR plus validated Defender assessment | Container platform team |
| Admission | AKS Azure Policy / Gatekeeper safeguards | Kubernetes platform team |
| Secrets | Azure Key Vault / CSI provider + scoped identity | App + platform owners |
| API | APIM JWT, limits, network and backend controls | API platform team |
| Monitoring | Defender for APIs, Containers and SOC integrations | Security operations |
| Governance | Ticket owners, exceptions, audit evidence and costs | CISO governance |

### 6.3 Phased modernization (illustrative, no fixed timeline)

**Phase 1: Discover and protect code**

- Inventory apps, APIs, CI systems and production owners.
- Enable supported repository security controls.
- Establish change-gate policy and remediation backlogs.

**Phase 2: Secure delivery**

- Harden pipeline identity and artifact promotion.
- Introduce safe DAST and SCA control points.
- Validate ACR assessment and AKS baseline in test environments.

**Phase 3: Protect workloads and APIs**

- Move application secrets to Key Vault/CSI.
- Apply tested Gatekeeper/Azure Policy assignments.
- Put approved REST APIs behind APIM and onboard supported ones to Defender for APIs.

**Phase 4: Operationalize**

- Run controlled detection and rollback exercises.
- Prioritize findings by prod exposure, criticality and exploitability.
- Report performance, open exceptions and cost.

### 6.4 Acceptance criteria

- [ ] Repositories have eligible security scanning and protected merge controls.
- [ ] Supported token-like test secret is prevented by push protection in safe demo cases.
- [ ] Dependabot findings and PR ownership are demonstrated.
- [ ] Pipeline identity is scoped and auditable.
- [ ] ACR image vulnerability assessment is verified with correct scan timing.
- [ ] AKS admission policies show intended audit/deny result.
- [ ] Secrets are retrieved through approved identity and CSI pattern.
- [ ] APIM token validation and rate limits are tested.
- [ ] Defender for APIs onboarding and supported API coverage are confirmed.
- [ ] Business owners sign off exceptions, operating costs and residual risk.

---

## 7. Security Architect Master Implementation Checklist

### 7.1 Prerequisites and discovery

- [ ] List in-scope repositories, teams, applications and APIs.
- [ ] Map build, registry, cluster and API data flows.
- [ ] Determine GitHub/Azure DevOps licenses and permissions.
- [ ] Review environment isolation, network constraints and vault topology.
- [ ] Define release risk, change approvals, rollback and incident ownership.

### 7.2 Repository and pipelines

- [ ] Enable supported CodeQL scanning and branch protection.
- [ ] Configure secret scanning and push protection where available.
- [ ] Verify Dependabot alert/security-update behavior.
- [ ] Configure safe tests for DAST and SCA.
- [ ] Adopt federated or otherwise minimized build identities.
- [ ] Define auditable risk exceptions and merge gates.
- [ ] Validate issue ownership and remediation cycle.

### 7.3 Containers and AKS

- [ ] Build secure ACR identity/network model.
- [ ] Enable eligible Defender CSPM or Defender for Containers capabilities.
- [ ] Validate registry-scanned image findings by digest.
- [ ] Configure Azure Policy add-on and safe audit-first rollout.
- [ ] Exercise logic of a deliberately noncompliant test manifest.
- [ ] Configure Key Vault access and CSI driver identity.
- [ ] Test mounted secret path, rotation and failure behavior.
- [ ] Validate eligible runtime security telemetry.

### 7.4 APIs

- [ ] Create authoritative API catalog and ownership.
- [ ] Implement APIM supported authentication, authorization and traffic control policies.
- [ ] Test invalid JWT and throttling cases in a permitted sandbox.
- [ ] Validate direct backend exposure and network architecture.
- [ ] Enable Defender for APIs with correct REST/onboarding and licensing constraints.
- [ ] Review API alerts, data sensitivity and incident triage.

### 7.5 Governance

- [ ] Record architecture decisions and technical assumptions.
- [ ] Document feature limitations and unsupported API types.
- [ ] Confirm licensing meters and plan/billing ownership.
- [ ] Capture redacted screenshots and validation results.
- [ ] Obtain application owner, SOC and security architect sign-off.

---

## 8. Security Evangelist Playbook

### 8.1 Executive presentation storyline

**Opening:** “Software security succeeds when protection becomes a repeatable part of delivery. The same workflow that moves code to production should also generate evidence that its dependencies, credentials, containers and API access have been examined.”

**Four anchor messages:**

1. **Before merge:** detect code issues and secrets at source.
2. **Before deployment:** inspect packages, build identity, images and workload settings.
3. **At runtime:** operate detection and API controls against actual exposure.
4. **After detection:** return actionable findings to code owners, track closure and measure improvement.

### 8.2 Presales customer discovery framework

**Strategy**

- What is driving the effort: software audit, cloud modernization, breach reduction or release speed?
- How are development teams measured and funded?
- Who accepts residual risk when deadlines conflict with critical findings?

**Development and tools**

- Which repositories, languages and CI/CD platforms are used?
- Are security scans already integrated into pull requests?
- How are dependencies, build actions and third-party artifacts approved?
- Which secrets and service identities are used for release?

**Platform and runtime**

- Which applications deploy to AKS and use ACR?
- Is there an approved baseline for privileged pods, images and network policies?
- Which services use Azure Key Vault and workload identities?
- How are exposed APIs cataloged, versioned and protected?

**Operations and commercials**

- Is there ownership for code vulnerabilities and runtime alerts?
- What GitHub security packages, Defender plans and APIM tiers are purchased?
- How will API traffic and container assessment costs be tracked?

### 8.3 Safe demonstration menu

| Demo | What to show | Proof point |
|---|---|---|
| CodeQL | Harmless intentionally insecure training repository finding | Code issue triage and fix PR |
| Push protection | Non-reusable demonstration token of supported pattern | Block/help message, no live secret |
| Dependabot | Vulnerable sample package advisory and update PR | Dependency remediation lifecycle |
| CI/CD gate | Mock/real safe failing policy on demonstration branch | Enforcement and exception policy |
| ACR posture | Existing sample digest vulnerability finding | Image/rebuild traceability |
| AKS policy | Nonproduction constraint in Audit then Deny | Admission outcome |
| Key Vault CSI | Test secret consumed by authorized pod | No plaintext in Git manifest |
| APIM | Approved token validation and throttling request set | Expected controlled responses |
| Defender for APIs | Supported onboarded demo API security findings | Coverage limitation-aware monitoring |

### 8.4 Three ready-to-use talk tracks

**30-second pitch:** “DevSecOps makes security part of the engineering delivery workflow. GitHub security reduces code and credential risk, Defender extends insight into container images and workloads, Azure Policy governs Kubernetes admission, Key Vault keeps secrets out of source, and APIM/Defender for APIs protect eligible service traffic.”

**Technical pitch:** “Build gates are responsible for reproducible checks; cloud posture and runtime detection are complementary. Our architecture tracks code and dependency findings from PR to deployed workload, while limiting build identities, enforcing supported Kubernetes policies, and verifying API tokens at the gateway.”

**CISO pitch:** “We are not measuring scanner quantity. We are measuring how often critical risks are prevented from entering production, how quickly real exposures are remediated, and whether teams can prove their decisions.”

### 8.5 Executive FAQ

**Q: Can CodeQL replace dynamic testing?**  
**A:** No. Static analysis and permitted runtime testing expose different classes of issues.

**Q: Does GHAS automatically block all credentials?**  
**A:** No. Secret scanning/push protection depend on supported patterns, configurations and permissions; leaked real secrets must be revoked.

**Q: Is ACR scanning instantaneous?**  
**A:** Not necessarily. Defender assessments are scheduled/asynchronous; use explicit release mechanisms if immediate results are required.

**Q: Does Azure Policy stop all container runtime attacks?**  
**A:** No. It governs supported admission/configuration conditions; runtime protection needs separate services and operational controls.

**Q: Does Defender for APIs discover all shadow APIs on the internet?**  
**A:** No. It currently protects supported onboarded APIs in Azure API Management, and can identify certain external/unused/unauthed conditions within that scope.

---

## 9. Security KPIs, Testing and Evidence

### 9.1 KPI catalog

| KPI | Definition | Evidence source |
|---|---|---|
| Repository scan coverage | In-scope repos with eligible scanning / expected repos | GitHub/ADO settings export |
| Pull request security completion | PRs with required checks completed / eligible PRs | CI logs and branch policy |
| High-severity code finding age | Open time for actionable critical findings | Code scanning backlog |
| Prevented secret pushes | Valid supported push-protection interventions | Security alerts/events |
| Dependency patch lead time | Time from prioritized advisory to accepted update | Dependabot activity |
| Scanner false-positive burden | Reviewed non-actionable findings / triaged findings | AppSec tracker |
| ACR image assessment coverage | Eligible images with findings/assessment status | Defender for Cloud inventory |
| AKS admission policy coverage | Assigned/supported constraints per cluster | Azure Policy compliance |
| Vault-backed workload secrets | Eligible workloads without plaintext secret use | App/AKS review |
| Protected API coverage | Supported APIM APIs onboarded / eligible in-scope APIs | Defender for APIs dashboard |
| API policy rejection validation | Passed invalid token/limit test cases | APIM test evidence |
| Remediation closure time | Time from accepted finding to verified fix | Work item tracker |

### 9.2 Validation test matrix

| Test | Safe procedure | Expected evidence |
|---|---|---|
| SAST | Intentionally vulnerable disposable sample | CodeQL result and repaired PR |
| SCA | Sample outdated package in test repo | Advisory/PR and fix attempt |
| Secret push protection | Supported harmless demo credential | Policy intervention without live secrets |
| DAST | Authorized nonproduction API | Reviewed safe findings |
| Build identity | Test denied out-of-scope access | Least-privilege evidence |
| Container image scan | Evaluate test image digest and later scan status | Defender finding/freshness |
| Admission | Noncompliant test pod with audit/dry-run/deny as approved | Admission and policy report |
| CSI secret | Test vault object shared only with target workload | Pod mount and permission proof |
| JWT | Valid vs invalid sample tokens under approved test identity | Accept/reject responses |
| Rate limit | Low-volume authorized request sequence | Predictable throttle response |
| Defender for APIs | Onboard supported REST test resource | Resource appears in coverage view |

### 9.3 Evidence and screenshot placeholders

- [ ] `EVIDENCE-01`: Repository protection and CodeQL settings.
- [ ] `EVIDENCE-02`: Secure development pull request checks.
- [ ] `EVIDENCE-03`: Secret scanning/push-protection harmless test.
- [ ] `EVIDENCE-04`: Dependabot advisory and update PR.
- [ ] `EVIDENCE-05`: SAST/DAST/SCA coverage matrix.
- [ ] `EVIDENCE-06`: CI pipeline identity and approval scope.
- [ ] `EVIDENCE-07`: ACR image digest and Defender recommendation.
- [ ] `EVIDENCE-08`: AKS Policy add-on and compliance status.
- [ ] `EVIDENCE-09`: Test admission restriction result.
- [ ] `EVIDENCE-10`: Key Vault/CSI configuration (no secret values).
- [ ] `EVIDENCE-11`: Vault-to-pod access authorization validation.
- [ ] `EVIDENCE-12`: APIM JWT policy test.
- [ ] `EVIDENCE-13`: APIM rate limit and IP policy test.
- [ ] `EVIDENCE-14`: Defender for APIs eligibility and onboarding.
- [ ] `EVIDENCE-15`: Security finding remediated and revalidated.
- [ ] `EVIDENCE-16`: Executive KPIs and cost assumptions.

> **GitHub publishing precaution:** Redact tenant IDs, credentials, token payloads, private API routes, customer identifiers, internal IP addresses, production architecture details and real incident data. Do not commit test secrets that might be mistaken for live credentials.

---

## 10. 30 Architecture Deliverables

| # | Deliverable | Purpose |
|---|---|---|
| 01 | Executive security solution brief | Explain business motivations |
| 02 | Application and API inventory | Establish scope |
| 03 | Current-state DevSecOps assessment | Identify gaps |
| 04 | Threat model and trust boundaries | Model application risk |
| 05 | Secure SDLC policy | Standardize delivery |
| 06 | SAST/CodeQL architecture | Manage source issues |
| 07 | DAST test-scope plan | Validate deployed applications |
| 08 | SCA/SBOM design | Govern libraries |
| 09 | Secrets scanning architecture | Prevent credential exposure |
| 10 | GitHub Code Security license/coverage matrix | Clarify entitlement |
| 11 | GitHub Secret Protection governance | Govern push blocking |
| 12 | Dependabot policy | Manage updates |
| 13 | CI/CD architecture diagram | Show delivery controls |
| 14 | Build identity and permissions model | Reduce privileges |
| 15 | Code-repository change/approval policy | Protect releases |
| 16 | ACR architecture and access design | Protect images |
| 17 | Image vulnerability remediation plan | Address affected packages |
| 18 | AKS target-state hardening design | Protect cluster |
| 19 | Azure Policy/Gatekeeper baseline | Govern admission |
| 20 | Key Vault and CSI secrets design | Reduce embedded secrets |
| 21 | Workload identity architecture | Secure app-to-service access |
| 22 | Defender for Containers integration | Monitor runtime |
| 23 | API catalog and ownership register | Govern endpoints |
| 24 | APIM gateway security design | Apply authentication and limits |
| 25 | Defender for APIs coverage model | Monitor supported REST APIs |
| 26 | DevSecOps exception/risk process | Manage residual risk |
| 27 | Security test and evidence pack | Prove control behavior |
| 28 | SOC handoff and response playbook | Operationalize detections |
| 29 | Licensing/TCO assumptions sheet | Explain costs |
| 30 | Security Evangelist presentation | Communicate the design |

---

## 11. SC-100 Scenario-Based Interpretation

### 11.1 Architecture decision patterns

| Exam-style requirement | Best design focus | Common trap |
|---|---|---|
| Find insecure code before merge | SAST/CodeQL | Replace DAST entirely |
| Detect vulnerable open-source packages | SCA/Dependabot | Assume update PR always safe to merge |
| Stop accidental credential publishing | Secret scanning + push protection | Ignore revocation after leakage |
| Protect private GitHub repositories | Check Code Security/Secret Protection entitlement | Assume every public feature applies to private repos |
| Assess ACR container images | Eligible Defender for Containers / Defender CSPM config | Assume ACR storage alone performs security assessment |
| Reject risky AKS pod configurations | Azure Policy for AKS / Gatekeeper | Confuse admission control with runtime EDR |
| Avoid secrets in YAML/images | Key Vault + CSI/identity | Put plaintext in a Kubernetes Secret by default |
| Validate bearer tokens for APIs | APIM JWT/Entra token policy | Use subscription key as complete authorization |
| Limit requests per caller | APIM rate-limit policy | Rely only on frontend application logic |
| Detect OWASP API patterns in managed APIs | Defender for APIs | Claim every external shadow API discovered |
| Correlate source and production risk | Supported Defender for Cloud DevOps/GHAS integration | Ignore connectors and commercial prerequisites |

### 11.2 Scenario A: Secrets in code

**Question:** A repository commit contains a production API token.  
**Model answer:** Revoke/rotate the credential, assess usage, remove exposure, configure eligible secret scanning and push protection, and move runtime credentials into a controlled vault/managed identity solution.

### 11.3 Scenario B: Vulnerable container base

**Question:** The AKS application is running images with known package vulnerabilities.  
**Model answer:** Review registry and running-image assessment coverage, rebuild from updated base/dependencies, validate new image digest, apply cluster admission controls and monitor supported runtime telemetry.

### 11.4 Scenario C: Pod credentials

**Question:** Production manifests contain long-lived database passwords.  
**Model answer:** Use Azure Key Vault and supported CSI provider with least-privileged workload identity, test secret mount/rotation and eliminate hardcoding from source/images.

### 11.5 Scenario D: Unauthenticated API

**Question:** An APIM-published REST endpoint handles sensitive customer records.  
**Model answer:** Implement robust authentication/authorization and token validation, controlled network/backend routes, rate limits, and onboard the supported API to Defender for APIs for applicable posture and detection telemetry.

### 11.6 SC-100 memory anchors

- **SAST =** examine code; **DAST =** test approved running app; **SCA =** software dependencies; **secrets =** credentials.
- **CodeQL =** static source security analysis.
- **Push protection =** preventive supported secret patterns; **rotation =** required if a real credential leaks.
- **Dependabot =** library advisory/update workflows.
- **ACR ≠ scanning plan by itself**; Defender coverage is separate.
- **Gatekeeper/OPA =** admission policy and constraints, not runtime threat detection.
- **Key Vault CSI =** mount secrets via controlled identity.
- **APIM =** gateway enforcement; **Defender for APIs =** eligible onboarded API posture/threat insights.

---

## 12. Four Mermaid Architecture and Process Diagrams

### 12.1 End-to-end secure delivery architecture

```mermaid
flowchart LR
  DEV[Developer and Pull Request] --> REPO[GitHub or Azure DevOps Repository]
  REPO --> SCANS[SAST SCA Secret and IaC Checks]
  SCANS --> BUILD[Approved CI Build]
  BUILD --> ACR[Azure Container Registry]
  ACR --> IMAGE[Defender Image Assessment]
  ACR --> AKS[AKS Deployment]
  POLICY[Azure Policy and Gatekeeper] --> AKS
  VAULT[Azure Key Vault plus CSI] --> AKS
  AKS --> APIM[Azure API Management]
  APIM --> USER[Approved API Clients]
  AKS --> SOC[Defender Runtime and SecOps]
  APIM --> APISEC[Defender for APIs]
  APISEC --> SOC
```

### 12.2 Pull-request security and release gate

```mermaid
flowchart TD
  PR[Open Pull Request] --> SAST[CodeQL or SAST]
  PR --> SCA[Dependencies and SCA]
  PR --> SECRET[Secret Scanning]
  SAST --> CHECK{Approved Security Criteria Met}
  SCA --> CHECK
  SECRET --> CHECK
  CHECK -->|No| FIX[Fix or Governed Exception]
  FIX --> PR
  CHECK -->|Yes| REVIEW[Code Owner and Protected Review]
  REVIEW --> BUILD[Build and Test]
  BUILD --> RELEASE[Approved Promotion]
```

### 12.3 AKS admission and secrets process

```mermaid
flowchart TD
  IMAGE[Reviewed ACR Image] --> DEPLOY[Kubernetes Deployment Request]
  DEPLOY --> POLICY{Gatekeeper Admission Policy}
  POLICY -->|Denied| REJECT[Reject and Report]
  POLICY -->|Allowed| POD[Running Pod]
  ID[Workload or Managed Identity] --> VAULT[Azure Key Vault]
  VAULT --> CSI[Secrets Store CSI Provider]
  CSI --> POD
  POD --> DEFENDER[Runtime Telemetry and Security Review]
```

### 12.4 API request security and investigation

```mermaid
flowchart LR
  CLIENT[Approved Client] --> GATEWAY[Azure API Management]
  GATEWAY --> TOKEN{Token and Claims Valid}
  TOKEN -->|No| DENY[Reject Request]
  TOKEN -->|Yes| RATE{Rate and Access Policy Met}
  RATE -->|No| LIMIT[Throttle or Reject]
  RATE -->|Yes| API[Backend API]
  GATEWAY --> DEF[Defender for APIs on Onboarded REST APIs]
  DEF --> SOC[SOC Investigation]
  SOC --> DEV[Developer and API Owner Remediation]
```

**Diagram caution:** These are logical patterns, not deployable templates or a claim that Defender image scanning executes synchronously before every push or that every API is supported.

---

## 13. Official Microsoft and GitHub References

### 13.1 GitHub and pipeline security

1. [GitHub Advanced Security products and eligibility](https://docs.github.com/en/get-started/learning-about-github/about-github-advanced-security)
2. [GitHub security features](https://docs.github.com/en/code-security/getting-started/github-security-features)
3. [Repository security and analysis settings](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/enabling-features-for-your-repository/managing-security-and-analysis-settings-for-your-repository)
4. [GitHub Dependabot documentation](https://docs.github.com/en/code-security/dependabot)
5. [GitHub CodeQL documentation](https://docs.github.com/en/code-security/code-scanning/introduction-to-code-scanning/about-code-scanning-with-codeql)
6. [Defender for Cloud DevOps support](https://learn.microsoft.com/en-us/azure/defender-for-cloud/devops-support)
7. [GHAS integration with Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/github-advanced-security-overview)
8. [Connect Azure DevOps to Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/quickstart-onboard-devops)

### 13.2 Container and AKS security

9. [Defender container vulnerability management](https://learn.microsoft.com/en-us/azure/defender-for-cloud/agentless-vulnerability-assessment-azure)
10. [Azure Policy for Kubernetes](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/policy-for-kubernetes)
11. [Secure AKS with Azure Policy](https://learn.microsoft.com/en-us/azure/aks/use-azure-policy)
12. [AKS Key Vault CSI driver](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-driver)
13. [CSI driver identity access](https://learn.microsoft.com/en-us/azure/aks/csi-secrets-store-identity-access)
14. [Defender for Cloud workload protection training](https://learn.microsoft.com/en-us/training/modules/enable-configure-workload-protection-plans/)

### 13.3 API security

15. [API Management policy reference](https://learn.microsoft.com/en-us/azure/api-management/api-management-policies)
16. [APIM JWT validation policy](https://learn.microsoft.com/en-us/azure/api-management/validate-jwt-policy)
17. [APIM API security learning module](https://learn.microsoft.com/en-us/training/modules/implement-application-interface-security-management/)
18. [Microsoft Defender for APIs overview](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-introduction)
19. [Enable Defender for APIs on APIM](https://learn.microsoft.com/en-us/azure/api-management/protect-with-defender-for-apis)
20. [Defender for APIs deployment and billing](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-deploy)
21. [Defender for APIs support matrix](https://learn.microsoft.com/en-us/azure/defender-for-cloud/defender-for-apis-prepare)
22. [Defender for APIs FAQ](https://learn.microsoft.com/en-us/azure/defender-for-cloud/faq-defender-for-apis)

> **Reference note:** Feature support and licensing are not interchangeable across GitHub public/private repositories, Azure DevOps, Defender plans, APIM tiers and regional deployments. Verify each relevant reference for customer sizing and solution assumptions.

---

## 14. Final Security Evangelist Message

> **“Application security succeeds when every transition of software, from pull request to production API request, has a trustworthy control, a responsible owner, and measurable evidence.”**

### Architect's final solution review

- **Code:** Are static, dynamic, dependency and secret controls appropriate to each application?
- **Supply chain:** Are build identity, branch approval and artifact provenance safeguarded?
- **Containers:** Is ACR protected and eligible image assessment verified?
- **AKS:** Are admission policies tested, and runtime controls separately enabled?
- **Secrets:** Are sensitive values removed from manifests/images with supported vault access?
- **API:** Are OAuth/JWT validation, rate limits, network boundaries and monitoring correctly scoped?
- **SecOps:** Do security findings return to engineering and operational owners?
- **Governance:** Can the customer prove outcomes, exceptions, costs and residual risks?

### Portfolio statement

This guide demonstrates a **Microsoft Security Architect / SC-100 / Security Evangelist** approach to modern **DevSecOps and Application Security**, bringing together GitHub/Azure DevOps pipeline controls, GitHub security capabilities, Microsoft Defender for Cloud, Azure Container Registry, Azure Kubernetes Service, Azure Policy/Gatekeeper, Azure Key Vault CSI, Azure API Management and Defender for APIs.

**Suggested portfolio evidence:** approved training repository results, sanitized CI/CD run, image-assessment screenshot, safe AKS policy test, CSI access demonstration, APIM JWT/rate tests, API security coverage and an executive risk-reduction briefing.

---

*Educational and fictional solution architecture. Production design requires authorization, licensing and capability validation, application testing, and documented change controls.*
