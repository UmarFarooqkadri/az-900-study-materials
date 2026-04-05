# Episode 13: Monitoring Tools — Cheatsheet

## One-Page Summary

Azure provides a layered monitoring approach. Azure Advisor gives proactive best-practice recommendations across reliability, security, performance, cost, and operations. Azure Service Health tracks Azure platform issues affecting your services. Azure Monitor is the central platform for collecting metrics and logs, setting alerts, and building dashboards. Log Analytics lets you query log data with KQL for deep analysis. Application Insights monitors live web applications for performance, availability, and anomalies.

## Key Facts

- **Azure Advisor** provides recommendations in 5 categories: reliability, security, performance, cost, operational excellence
- Advisor recommendations are **personalised** based on your actual Azure configuration and usage
- **Azure Service Health** has three components: Azure Status (global), Service Health (your services), Resource Health (your resources)
- Service Health lets you set up **alerts** for Azure outages and planned maintenance affecting your resources
- **Azure Monitor** collects two types of data: **Metrics** (numbers) and **Logs** (text/events)
- Metrics are stored for **93 days** by default
- Logs are stored in a **Log Analytics workspace** and queried with **KQL**
- **Alerts** trigger when a metric crosses a threshold or a log query returns results
- Alert actions include: email, SMS, webhook, Azure Function, Logic App, ITSM
- **Application Insights** supports .NET, Node.js, Java, Python — auto-instrumentation or SDK
- App Insights tracks: request rates, response times, failure rates, dependency calls, page views
- App Insights provides **smart detection** — automatically identifies performance anomalies

## Monitoring Tools — Decision Table

| Tool | Use When |
|------|----------|
| **Azure Advisor** | You want proactive recommendations to optimise your Azure environment |
| **Azure Service Health** | You need to know if an Azure platform issue is affecting your resources |
| **Azure Monitor (Metrics)** | You need real-time numerical data (CPU, memory, requests) |
| **Azure Monitor (Logs)** | You need to query and analyse detailed log data |
| **Log Analytics** | You need to run complex queries across multiple data sources |
| **Azure Monitor Alerts** | You need automated notifications when something crosses a threshold |
| **Application Insights** | You need to monitor live web application performance and diagnose issues |

## Azure Service Health — Three Levels

| Level | Scope | Use Case |
|-------|-------|----------|
| **Azure Status** | All regions, all services | Is there a widespread Azure outage? |
| **Service Health** | Your regions, your services | Is a service I use affected by an issue or maintenance? |
| **Resource Health** | Your specific resources | Is my specific VM or database having problems? |

## Azure Monitor — Data Types

| Data Type | What It Is | Storage | Query Tool |
|-----------|-----------|---------|-----------|
| **Metrics** | Numerical time-series (CPU %, request count) | 93 days (default) | Metrics Explorer |
| **Logs** | Text events, traces, performance data | Log Analytics workspace | KQL in Log Analytics |

## Azure Advisor Categories

| Category | Example Recommendation |
|----------|----------------------|
| **Reliability** | Enable VM backup, add availability zones |
| **Security** | Enable MFA, fix network security misconfigurations |
| **Performance** | Right-size underutilised VMs, enable caching |
| **Cost** | Delete unused resources, buy reserved instances |
| **Operational Excellence** | Set up Service Health alerts, configure diagnostics |

## Application Insights Key Features

| Feature | Description |
|---------|-------------|
| **Live Metrics** | Real-time performance data stream |
| **Smart Detection** | Automatic anomaly detection for failures and performance |
| **Application Map** | Visual dependency map of application components |
| **Availability Tests** | Synthetic monitoring — ping your app from multiple locations |
| **Transaction Diagnostics** | End-to-end tracing of individual requests |
| **Usage Analytics** | Page views, user sessions, custom events |
