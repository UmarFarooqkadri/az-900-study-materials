# Episode 10: Cost Management - Flashcards

### Q: What factors affect Azure costs?
**A:** Key cost factors include resource type and configuration, region (prices vary by geography), bandwidth (inbound data is usually free, outbound data is billed by zone), reserved vs. pay-as-you-go pricing, and the Azure Marketplace for third-party solutions.

### Q: What is the Azure Pricing Calculator?
**A:** The Pricing Calculator is a web tool that lets you estimate the cost of Azure services before you deploy them. You can configure resources (region, tier, instances) and get a monthly cost estimate. It helps with budgeting and comparing service options.

### Q: What is the Total Cost of Ownership (TCO) Calculator?
**A:** The TCO Calculator helps you estimate cost savings by comparing the cost of running workloads on-premises versus in Azure. You input your current infrastructure details, and it generates a report showing potential savings over 1-5 years.

### Q: What is Azure Cost Management?
**A:** Azure Cost Management is a built-in tool for monitoring, allocating, and optimising cloud costs. It provides cost analysis dashboards, budget alerts, spending recommendations, and export capabilities. It helps organisations track spending and identify areas to reduce costs.

### Q: What are resource tags and how do they help with cost management?
**A:** Tags are key-value pairs (e.g., Department: Marketing, Environment: Production) applied to Azure resources. They help organise resources for cost tracking, billing reports, and chargeback. Tags are not inherited by default and must be applied at each resource level.

### Q: What is a budget in Azure Cost Management?
**A:** A budget sets a spending threshold for a subscription or resource group. You can configure alerts at different percentages (e.g., 50%, 75%, 100%) to notify stakeholders when spending approaches or exceeds the budget. Budgets do not automatically stop resource usage.

### Q: What is the difference between the Pricing Calculator and the TCO Calculator?
**A:** The Pricing Calculator estimates costs for specific Azure services you plan to deploy. The TCO Calculator compares the total cost of your current on-premises infrastructure against the equivalent Azure infrastructure, showing potential savings from migration.

### Q: How does choosing an Azure region affect pricing?
**A:** Azure pricing varies by region due to differences in demand, power costs, local taxes, and operational expenses. Deploying resources in a less expensive region can reduce costs, but you must balance this against latency and data residency requirements.

### Q: What are Azure Reservations?
**A:** Azure Reservations let you commit to one-year or three-year plans for multiple products (VMs, storage, databases) in exchange for significant discounts -- up to 72% compared to pay-as-you-go pricing. They are best suited for predictable, steady-state workloads.

### Q: How is network bandwidth billed in Azure?
**A:** Inbound data transfers (data going into Azure) are generally free. Outbound data transfers (data leaving Azure) are billed based on the volume of data and the billing zone. Data transfers between Azure services in the same region are often free.

### Q: What is the Azure Marketplace?
**A:** The Azure Marketplace is an online store for purchasing solutions and services built on or designed for Azure, from both Microsoft and third-party vendors. Costs from Marketplace purchases appear on your Azure bill alongside native service costs.

### Q: How can you use tags for cost allocation and chargeback?
**A:** By tagging resources with department, project, or cost centre identifiers, you can filter and group costs in Cost Management reports. This enables accurate chargeback to business units and helps identify which teams or projects are driving cloud spend.
