# Episode 04: Azure Core Architecture — Cheatsheet

## One-Page Summary

Azure's physical infrastructure is organised into regions (geographic areas with datacenters), which contain availability zones (isolated datacenters for high availability), which are paired with another region for disaster recovery. The logical hierarchy for organising resources is: Management Groups > Subscriptions > Resource Groups > Resources. Every resource must live in exactly one resource group. All interactions with Azure pass through Azure Resource Manager (ARM), which handles authentication and orchestration.

## Key Facts

- Azure has **60+ regions** worldwide across 140+ countries
- Each region has at least **3 availability zones** (physically separate datacenters)
- **Region pairs** ensure that planned updates roll out to one region at a time, and data stays within the same geography
- **Sovereign regions** (US Gov, China) are physically and logically isolated from commercial Azure
- Every Azure resource must belong to **exactly one resource group**
- A resource group can contain resources from **different regions**
- Deleting a resource group **deletes all resources inside it**
- **Subscriptions** are billing boundaries — you can have multiple subscriptions per organisation
- **Management groups** can be nested up to 6 levels deep (excluding root and subscription level)
- **ARM** processes every request — whether from Portal, CLI, PowerShell, or SDK

## Azure Resource Hierarchy

```
Root Management Group
  └── Management Group (e.g., "Production")
        └── Subscription (e.g., "Prod-Sub-01")
              └── Resource Group (e.g., "rg-webapp-prod")
                    ├── App Service
                    ├── SQL Database
                    └── Storage Account
```

## Regions and Availability Zones

| Concept | Purpose | Key Detail |
|---------|---------|------------|
| **Region** | Low-latency access for users in a geography | Choose closest to your users |
| **Region Pair** | Disaster recovery and update isolation | Updates roll to one pair at a time |
| **Availability Zone** | Protection from datacenter failure | 3+ zones per region, independent power/cooling |
| **Sovereign Region** | Regulatory isolation | Separate identity, compliance, and data residency |

## Hierarchy Decision Framework

| Level | Controls | Use For |
|-------|----------|---------|
| **Management Group** | Policy, RBAC inheritance | Multi-subscription governance (e.g., by department or environment) |
| **Subscription** | Billing, access boundary, resource limits | Separate billing per project, team, or environment |
| **Resource Group** | Lifecycle management, access control | Group resources that share the same lifecycle (deploy/delete together) |
| **Resource** | Individual service settings | The actual VM, database, storage account, etc. |

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Protect against a single datacenter failure | Deploy across **Availability Zones** |
| Protect against an entire region failure | Deploy across **Region Pairs** |
| Apply a policy to all subscriptions | Assign at the **Management Group** level |
| Track costs separately for dev and prod | Use separate **Subscriptions** |
| Delete all resources for a decommissioned app | Delete the **Resource Group** |
