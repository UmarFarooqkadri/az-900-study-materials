# Episode 04: Azure Core Architecture — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Region** | A geographic area containing one or more datacenters networked together with low-latency connections. Examples: UK South, East US, West Europe |
| **Region Pair** | Two regions within the same geography paired for disaster recovery. Updates are rolled out to one region at a time. Example: UK South paired with UK West |
| **Sovereign Region** | Physically and logically isolated Azure regions for government or regulatory requirements (e.g., Azure Government for US, Azure China operated by 21Vianet) |
| **Availability Zone** | A physically separate datacenter within a region, with independent power, cooling, and networking. Azure regions have a minimum of three zones |
| **Datacenter** | A physical facility housing servers, storage, and networking equipment. Multiple datacenters form an Availability Zone |
| **Azure Resource** | Any manageable item in Azure: a VM, storage account, database, virtual network, etc. |
| **Resource Group** | A logical container that holds related Azure resources. Every resource must belong to exactly one resource group |
| **Azure Subscription** | A billing and access boundary. Resources are provisioned within a subscription, and costs are tracked per subscription |
| **Management Group** | A container above subscriptions for organising multiple subscriptions and applying governance (policies, RBAC) at scale |
| **Azure Resource Manager (ARM)** | The deployment and management layer for Azure. All requests (Portal, CLI, SDK) pass through ARM for authentication and authorisation |

## Official Microsoft Documentation

- [Describe core architectural components of Azure](https://learn.microsoft.com/en-gb/training/modules/describe-core-architectural-components-of-azure/) — MS Learn module for Episode 04
- [Azure regions](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) — Regions and availability zones
- [Azure region pairs](https://learn.microsoft.com/en-us/azure/reliability/cross-region-replication-azure) — Cross-region replication and pairing
- [Azure resource group overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/overview) — ARM and resource organisation
- [Azure management groups](https://learn.microsoft.com/en-us/azure/governance/management-groups/overview) — Organising subscriptions at scale

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Resource Manager (ARM)** | Central management layer for all Azure resource operations |
| **Azure Management Groups** | Hierarchical governance above subscriptions |
| **Azure Policy** | Governance rules that can be applied at management group, subscription, or resource group level |
| **Azure RBAC** | Role-based access control applied at any level of the hierarchy |
| **Azure Sovereign Regions** | Isolated instances for government and regulated workloads |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe the core architectural components of Azure
