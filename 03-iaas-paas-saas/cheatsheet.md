# Episode 03: IaaS vs PaaS vs SaaS — Cheatsheet

## One-Page Summary

Cloud services are categorised into three models based on how much the provider manages for you. IaaS gives you virtualised hardware and maximum control — you manage the OS upward. PaaS abstracts the OS and runtime so you focus only on your application code and data. SaaS delivers a complete, ready-to-use application. As you move from IaaS to SaaS, you trade control for convenience. The shared responsibility model shifts accordingly: with IaaS you manage almost everything; with SaaS the provider manages almost everything.

## Key Facts

- **IaaS** = you rent infrastructure (VMs, networks, storage) and manage everything from the OS up
- **PaaS** = you deploy code; the provider manages OS, patching, scaling, and runtime
- **SaaS** = you use the application; the provider manages everything
- IaaS is best for **lift-and-shift migrations** and custom environments
- PaaS is best for **developers** who want to focus on code, not infrastructure
- SaaS is best for **end users** who need ready-to-use software
- You always remain responsible for your **data, identities, and access controls** regardless of model
- PaaS eliminates OS patching but limits what you can customise at the OS level
- SaaS is the least flexible but the lowest maintenance

## IaaS vs PaaS vs SaaS — Comparison Table

| Aspect | IaaS | PaaS | SaaS |
|--------|------|------|------|
| **You manage** | OS, middleware, runtime, app, data | App, data | Data, configuration |
| **Provider manages** | Physical hardware, network, virtualisation | OS, middleware, runtime, hardware | Everything except config |
| **Flexibility** | Highest | Medium | Lowest |
| **Maintenance effort** | Highest | Medium | Lowest |
| **Use case** | Custom VMs, legacy apps, dev/test | Web apps, APIs, databases | Email, CRM, collaboration |
| **Azure example** | Azure VMs | Azure App Service, Azure SQL | Microsoft 365, Dynamics 365 |

## Responsibility Matrix

| Layer | IaaS | PaaS | SaaS |
|-------|------|------|------|
| Physical datacenter | Provider | Provider | Provider |
| Networking | Provider | Provider | Provider |
| Virtualisation | Provider | Provider | Provider |
| Operating system | **You** | Provider | Provider |
| Middleware / runtime | **You** | Provider | Provider |
| Application | **You** | **You** | Provider |
| Data | **You** | **You** | **You** |
| Identity & access | **You** | **You** | **You** |

## Decision Framework

| Choose... | When... |
|-----------|---------|
| **IaaS** | You need full control over the OS, are migrating existing VMs, or require custom software installations |
| **PaaS** | You want to deploy application code without managing infrastructure, OS patches, or scaling |
| **SaaS** | You need a ready-to-use application with minimal setup and no development effort |
