# NHI-RiskLab — Non-Human Identity Security Research

**Status:** Preliminary research; experimental implementation paused while I strengthen my IAM and Microsoft Entra ID foundations.

## Research focus

Investigate how non-human identities (such as application and workload identities) can accumulate excessive privileges in Microsoft Entra ID and how least-privilege controls could reduce unnecessary access.

## Preliminary research questions

- How can excessive permissions and unused access be identified in a controlled identity environment?
- How can the scope of access change when permissions are reduced or identity lifecycle controls are introduced?
- Which metrics could distinguish observed permissions from inferred risk?

## Proposed methodology — not executed

1. Define a synthetic Entra ID environment and a repeatable set of workload-identity scenarios.
2. Establish a baseline of assigned permissions, effective access, and permitted tasks.
3. Apply least-privilege changes and compare results with the baseline.
4. Record both security improvements and any loss of legitimate functionality.
5. Document reproducible procedures, uncertainty, and limitations before drawing conclusions.

Potential metrics include unnecessary permissions removed, permitted tasks preserved, and unauthorized access attempts denied. No experimental data, measured outcomes, paper, or completed implementation is claimed.

## Related work

- [Aegis](https://github.com/keason-KE/aegis) — separate AI-agent access-control prototype.
- [Nexora](../../Projects/Nexora/README.md) — Azure infrastructure and identity-access lab.
- [IAM learning and lifecycle lab roadmap](../IAM-Lifecycle/README.md).
