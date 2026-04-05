# Episode 13: Monitoring Tools — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Advisor** | A personalised recommendation engine that analyses your Azure configuration and usage, then provides best-practice recommendations across five categories: reliability, security, performance, cost, and operational excellence |
| **Azure Service Health** | A suite of tools that tracks the health of Azure services in the regions you use. Includes Azure Status (global), Service Health (your services), and Resource Health (your specific resources) |
| **Azure Status** | A global dashboard showing the health of all Azure services across all regions. For widespread outages |
| **Service Health** | A personalised view of Azure service issues, planned maintenance, and health advisories that affect the specific services and regions you are using |
| **Resource Health** | A view of the health of individual Azure resources (e.g., a specific VM). Shows whether the resource is running normally or experiencing issues |
| **Azure Monitor** | A comprehensive monitoring platform that collects, analyses, and acts on telemetry from Azure, on-premises, and multi-cloud environments. Central hub for metrics, logs, alerts, and dashboards |
| **Azure Monitor Metrics** | Numerical time-series data collected at regular intervals (e.g., CPU percentage, memory usage, request count). Stored for 93 days |
| **Azure Monitor Logs** | Text-based log data and telemetry stored in a Log Analytics workspace. Queried using Kusto Query Language (KQL) |
| **Log Analytics** | A tool within Azure Monitor for writing and running KQL queries against log data. Used for deep analysis, troubleshooting, and building custom reports |
| **Kusto Query Language (KQL)** | The query language used in Log Analytics to search, filter, aggregate, and visualise log data |
| **Azure Monitor Alerts** | Automated notifications triggered when metrics or logs cross defined thresholds. Alerts can send emails, SMS, trigger webhooks, or run automated actions |
| **Application Insights** | An Application Performance Management (APM) feature of Azure Monitor. Monitors live web applications for performance, availability, and usage. Detects anomalies, traces requests, and provides dependency maps |

## Official Microsoft Documentation

- [Describe monitoring tools in Azure](https://learn.microsoft.com/en-gb/training/modules/describe-monitoring-tools-azure/) — MS Learn module for Episode 13
- [Azure Advisor overview](https://learn.microsoft.com/en-us/azure/advisor/advisor-overview) — Best-practice recommendations
- [Azure Service Health overview](https://learn.microsoft.com/en-us/azure/service-health/overview) — Service health tracking
- [Azure Monitor overview](https://learn.microsoft.com/en-us/azure/azure-monitor/overview) — Comprehensive monitoring platform
- [Log Analytics overview](https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview) — Query and analyse logs
- [Azure Monitor alerts](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview) — Automated notifications
- [Application Insights overview](https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview) — Application performance monitoring

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Monitor** | Central monitoring hub for all Azure telemetry |
| **Log Analytics Workspace** | Storage and query engine for Azure Monitor Logs |
| **Application Insights** | APM for web applications, part of Azure Monitor |
| **Azure Advisor** | Recommendations engine (not real-time monitoring) |
| **Azure Service Health** | Azure platform health tracking |
| **Microsoft Sentinel** | Cloud-native SIEM that builds on Log Analytics for security monitoring |
| **Azure Workbooks** | Interactive reports and dashboards built from Monitor data |

## Exam Domain

**Azure Management and Governance (30-35%)** — Describe monitoring tools in Azure
