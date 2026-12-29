# Cybersecurity Portfolio

I am Kobe Eason, a cybersecurity student at Maryville University of St. Louis, with an expected graduation in 2028. This portfolio brings together my cloud and identity security labs, security operations experience, technical demonstrations, and AI-assisted security engineering projects.

**Focus areas:** Identity and access management (IAM) · Cloud security · Security operations · Vulnerability management

## Security projects

### [Aegis — AI agent identity and access control](https://github.com/keason-KE/aegis)

Project focus: a Python gateway using RBAC, JWT authentication, task-scoped permissions, and human approvals for account changes, with a dashboard for identities and audit tracing.

**My contribution:** Defined security requirements and directed AI-assisted development. Implementation was AI-assisted, rather than independently hand-coded by me.

**Verified locally on September 21, 2026:** 124 automated tests and 16 synthetic HTTP checks passed. These results do not establish production readiness or systematic resistance to prompt injection.

### [Mimir — Vulnerability management and compliance](https://github.com/keason-KE/mimir)

Project focus: connecting network scans, CVE analysis, and asset context; visualizing potential attack paths; and comparing questionnaire responses with technical findings to identify contradictions and potential control gaps.

**My contribution:** Defined requirements and directed AI-assisted development. Implementation was AI-assisted, rather than independently hand-coded by me.

Mimir validation on September 21, 2026: 100 automated tests passed. Compliance outputs and modeled attack paths require human review.

### [Nexora — Azure cloud infrastructure and security lab](Projects/Nexora/README.md)

Built a simulated enterprise in Microsoft Azure with two Ubuntu 24.04 VMs, peered hub/development virtual networks, Terraform-managed NSG rules, private VM IP addresses, Azure Bastion, and Trusted Launch security features. Practiced Entra ID and Azure RBAC.

**Status:** Built lab; architecture write-up available. Original source and live validation are not included.

## Reproduce and inspect the projects

| Project | Evidence | Run locally | Limits |
|---|---|---|---|
| Aegis | [Case study and screenshots](https://github.com/keason-KE/aegis) | [Setup](https://github.com/keason-KE/aegis/blob/main/docs/SETUP.md) | [Assessment](https://github.com/keason-KE/aegis/blob/main/docs/SECURITY_ASSESSMENT.md) |
| Mimir | [My decisions and tradeoffs](https://github.com/keason-KE/mimir/blob/main/docs/CASE_STUDY.md) | [Setup and offline example](https://github.com/keason-KE/mimir/blob/main/docs/SETUP.md) | [Security boundaries](https://github.com/keason-KE/mimir/blob/main/docs/SECURITY.md) |

For Mimir, I identified the HIPAA-focused compliance experience as a limitation and directed remediation-script generation. Generated scripts require human review; multi-framework compliance support is a future direction.

## Identity security research and learning

| Project or activity | Status |
|---|---|
| [NHI-RiskLab — Microsoft Entra ID workload identity research](Research/NHI-RiskLab/README.md) | Preliminary research; experiments paused |
| [Entra ID Joiner–Mover–Leaver lifecycle lab](Research/IAM-Lifecycle/README.md) | Planned / design stage |
| [IAM Learning Series: Okta Essentials and IAM with SailPoint](Research/IAM-Lifecycle/README.md) | Completion certificate, November 29, 2026 |

## Lab demonstrations

The existing portfolio links to these demonstrations:

- [Wireshark traffic analysis](https://youtu.be/crOmRfHwK2w)
- [Subnetting explanation](https://youtu.be/tFZkJNMbSRk)
- [EternalBlue exploitation lab](https://youtu.be/Twgs1CZ13V0)

## Reports and exercises

- [CIS controls exercise for a fictional company](https://github.com/user-attachments/files/25527210/CIS.Critical.Security.Controls.pdf)
- [Snail mock penetration test report](https://github.com/user-attachments/files/25527119/Snail.Pentest.Report.pdf)
- [Cyberlou mock penetration test report](https://github.com/user-attachments/files/25527148/Pentest.Report.pdf)
- [CTF documentation](CTFs/README.md)

These exercises are presented as lab work, not as production penetration testing engagements or proof of an organization's compliance.

## Professional context

### [Security operations and infrastructure experience](Experience/Security-Operations/README.md)

- **Maryville University MSSP — L1 Security Analyst:** Wazuh alert triage, authentication and endpoint log analysis, IOC investigation, MITRE ATT&CK mapping, incident documentation, and escalation.
- **World Wide Technology — Data Center Technician Intern:** Enterprise server and network equipment deployment, hardware maintenance, connectivity diagnostics, and SecureCRT-based configuration.

Client and employer-owned records are excluded from this public portfolio.

[GitHub profile](https://github.com/keason-KE) · [LinkedIn](https://www.linkedin.com/in/kobe-eason-65a306335/)
