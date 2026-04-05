# Episode 06: Containers & Serverless — Cheatsheet

## One-Page Summary

Containers package your app and its dependencies into a portable unit that shares the host OS kernel, starting in seconds. Azure Container Instances (ACI) runs single containers quickly with no orchestration. Azure Kubernetes Service (AKS) manages multi-container architectures with automatic scaling and self-healing. Azure App Service is a fully managed PaaS for web apps where you just deploy code. Azure Functions is serverless compute that runs code only when triggered, scaling to zero when idle. Each option trades control for convenience.

## Key Facts

- **Containers** share the host OS kernel — lighter and faster than VMs (seconds vs minutes to start)
- **ACI** = simplest way to run a container. No VMs, no cluster. Per-second billing
- ACI is ideal for **batch jobs, build agents, and quick tasks** — not multi-container architectures
- **AKS** = managed Kubernetes. Azure runs the control plane; you manage worker nodes
- AKS is for **microservices** that need orchestration, auto-scaling, and self-healing
- Kubernetes has a **steep learning curve** — only use it when orchestration is truly needed
- **App Service** supports .NET, Node.js, Python, Java, PHP — no infrastructure management
- App Service **deployment slots** allow zero-downtime releases (stage then swap)
- **Azure Functions** = serverless, event-driven, scale to zero
- Functions have a **5-minute default execution limit** on the Consumption plan
- **Cold starts** add latency to the first invocation after idle
- Functions are not suited for **long-running or continuous** workloads

## Containers vs VMs

| Aspect | VM | Container |
|--------|-----|-----------|
| Isolation | Full OS + kernel | Shared kernel, process-level |
| Start time | Minutes | Seconds |
| Size | Gigabytes | Megabytes |
| Density | Few per host | Dozens per host |
| Use case | Full OS control, custom software | Portable apps, microservices |

## Compute Decision Table

| Service | Use When | You Manage | Azure Manages |
|---------|----------|------------|---------------|
| **VM** | Full OS control needed | Everything above hardware | Hardware |
| **ACI** | Quick single-container tasks | Container image | Infrastructure |
| **AKS** | Multi-container orchestration | Nodes, manifests | Control plane |
| **App Service** | Web apps and APIs | Code | OS, scaling, patching |
| **Azure Functions** | Event-driven, short tasks | Function code | Everything else |

## Azure Functions Trigger Types

| Trigger | Fires When |
|---------|-----------|
| HTTP | An HTTP request is received |
| Timer | A scheduled time is reached (CRON expression) |
| Blob Storage | A file is uploaded or modified in a container |
| Queue Storage | A message arrives in a storage queue |
| Service Bus | A message arrives in a Service Bus queue or topic |
| Cosmos DB | A document is created or updated |
| Event Grid | An event is published to Event Grid |
