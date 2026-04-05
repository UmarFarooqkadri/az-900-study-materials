# Episode 11: Governance & Compliance — Cheatsheet

## One-Page Summary

As cloud environments grow, governance ensures everyone follows the rules. Microsoft Purview provides visibility into your data estate with automatic classification and data mapping. Azure Policy enforces organisational standards by denying non-compliant deployments and auditing existing resources. Policy initiatives bundle multiple policies for compliance frameworks. Resource locks protect critical resources from accidental deletion (CanNotDelete) or any modification (ReadOnly), overriding RBAC permissions. The Service Trust Portal provides audit reports and compliance documentation to prove Azure meets regulatory standards.

## Key Facts

- **Purview** scans SQL, Storage, Cosmos DB, and more to build a unified data map
- Purview **automatically classifies** sensitive data types (credit cards, national IDs, etc.)
- **Azure Policy** can **deny** non-compliant deployments or **audit** existing resources
- Policies are assigned at **management group, subscription, or resource group** scope
- An **initiative** is a collection of related policies — like a compliance rulebook
- Azure provides **built-in initiatives** for ISO 27001, NIST, CIS, and more
- **Resource locks** override RBAC — even an Owner cannot delete a locked resource without first removing the lock
- **CanNotDelete** = read and modify allowed, delete blocked
- **ReadOnly** = read only, no modifications, no deletions
- Locks apply at **resource, resource group, or subscription** level and are inherited by child resources
- **Service Trust Portal** provides independent third-party audit reports
- Use the portal when an auditor asks for GDPR, SOC 2, or HIPAA compliance evidence

## Governance Tools — Decision Table

| Tool | Use When |
|------|----------|
| **Microsoft Purview** | You need to discover, classify, and govern data across your entire estate |
| **Azure Policy** | You need to enforce organisational rules and prevent non-compliant deployments |
| **Policy Initiatives** | You need to enforce a compliance framework (ISO 27001, NIST, etc.) rather than individual rules |
| **Resource Locks** | You need to protect critical resources from accidental deletion or modification |
| **Service Trust Portal** | You need to prove that Azure meets specific compliance or regulatory standards |

## Resource Locks Comparison

| Lock Type | Read | Modify | Delete |
|-----------|------|--------|--------|
| **No lock** | Yes | Yes | Yes |
| **CanNotDelete** | Yes | Yes | No |
| **ReadOnly** | Yes | No | No |

## Azure Policy Effects

| Effect | What Happens |
|--------|-------------|
| **Deny** | Blocks the resource creation or modification that violates the policy |
| **Audit** | Allows the action but logs it as non-compliant in the compliance dashboard |
| **Append** | Adds specified fields to the resource (e.g., add a required tag) |
| **DeployIfNotExists** | Deploys a related resource if it does not already exist |
| **Disabled** | Policy is not enforced (useful for testing) |

## Policy vs Lock vs RBAC

| Tool | Controls | Scope |
|------|----------|-------|
| **RBAC** | Who can do what (permissions) | Management group, subscription, RG, resource |
| **Azure Policy** | What is allowed to be created/configured (rules) | Management group, subscription, RG |
| **Resource Lock** | Whether a resource can be modified or deleted (protection) | Subscription, RG, resource |

Key difference: RBAC controls **who**, Policy controls **what**, Locks control **whether**.
