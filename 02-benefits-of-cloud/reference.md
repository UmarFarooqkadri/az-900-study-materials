# Episode 02: Benefits of Cloud Services — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **High Availability (HA)** | The ability of a system to remain operational with minimal downtime, typically measured as a percentage uptime (e.g., 99.9% = 8.76 hours downtime/year) |
| **Service Level Agreement (SLA)** | A formal commitment from a cloud provider guaranteeing a specific level of uptime or performance. Azure SLAs vary by service (e.g., 99.95% for VMs with Availability Zones) |
| **Scalability** | The ability to adjust resources to meet demand. Includes vertical scaling (scaling up/down) and horizontal scaling (scaling out/in) |
| **Vertical Scaling** | Adding more power to an existing resource (e.g., upgrading a VM from 2 CPUs to 8 CPUs). Also called scaling up/down |
| **Horizontal Scaling** | Adding more instances of a resource (e.g., going from 1 VM to 10 VMs behind a load balancer). Also called scaling out/in |
| **Reliability** | The ability of a system to recover from failures and continue functioning, often through geographic distribution and redundancy |
| **Predictability** | Confidence in consistent performance and cost. Performance predictability through autoscaling; cost predictability through monitoring and forecasting tools |
| **Security** | The cloud provider offers tools and infrastructure to protect resources. Shared responsibility applies — the provider secures the foundation, you secure your configuration and data |
| **Governance** | The ability to enforce organisational standards and regulatory compliance through policies, auditing, and automated rules |
| **Manageability** | Two dimensions: management *of* the cloud (autoscaling, template deployments, monitoring) and management *through* the cloud (portal, CLI, APIs, PowerShell) |

## Official Microsoft Documentation

- [Describe the benefits of using cloud services](https://learn.microsoft.com/en-gb/training/modules/describe-benefits-use-cloud-services/) — MS Learn module for Episode 02
- [Azure SLA summary](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services) — Official SLA documents for all Azure services
- [Azure regions and availability zones](https://learn.microsoft.com/en-us/azure/reliability/availability-zones-overview) — How Azure achieves reliability through geographic distribution
- [Overview of autoscale in Azure](https://learn.microsoft.com/en-us/azure/azure-monitor/autoscale/autoscale-overview) — Autoscaling for performance predictability

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Availability Zones** | Physically separate datacenters within a region for high availability |
| **VM Scale Sets** | Horizontal scaling of virtual machines with autoscale rules |
| **Azure Load Balancer** | Distributes traffic across multiple instances for HA and scalability |
| **Azure Monitor** | Tracks performance metrics for predictability and governance |
| **Azure Policy** | Enforces governance rules across subscriptions and resource groups |
| **Azure Cost Management** | Provides cost predictability through budgets, alerts, and forecasting |

## Exam Domain

**Cloud Concepts (25-30%)** — Describe the benefits of using cloud services
