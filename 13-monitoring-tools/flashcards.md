# Episode 13: Monitoring Tools - Flashcards

### Q: What is Azure Advisor?
**A:** Azure Advisor is a free personalised recommendation engine that analyses your deployed Azure resources and provides best-practice recommendations across five categories: Reliability, Security, Performance, Cost, and Operational Excellence.

### Q: What is Azure Service Health?
**A:** Azure Service Health is a collection of services that notify you about Azure service issues, planned maintenance, and health advisories that may affect your resources. It combines three components: Azure Status, Service Health, and Resource Health.

### Q: What is the difference between Azure Status, Service Health, and Resource Health?
**A:** Azure Status provides a global view of the health of all Azure services across all regions. Service Health provides a personalised view of the Azure services and regions you are actually using. Resource Health provides the health status of your individual deployed resources.

### Q: What is Azure Monitor?
**A:** Azure Monitor is a comprehensive platform for collecting, analysing, and acting on telemetry from Azure and on-premises environments. It collects metrics and logs from resources and can trigger alerts, autoscale actions, and visualisations.

### Q: What is Log Analytics in Azure Monitor?
**A:** Log Analytics is a tool within Azure Monitor for writing and running log queries against data collected in Azure Monitor Logs. It uses Kusto Query Language (KQL) to query, filter, and analyse log data from Azure resources, providing deep operational insights.

### Q: What are Azure Monitor alerts?
**A:** Alerts proactively notify you when Azure Monitor detects a threshold being crossed in your metrics or logs. You define alert rules with conditions, and when triggered, alerts can send notifications (email, SMS), run Azure Functions, trigger Logic Apps, or create ITSM tickets.

### Q: What is Application Insights?
**A:** Application Insights is an Azure Monitor feature for application performance management (APM). It monitors live web applications, detects performance anomalies, and provides analytics tools to diagnose issues and understand user behaviour. It supports .NET, Java, Node.js, Python, and more.

### Q: What types of data does Azure Monitor collect?
**A:** Azure Monitor collects two fundamental types of data: Metrics (numerical time-series data describing resource performance, collected at regular intervals) and Logs (structured or unstructured event records stored in Log Analytics workspaces for detailed query and analysis).

### Q: What are the five categories of Azure Advisor recommendations?
**A:** Reliability (ensuring business-critical applications are resilient), Security (detecting threats and vulnerabilities), Performance (improving application speed), Cost (optimising and reducing spending), and Operational Excellence (achieving process and workflow efficiency).

### Q: How does Azure Service Health help with planned maintenance?
**A:** Service Health notifies you in advance about planned maintenance events that could affect your Azure services. It provides details about what is happening, which resources are affected, and suggested actions you can take to minimise impact.

### Q: What can you do with Azure Monitor metrics?
**A:** You can visualise metrics in charts and dashboards, set up alert rules based on threshold values, use metrics to trigger autoscale actions, export metrics data for external analysis, and query near-real-time performance data for all Azure resources.

### Q: What is the difference between Azure Advisor and Azure Monitor?
**A:** Azure Advisor provides one-time or periodic best-practice recommendations to improve your resources. Azure Monitor continuously collects and analyses operational telemetry in real time, enabling alerts, diagnostics, and visualisations for ongoing monitoring.
