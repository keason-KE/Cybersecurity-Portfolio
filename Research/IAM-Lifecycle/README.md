# Identity and Access Management — Learning & Lifecycle Lab

## Completed learning

**Identity and Access Management (IAM) Learning Series** — certificate of completion dated November 29, 2026 (3 hours, 10 minutes).

- Okta Essentials
- Identity and Access Management with SailPoint

This is a learning-series completion, not a vendor professional certification.

## Entra ID Joiner–Mover–Leaver lab

**Status:** Planned / design stage. No working automation or test results are claimed.

The proposed lab uses the fictional Nexora organization to practice identity lifecycle management.

| Scenario | Intended control |
|---|---|
| Joiner | Create an account; assign only job-appropriate access. |
| Mover | Change role assignments, remove obsolete access, and verify the transition. |
| Leaver | Disable access, revoke active sessions where applicable, remove assignments, and retain an audit record. |

Proposed implementation: PowerShell, Microsoft Graph, synthetic employee records, and test cases for account state, least privilege, and repeatable access changes. Actual scripts and tests will be added only once implemented and verified.

Related: [Nexora Azure lab](../../Projects/Nexora/README.md) and [NHI-RiskLab](../NHI-RiskLab/README.md).
