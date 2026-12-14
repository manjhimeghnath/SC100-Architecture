# Lab 32: Infrastructure Incident Response

## Microsoft Security Operations and Incident Response Series

### Lab Overview

Infrastructure incidents can severely disrupt business operations, impact customer trust, and create significant financial and regulatory consequences. As a Microsoft Certified Security Architect Expert, understanding how to rapidly contain breaches, design secure recovery strategies, and coordinate crisis management activities is critical for maintaining cyber resilience.

This hands-on lab focuses on responding to infrastructure-based security incidents by leveraging Microsoft Security technologies, incident response best practices, Zero Trust principles, and enterprise recovery methodologies.

---

# Lab Information

| Property | Value |
|-----------|---------|
| Lab Number | 32 |
| Lab Title | Infrastructure Incident Response |
| Difficulty | Advanced |
| Role Alignment | Microsoft Security Architect Expert |
| Estimated Duration | 4-5 Hours |
| Environment | Microsoft Sentinel, Microsoft Defender XDR, Microsoft Entra ID, Azure Monitor, Azure Backup, Azure Site Recovery |
| Scenario Type | Enterprise Infrastructure Compromise |
| MITRE ATT&CK Focus | Initial Access, Persistence, Lateral Movement, Impact |
| Security Domains | Incident Response, Recovery, Crisis Management |
| Architecture Model | Zero Trust + Cyber Resilience |

---

# Lab Objectives

Upon completion of this lab, you will be able to:

- Identify infrastructure compromise indicators.
- Execute breach containment procedures.
- Isolate compromised systems and identities.
- Design secure recovery architectures.
- Implement business continuity mechanisms.
- Coordinate executive-level crisis response actions.
- Utilize Microsoft Security solutions for incident handling.
- Document lessons learned and future improvements.

---

# Business Scenario

Contoso Financial Services has detected unusual infrastructure behavior originating from multiple servers within its hybrid environment.

The Security Operations Center (SOC) has identified:

- Unauthorized administrator account creation.
- Lateral movement attempts across servers.
- Active malware communication with external command-and-control infrastructure.
- Backup repositories being targeted.
- Critical business applications becoming unavailable.

The Chief Information Security Officer (CISO) activates the Incident Response Team and instructs the Microsoft Security Architect to lead containment, recovery, and crisis coordination efforts.

Your responsibility is to design and execute the organization-wide infrastructure incident response strategy.

---

# Core Topics Covered

## 1. Breach Containment

### Objectives

- Identify compromised assets.
- Prevent attacker propagation.
- Preserve evidence.
- Limit business impact.

### Microsoft Technologies

- Microsoft Defender XDR
- Microsoft Defender for Endpoint
- Microsoft Sentinel
- Microsoft Entra ID
- Microsoft Intune

---

## 2. Recovery Design

### Objectives

- Restore services securely.
- Validate system integrity.
- Rebuild trust boundaries.
- Ensure business continuity.

### Microsoft Technologies

- Azure Backup
- Azure Site Recovery
- Microsoft Defender for Cloud
- Azure Monitor
- Azure Virtual Machines

---

## 3. Crisis Management

### Objectives

- Coordinate executive response.
- Communicate with stakeholders.
- Manage regulatory obligations.
- Lead incident command operations.

### Microsoft Technologies

- Microsoft Teams
- Microsoft Sentinel
- Microsoft Purview
- Microsoft Defender XDR

---

# Target Architecture

## Enterprise Incident Response Architecture

```mermaid
flowchart LR

A[Threat Detection] --> B[Microsoft Sentinel]

B --> C[Security Operations Center]

C --> D[Containment Actions]

D --> E[Identity Isolation]
D --> F[Endpoint Isolation]
D --> G[Network Segmentation]

E --> H[Recovery Planning]
F --> H
G --> H

H --> I[System Restoration]

I --> J[Validation Testing]

J --> K[Business Recovery]

K --> L[Lessons Learned]
```

---

# Incident Response Process Flow

