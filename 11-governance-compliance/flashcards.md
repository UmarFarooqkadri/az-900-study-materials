# Episode 11: Governance and Compliance - Flashcards

### Q: What is Microsoft Purview?
**A:** Microsoft Purview is a unified data governance solution that helps organisations manage and govern data across on-premises, multi-cloud, and SaaS environments. It provides data discovery, classification, lineage tracking, and compliance management in a single platform.

### Q: What is Azure Policy?
**A:** Azure Policy is a service that creates, assigns, and manages policies to enforce rules and effects over Azure resources. Policies ensure resources remain compliant with corporate standards and SLAs. For example, a policy can restrict which VM sizes can be created or require tags on all resources.

### Q: What is the difference between Azure Policy and RBAC?
**A:** Azure Policy focuses on resource properties and ensures compliance during deployment and for existing resources (what can be configured). RBAC focuses on user actions and controls what users can do at a given scope (who can do what). They are complementary -- Policy controls the resource, RBAC controls the user.

### Q: What are Azure Policy initiatives?
**A:** An initiative is a collection of related Azure Policy definitions grouped together to track compliance for a larger goal. For example, an initiative might bundle multiple policies required for a regulatory standard like ISO 27001 into a single assignable unit.

### Q: What are resource locks in Azure?
**A:** Resource locks prevent accidental deletion or modification of Azure resources. There are two lock types: CanNotDelete (users can read and modify but not delete) and ReadOnly (users can read but not modify or delete). Locks can be applied at the resource, resource group, or subscription level.

### Q: How do resource locks interact with RBAC?
**A:** Resource locks apply regardless of RBAC permissions. Even an Owner-role user cannot delete a resource with a CanNotDelete lock until the lock is removed. Locks act as an additional safety layer on top of RBAC permissions.

### Q: What is the Microsoft Service Trust Portal?
**A:** The Service Trust Portal is a website that provides access to Microsoft's security, privacy, and compliance documentation. It includes audit reports, compliance guides, data protection information, and trust documents that help organisations assess Microsoft cloud services.

### Q: What happens when Azure Policy finds a non-compliant resource?
**A:** Azure Policy can flag the resource as non-compliant, deny the resource change, alter the resource to add required configuration (e.g., append a required tag), deploy a related resource if missing, or audit existing resources and report. The specific action depends on the policy effect.

### Q: What are the common Azure Policy effects?
**A:** Key effects include: Deny (blocks the resource creation/update), Audit (creates a warning but allows the action), Append (adds additional settings to the resource), DeployIfNotExists (deploys a related resource if missing), and Disabled (turns off the policy evaluation).

### Q: How are resource locks inherited?
**A:** Resource locks are inherited from parent scopes. A lock applied at a resource group level applies to all resources within that group. A lock at the subscription level applies to all resource groups and resources in the subscription.

### Q: What compliance features does Microsoft Purview provide?
**A:** Purview provides automated data discovery across your data estate, sensitive data classification, end-to-end data lineage tracking, and a compliance portal with compliance manager to assess and improve your organisation's regulatory compliance posture.
