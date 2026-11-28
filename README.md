# Penetration Testing Portfolio

**Authorized security assessments · Technical reporting · Remediation verification · Adversary-emulation analysis**

A collection of four documented security assessments conducted in a controlled VMware laboratory. The projects cover network exposure, web-application security, Linux privilege escalation, and multi-source attack reconstruction. Each case study links to a detailed technical report and supporting evidence.

The work emphasizes **reproducible methodology, demonstrated impact, accurate reporting of unsuccessful tests, and verification of corrective actions**. Deliberately introduced weaknesses are identified as laboratory configurations, not vulnerabilities discovered in the underlying Linux distribution or in external organizations.

## Projects

| Project | Environment | Demonstrated result | Documentation |
|:--|:--|:--|:--|
| **01 — Network Exposure to Initial Access** | AlmaLinux 9.8 · Apache · OpenSSH | A synthetic credential exposed through an HTTP backup enabled low-privilege SSH access; the tested disclosure and credential pathway was remediated. | [Case study](projects/01-network-exposure-initial-access/README.md) · [PDF report](projects/01-network-exposure-initial-access/Project1_Network_Exposure_Initial_Access.pdf) |
| **02 — Web Application Exploitation** | AlmaLinux 10.3 · OWASP Juice Shop v20.3.0 · Podman | SQL injection bypassed login and provided access to the seeded administrator interface. A separate basket IDOR attempt **did not establish** unauthorized cross-account access. | [Case study](projects/02-web-application-exploitation/README.md) · [PDF report](projects/02-web-application-exploitation/Project2_Web_Application_Exploitation.pdf) |
| **03 — Linux Privilege Escalation** | AlmaLinux 10.3 · Bash · Cronie | A provisioned unprivileged account modified a group-writable, root-executed script. A root-owned proof confirmed UID 0 execution; targeted remediation and retesting passed. | [Case study](projects/03-linux-privilege-escalation/README.md) · [PDF report](projects/03-linux-privilege-escalation/Project3_Linux_Privilege_Escalation.pdf) |
| **04 — Attack-Chain Simulation & Detection Analysis** | AlmaLinux 10.3 · Apache · SSH · cron · auditd | Exposed synthetic credentials led to SSH access and controlled root-context execution. Apache, SSH, audit, and cron records supported retrospective correlation; the tested attack pathways were remediated. | [Case study](projects/04-attack-chain-detection/README.md) · [PDF report](projects/04-attack-chain-detection/Project4_Attack_Chain_Detection.pdf) |

All four assessments are documented as completed laboratory exercises. **Project 2 did not include application patching or a post-fix retest**; its report supplies remediation recommendations instead. The unsuccessful IDOR attempt is retained as a negative result rather than characterized as a confirmed vulnerability or proof of universal protection.

## Featured case studies

### 01 — Network Exposure to Initial Access

Service enumeration identified exposed HTTP and SSH services on a deliberately configured AlmaLinux 9.8 target. An accessible backup disclosed disposable credentials that enabled SSH authentication as an ordinary user. The report follows discovery, impact validation, remediation, and targeted retesting. An open network port is not treated as a vulnerability on its own.

[Read Project 01](projects/01-network-exposure-initial-access/README.md)

### 02 — Web Application Exploitation

An assessment of OWASP Juice Shop v20.3.0 confirmed SQL injection authentication bypass and access to the administrator interface. Separate customer accounts and baskets were used to investigate object-level authorization. The submitted evidence **did not demonstrate an IDOR**; limitations in the modified-request response capture are documented rather than replaced with an assumed HTTP denial status.

[Read Project 02](projects/02-web-application-exploitation/README.md)

### 03 — Linux Privilege Escalation

A controlled local assessment demonstrated how a group-writable maintenance script scheduled by root can cross a privilege boundary. The `p3user` account was provisioned for the exercise; no remote initial-access exploit was claimed. A harmless diagnostic file established root-context execution, followed by permission correction and successful targeted retesting. Cron parsing errors and an invalid intermediate permission-check command are addressed in the full report.

