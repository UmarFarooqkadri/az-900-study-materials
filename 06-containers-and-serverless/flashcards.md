# Episode 6: Containers and Serverless - Flashcards

### Q: What is the key difference between containers and virtual machines?
**A:** VMs virtualise the hardware and include a full operating system, while containers virtualise the operating system and share the host OS kernel. Containers are more lightweight, start faster, and use fewer resources than VMs.

### Q: What is Azure Container Instances (ACI)?
**A:** ACI is the fastest and simplest way to run a container in Azure. It is a PaaS offering that lets you run containers without managing virtual machines or adopting container orchestration. ACI is ideal for simple, isolated container workloads.

### Q: What is Azure Kubernetes Service (AKS)?
**A:** AKS is a managed container orchestration service that simplifies deploying and managing containerised applications at scale. Azure manages the Kubernetes control plane, while you manage the agent nodes. AKS handles health monitoring, scaling, and updates.

### Q: What is Azure App Service?
**A:** Azure App Service is a fully managed PaaS for building, deploying, and scaling web apps, REST APIs, and mobile backends. It supports .NET, Java, Node.js, Python, PHP, and Ruby. App Service handles infrastructure, patching, and scaling automatically.

### Q: What are Azure Functions?
**A:** Azure Functions is a serverless compute service that lets you run event-driven code without managing infrastructure. You write the function code, and Azure handles scaling, execution, and resource management. You only pay for the compute time your code actually uses.

### Q: What is the difference between Azure Functions and Azure App Service?
**A:** Azure Functions is event-driven and scales automatically to zero when not in use (true serverless). App Service is an always-on platform for hosting web applications and APIs. Functions are best for short-lived, event-triggered tasks, while App Service suits full web applications.

### Q: What triggers can invoke Azure Functions?
**A:** Azure Functions can be triggered by HTTP requests, timers (scheduled execution), queue messages, blob storage events, Cosmos DB changes, Event Hub events, and many other Azure service events.

### Q: What are the Azure Functions hosting plans?
**A:** The three main plans are: Consumption plan (true serverless, auto-scales, pay per execution), Premium plan (pre-warmed instances, VNet connectivity, no cold start), and Dedicated (App Service) plan (runs on existing App Service infrastructure with predictable billing).

### Q: When would you use containers over serverless?
**A:** Use containers when you need full control over the runtime environment, have long-running processes, need specific OS-level dependencies, want to run microservices architectures, or need to run the same container across multiple environments (dev, test, prod).

### Q: What is the benefit of App Service deployment slots?
**A:** Deployment slots let you deploy a new version of your app to a staging slot, test it, and then swap it with the production slot with zero downtime. If something goes wrong, you can swap back immediately.

### Q: What is a container image?
**A:** A container image is a lightweight, standalone, executable package that includes everything needed to run a piece of software: code, runtime, system tools, libraries, and settings. Images are stored in registries like Azure Container Registry.

### Q: What is Azure Container Registry (ACR)?
**A:** ACR is a managed Docker registry service for storing and managing container images. It integrates with ACI and AKS for seamless deployment, supports geo-replication, and provides role-based access control for image security.
