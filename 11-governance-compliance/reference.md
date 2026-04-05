# Episode 11: Governance & Compliance — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Microsoft Purview** | A unified data governance platform that scans your data estate, builds a data map, automatically classifies sensitive data (credit card numbers, national IDs), and tracks data lineage. Use for visibility across your entire data landscape |
| **Azure Policy** | A service that creates, assigns, and manages rules (policy definitions) to enforce organisational standards. Policies can deny non-compliant deployments or audit existing resources for drift |
| **Policy Definition** | A single rule that describes a condition and an effect (e.g., "all resources must be in UK South" — if violated, deny the deployment) |
| **Policy Initiative** | A collection of related policy definitions bundled together. Assign the initiative once and all included policies apply. Built-in initiatives exist for frameworks like ISO 27001 |
| **Resource Lock** | A setting applied to a resource, resource group, or subscription that prevents accidental deletion or modification, regardless of RBAC permissions |
| **CanNotDelete Lock** | Allows reading and modifying the resource but blocks deletion until the lock is removed |
| **ReadOnly Lock** | Blocks all changes to the resource — it becomes view-only. No modifications or deletions allowed |
| **Service Trust Portal** | A public Microsoft website providing independent audit reports, compliance documentation, and data protection resources. Used to prove that Azure meets specific regulatory standards (GDPR, SOC 2, ISO 27001, HIPAA) |

## Official Microsoft Documentation

- [Describe features and tools for governance and compliance](https://learn.microsoft.com/en-gb/training/modules/describe-features-tools-azure-for-governance-compliance/) — MS Learn module for Episode 11
- [Microsoft Purview overview](https://learn.microsoft.com/en-us/purview/purview) — Data governance platform
- [Azure Policy overview](https://learn.microsoft.com/en-us/azure/governance/policy/overview) — Enforce organisational standards
- [Azure Policy built-in initiatives](https://learn.microsoft.com/en-us/azure/governance/policy/samples/built-in-initiatives) — Pre-built compliance frameworks
- [Resource locks overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources) — Protect resources from changes
- [Service Trust Portal](https://servicetrust.microsoft.com/) — Compliance documentation and audit reports

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Microsoft Purview** | Data discovery, classification, and governance |
| **Azure Policy** | Rule enforcement across subscriptions and resource groups |
| **Azure Blueprints** | Packages of policies, RBAC, and ARM templates for repeatable environment setup |
| **Azure Management Groups** | Apply policies and locks at scale across multiple subscriptions |
| **Azure RBAC** | Controls who can do what; resource locks override RBAC permissions |
| **Microsoft Defender for Cloud** | Regulatory compliance dashboard tracks adherence to standards |

## Exam Domain

**Azure Management and Governance (30-35%)** — Describe features and tools for governance and compliance
