# Episode 10: Cost Management — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Pricing Calculator** | A web tool for estimating the cost of Azure services before you deploy them. You configure resources and get a monthly cost estimate |
| **Total Cost of Ownership (TCO) Calculator** | A tool that compares the cost of running workloads on-premises versus in Azure, factoring in hardware, software, electricity, labour, and datacentre costs |
| **Azure Cost Management + Billing** | A built-in Azure service for monitoring, analysing, and optimising cloud spending. Provides cost analysis, budgets, alerts, and recommendations |
| **Resource Tags** | Key-value pairs applied to Azure resources for organising and tracking costs by project, department, environment, or any custom category |
| **Capital Expenditure (CapEx)** | Upfront spending on physical infrastructure that is depreciated over time |
| **Operational Expenditure (OpEx)** | Ongoing pay-as-you-go spending based on actual consumption |
| **Reserved Instances** | A commitment to use a specific VM size in a specific region for 1 or 3 years, offering up to 72% discount compared to pay-as-you-go pricing |
| **Azure Spot VMs** | VMs that use unused Azure capacity at steep discounts (up to 90%). Azure can evict them at any time when capacity is needed |
| **Azure Hybrid Benefit** | Allows you to use existing Windows Server or SQL Server licences (with Software Assurance) on Azure, reducing costs |

## Factors That Affect Azure Costs

| Factor | Impact |
|--------|--------|
| **Resource type** | Each service has its own pricing model (per hour, per GB, per transaction) |
| **Consumption** | Pay for what you use — more usage = higher cost |
| **Region** | Prices vary by region due to local costs and demand |
| **Bandwidth** | Inbound data is free; outbound data is charged per GB after the first 5 GB/month |
| **Reserved vs pay-as-you-go** | Reservations save up to 72% but require commitment |
| **Azure Marketplace** | Third-party solutions may add additional licensing costs |

## Official Microsoft Documentation

- [Describe cost management in Azure](https://learn.microsoft.com/en-gb/training/modules/describe-cost-management-azure/) — MS Learn module for Episode 10
- [Azure Pricing Calculator](https://azure.microsoft.com/en-us/pricing/calculator/) — Estimate costs before deployment
- [TCO Calculator](https://azure.microsoft.com/en-us/pricing/tco/calculator/) — Compare on-prem vs Azure costs
- [Azure Cost Management overview](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/overview-cost-management) — Monitor and optimise spending
- [Resource tags overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/tag-resources) — Organise resources with tags
- [Azure Reserved VM Instances](https://learn.microsoft.com/en-us/azure/cost-management-billing/reservations/save-compute-costs-reservations) — Commitment discounts
- [Azure Hybrid Benefit](https://azure.microsoft.com/en-us/pricing/hybrid-benefit/) — Bring your own licences

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Cost Management + Billing** | Central tool for cost tracking, budgets, and alerts |
| **Azure Advisor** | Provides cost optimisation recommendations (right-sizing, unused resources) |
| **Azure Policy** | Can enforce tagging standards and restrict expensive resource types |
| **Azure Reservations** | Commit to 1-3 year terms for significant discounts |
| **Azure Spot VMs** | Use surplus capacity at steep discounts |

## Exam Domain

**Azure Management and Governance (30-35%)** — Describe cost management in Azure
