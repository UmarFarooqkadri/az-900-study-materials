# Episode 03: IaaS vs PaaS vs SaaS — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Infrastructure as a Service (IaaS)** | The cloud provider supplies virtualised hardware (VMs, networking, storage). You manage the OS, middleware, runtime, and applications. Maximum flexibility, maximum responsibility |
| **Platform as a Service (PaaS)** | The provider manages the OS, middleware, and runtime. You manage the application code and data. Designed for developers who want to deploy without managing infrastructure |
| **Software as a Service (SaaS)** | A complete application delivered over the internet. The provider manages everything. You configure and use the software (e.g., Microsoft 365, Dynamics 365) |
| **Middleware** | Software that sits between the OS and your application, handling things like messaging, authentication, or API management |
| **Runtime** | The execution environment for your application code (e.g., .NET runtime, Node.js, Python interpreter) |
| **Lift and Shift** | A migration strategy where existing on-premises applications are moved to cloud VMs with minimal changes. Common IaaS use case |

## Official Microsoft Documentation

- [Describe cloud service types](https://learn.microsoft.com/en-gb/training/modules/describe-cloud-service-types/) — MS Learn module for Episode 03
- [What is IaaS?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-iaas) — Azure IaaS overview
- [What is PaaS?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-paas) — Azure PaaS overview
- [What is SaaS?](https://azure.microsoft.com/en-us/resources/cloud-computing-dictionary/what-is-saas) — Azure SaaS overview
- [Shared responsibility model](https://learn.microsoft.com/en-us/azure/security/fundamentals/shared-responsibility) — How responsibility shifts across IaaS/PaaS/SaaS

## Related Azure Services

| Service | Category | Description |
|---------|----------|-------------|
| **Azure Virtual Machines** | IaaS | Full VM with OS-level control |
| **Azure Virtual Network** | IaaS | Software-defined networking |
| **Azure Disk Storage** | IaaS | Managed disks for VMs |
| **Azure App Service** | PaaS | Managed web app hosting |
| **Azure SQL Database** | PaaS | Managed relational database |
| **Azure Functions** | PaaS / Serverless | Event-driven code execution |
| **Azure Cosmos DB** | PaaS | Globally distributed NoSQL database |
| **Microsoft 365** | SaaS | Productivity suite (Word, Excel, Teams) |
| **Dynamics 365** | SaaS | Business applications (CRM, ERP) |

## Exam Domain

**Cloud Concepts (25-30%)** — Describe cloud service types
