# 🔐 Cryptographic & Secret Management Architecture

> **Microsoft Security Architect | SC-100 Expert Preparation | Security Evangelist Portfolio**  
> **Scope:** Azure Key Vault, Managed HSM, Azure RBAC, managed identities, encryption at rest/in transit/in use, confidential computing, SQL Always Encrypted/TDE/DDM/RLS  
> **Recommended GitHub path:** `SC100-Architecture/Cryptographic-Secret-Management/README.md`  
> **Purpose:** Technical and executive-facing security solutioning, architecture validation, SC-100 scenarios, customer workshops and GitHub evidence

> [!IMPORTANT]
> All scenarios and customer names in this document are **fictional**. Product eligibility, encryption support, key compatibility, role availability and SQL feature limits vary by platform and service. Verify requirements through the current official Microsoft Learn references before using these patterns in production. Never put real keys, recovery material, credentials or decrypted regulated data in a public repository.

---

## 📑 Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Azure Key Vault, HSM and Cryptographic Governance](#2-azure-key-vault-hsm-and-cryptographic-governance)
3. [Managed Identities and Credentialless Application Design](#3-managed-identities-and-credentialless-application-design)
4. [Encryption at Rest, in Transit and in Use](#4-encryption-at-rest-in-transit-and-in-use)
5. [SQL Data Protection Architecture](#5-sql-data-protection-architecture)
6. [Integrated Enterprise Financial Services Scenario](#6-integrated-enterprise-financial-services-scenario)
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

### 1.1 Business imperative

An enterprise must protect customer data **while stored, moving between systems and being processed**, while ensuring secret/key material is accessible only to authorized workloads and operators. Encryption strength alone does not secure data if identities are overprivileged, keys are mishandled, recovery is impossible, or sensitive SQL columns are exposed to unnecessary administrative access.

### 1.2 Architect's defense-in-depth model

| Security objective | Core control | Typical business benefit |
|---|---|---|
| Store credentials out of code | Azure Key Vault secrets, managed identity | Reduce accidental leaks |
| Govern cryptographic keys | Key Vault keys / HSM-backed keys / Managed HSM | Separate cryptographic duties |
| Limit secret operations | Key Vault data-plane Azure RBAC | Least-privilege administration |
| Protect key continuity | Rotation, soft delete, purge protection, recovery plans | Lower destructive-change risk |
| Encrypt persistent data | PMK or CMK; service-specific encryption at rest | Protect persisted information |
| Protect relevant VM host data | Encryption at host | Extend VM-specific at-rest protection |
| Protect sensitive compute | Azure Confidential Computing/TEEs | Reduce data-in-use trust exposure |
| Protect sensitive SQL columns | Always Encrypted, appropriately configured clients | Reduce DBA/cloud-operator data visibility |
| Encrypt databases at rest | Transparent Data Encryption (TDE) | Protect persisted database files |
| Limit SQL query display | Dynamic Data Masking (DDM), permissions | Reduce casual sensitive-data display |
| Segregate SQL rows by context | Row-Level Security (RLS) | Enforce server-side row access rules |

### 1.3 Key distinction for SC-100

**Authenticating an application is not the same as authorizing it to unwrap a key. Encrypting a full database is not the same as preventing its DBA from reading select columns. Masking a field is not encryption.**

### 1.4 Solutioning formula

**Regulatory/data requirement → Threat model → Identity boundary → Key custody → Encryption state → Recovery → Logging → Evidence → Operational ownership**

### 1.5 Evangelist opening

> “A usable encryption architecture is not just a key in a vault. It is a deliberately separated system of identities, permissions, cryptographic operations, rotation, recoverability and verified access to sensitive data.”

---

## 2. Azure Key Vault, HSM and Cryptographic Governance

### 2.1 Key evangelist notes

**Azure Key Vault** stores and manages **secrets**, **cryptographic keys** and **certificates**; keys can be software-protected or HSM-protected depending on service tier/type, while **Azure Key Vault Managed HSM** is the dedicated HSM service for applicable key use cases. Do not confuse a **secret value** with a non-exportable cryptographic **key** or a **certificate lifecycle** record.

Reference: [Key Vault security and key types](https://learn.microsoft.com/en-us/azure/key-vault/keys/secure-keys).

### 2.2 Asset taxonomy

| Object | Example | Recommended governance |
|---|---|---|
| Secret | Third-party API password, connection credential | Minimize usage, rotate, restrict read, audit |
| Key | RSA key for encryption/signing/wrapping | Constrain crypto operations, rotate, recover |
| Certificate | TLS or application-authentication certificate | Renewal awareness, access controls, deployment ownership |
| Customer-managed key | External key used by supported Azure storage/database service | Assure key-store reachability and continuity |
| HSM-backed key | Hardware-protected key | Confirm required assurance and key operations |

### 2.3 Key Vault authorization: RBAC versus access policies

**Architect recommendation:** Prefer **Azure RBAC** for Key Vault's data plane over legacy Access Policies. The control plane manages the vault resource; the data plane accesses the contained objects. Azure RBAC centralizes and separates access decisions. Microsoft documents Azure RBAC as the recommended and, for new vaults with API version **2026-02-01**, default control model. [Official comparison](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy).

| Area | Azure RBAC model | Legacy access policy model |
|---|---|---|
| Permission management | Azure role assignments | Vault-specific access policies |
| Boundary | Resource and available data-plane roles | Native key/secret/certificate operations |
| Risk | Mis-scoping high-power role assignments | Contributors with vault write rights may self-grant data access |
| Preferred deployment | New secure vaults and planned migration | Legacy compatibility only when justified |

**Common roles to assess:** Key Vault Secrets User, Key Vault Crypto User, Key Vault Crypto Service Encryption User, Key Vault Certificates Officer and possession-sensitive administrator/purge roles. Grant only the needed operations and scope; not every role grants data-plane read of secret values.

### 2.4 Customer scenario: overly privileged vault administrators

**Scenario:** Application developers have Contributor on a production resource group and a legacy Key Vault Access Policy model that may let them change object access rights.

**Risk:** Management-plane permissions might be leveraged to gain unauthorized access to sensitive application secrets.

**Solution architecture:**

1. Inventory vaults, authorization model, dependent applications and current assignments.
2. Separate platform administrators, key custodians and application secret consumers.
3. Plan migration to Azure RBAC with **role-equivalence review**.
4. Stage permissions and validate each workload's access before changing the model.
5. Restrict role-assignment administration, govern with PIM when appropriate.
6. Protect access with network controls, logs and recovery settings.

**Validation:** Approved app reads only its secret; another app and unapproved operator are denied. Verify that production services do not break during authorization model changes.

**Evangelist sound bite:** “The safest vault is not the one with the most locks, but the one whose access paths are deliberately minimal and continuously reviewed.”

### 2.5 Software keys, HSM keys and Managed HSM selection

| Option | General design fit | Architect concern |
|---|---|---|
| Key Vault software-protected keys | Standard application cryptographic operations | Control access and rotation without overengineering |
| Key Vault HSM-backed keys | Higher assurance requiring hardware-backed cryptographic material | Supported tier, algorithms and cost |
| Managed HSM | Dedicated HSM-backed key-management scenario | Specialized RBAC/local roles, cost, recovery and operations |

> [!CAUTION]
> Azure Key Vault **vault RBAC does not automatically define the Managed HSM authorization model**. Review the separate Managed HSM access-control guidance. HSM-backed does not automatically mean every cryptographic operation or service integration is supported.

### 2.6 Network, resilience and key lifecycle governance

- Separate dev/test/prod vaults and application ownership boundaries as appropriate.
- Restrict public network exposure and authorize private connectivity where applicable.
- Enable diagnostic logging, activity monitoring, alerts and retention controls.
- Configure soft delete and purge protection according to service and dependency requirements.
- Define key creation, import, rotation, expiration, revocation, recovery and retirement procedures.
- Record key version references and downstream service compatibility before rotation.
- Back up/recover keys using approved methods and protect recovery material.
- Avoid unnecessary per-object role assignments that become unmanageable.

**Important:** Key deletion or lost key availability can cause **data unavailability even if ciphertext remains intact**. A CMK design needs tested key-availability and recovery procedures.

### 2.7 Scenario: accidental CMK deletion

**Scenario:** Someone with excessive vault privilege deletes a key needed by a regulated storage application.

**Solution:** Use appropriate vault soft-delete and purge-protection configuration, tightly controlled purge rights, alerts and documented recovery steps. Test a **nonproduction** key recovery scenario, and validate service availability at each step.

### 2.8 Implementation checklist

- [ ] Classify all secrets, certificates and corporate/key usage requirements.
- [ ] Select standard Key Vault, HSM-backed key or Managed HSM scope.
- [ ] Choose Azure RBAC for eligible vault authorization and govern migration from legacy policies.
- [ ] Separate infrastructure management and object access duties.
- [ ] Create scope-restricted roles for app identities and administrators.
- [ ] Evaluate private networking, firewall and approved endpoints.
- [ ] Configure appropriate soft delete, purge protection and recovery operations.
- [ ] Define rotation, expiry alerts, logging and evidence requirements.
- [ ] Validate authorized and unauthorized access outcomes.

---

## 3. Managed Identities and Credentialless Application Design

### 3.1 Key evangelist notes

**Managed identities** let eligible Azure resources obtain Microsoft Entra access tokens without developers managing credential secrets. They reduce credential storage, but permissions still need deliberate authorization at target resources. See [official managed identity overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview).

### 3.2 System-assigned versus user-assigned managed identity

| Feature | System-assigned | User-assigned |
|---|---|---|
| Creation | Enabled on an eligible Azure resource | Created as a standalone Azure resource |
| Lifecycle | Created/deleted with parent resource | Independent; explicitly managed/deleted |
| Resource sharing | One Azure resource | Can be associated with multiple supported resources |
| Role preassignment | Identity normally appears with resource | Can be preauthorized before workload deployment |
| Attractive use | Dedicated unique permissions, straightforward lifecycle | Shared app permission pattern, repeatable deployment |
| Tradeoff | Identity and role assignment tied to resource creation | Sharing can increase blast radius if not carefully scoped |

### 3.3 Identity selection decision tree

1. Does the Azure hosting service support a managed identity?
2. Is the workload bound to one resource and should its identity disappear with it? Consider **system-assigned**.
3. Must identity/permissions exist ahead of resource deployment or span several identical workloads? Consider **user-assigned**.
4. What exact **target-service data-plane role** does it need?
5. Does it need to access one secret/key or multiple objects with shared purpose?
6. Will workload lifetime, failover and scaling change identity scope?
7. Can retrieval, authorization failures, revocation and telemetry be demonstrated?

### 3.4 Customer scenario: hardcoded credentials in web apps

**Scenario:** Several Azure App Service applications embed a shared database connection secret in deployment settings.

**Risk:** Secret leakage during development, weak rotation and a common compromise blast radius.

**Solution architecture:**

- Prefer native **Microsoft Entra token-based access** to a compatible database when supported.
- Assign a system-assigned identity to independently managed apps, or a narrowly scoped user-assigned identity when shared lifecycle/permission requirements justify it.
- Authorize only required operations on the destination resource.
- Where a third-party system *requires* a password, store that credential in Key Vault rather than code; use managed identity solely to retrieve it.
- Rotate/revoke the previous secret, remove it from source, and review exposure.

**Validation:** Authorized app works with no developer-managed password; unassigned app fails; logs show the expected identity and access operation.

### 3.5 Caveats

- Managed identity is an **authentication mechanism**, not blanket authorization.
- User-assigned identity reuse should not cause unrelated services to share broad permissions.
- Replacing application passwords does not remove the need to secure application code, tokens, network flows and audit logs.
- AKS workload identity and CSI-mounted Key Vault secret workflows require separately validated cluster and service prerequisites.

### 3.6 Implementation checklist

- [ ] Inventory hardcoded secrets and token-authentication opportunities.
- [ ] Select eligible hosting platforms and identity type.
- [ ] Enable identity and capture non-sensitive principal metadata.
- [ ] Grant least-privileged target RBAC/SQL permissions.
- [ ] Modify app SDK/configuration to use supported token auth.
- [ ] Remove, rotate and revoke previous credentials.
- [ ] Test successful and denied identity operations.
- [ ] Validate scaling, identity rotation/lifecycle, rollback and revocation.
- [ ] Review login and target-resource audit evidence.

**Evangelist talk track:** “We eliminate passwords from app configuration whenever the target can trust Microsoft Entra tokens. Where it cannot, we still control the residual secret centrally in Key Vault.”

---

## 4. Encryption at Rest, in Transit and in Use

### 4.1 Security states

| State | Typical threat | Architecture pattern |
|---|---|---|
| At rest | Exfiltrated physical/cloud storage media or data copies | Service-side encryption, PMK/CMK, key governance |
| In transit | Interception or impersonation on network paths | TLS, certificate lifecycle and service authentication |
| In use | Unauthorized access to memory while code processes plaintext | Confidential computing / eligible TEE workloads |

**Exam prompt:** Do not confuse encryption in use with disk encryption or Always Encrypted's non-enclave query behavior. Evaluate the actual trust boundary.

### 4.2 PMK versus CMK

| Dimension | Platform-managed key (PMK) | Customer-managed key (CMK) |
|---|---|---|
| Key custody | Platform controls relevant key management | Customer controls applicable key in Key Vault or Managed HSM |
| Deployment | Simpler default encrypted-at-rest model | Additional identity, key storage, roles and recovery dependencies |
| Rotation operations | Platform-managed lifecycle | Must design customer key lifecycle and service integration |
| Main benefit | Lower operational overhead | Additional governance and key-control requirements |
| Primary risk | Less direct customer key control | Accidental revoke/purge or key access failure can disrupt service |
| Selection criterion | Standard requirement satisfied by platform controls | Compliance, customer-control or separation requirement warrants complexity |

**Important technical nuance:** In many services, a CMK acts as a **key-encryption/wrapping key** controlling the service's data encryption key; this is not necessarily direct encryption of every byte with the CMK.

### 4.3 Azure managed disks and encryption at host

**Scenario:** A bank wants Azure VMs with protection of host-associated caches/temporary data as well as standard persistent OS/data disk encryption.

**Solution:** Review VM SKU and disk constraints and evaluate **encryption at host**. Distinguish it from server-side storage encryption and from guest-based Azure Disk Encryption. Encryption at host applies a host encryption path to eligible VM data and can protect applicable temporary disks and disk caches. See [Azure managed disk encryption](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption).

**Validation:** Collect VM host encryption setting, disk encryption model, key configuration, service prerequisites and supported disallowed combinations. Do not assume every VM/disk can use all encryption modes together.

### 4.4 CMK for Azure Storage example

**Scenario:** A regulated storage account requires customer control over an encryption key.

**Architect pattern:**

1. Create an appropriate Key Vault/Managed HSM key and define owners.
2. Enable required deletion recovery protections.
3. Select compatible system- or user-assigned managed identity for the storage service.
4. Grant the key operations required by the storage integration, with proper scope.
5. Configure CMK in the service and monitor effective state.
6. Test key rotation, identity access changes and **non-destructive** recovery procedures.

**Caution:** Misconfiguration of CMK access may make the data service unavailable. Plan change windows, monitoring and rollback before altering production key access.

### 4.5 Confidential Computing: encryption in use

**Key notes:** Azure Confidential Computing uses hardware-based **Trusted Execution Environments (TEEs)** to help protect code and data while processing. Options include properly supported confidential VMs and enclave-based models, with different application and infrastructure constraints. See [TEE documentation](https://learn.microsoft.com/en-us/azure/confidential-computing/trusted-execution-environment).

**Scenario:** Two organizations process confidential risk scores in a cloud environment but want to reduce trust in the underlying compute operator.

**Solution approach:** Select a supported confidential computing model, confirm workload compatibility and attestation needs, define encryption/key release controls and test behavior under the intended trust model.

**Architect caution:** A TEE protects within a specific boundary. It does not protect data deliberately exposed by the application, an authorized endpoint, an inadequately controlled key store or insecure output channels.

### 4.6 Encryption in transit

- Require appropriate TLS and current certificate practices for app/API/network routes.
- Validate server certificates, trust roots and supported protocol versions.
- Use mutual TLS where the business case requires client certificate identity.
- Govern certificate issuance, renewal, ownership and revocation.
- Separate network confidentiality from application/data authorization.

### 4.7 Implementation checklist

- [ ] Map data states for each business workload.
- [ ] Classify the need for PMK, CMK or HSM-backed key protection.
- [ ] Confirm the selected service and key type support the intended integration.
- [ ] Plan key access, rotation, deletion protection and recovery.
- [ ] Validate encryption-at-host eligibility on relevant VMs.
- [ ] Confirm TLS and certificate lifecycle for data in transit.
- [ ] Evaluate confidential computing only for workloads with qualifying trust needs.
- [ ] Test the real enforcement and recovery controls, not just a portal setting.

---

## 5. SQL Data Protection Architecture

### 5.1 Core architecture note

**Always Encrypted, TDE, Dynamic Data Masking and Row-Level Security solve different problems** and can be combined selectively by product compatibility and design requirements.

| Technology | Core mechanism | Main protection | What it does **not** do |
|---|---|---|---|
| Always Encrypted | Client-side encryption of selected columns | Keep plaintext/keys outside SQL engine under normal model | Not full DB encryption; queries constrained |
| TDE | Transparent encryption of database data/log files at rest | Persisted database, backups under supported model | Does not shield selected SQL results from authorized DB readers |
| Dynamic Data Masking | Query-result display masking for applicable users | Limit incidental data exposure in result sets | **Not encryption or robust prevention of privileged data inference** |
| Row-Level Security | Engine-enforced predicate-based row filtering/control | Isolate tenant/user-specific rows | Does not encrypt rows or solve all privileged administration concerns |

### 5.2 Always Encrypted (AE)

**Key notes:** Supported clients use an Always Encrypted-capable driver to encrypt sensitive values before they reach the database engine and decrypt authorized results client-side. It uses **column encryption keys (CEKs)** and **column master keys (CMKs)**. CMK key material is managed outside the database engine; do not confuse this SQL column master key with a service-level storage CMK. [Official guidance](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine).

**Scenario:** A bank must protect account identifiers so routine SQL admins can administer the database without seeing plaintext values.

**Solution:** Encrypt selected columns using AE-compatible driver and well-controlled CMK provider, test application query changes and separate DBA responsibilities from application/key access.

**Design considerations:**

- Determine deterministic versus randomized encryption according to security and query needs.
- Test equality searches and unsupported expressions against actual application requirements.
- Confirm driver support, column metadata and operational key rotation.
- Consider supported **Always Encrypted with secure enclaves** for richer confidential queries when required.
- Verify database backup/recovery and app deployment processes with encrypted columns.

**Evangelist sound bite:** “TDE protects the database files; Always Encrypted changes who can see the plaintext while performing database administration.”

### 5.3 Transparent Data Encryption (TDE)

**Scenario:** Financial customer requires database-at-rest protection and a defined key-rotation/restore model.

**Architect:** Confirm TDE availability and defaults for the SQL offering, assess service-managed versus customer-managed TDE protectors where supported, and document backup, failover, restore and key availability requirements.

**Limitation:** A database administrator or authorized SQL query context can still retrieve plaintext through the database engine according to permissions. Therefore, TDE is not the correct standalone solution for “DBA must never see sensitive customer columns.”

### 5.4 Dynamic Data Masking (DDM)

**Scenario:** Customer service staff should only see a masked portion of sensitive contact details.

**Architect:** Apply DDM for a controlled display experience in supported scenarios, paired with appropriate SQL access controls and application authorization.

**Limitation:** DDM does not cryptographically secure raw values. Privileged users and query techniques may reveal sensitive data depending on permissions and implementation. Use stronger column protection when confidentiality from database operators is required.

### 5.5 Row-Level Security (RLS)

**Scenario:** A single database stores branches' customer records, but each branch employee must only query their approved records.

**Architect pattern:** Define row filtering predicates and security policies based on trusted user/tenant context, use least-privilege authentication and thoroughly test cross-tenant/branch boundaries. Avoid relying on client-side filtering alone.

**Limitation:** RLS is access control, not encryption. A broadly privileged and incorrectly authorized identity can defeat the intended business segmentation.

### 5.6 Combined design: financial database

| Requirement | Recommended candidate | Additional assurance |
|---|---|---|
| Encrypt database files | TDE | Backups/key custody and restore testing |
| Hide designated columns from DBA | Always Encrypted | Client/CMK authorization and query compatibility |
| Mask contact details for junior agents | DDM | Application authorization and least privilege |
| Separate branch/tenant records | RLS | Policy predicate tests and audited context |
| Protect especially sensitive in-memory query operations | AE with supported secure enclave where justified | Enclave support/attestation and risk review |

### 5.7 SQL validation test cases

- [ ] Authorized application retrieves selected AE-protected column values through supported client.
- [ ] DBA without AE client/key access sees ciphertext rather than plaintext.
- [ ] TDE encryption state and dependent key availability are documented.
- [ ] DDM displays expected masked values only for appropriately restricted users.
- [ ] RLS prevents one test tenant/branch identity from seeing another's rows.
- [ ] Adverse tests for misassigned roles or query behavior are performed in nonproduction.
- [ ] Restore and service continuity are validated against correct protector/key dependencies.

### 5.8 Architecture pitfalls

- Confusing SQL **column master key** with Azure Storage CMK terminology.
- Treating DDM as encryption.
- Treating TDE as prohibiting DBA queries.
- Making RLS predicates depend on untrusted client-supplied context.
- Selecting AE before assessing application search/filter requirements.
- Rotating or deleting key dependencies without a tested restore plan.

---

## 6. Integrated Enterprise Financial Services Scenario

> **Fictional case study:** Contoso Meridian Bank operates Azure App Service transaction APIs, encrypted Azure Storage, finance SQL databases and selected high-sensitivity analytics workloads. A security review finds embedded credentials, a legacy vault Access Policy model, unclear CMK ownership and unrestricted DBA visibility into some customer fields.

### 6.1 Current-state finding to business impact

| Finding | Business risk | Target architecture |
|---|---|---|
| Hardcoded application key | Credential compromise | Managed identity or vault-backed secret use |
| Legacy vault access policies | Privilege escalation | Data-plane Azure RBAC with role separation |
| Missing key recovery practices | Data unavailability | Soft delete, purge protection, restore procedure |
| PMK used where customer custody mandated | Governance gap | Approved CMK support/design |
| Sensitive customer columns DBA-readable | Confidential-data disclosure | Always Encrypted where compatible |
| Customer service sees excessive fields | Least-privilege issue | DDM and application permissions |
| Branch users see cross-branch data | Tenant data separation risk | Tested SQL RLS |
| Sensitive in-memory workload | Operator trust exposure | Eligible confidential computing/TEE |

### 6.2 Target-state controls

1. Inventory critical data, keys, vault objects and dependent services.
2. Standardize appropriate Key Vault RBAC, environment separation and network restrictions.
3. Replace in-code Azure credentials with correct managed identities.
4. Use vault secret fallback only for dependencies that cannot use tokens.
5. Map Azure Storage/managed disk requirements to PMK/CMK/encryption-at-host.
6. Introduce supported confidential compute only where threat model warrants it.
7. Assign SQL AE to selected sensitive columns, TDE for at-rest, DDM for display and RLS for branch isolation.
8. Define SOC logs, key-alert dashboards, emergency response and periodic access reviews.

### 6.3 Phased delivery plan (illustrative)

**Phase 1: Discovery and control selection**

- Determine critical secrets and keys, target compute/database services and regulations.
- Identify role, network and recovery gaps.
- Approve threat model and cryptographic selection criteria.

**Phase 2: Vault and identity governance**

- Pilot RBAC changes on nonproduction vaults.
- Migrate one app to managed identity and test revocation.
- Implement key retention, rotation, monitoring and incident workflows.

**Phase 3: Data protection**

- Confirm PMK versus CMK designs and service compatibility.
- Test encryption at host/confidential computing for eligible workloads.
- Introduce SQL AE, DDM and RLS on sample data with app owner validation.

**Phase 4: Evidence and operationalization**

- Validate failure/recovery and least-privilege test cases.
- Document key custody, backups, ownership and cost.
- Approve handover to engineering and SOC teams.

### 6.4 Acceptance criteria

- [ ] No hardcoded production credentials remain in scoped application configuration/code.
- [ ] All selected apps use approved managed identities or secure vault retrieval.
- [ ] Vault RBAC demonstrates intentional least privileged outcomes.
- [ ] Relevant protected resources use the approved encryption model.
- [ ] CMK access failure and recovery procedures are documented and safely tested.
- [ ] SQL AE, TDE, DDM and RLS produce different, verifiable expected outcomes.
- [ ] Data-in-use workloads have justified TEE candidates and validation plans.
- [ ] Key/event logs, role reviews, exceptions and annual cost assumptions are assigned.

---

## 7. Security Architect Master Implementation Checklist

### 7.1 Discovery

- [ ] Identify business-critical datasets and confidentiality requirements.
- [ ] Record cloud services, vaults, managed identities and database engines.
- [ ] Build trust boundary and administrative plane diagrams.
- [ ] Establish key custodians, app owners, audit and SOC teams.
- [ ] Review license/region/service prerequisites and commercials.

### 7.2 Vault/HSM controls

- [ ] Choose Key Vault software, HSM-backed or Managed HSM keys deliberately.
- [ ] Enforce recommended RBAC model on eligible vaults.
- [ ] Separate management-plane and data-plane permissions.
- [ ] Apply appropriate Key Vault network restrictions.
- [ ] Enable required recovery and purge-protection settings.
- [ ] Set rotation, expiration and alert lifecycle.
- [ ] Verify audit logs and failed/approved object operations.

### 7.3 Managed identities

- [ ] Prefer token-based access over client secrets where supported.
- [ ] Select system-assigned versus user-assigned by lifecycle and blast radius.
- [ ] Authorize specific destination data-plane operations.
- [ ] Revoke old hardcoded credentials and audit exposure.
- [ ] Verify authorization failures on unapproved workloads.

### 7.4 Encryption models

- [ ] Define PMK versus CMK selection in an architecture decision record.
- [ ] Document key wrap/unwrap and access paths for CMK.
- [ ] Validate encryption at host on intended VM/disk SKU.
- [ ] Validate TLS and certificate lifecycle.
- [ ] Check confidential VMs/enclave availability and attestation model.
- [ ] Design key availability, outage and restoration steps.

### 7.5 SQL controls

- [ ] Confirm product compatibility for Always Encrypted/TDE/DDM/RLS.
- [ ] Select sensitive columns and AE client driver support.
- [ ] Separate Column Encryption Key/Column Master Key with approved custody.
- [ ] Test SQL query changes for AE.
- [ ] Verify TDE protecting appropriate at-rest data.
- [ ] Test DDM against help-desk and audit roles.
- [ ] Test RLS boundary using distinct tenant/branch test accounts.
- [ ] Document secure enclave support if richer AE queries required.

### 7.6 Operational handover

- [ ] Record recovery owners and emergency procedures.
- [ ] Create evidence screenshots with no real sensitive values.
- [ ] Capture successful and denied identity/key tests.
- [ ] Review exceptions, risk register and estimated cost.
- [ ] Obtain application/security governance sign-off.

---

## 8. Security Evangelist Playbook

### 8.1 Boardroom narrative

**Opening:** “Our regulated data is not protected simply because the database says ‘encrypted.’ We need to establish who holds the keys, who can request access, what happens during a key outage, and whether administrators can see plaintext they should never need.”

**Message 1: Eliminate exposed credentials**  
“Managed identities reduce the need for passwords embedded in applications.”

**Message 2: Separate custody and administration**  
“Key Vault RBAC constrains who operates the vault and who can use confidentiality-sensitive objects.”

**Message 3: Protect all data states**  
“Encryption-at-rest models, TLS and confidential computing address different threat boundaries.”

**Message 4: Apply SQL protection correctly**  
“Use encryption, masking and row filtering for the distinct problems each one solves.”

### 8.2 Customer discovery questions

**Business requirements**

- Which data categories require customer-controlled cryptography?
- Must DBAs or cloud operators be prevented from viewing particular columns?
- What is the maximum acceptable data-unavailability risk due to lost keys?
- Are regulatory requirements about key custody, HSM assurance or encryption state explicit?

**Technical architecture**

- Which Azure resources and third-party apps currently use secret strings?
- Who holds Owner/User Access Administrator and object-data permissions?
- Are any key vaults still on legacy access policies?
- Which services support managed identity and direct Entra token authentication?
- Which storage accounts/disks use PMK or CMK today?
- Is there a special use case for protected in-memory computation?
- Which SQL applications can support Always Encrypted drivers and query constraints?

**Operations and commercials**

- Who manages key rotation, certificate expiry and purge rights?
- Are there tested key recoveries and database restores?
- What are HSM, vault operations, CMK and confidential VM costs?
- Can SOC and application owners correlate access errors to recovery actions?

### 8.3 Demonstration plan: Key Vault and identity

1. Create a nonproduction vault with RBAC model and no production values.
2. Show a test secret/key and separate data-plane roles.
3. Demonstrate one approved managed identity's access.
4. Demonstrate denied access from an unrelated identity.
5. Review logs, expiration/rotation and documented recovery settings.

### 8.4 Demonstration plan: encryption states

1. Compare a test storage resource under PMK and a suitable CMK design.
2. Show applicable encryption-at-host setting for an eligible test VM.
3. Illustrate a confidential VM/TEE trust model with vendor documentation or safe lab evidence.
4. Explain which risks encryption cannot solve without identity and recovery controls.

### 8.5 Demonstration plan: SQL

1. Use synthetic non-sensitive account numbers in all tables.
2. Show TDE state on a supported database.
3. Query a designated AE field with a supported client/key; compare with an unauthorized administrative context.
4. Show DDM masks for a restricted user, with permissions differentiated.
5. Show RLS returning only authorized branch/tenant rows.
6. Capture redacted output and record limitations for each control.

### 8.6 Three reusable speaking notes

**30-second pitch:** “Azure Key Vault governs secrets and cryptographic objects, while managed identities remove credentials from many cloud application connections. Encryption-at-rest and confidential computing protect different data states, and SQL adds controls to prevent unnecessary column and row access. A complete design includes identity, separation of duties, recovery and measurable validation.”

**Technical pitch:** “We separate vault control-plane roles from object operations, choose managed identity by lifecycle, map PMK/CMK to service requirements, and test TDE versus Always Encrypted rather than treating every encryption control as equivalent. DDM and RLS are additional data access controls, not substitutes for cryptography.”

**CISO pitch:** “The critical question is not ‘Are we encrypted?’ It is ‘Can authorized systems keep operating while unauthorized people, including highly privileged operators, are prevented from seeing or manipulating protected information?’”

### 8.7 Executive FAQ

**Q: Does a managed identity automatically access every Azure resource?**  
**A:** No. It identifies the workload; the destination still requires appropriate authorization.

**Q: Is CMK always more secure than PMK?**  
**A:** It gives extra customer key control with additional governance and availability responsibilities. Select it for a defined requirement.

**Q: Does TDE hide credit-card information from DBAs?**  
**A:** Not while querying with the appropriate database permissions. Always Encrypted is intended for applicable sensitive column protections.

**Q: Does DDM encrypt sensitive fields?**  
**A:** No. It alters presentation in query results for affected users.

**Q: Can a Key Vault owner lose access to important data?**  
**A:** Yes, especially through key unavailability or destructive key lifecycle errors. Recovery processes are part of the security design.

---

## 9. Security KPIs, Testing and Evidence

### 9.1 Suggested metrics

| KPI | Measurement | Evidence |
|---|---|---|
| Hardcoded credential remediation | Confirmed leaked/embedded credentials removed / in-scope findings | Code and configuration review |
| Managed identity coverage | Eligible apps using appropriate identity / apps eligible | Identity and resource inventory |
| Vault privilege review | Approved roles vs current vault and HSM assignments | RBAC export |
| Key rotation outcome | Keys meeting approved policy with validated consumers | Rotation/audit events |
| Key recovery capability | Safe successful tests / planned tests | Recovery exercise report |
| CMK dependency inventory | Documented dependent resources / CMK-enabled resources | Encryption register |
| Secret/certificate expiry alerts | Objects with configured coverage / in-scope expiring objects | Alert configuration |
| Encryption-at-rest coverage | Eligible assets with correct model / scoped assets | Asset configuration review |
| Sensitive column protection | Approved sensitive columns with intended control | SQL schema/test evidence |
| Tenant row isolation success | Passed negative and positive RLS test cases | SQL test report |
| Unexpected authorization denials | Open access configuration incidents | Vault target logging and incident tracker |
| Accepted risk exceptions | In-scope exceptions with owner/review date | Risk register |

### 9.2 Validation matrix

| Test | Safe approach | Expected evidence |
|---|---|---|
| Key Vault RBAC | Authorized and unauthorized test identities | Correct data-plane allow/deny |
| Managed identity | Token-authenticated app accesses only approved resource | Role and operation result |
| Rotation | Test nonproduction key update with dependent app | Successful continuity or controlled rollback |
| Soft delete | Delete/recover disposable test object under documented controls | Successful authorized recovery |
| Storage CMK | Check protected resource and vault key access | Config state and operational logs |
| Encryption at host | Verify supported VM setting | VM/disk state |
| Confidential computing | Review supported TEE and attestation proof if enabled | Architecture/attestation notes |
| Always Encrypted | Compare authorized app to unprivileged DBA view | Plaintext authorized, ciphertext otherwise |
| TDE | Verify at-rest state | Database encryption state |
| DDM | Compare user display privileges | Correct masks |
| RLS | Cross-tenant test identities | No unauthorized rows |

### 9.3 Evidence and screenshot placeholders

- [ ] `EVIDENCE-01`: Vault and HSM architecture.
- [ ] `EVIDENCE-02`: Vault data-plane Azure RBAC model.
- [ ] `EVIDENCE-03`: Approved and denied object access.
- [ ] `EVIDENCE-04`: Managed identity assignment and target role.
- [ ] `EVIDENCE-05`: Successful credentialless app authentication.
- [ ] `EVIDENCE-06`: Key runtime/rotation settings, redacted.
- [ ] `EVIDENCE-07`: Soft-delete and purge-protection controls.
- [ ] `EVIDENCE-08`: Storage PMK versus CMK comparison.
- [ ] `EVIDENCE-09`: Managed disk/host encryption evidence.
- [ ] `EVIDENCE-10`: Confidential compute support decision.
- [ ] `EVIDENCE-11`: SQL Always Encrypted synthetic demo.
- [ ] `EVIDENCE-12`: SQL TDE state.
- [ ] `EVIDENCE-13`: SQL DDM synthetic demo.
- [ ] `EVIDENCE-14`: SQL RLS cross-branch authorization test.
- [ ] `EVIDENCE-15`: Recovery tabletop and controlled restoration.
- [ ] `EVIDENCE-16`: Executive risk, cost and compliance summary.

> **Public GitHub safety:** Do not publish vault URLs tied to real customers, credential payloads, key material, production certificates, recovery files, database connection details or plaintext sensitive records.

---

## 10. 30 Architecture Deliverables

| # | Deliverable | Purpose |
|---|---|---|
| 01 | Executive crypto strategy | Set goals and outcomes |
| 02 | Data classification and protection map | Define sensitivity |
| 03 | Asset/secret/key inventory | Establish scope |
| 04 | Cryptographic threat model | Analyze boundaries |
| 05 | Key custody and ownership RACI | Assign responsibility |
| 06 | Azure Key Vault reference design | Establish vault topology |
| 07 | HSM/Managed HSM selection | Validate assurance |
| 08 | Vault authorization model | Control data plane |
| 09 | Least-privilege RBAC matrix | Constrain operators |
| 10 | Vault network architecture | Reduce exposure |
| 11 | Secret inventory and migration plan | Remove embedding |
| 12 | Certificate lifecycle policy | Avoid expiration incidents |
| 13 | Key rotation and versioning standard | Govern cryptographic change |
| 14 | Recovery, soft-delete and purge design | Protect availability |
| 15 | Managed identity selection matrix | Plan identity lifecycles |
| 16 | App-to-key authentication flow | Define service authorization |
| 17 | Credentialless app integration plan | Implement token auth |
| 18 | PMK versus CMK choice record | Justify custody |
| 19 | Azure Storage CMK design | Protect customer storage |
| 20 | VM encryption-at-host design | Protect eligible VM data |
| 21 | Data-in-transit/certificate plan | Establish secure channels |
| 22 | Confidential computing threat model | Protect data in use |
| 23 | Confidential VM/enclave feasibility assessment | Check workload fit |
| 24 | SQL TDE protection design | Cover persisted databases |
| 25 | SQL Always Encrypted design | Protect sensitive columns |
| 26 | SQL DDM and RLS policy design | Govern row/display access |
| 27 | Security test and evidence pack | Prove outcomes |
| 28 | Exception and incident response playbook | Manage risk |
| 29 | Key/HSM/crypto licensing TCO assumptions | Quantify cost |
| 30 | Security Evangelist briefing | Explain business benefit |

---

## 11. SC-100 Scenario-Based Interpretation

### 11.1 Decision patterns

| Exam-style requirement | Appropriate design | Common misconception |
|---|---|---|
| Centrally store app passwords, keys and certificates | Azure Key Vault appropriate object types | Treat everything as a secret string |
| Avoid developer-managed app credentials | Managed identity where supported | Identity equals blanket authorization |
| Resource identity removed with resource | System-assigned managed identity | User-assigned must always be used |
| Shared authorized identity pre-created for several services | Carefully scoped user-assigned identity | Sharing implies unlimited scope |
| Restrict vault secret access | Key Vault **data-plane RBAC** | Subscription reader can read secret values |
| Strong HSM-backed encryption key assurance | Appropriate HSM-backed key or Managed HSM | Standard software-protected key is identical |
| Customer controls Azure Storage encryption key | CMK in supported Key Vault/Managed HSM | CMK directly encrypts every block itself |
| Protect supported VM temp disks and caches | Encryption at host | Assume SSE and host encryption interchangeable |
| Protect plaintext in memory from operator context | Confidential computing/TEE | TDE addresses memory confidentiality |
| Prevent DBA from viewing sensitive columns | Always Encrypted with approved client/key control | TDE provides the same boundary |
| Encrypt database files at rest | TDE | TDE blocks privileged SQL queries |
| Obfuscate query display for low-privileged users | DDM | DDM is encryption |
| Enforce branch/tenant row separation | RLS predicates | RLS encrypts stored rows |

### 11.2 Scenario A: A customer wants control over encryption keys

**Model answer:** Define exact requirement for PMK versus CMK, confirm supported resource/key store, provide least-privilege identity for service cryptographic operations, enable key recovery protection and validate application continuity under key rotation and failure.

### 11.3 Scenario B: A secret embedded in deployment code

**Model answer:** Replace the credential with managed identity direct authentication where supported; otherwise control it through Key Vault. Rotate existing exposed credential, minimize authorization, validate negative/positive access and audit.

### 11.4 Scenario C: Database operators must not see national IDs

**Model answer:** Use Always Encrypted on sensitive columns with supported client driver and separate key custody. Test query compatibility. TDE alone encrypts data at rest but does not enforce this DBA confidentiality separation.

### 11.5 Scenario D: Tenant-specific records

**Model answer:** Use SQL RLS policy predicates with trusted identity context for row filtering. Add TDE or Always Encrypted separately for encryption requirements; use DDM only when display masking is appropriate.

### 11.6 Scenario E: Confidential regulated compute

**Model answer:** Evaluate appropriate Azure Confidential Computing/TEE option and attestation requirements, while separately securing input/output, keys and the app/identity surface.

### 11.7 Memory anchors

- **Vault:** objects and permissions; **Managed HSM:** dedicated HSM key governance.
- **RBAC:** preferred object authorization; **Access Policies:** legacy risk to assess.
- **System identity:** one resource lifecycle; **user identity:** independent and reusable.
- **PMK:** platform custody; **CMK:** customer key control plus operational obligations.
- **At rest:** storage encryption; **in transit:** TLS; **in use:** TEE.
- **AE:** client-controlled sensitive columns; **TDE:** database files; **DDM:** masking; **RLS:** rows.

---

## 12. Four Mermaid Architecture and Process Diagrams

### 12.1 Key Vault, identity and application architecture

```mermaid
flowchart TB
  APP[Azure App Service or VM Application] --> ID[System or User Assigned Managed Identity]
  ID --> ENTRA[Microsoft Entra Token]
  ENTRA --> RBAC[Approved Target Data Plane Authorization]
  RBAC --> VAULT[Azure Key Vault]
  VAULT --> S[Secrets]
  VAULT --> K[Cryptographic Keys]
  VAULT --> C[Certificates]
  VAULT --> AUDIT[Auditing and Alerting]
  ADMIN[Privileged Key Custodian] --> GOV[Least Privilege and PIM Governance]
  GOV --> VAULT
```

### 12.2 Data-state encryption reference model

```mermaid
flowchart LR
  DATA[Business Data] --> REST[At Rest Protection]
  DATA --> TRANSIT[In Transit Protection]
  DATA --> USE[In Use Protection]
  REST --> PMK[Platform Managed Key]
  REST --> CMK[Customer Managed Key via Vault or HSM]
  REST --> HOST[Eligible Encryption At Host]
  TRANSIT --> TLS[TLS and Certificates]
  USE --> TEE[Confidential Computing TEE]
  CMK --> RECOVERY[Rotation and Recovery Governance]
  PMK --> REVIEW[Security Control Review]
  TLS --> REVIEW
  TEE --> REVIEW
```

### 12.3 SQL data protection decisions

```mermaid
flowchart TD
  REQ[SQL Data Security Requirement] --> Q{Required Boundary}
  Q -->|Database Files At Rest| TDE[Transparent Data Encryption]
  Q -->|Sensitive Column Not DBA Visible| AE[Always Encrypted]
  Q -->|Masked Results For Selected Users| DDM[Dynamic Data Masking]
  Q -->|Tenant or Branch Row Isolation| RLS[Row Level Security]
  AE --> CMK[External Column Master Key Custody]
  AE --> APP[Compatible Client Driver]
  TDE --> TEST[Verify Through Safe Tests]
  DDM --> TEST
  RLS --> TEST
  APP --> TEST
```

### 12.4 Cryptographic change and recovery governance

```mermaid
flowchart LR
  INVENTORY[Discover Keys and Dependencies] --> OWNER[Choose Custodian and Roles]
  OWNER --> CONFIG[Set Protection and Rotation Policy]
  CONFIG --> PILOT[Test Nonproduction Consumer and Key Use]
  PILOT --> APPLY[Approved Production Change]
  APPLY --> MONITOR[Monitor Key Audit and Availability]
  MONITOR --> RECOVERY[Exercise Recovery Governance]
  RECOVERY --> REVIEW[Review Risk and Evidence]
  REVIEW --> INVENTORY
```

**Diagram interpretation:** Logical reference flows only. Azure Key Vault keys, managed HSM keys, storage encryption wrapping relationships and SQL column master keys have different APIs and semantics. Verify concrete integration before deployment.

---

## 13. Official Microsoft Learn References

### 13.1 Vault, identity, custody

1. [Azure Key Vault RBAC guide](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-guide)
2. [Azure RBAC versus legacy access policies](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-access-policy)
3. [Migrate Key Vault to Azure RBAC](https://learn.microsoft.com/en-us/azure/key-vault/general/rbac-migration)
4. [Secure Azure Key Vault keys and key protection levels](https://learn.microsoft.com/en-us/azure/key-vault/keys/secure-keys)
5. [Key Vault soft delete and recovery](https://learn.microsoft.com/en-us/azure/key-vault/general/key-vault-recovery)
6. [Managed HSM recovery and access considerations](https://learn.microsoft.com/en-us/azure/key-vault/managed-hsm/recovery)
7. [Managed identities overview](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview)
8. [Managed identity recommendations](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/managed-identity-best-practice-recommendations)

### 13.2 Encryption features

9. [Azure Storage server-side encryption](https://learn.microsoft.com/en-us/azure/storage/common/storage-service-encryption)
10. [Customer-managed keys for Azure Storage](https://learn.microsoft.com/en-us/azure/storage/common/customer-managed-keys-overview)
11. [Azure managed disk encryption and encryption at host](https://learn.microsoft.com/en-us/azure/virtual-machines/disk-encryption)
12. [Confidential Computing overview](https://learn.microsoft.com/en-us/azure/confidential-computing/overview)
13. [Trusted Execution Environments](https://learn.microsoft.com/en-us/azure/confidential-computing/trusted-execution-environment)

### 13.3 SQL data security

14. [SQL Always Encrypted](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-database-engine)
15. [Always Encrypted with secure enclaves](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/always-encrypted-enclaves)
16. [SQL Server security best practices](https://learn.microsoft.com/en-us/sql/relational-databases/security/sql-server-security-best-practices)
17. [Transparent Data Encryption](https://learn.microsoft.com/en-us/sql/relational-databases/security/encryption/transparent-data-encryption)
18. [Dynamic Data Masking](https://learn.microsoft.com/en-us/sql/relational-databases/security/dynamic-data-masking)
19. [Row-Level Security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security)

> **Reference note:** SQL Always Encrypted column master keys, Azure Storage CMKs, Key Vault crypto keys and Managed HSM keys should not be conflated. Review product-specific role/algorithm support, compatibility, attestation options and retention behavior before planning real integrations.

---

## 14. Final Security Evangelist Message

> **“Cryptography delivers value only when the right identities can use the right keys, unauthorized parties cannot access protected data, and the organization can recover safely when a key or service fails.”**

### Final architect assessment

- **Data:** Are classifications tied to applicable cryptographic requirements?
- **Keys:** Are software/HSM key choices, custody and separation of duties explicit?
- **Authorization:** Are management-plane and data-plane permissions independently controlled?
- **Credentialless access:** Are supported workloads using managed identity appropriately?
- **Resilience:** Can key operations, rotation, soft deletion and recovery be validated?
- **Encryption state:** Are at-rest, in-transit and in-use requirements separately covered?
- **SQL:** Are Always Encrypted, TDE, DDM and RLS assigned to their actual threat boundaries?
- **Operations:** Are maintenance, alerting, evidence and costs owned?

### Portfolio statement

This document demonstrates a **Microsoft Security Architect / SC-100 / Security Evangelist** approach to enterprise **Cryptographic & Secret Management**, connecting Azure Key Vault, Managed HSM, Microsoft Entra managed identities, PMK/CMK, encryption at host, confidential computing and dedicated SQL data protection controls to practical solution planning, validation and customer communication.

**Recommended companion evidence:** synthetic Key Vault demo, managed-identity access test, sanitized PMK/CMK comparison, key recovery rehearsal, SQL AE/TDE/DDM/RLS testing matrix and executive architecture summary.

---

*Educational and fictional solution architecture. Production adoption requires current official documentation, product eligibility checks, customer change approval, cryptographic recovery planning and testing on non-sensitive data.*
