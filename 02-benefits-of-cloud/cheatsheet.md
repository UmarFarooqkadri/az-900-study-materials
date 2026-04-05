# Episode 02: Benefits of Cloud Services — Cheatsheet

## One-Page Summary

Cloud services provide key benefits that traditional on-premises infrastructure cannot easily match. High availability keeps systems running with guaranteed uptime SLAs. Scalability lets you grow or shrink resources on demand (vertically or horizontally). Reliability comes from global distribution and redundancy. Predictability covers both performance (autoscaling) and cost (monitoring and forecasting). Security, governance, and manageability round out the benefits, giving organisations tools to protect, enforce standards, and manage infrastructure efficiently.

## Key Facts

- **High availability** is measured in "nines" — 99.9% SLA allows ~8.76 hours downtime/year; 99.99% allows ~52 minutes/year
- **Vertical scaling** = bigger machine (more CPU/RAM on one VM)
- **Horizontal scaling** = more machines (add VM instances behind a load balancer)
- **Reliability** uses geographic distribution — if one region fails, others continue serving
- **Performance predictability** = autoscaling matches resources to demand automatically
- **Cost predictability** = monitoring tools and budgets prevent bill surprises
- **Security** is shared — provider secures physical infrastructure, you secure data and configuration
- **Governance** = Azure Policy, role-based access control, audit logs enforce organisational rules
- **Manageability of the cloud** = autoscaling, template deployments, monitoring, alerts
- **Manageability through the cloud** = Azure Portal, CLI, PowerShell, REST APIs

## Benefits at a Glance

| Benefit | What It Means | Azure Example |
|---------|--------------|---------------|
| **High Availability** | Systems stay running with minimal downtime | Availability Zones, SLAs |
| **Scalability** | Adjust resources to match demand | VM Scale Sets, autoscale |
| **Reliability** | Recover from failures, keep functioning | Multi-region deployments |
| **Predictability** | Consistent performance and cost | Autoscale, Cost Management |
| **Security** | Protect resources and data | DDoS protection, encryption |
| **Governance** | Enforce standards and compliance | Azure Policy, RBAC |
| **Manageability** | Manage resources efficiently | Portal, CLI, ARM templates |

## SLA Quick Reference

| SLA | Downtime per Year | Downtime per Month |
|-----|-------------------|-------------------|
| 99% | 3.65 days | 7.31 hours |
| 99.9% | 8.76 hours | 43.8 minutes |
| 99.95% | 4.38 hours | 21.9 minutes |
| 99.99% | 52.6 minutes | 4.38 minutes |
| 99.999% | 5.26 minutes | 26.3 seconds |

## Scaling Comparison

| Aspect | Vertical Scaling (Up/Down) | Horizontal Scaling (Out/In) |
|--------|---------------------------|----------------------------|
| How | Add CPU/RAM to existing resource | Add more resource instances |
| Limit | Hardware maximum of the VM size | Virtually unlimited |
| Downtime | May require restart | No downtime (add behind LB) |
| Best for | Databases, single-instance apps | Web servers, stateless apps |
