# Episode 10: Cost Management — Cheatsheet

## One-Page Summary

Azure costs depend on resource type, consumption, region, and bandwidth. Before deploying, use the Pricing Calculator to estimate costs and the TCO Calculator to compare on-premises vs cloud. After deployment, Azure Cost Management + Billing provides cost analysis, budgets, and alerts. Resource tags organise spending by department, project, or environment. Save money with Reserved Instances (1-3 year commitment), Spot VMs (unused capacity), and Azure Hybrid Benefit (bring existing licences).

## Key Facts

- **Pricing Calculator** = estimate before you deploy (free to use)
- **TCO Calculator** = compare on-premises vs Azure total cost (includes hardware, power, labour)
- **Cost Management** = monitor and optimise after deployment
- **Inbound data** to Azure is free; **outbound data** is charged per GB
- **Reserved Instances** save up to 72% (1-year or 3-year commitment)
- **Spot VMs** save up to 90% but can be evicted with 30 seconds notice
- **Azure Hybrid Benefit** reuses Windows Server / SQL Server licences on Azure
- **Tags** are key-value pairs — they do not inherit from parent resource groups by default
- Tags can be enforced via **Azure Policy** (e.g., require a "CostCentre" tag on all resources)
- Budgets in Cost Management trigger **alerts** at configurable thresholds (e.g., 80%, 100%)
- **Azure Advisor** recommends cost savings: unused resources, right-sizing, reservations

## Cost Optimisation Strategies

| Strategy | Savings | Trade-off |
|----------|---------|-----------|
| **Reserved Instances** | Up to 72% | 1-3 year commitment, less flexibility |
| **Spot VMs** | Up to 90% | Can be evicted at any time |
| **Azure Hybrid Benefit** | Up to 40% | Requires existing licences with Software Assurance |
| **Right-sizing** | Varies | Requires monitoring to identify oversized resources |
| **Auto-shutdown** | Varies | VMs off during non-business hours |
| **Dev/Test pricing** | Varies | Discounted rates for non-production workloads |

## Azure Cost Tools — Decision Framework

| Tool | Use When |
|------|----------|
| **Pricing Calculator** | Estimating cost of new services before deployment |
| **TCO Calculator** | Building a business case: on-prem vs Azure migration |
| **Cost Management + Billing** | Monitoring, analysing, and optimising ongoing spend |
| **Azure Advisor (Cost)** | Getting automated recommendations to reduce waste |
| **Resource Tags** | Tracking costs by department, project, or environment |

## Bandwidth Pricing Quick Reference

| Direction | Cost |
|-----------|------|
| Inbound (data into Azure) | Free |
| Outbound (first 5 GB/month) | Free |
| Outbound (beyond 5 GB/month) | Per-GB charge (varies by region) |
| Between Azure regions | Charged both directions |
| Within same region/VNet | Free |

## Tag Strategy Example

| Tag Key | Example Values | Purpose |
|---------|---------------|---------|
| `CostCentre` | CC-1234, CC-5678 | Chargeback to department |
| `Environment` | Production, Staging, Dev | Filter costs by environment |
| `Project` | ProjectAlpha, ProjectBeta | Track spending per project |
| `Owner` | umar.kadri, dev-team | Identify who is responsible |
| `AutoShutdown` | true, false | Identify VMs for scheduled shutdown |
