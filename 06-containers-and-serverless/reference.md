# Episode 06: Containers & Serverless — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Container** | A lightweight, portable package containing an application, its dependencies, and a thin runtime layer. Containers share the host OS kernel, making them faster to start and more resource-efficient than VMs |
| **Container Image** | A read-only template used to create container instances. Stored in a container registry (e.g., Azure Container Registry, Docker Hub) |
| **Azure Container Instances (ACI)** | The fastest and simplest way to run a container in Azure. No VM management, no orchestration — just provide an image, pick CPU/memory, and it runs. Per-second billing |
| **Azure Kubernetes Service (AKS)** | A managed Kubernetes cluster in Azure. Azure manages the control plane; you manage worker nodes and deployment manifests. Built for multi-container microservice architectures |
| **Kubernetes** | An open-source container orchestration platform that handles automatic scaling, rolling deployments, self-healing, service discovery, and load balancing across containers |
| **Azure App Service** | A fully managed PaaS platform for hosting web apps, REST APIs, and mobile backends. Supports .NET, Node.js, Python, Java, and PHP. Handles OS, patching, scaling, and load balancing |
| **Deployment Slots** | An App Service feature that lets you stage a new version of your app alongside production and swap them with zero downtime |
| **Azure Functions** | A serverless compute service that runs code only when triggered by an event (HTTP request, queue message, blob upload, timer). Scales to zero when idle |
| **Serverless** | A cloud model where the provider manages all infrastructure. You deploy only function code, and the provider handles provisioning, scaling, and billing per execution |
| **Cold Start** | The latency added when a serverless function is invoked after being idle, as the platform needs to allocate resources and load the function |

## Official Microsoft Documentation

- [Describe Azure compute and networking services](https://learn.microsoft.com/en-gb/training/modules/describe-azure-compute-networking-services/) — MS Learn module for Episode 06
- [Azure Container Instances overview](https://learn.microsoft.com/en-us/azure/container-instances/container-instances-overview) — Serverless containers
- [Azure Kubernetes Service overview](https://learn.microsoft.com/en-us/azure/aks/what-is-aks) — Managed Kubernetes
- [Azure App Service overview](https://learn.microsoft.com/en-us/azure/app-service/overview) — Managed web hosting
- [Azure Functions overview](https://learn.microsoft.com/en-us/azure/azure-functions/functions-overview) — Serverless compute
- [Azure Container Registry](https://learn.microsoft.com/en-us/azure/container-registry/container-registry-intro) — Private container image storage

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Container Registry (ACR)** | Private registry for storing and managing container images |
| **Azure Container Apps** | Serverless container hosting with built-in scaling, an alternative between ACI and AKS |
| **Azure Load Balancer** | Distributes traffic to AKS worker nodes |
| **Azure Application Gateway** | Layer 7 load balancing with WAF for App Service and AKS |
| **Azure Service Bus** | Message queue that can trigger Azure Functions |
| **Azure Blob Storage** | Blob events can trigger Azure Functions |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe Azure compute and networking services