```mermaid
flowchart TD

A[Security Alert Generated]

A --> B[Incident Triage]

B --> C[Threat Validation]

C --> D{Compromise Confirmed?}

D -->|Yes| E[Containment Phase]

D -->|No| F[Close Incident]

E --> G[System Isolation]

G --> H[Identity Protection]

H --> I[Recovery Planning]

I --> J[Service Restoration]

J --> K[Security Validation]

K --> L[Executive Review]

L --> M[Post Incident Report]
```

---

# Lab Prerequisites

## Required Licenses

- Microsoft Sentinel
- Microsoft Defender XDR
- Microsoft Defender for Endpoint P2
- Microsoft Defender for Cloud
- Azure Backup
- Azure Site Recovery
- Microsoft Entra ID P2

---

## Required Permissions

- Global Reader
- Security Administrator
- Security Operator
- Sentinel Contributor
- Backup Contributor

---

# Exercise 1: Breach Containment

## Objective

Rapidly stop the attack from spreading while preserving forensic evidence.

---

## Step 1: Investigate Active Alerts

Navigate to:

```text
Microsoft Sentinel
→ Incidents
```

Review:

- Alert timeline
- Impacted assets
- Attack path
- MITRE ATT&CK mapping

### Expected Outcome

Multiple correlated incidents are observed across servers and privileged identities.

---

## Step 2: Identify Compromised Endpoints

Navigate to:

```text
Microsoft Defender XDR
→ Assets
→ Devices
```

Review:

- Device risk level
- Active alerts
- Malware indicators
- User associations

### Expected Outcome

Compromised systems are identified with high severity alerts.

---

## Step 3: Isolate Endpoints

Navigate to:

```text
Microsoft Defender for Endpoint
→ Device Page
→ Isolate Device
```

Choose:

```text
Full Isolation
```

### Expected Outcome

Compromised systems are disconnected from network communications.

---

## Step 4: Disable Compromised Accounts

Navigate to:

```text
Microsoft Entra Admin Center
→ Users
→ Block Sign-in
```

Disable:

- Suspicious Admin Accounts
- Service Accounts
- Compromised User Accounts

### Expected Outcome

Attacker persistence mechanisms are disrupted.

---

## Step 5: Initiate Evidence Preservation

Collect:

- Memory captures
- Device timelines
- Event logs
- Sentinel incident data

### Expected Outcome

Chain-of-custody evidence is preserved.

---

# Exercise 2: Recovery Design

## Objective

Design a secure recovery strategy while preventing re-compromise.

---

## Recovery Architecture

```mermaid
flowchart LR

A[Compromised Environment]

A --> B[Forensic Validation]

B --> C[Clean Recovery Zone]

C --> D[Restore Backups]

D --> E[Security Hardening]

E --> F[Validation Testing]

F --> G[Production Cutover]
```

---

## Step 1: Validate Backup Integrity

Navigate to:

```text
Azure Backup Center
→ Recovery Points
```

Verify:

- Backup timestamps
- Backup integrity
- Malware-free state

### Expected Outcome

Trusted recovery points are identified.

---

## Step 2: Create Recovery Zone

Deploy:

- New Resource Group
- Segregated Virtual Network
- Temporary Security Controls

### Expected Outcome

Clean infrastructure environment established.

---

## Step 3: Restore Systems

Navigate to:

```text
Azure Backup
→ Restore
```

Restore:

- Virtual Machines
- Databases
- Application Servers

### Expected Outcome

Services restored into clean environment.

---

## Step 4: Security Revalidation

Perform:

- Vulnerability Assessment
- Defender Recommendations
- Secure Score Review
- Configuration Validation

### Expected Outcome

Restored systems meet security standards.

---

## Step 5: Production Recovery

Move validated workloads back into production.

### Expected Outcome

Business services return to operational state.

---

# Exercise 3: Crisis Management

## Objective

Lead executive response and manage business continuity.

---

## Crisis Management Structure

```mermaid
flowchart TD

A[CISO]

A --> B[Incident Commander]

B --> C[Security Team]

B --> D[Infrastructure Team]

B --> E[Legal Team]

B --> F[Compliance Team]

B --> G[Communications Team]

B --> H[Executive Leadership]
```

---

## Step 1: Activate Incident Command

