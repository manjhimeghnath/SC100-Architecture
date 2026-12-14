# 🔐 Lab 43: DevSecOps Security Architecture
### Designing Enterprise Secure Software Development Lifecycle (SSDLC) with GitHub Advanced Security, Secret Scanning, Code Security, and AI-Aware DevSecOps Governance

<p align="center">

![](https://img.shields.io/badge/GitHub-Advanced%20Security-181717?style=for-the-badge&logo=github)
![](https://img.shields.io/badge/SC--100-Security%20Architect-green?style=for-the-badge)
![](https://img.shields.io/badge/Architecture-Expert-red?style=for-the-badge)
![](https://img.shields.io/badge/DevSecOps-Secure%20SDLC-blue?style=for-the-badge)

</p>

---

# 📖 Executive Summary

Modern organizations are delivering applications faster than ever through Agile, DevOps, Cloud-Native Development, AI-Assisted Coding, GitHub Copilot, containerized platforms, and automated CI/CD pipelines. While these innovations accelerate business value, they also introduce significant risks such as exposed secrets, insecure code, vulnerable dependencies, supply chain attacks, and compliance violations.

As organizations adopt AI-driven development and software factories, security must no longer be treated as a final-stage testing activity. Instead, security must be integrated into every phase of the Secure Software Development Lifecycle (SSDLC).

GitHub Advanced Security provides enterprise-grade capabilities that enable organizations to detect vulnerabilities, identify exposed secrets, scan code, secure dependencies, and strengthen software supply chain security throughout the development lifecycle.

This hands-on lab focuses on designing and implementing an enterprise-grade **DevSecOps Security Architecture** using:

- GitHub Advanced Security (GHAS)
- Secret Scanning
- Code Security
- Secure SDLC
- CodeQL
- Dependency Security
- Software Supply Chain Protection
- Microsoft Defender for Cloud
- Microsoft Purview Governance
- AI-Assisted Development Security

By completing this lab, you will gain practical experience implementing secure application development architectures aligned with Microsoft Cybersecurity Architect Expert (SC-100), DevSecOps principles, secure coding practices, and enterprise application security requirements.

---

# 🎯 Lab Objectives

After completing this lab, you will be able to:

✅ Design Enterprise DevSecOps Architectures

✅ Implement GitHub Advanced Security

✅ Configure Secret Scanning

✅ Implement Code Security Controls

✅ Secure Software Supply Chains

✅ Build Secure SDLC Workflows

✅ Integrate Security into CI/CD Pipelines

✅ Protect AI-Assisted Development Workflows

✅ Reduce Application Security Risks

✅ Improve Application Governance

✅ Align DevSecOps Programs with SC-100 Objectives

---

# 🧠 Skills Measured

| Domain | Skills |
|----------|-----------|
| DevSecOps | Secure SDLC |
| Application Security | Code Security |
| Software Supply Chain Security | Dependency Protection |
| GitHub Security | GitHub Advanced Security |
| Secrets Management | Secret Scanning |
| Secure Development | Shift Left Security |
| AI Security | Secure AI-Assisted Development |
| Security Architecture | Enterprise DevSecOps |

---

# 🏗️ Architecture Components Covered

| Component | Purpose |
|------------|----------|
| GitHub Advanced Security | Security Platform |
| Secret Scanning | Credential Protection |
| CodeQL | Static Application Security Testing |
| Dependabot | Dependency Security |
| GitHub Actions | Secure CI/CD |
| Microsoft Defender for Cloud | DevOps Security |
| Microsoft Purview | Data & Governance Controls |
| DSPM for AI | AI Security Governance |
| Microsoft 365 Copilot | AI Productivity Governance |
| Microsoft Sentinel | Security Monitoring |

---

# 📋 Prerequisites

## Microsoft Requirements

- GitHub Enterprise Cloud
- GitHub Advanced Security
- Azure Subscription
- Microsoft Defender for Cloud
- Microsoft Purview

## Required Services

- GitHub Advanced Security
- CodeQL
- Dependabot
- Secret Scanning
- Microsoft Defender for Cloud
- Microsoft Sentinel
- Microsoft Purview
- DSPM for AI

## Recommended Lab Environment

- GitHub Repository
- Sample Web Application
- Azure DevOps or GitHub Actions Pipeline
- Microsoft Defender for Cloud
- Microsoft Sentinel Workspace

## Knowledge Requirements

- Secure Coding Fundamentals
- DevOps Concepts
- CI/CD Pipelines
- OWASP Top 10
- Cloud Security Fundamentals
- Application Security Concepts

---

# 🏢 Enterprise Scenario

Contoso Corporation develops:

### Enterprise Applications

- Web Applications
- APIs
- Mobile Applications

### Cloud-Native Platforms

- Containerized Services
- Microservices
- Azure Functions

### AI Platforms

- GitHub Copilot
- Microsoft 365 Copilot
- AI-Driven Development Workflows

The organization requires:

- Shift Left Security
- Secure SDLC
- Secret Protection
- Code Security Reviews
- Dependency Management
- Software Supply Chain Security
- AI Governance Controls

As a Microsoft Security Architect, your responsibility is to design and validate a comprehensive DevSecOps Security Architecture capable of securing software delivery pipelines while enabling developer productivity.

---

# 🏛️ Enterprise DevSecOps Security Architecture

```text
                    Developers

                         │

                         ▼

                  GitHub Platform

                         │

         ┌───────────────┼────────────────┐

         ▼               ▼                ▼

   Secret Scan      CodeQL Scan      Dependabot

         │               │                │

         └───────────────┼────────────────┘

                         ▼

              Secure Pull Requests

                         ▼

                  GitHub Actions

                         ▼

                 Security Gates

                         ▼

                CI/CD Deployment

                         ▼

             Azure Applications

                         ▼

     Defender for Cloud + Sentinel

                         ▼

           Security Operations Center
```

---

# 🔬 Lab Exercise 1: Design a Secure SDLC Framework

## Objective

Establish security requirements throughout the software lifecycle.

---

## Step 1: Define SSDLC Stages

Include:

```text
Planning

Development

Testing

Deployment

Operations
```

---

## Step 2: Map Security Activities

Examples:

```text
Threat Modeling

Code Reviews

Security Testing

Compliance Reviews
```

---

## Step 3: Define Security Gates

Require:

- Code Review Approval
- Vulnerability Validation
- Secret Validation

---

## Step 4: Validate Architecture

Document governance standards.

✅ Validation Check

Secure SDLC framework established.

---

# 🔬 Lab Exercise 2: Enable GitHub Advanced Security

## Objective

Implement integrated repository security controls.

---

## Step 1: Open Repository Settings

Navigate:

```text
GitHub Repository
```

---

## Step 2: Enable GitHub Advanced Security

Enable:

```text
GitHub Advanced Security
```

---

## Step 3: Review Security Features

Validate:

- Code Scanning
- Secret Scanning
- Dependency Security

---

## Step 4: Confirm Configuration

Review security dashboard.

✅ Validation Check

GitHub Advanced Security operational.

---

# 🔬 Lab Exercise 3: Configure Secret Scanning

## Objective

Detect exposed credentials and secrets.

---

## Step 1: Enable Secret Scanning

Configure:

```text
Secret Scanning
```

---

## Step 2: Review Secret Types

Examples:

```text
API Keys

Azure Secrets

Connection Strings

Tokens
```

---

## Step 3: Upload Test Secret

Simulate credential exposure.

---

## Step 4: Review Findings

Analyze generated alerts.

✅ Validation Check

Secret scanning operational.

---

# 🔬 Lab Exercise 4: Implement Code Security

## Objective

Identify vulnerabilities within source code.

---

## Step 1: Configure CodeQL

Enable:

```text
CodeQL Analysis
```

---

## Step 2: Run Security Scan

Analyze:

- OWASP Risks
- Injection Vulnerabilities
- Insecure Coding Patterns

---

## Step 3: Review Findings

Prioritize:

```text
Critical

High

Medium
```

---

## Step 4: Validate Security Results

Resolve identified issues.

✅ Validation Check

Code security controls operational.

---

# 🔬 Lab Exercise 5: Secure Dependency Management

## Objective

Protect the software supply chain.

---

## Step 1: Enable Dependabot

Configure:

```text
Dependency Monitoring
```

---

## Step 2: Review Dependency Risks

Analyze:

- Vulnerable Packages
- Outdated Components
- CVE Findings

---

## Step 3: Configure Automated Updates

Enable secure dependency updates.

---

## Step 4: Validate Remediation

Review updated dependencies.

✅ Validation Check

Dependency security operational.

---

# 🔬 Lab Exercise 6: Integrate Security into CI/CD

## Objective

Implement security gates before deployment.

---

## Step 1: Configure GitHub Actions

Create pipeline stages:

```text
Build

Test

Security Scan

Deploy
```

---

## Step 2: Add Security Controls

Include:

- CodeQL
- Secret Scanning
- Dependency Validation

---

## Step 3: Create Deployment Gates

Block builds with critical findings.

---

## Step 4: Validate Pipeline

Run secure deployment process.

✅ Validation Check

Security integrated into CI/CD pipeline.

---

# 🔬 Lab Exercise 7: Implement AI-Aware DevSecOps Governance

## Objective

Protect AI-assisted development environments.

---

## Step 1: Review GitHub Copilot Usage

Analyze:

- Generated Code
- Sensitive Information Exposure
- Security Risks

---

## Step 2: Review DSPM for AI Findings

Analyze:

```text
AI-Accessible Repositories

Sensitive Development Data

Oversharing Risks
```

---

## Step 3: Define Governance Standards

Implement:

- Developer Guidelines
- AI Usage Policies
- Secure Coding Controls

---

## Step 4: Validate Governance

Review security posture.

✅ Validation Check

AI governance operational.

---

# 🔬 Lab Exercise 8: Design Enterprise DevSecOps Governance Architecture

## Development Layer

Implement:

- Secure Coding Standards
- Code Reviews
- Threat Modeling

---

## Security Layer

Implement:

- Secret Scanning
- CodeQL
- Dependabot

---

## Pipeline Layer

Implement:

- Secure CI/CD
- Deployment Gates
- Automated Validation

---

## AI Governance Layer

Implement:

- GitHub Copilot Security
- DSPM for AI
- Repository Governance

---

## Operations Layer

Implement:

- Sentinel
- Defender for Cloud
- Incident Response

✅ Validation Check

Enterprise DevSecOps Architecture operational.

---

# ⚙️ Automation Using PowerShell

## Connect to Azure

```powershell
Connect-AzAccount
```

---

## Retrieve Security Recommendations

```powershell
Get-AzSecurityTask
```

---

## Review Defender Assessments

```powershell
Get-AzSecurityAssessment
```

---

## Connect to Microsoft Graph

```powershell
Connect-MgGraph
```

---

## Review Risk Detections

```powershell
Get-MgRiskDetection
```

---

## Export Security Findings

```powershell
Search-AzGraph `
-Query "SecurityResources"
```

---

## Review Compliance Cases

```powershell
Get-ComplianceCase
```

---

## Review Audit Activities

```powershell
Search-UnifiedAuditLog
```

---

## Export Security Reports

```powershell
Get-AzSecuritySecureScore
```

---

# 💰 Cost Optimization Best Practices

## DevSecOps Optimization

✅ Prioritize High-Risk Repositories

✅ Enable Security Controls Incrementally

✅ Focus on Critical Applications

✅ Automate Security Validation

---

## Pipeline Optimization

✅ Reduce Unnecessary Scans

✅ Consolidate Security Testing

✅ Reuse Secure Templates

✅ Standardize Controls

---

## AI Governance Optimization

✅ Monitor AI Usage Patterns

✅ Protect Sensitive Code Repositories

✅ Review DSPM Findings Regularly

✅ Apply Least Privilege Access

---

# 📸 Evidence Collection

## Screenshot 1

GitHub Advanced Security Dashboard

```text
/docs/screenshots/lab43-ghas-dashboard.png
```

---

## Screenshot 2

Secret Scanning Findings

```text
/docs/screenshots/lab43-secret-scanning.png
```

---

## Screenshot 3

CodeQL Security Results

```text
/docs/screenshots/lab43-codeql-scan.png
```

---

## Screenshot 4

Dependabot Dashboard

```text
/docs/screenshots/lab43-dependabot.png
```

---

## Screenshot 5

Secure CI/CD Pipeline

```text
/docs/screenshots/lab43-secure-pipeline.png
```

---

## Screenshot 6

DSPM for AI Governance

```text
/docs/screenshots/lab43-dspm-ai-devsecops.png
```

---

## Screenshot 7

Microsoft Defender for Cloud DevOps Security

```text
/docs/screenshots/lab43-defender-devops.png
```

---

# 📊 Mermaid Diagram: DevSecOps Security Architecture

```mermaid
flowchart TB

Developer["Developers"]

GitHub["GitHub Repository"]

SecretScan["Secret Scanning"]

CodeQL["CodeQL Analysis"]

Dependabot["Dependabot"]

Pipeline["GitHub Actions"]

SecurityGate["Security Gates"]

Azure["Azure Applications"]

Defender["Microsoft Defender for Cloud"]

Sentinel["Microsoft Sentinel"]

Developer --> GitHub

GitHub --> SecretScan
GitHub --> CodeQL
GitHub --> Dependabot

SecretScan --> Pipeline
CodeQL --> Pipeline
Dependabot --> Pipeline

Pipeline --> SecurityGate

SecurityGate --> Azure

Azure --> Defender

Defender --> Sentinel
```

---

# 📊 Mermaid Diagram: Secure SDLC Process Flow

```mermaid
flowchart LR

Plan["Planning"]

Design["Threat Modeling"]

Develop["Secure Development"]

Test["Security Testing"]

Deploy["Secure Deployment"]

Monitor["Continuous Monitoring"]

Plan --> Design

Design --> Develop

Develop --> Test

Test --> Deploy

Deploy --> Monitor
```

---

# 📊 Mermaid Diagram: Secret Scanning & Code Security Workflow

```mermaid
sequenceDiagram

participant Developer
participant GitHub
participant SecretScan
participant CodeQL
participant SecurityTeam

Developer->>GitHub: Commit Code

GitHub->>SecretScan: Secret Analysis

GitHub->>CodeQL: Security Analysis

SecretScan-->>SecurityTeam: Secret Alert

CodeQL-->>SecurityTeam: Vulnerability Findings

SecurityTeam->>Developer: Remediation Request
```

---

# 📊 Mermaid Diagram: AI-Aware DevSecOps Governance Framework

```mermaid
flowchart TB

Code["Source Code"]

Copilot["GitHub Copilot"]

DSPM["DSPM for AI"]

Security["Security Controls"]

Governance["Governance Policies"]

Pipeline["Secure CI/CD"]

Monitoring["Security Monitoring"]

Code --> Copilot

Copilot --> DSPM

DSPM --> Security

Security --> Governance

Governance --> Pipeline

Pipeline --> Monitoring
```

---

# 📚 Microsoft Learn Resources

## GitHub Advanced Security

https://learn.microsoft.com/github/get-started/learning-about-github/about-github-advanced-security

## CodeQL Documentation

https://learn.microsoft.com/code-security/codeql-overview

## Secret Scanning

https://learn.microsoft.com/code-security/secret-scanning/about-secret-scanning

## Dependabot Security Updates

https://learn.microsoft.com/code-security/dependabot/

## Microsoft Defender for Cloud DevOps Security

https://learn.microsoft.com/azure/defender-for-cloud/defender-for-devops-introduction

## Microsoft Purview

https://learn.microsoft.com/purview/

## DSPM for AI

https://learn.microsoft.com/purview/dspm-for-ai/

## Microsoft Sentinel

https://learn.microsoft.com/azure/sentinel/

---

# 🎓 Skills Validated

✅ DevSecOps Security Architecture

✅ GitHub Advanced Security

✅ Secret Scanning

✅ Code Security Analysis

✅ Secure SDLC Implementation

✅ Software Supply Chain Security

✅ GitHub Actions Security

✅ DSPM for AI

✅ Secure AI-Assisted Development

✅ Enterprise Application Security

✅ Microsoft Certified Cybersecurity Architect Expert (SC-100)

---

# 🏁 Key Takeaways

This lab demonstrates how Microsoft Security Architects design enterprise DevSecOps programs using GitHub Advanced Security, Secret Scanning, CodeQL, Dependabot, Secure SDLC practices, DSPM for AI, and secure application development principles. Modern application security requires embedding security into every stage of software delivery rather than treating security as a final validation activity.

Key concepts reinforced include:

- DevSecOps Architecture
- GitHub Advanced Security
- Secret Scanning
- Code Security Analysis
- Secure SDLC
- Software Supply Chain Security
- Secure CI/CD
- DSPM for AI
- GitHub Copilot Governance
- Secure Application Architecture

Completing this lab provides practical experience with enterprise DevSecOps architectures expected from a **Microsoft Certified Cybersecurity Architect Expert (SC-100)**, Application Security Architect, DevSecOps Architect, Cloud Security Architect, and Microsoft Security Evangelist.

---

> 💡 **Microsoft Security Architect & Evangelist Insight:**  
> Every application becomes a potential security boundary, and every developer becomes a security stakeholder. The most effective Security Architects no longer treat security as a separate review process performed after development. Instead, they embed security directly into planning, coding, testing, deployment, and operations. As AI-assisted development tools such as GitHub Copilot become integral to modern software engineering, organizations must govern not only source code and pipelines but also the AI systems helping create them. Successful DevSecOps programs combine automation, governance, secure coding standards, software supply chain security, and continuous risk visibility to create security-by-design across the entire application lifecycle.
