# Episode 01: Cloud Computing — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Cloud Computing** | Delivery of computing services (compute, storage, networking) over the internet on a pay-as-you-go basis, instead of owning and maintaining physical infrastructure |
| **Shared Responsibility Model** | The division of security and operational responsibilities between the cloud provider and the customer. The provider manages physical infrastructure; the customer manages data, identities, and access controls |
| **Public Cloud** | Cloud infrastructure owned and operated by a third-party provider (e.g., Azure, AWS, GCP), available to anyone who wants to purchase services. Hardware is shared among multiple tenants with logical isolation |
| **Private Cloud** | Cloud infrastructure dedicated to a single organisation, either on-premises or hosted exclusively by a third party. Offers full control over security and compliance |
| **Hybrid Cloud** | A combination of public and private cloud, allowing workloads to move between environments. Provides flexibility but adds networking and management complexity |
| **Capital Expenditure (CapEx)** | Upfront spending on physical infrastructure (servers, datacenters) that is depreciated over time |
| **Operational Expenditure (OpEx)** | Ongoing spending based on actual consumption, with no upfront cost. Cloud services follow this model |
| **Consumption-Based Pricing** | A billing model where you pay only for the resources you actually use, measured by time, transactions, or data volume |
| **Serverless** | A compute model where the cloud provider manages all infrastructure. Code runs only when triggered, scaling to zero when idle (e.g., Azure Functions) |

## Official Microsoft Documentation

- [Describe cloud computing](https://learn.microsoft.com/en-gb/training/modules/describe-cloud-compute/) — MS Learn module covering all Episode 01 topics
- [What is cloud computing?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/what-is-azure) — Cloud Adoption Framework overview
- [Shared responsibility in the cloud](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) — Detailed breakdown of provider vs customer responsibilities
- [What are public, private, and hybrid clouds?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-are-private-public-hybrid-clouds) — Azure cloud models comparison
- [Azure serverless overview](https://azure.microsoft.com/en-us/solutions/serverless/) — Serverless computing on Azure

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Functions** | Serverless compute; pay-per-execution with scale-to-zero |
| **Azure Virtual Machines** | IaaS compute; you manage the OS and everything above it |
| **Azure ExpressRoute** | Private connection between on-premises and Azure, used in hybrid cloud scenarios |
| **Azure VPN Gateway** | Encrypted tunnel between on-premises and Azure, used in hybrid cloud setups |
| **Azure Arc** | Extends Azure management to on-premises and multi-cloud environments |

## Exam Domain

**Cloud Concepts (25-30%)** — Describe cloud computing
