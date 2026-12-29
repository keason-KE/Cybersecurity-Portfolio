# Nexora — Azure Cloud Infrastructure & Security Lab

**Status:** Built lab; portfolio documentation. Source Terraform files and live Azure validation are not included here.

Nexora is a simulated enterprise environment created to practice cloud infrastructure, network segmentation, secure administration, and identity and access management in Microsoft Azure.

## Implemented lab scope

- Two Ubuntu 24.04 virtual machines in peered hub and development virtual networks.
- Dedicated resource groups for hub, development, and shared networking resources.
- Terraform-managed network security group (NSG) rules covering HTTP/HTTPS, Bastion administration, and source-specific SSH access.
- Azure Bastion deployment and virtual machines without public IP addresses.
- Trusted Launch, Secure Boot, and virtual TPM (vTPM) enabled on both virtual machines.
- Microsoft Entra ID and Azure role-based access control (RBAC) practice with users and role assignments in the simulated organization.

## Logical architecture

The following simplified diagram represents the lab's documented topology, not an exported Azure deployment.

```mermaid
flowchart LR
    Admin[Administrator] --> B[Azure Bastion]
    subgraph Hub[Hub virtual network]
        B
        H[Ubuntu VM - private IP]
    end
    subgraph Dev[Development virtual network]
        D[Ubuntu VM - private IP]
    end
    Hub <-->|VNet peering| Dev
    T[Terraform] --> N[NSG rules]
    N -. network access policy .-> H
    N -. network access policy .-> D
    I[Microsoft Entra ID] --> R[Azure RBAC]
    R -. management access .-> Hub
    R -. management access .-> Dev
```

## Security decisions

| Decision | Purpose |
|---|---|
| Separate hub and development networks | Practice segmentation and controlled connectivity between environments. |
| Private-IP-only VMs and Bastion | Avoid direct Internet-facing VM management endpoints. |
| Source-specific SSH rules | Scope administrative network access rather than permitting unrestricted sources. |
| Terraform-managed NSGs | Express network access rules as repeatable infrastructure configuration. |
| Trusted Launch, Secure Boot, vTPM | Practice VM boot-integrity controls. |
| Entra ID and Azure RBAC | Practice identity-based control over resource management. |

## Evidence and boundaries

This case study summarizes my lab work as documented in my December 2026 resume and earlier project notes. It is not a claim of a production rollout, penetration test, live deployment verification, or comprehensive cloud security assessment. Original Terraform configuration, cloud screenshots, and measured connectivity/security test results are not available in this repository.

Further work: publish sanitized Terraform configuration and a reproducible validation checklist; document role assignment scope and test least-privilege boundaries. These are next steps, not completed deliverables.