Establish:

- Incident Commander
- Technical Lead
- Communications Lead
- Executive Liaison

### Expected Outcome

Clear accountability established.

---

## Step 2: Executive Briefing

Provide:

- Scope of incident
- Business impact
- Recovery timeline
- Risk assessment

### Expected Outcome

Leadership aligned on priorities.

---

## Step 3: Regulatory Assessment

Review:

- GDPR Requirements
- Industry Obligations
- Breach Notification Criteria

### Expected Outcome

Compliance obligations identified.

---

## Step 4: Stakeholder Communications

Communicate with:

- Employees
- Customers
- Partners
- Regulators

### Expected Outcome

Consistent messaging delivered.

---

## Step 5: Post-Incident Review

Document:

- Root Cause
- Attack Path
- Response Actions
- Recovery Activities
- Improvement Plans

### Expected Outcome

Continuous improvement opportunities identified.

---

# Microsoft Sentinel KQL Investigation Queries

## Identify High Severity Incidents

```kql
SecurityIncident
| where Severity == "High"
| project Title, Status, Owner, TimeGenerated
```

---

## Suspicious Administrative Activity

```kql
AuditLogs
| where OperationName contains "Add member to role"
| project TimeGenerated, InitiatedBy, TargetResources
```

---

## Potential Lateral Movement

```kql
DeviceNetworkEvents
| where ActionType == "ConnectionSuccess"
| summarize Count=count() by DeviceName, RemoteIP
| order by Count desc
```

---

# Validation Checklist

## Breach Containment Validation

- [ ] Compromised endpoints isolated
- [ ] Malicious accounts disabled
- [ ] Active attacker access removed
- [ ] Evidence preserved
- [ ] Incident documented

---

## Recovery Validation

- [ ] Clean backups verified
- [ ] Recovery zone deployed
- [ ] Systems restored
- [ ] Security validation completed
- [ ] Production operations resumed

---

## Crisis Management Validation

- [ ] Incident commander assigned
- [ ] Executive briefing completed
- [ ] Legal review completed
- [ ] Regulatory assessment conducted
- [ ] Post-incident review documented

---

# Expected Lab Deliverables

- Microsoft Sentinel Incident Reports
- Endpoint Isolation Evidence
- Identity Containment Records
- Recovery Architecture Documentation
- Business Continuity Plan
- Crisis Management Report
- Lessons Learned Report

---

# Key Security Architect Design Considerations

## Architecture Considerations

- Assume breach and verify continuously.
- Protect privileged identities first.
- Isolate affected systems rapidly.
- Maintain forensic evidence integrity.
- Recover into trusted environments.
- Validate security before production restoration.
- Integrate crisis management into technical response.

---

## Zero Trust Alignment

| Zero Trust Principle | Implementation |
|---------------------|--------------|
| Verify Explicitly | Continuous validation of identities and devices |
| Use Least Privilege | Restrict recovered accounts and access rights |
| Assume Breach | Containment-first recovery strategy |
| Continuous Monitoring | Sentinel-driven incident visibility |

---

# Microsoft Security Architect & Evangelist Insight

A world-class Microsoft Security Architect does not measure success by how quickly systems are restored, but by how effectively the organization emerges stronger and more resilient after the incident.

The most mature organizations adopt a cyber-resilience mindset where incident response, recovery engineering, executive crisis management, and continuous improvement operate as a unified security capability. Microsoft Security solutions such as Microsoft Sentinel, Microsoft Defender XDR, Microsoft Entra ID, Microsoft Defender for Cloud, Azure Backup, and Azure Site Recovery provide the foundation for an integrated response architecture that enables organizations to contain attacks, recover securely, and continuously strengthen their security posture.

As a Microsoft Certified Security Architect Expert and Security Evangelist, your role extends beyond technology implementation. You are responsible for guiding leadership through uncertainty, transforming incidents into strategic learning opportunities, operationalizing Zero Trust principles, and building a security culture that views resilience as a competitive advantage rather than merely a compliance requirement.

> **Security Architecture Principle:** "Contain Fast. Recover Securely. Learn Continuously. Build Resilience."