[Read Project 03](projects/03-linux-privilege-escalation/README.md)

### 04 — Attack-Chain Simulation & Detection Analysis

The final exercise linked an exposed backup, SSH authentication as `p4user`, modification of a root-executed script, and controlled UID 0 execution. Apache access logs, SSH authentication records, auditd attribution, and cron execution were correlated into a single timeline. Laboratory preparation was separated from the formal adversary-emulation sequence, and timestamps were normalized where supported. **Manual reconstruction was demonstrated; real-time alert generation or SOC response was not evaluated.** Corrected evidence supports successful retesting after credential rotation, removal of web exposure, and script hardening.

[Read Project 04](projects/04-attack-chain-detection/README.md) · [Attack timeline](projects/04-attack-chain-detection/detection/attack-timeline.md) · [Detection coverage](projects/04-attack-chain-detection/detection/detection-coverage.md) · [ATT&CK mapping](projects/04-attack-chain-detection/detection/attack-mapping.md)

## Skills and tools demonstrated

| Area | Evidence of practice |
|:--|:--|
| **Network reconnaissance** | Nmap scanning, service identification, analysis of exposed HTTP and SSH services |
| **Web application security** | HTTP request inspection, SQL injection, administrator-access validation, basket authorization hypothesis testing |
| **Linux security** | Unix permissions, group membership, privileged cron dependencies, root-context execution proof |
| **Host and service telemetry** | Apache access logs, SSH authentication records, `auditd`, cron logs, timestamp correlation |
| **Defensive analysis** | MITRE ATT&CK mapping, detection hypotheses, limitations and false-positive considerations |
| **Assessment delivery** | Evidence registers, technical findings, scope boundaries, remediation guidance, and verification results |

**Tooling:** Kali Linux, AlmaLinux, VMware, Nmap, Apache HTTP Server, OpenSSH, OWASP Juice Shop, Podman, Burp Suite Community Edition, Firefox Developer Tools, Bash, Cronie, and Linux audit tools.

## Repository structure

```text
penetration-testing-portfolio/
├── README.md
└── projects/
    ├── 01-network-exposure-initial-access/
    │   ├── README.md
    │   └── Project1_Network_Exposure_Initial_Access.pdf
    ├── 02-web-application-exploitation/
    │   ├── README.md
    │   ├── Project2_Web_Application_Exploitation.pdf
    │   └── evidence/
    ├── 03-linux-privilege-escalation/
    │   ├── README.md
    │   ├── Project3_Linux_Privilege_Escalation.pdf
    │   └── evidence/
    └── 04-attack-chain-detection/
        ├── README.md
        ├── Project4_Attack_Chain_Detection.pdf
        ├── evidence/
        └── detection/
            ├── attack-timeline.md
            ├── detection-coverage.md
            └── attack-mapping.md
```

Additional source documents, evidence files, references, and template-attribution files are retained within the respective project directories. The tree above highlights the main navigation paths rather than listing every artifact.

## Scope, ethics, and evidence standards

These are independent, **authorized training exercises** on controlled laboratory systems, not engagements conducted for a prospective employer or a third-party client. Several vulnerabilities were deliberately created to provide reproducible demonstrations. The projects do not claim discovery of previously unknown AlmaLinux vulnerabilities, compromise of production infrastructure, or unrestricted host compromise beyond what the evidence supports.

Published evidence is intended to exclude live passwords, authentication tokens, and sensitive unrelated material. Findings distinguish **confirmed exploitation**, **unsuccessful or inconclusive tests**, **remediation recommendations**, and **verified retests**. A recorded event is not represented as an automatic alert unless an actual alerting mechanism was tested.

## Report format and attribution

Project reports use a professional technical-assessment structure adapted from [Alexandre ZANNI (noraj)'s Markdown penetration-test report template](https://github.com/noraj/OSCP-Exam-Report-Template-Markdown). Relevant licensing and reference information is retained in the project folders. The portfolio is neither an OSCP exam submission nor an official report issued on behalf of an employer.
