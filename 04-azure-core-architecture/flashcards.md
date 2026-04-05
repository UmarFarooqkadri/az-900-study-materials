# Episode 4: Azure Core Architecture - Flashcards

### Q: What is an Azure region?
**A:** An Azure region is a geographical area containing one or more datacenters that are networked together with a low-latency network. Azure has 60+ regions worldwide, giving you the flexibility to deploy resources close to your users.

### Q: What are Azure region pairs?
**A:** Region pairs are two Azure regions within the same geography that are paired together for disaster recovery. If one region suffers an outage, services automatically fail over to the paired region. For example, East US is paired with West US.

### Q: What are Azure sovereign regions?
**A:** Sovereign regions are Azure instances isolated from the main Azure cloud to meet compliance and legal requirements. Examples include Azure Government (for US government agencies) and Azure China (operated by 21Vianet). These regions have restricted access and separate compliance certifications.

### Q: What are Azure availability zones?
**A:** Availability zones are physically separate datacenters within an Azure region. Each zone has its own independent power, cooling, and networking. They protect against datacenter-level failures and provide a minimum of three zones in enabled regions.

### Q: What is an Azure datacenter?
**A:** An Azure datacenter is a physical facility that houses Azure's computing infrastructure, including servers, storage, and networking equipment. Datacenters are grouped into regions and availability zones, and they are secured with strict physical and logical access controls.

### Q: What is an Azure resource?
**A:** An Azure resource is any manageable item available through Azure, such as a virtual machine, storage account, database, or virtual network. Every Azure service you create or use is a resource.

### Q: What is an Azure resource group?
**A:** A resource group is a logical container for Azure resources. Every resource must belong to exactly one resource group. Resource groups help you organise, manage, and apply policies to related resources as a unit. Deleting a resource group deletes all resources within it.

### Q: What is an Azure subscription?
**A:** An Azure subscription is a billing and access-control boundary. It links to an Azure account and provides authenticated and authorised access to Azure resources. You can use multiple subscriptions to separate environments (dev, test, prod) or organisational structures.

### Q: What are Azure management groups?
**A:** Management groups are containers that help you manage access, policy, and compliance across multiple Azure subscriptions. You can nest management groups up to six levels deep, and policies applied to a management group are inherited by all subscriptions beneath it.

### Q: How is the Azure resource hierarchy structured?
**A:** The hierarchy from top to bottom is: Management Groups > Subscriptions > Resource Groups > Resources. Management groups contain subscriptions, subscriptions contain resource groups, and resource groups contain individual resources.

### Q: Can a resource belong to more than one resource group?
**A:** No. Each Azure resource can belong to only one resource group at a time. However, resources in a resource group can span different Azure regions. You can move a resource from one resource group to another.

### Q: What happens when you apply a policy at the management group level?
**A:** Policies applied at the management group level are automatically inherited by all subscriptions, resource groups, and resources nested underneath that management group. This enables governance at scale across an entire organisation.

### Q: What is the purpose of having multiple Azure subscriptions?
**A:** Multiple subscriptions allow organisations to create separate billing boundaries, access-control boundaries, and environments. Common patterns include separate subscriptions for development, testing, and production, or for different departments or business units.
