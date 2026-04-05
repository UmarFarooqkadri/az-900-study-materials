# Episode 12: Management & Deployment Tools — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Portal** | A web-based GUI for managing Azure resources. Provides dashboards, resource creation wizards, and visual monitoring. Accessible from any browser |
| **Azure Cloud Shell** | A browser-based shell environment (Bash or PowerShell) built into the Azure Portal. Pre-authenticated and pre-configured with Azure tools. Requires a storage account for persistence |
| **Azure CLI** | A cross-platform command-line tool for managing Azure resources. Uses `az` commands (e.g., `az vm create`). Available on Windows, macOS, Linux, and Cloud Shell |
| **Azure PowerShell** | A set of PowerShell cmdlets for managing Azure resources. Uses `Az` module commands (e.g., `New-AzVM`). Available on Windows, macOS, Linux, and Cloud Shell |
| **Azure Arc** | A service that extends Azure management and governance (Policy, RBAC, monitoring) to resources running outside Azure — on-premises servers, other clouds (AWS, GCP), and edge environments |
| **Infrastructure as Code (IaC)** | Managing and provisioning infrastructure through code files rather than manual configuration. Ensures repeatable, consistent, and version-controlled deployments |
| **Azure Resource Manager (ARM) Templates** | JSON files that define the infrastructure and configuration of Azure resources. Declarative — you describe what you want, and ARM handles the deployment order and dependencies |
| **Bicep** | A domain-specific language (DSL) that simplifies authoring ARM templates. Compiles to ARM JSON but uses a cleaner, more readable syntax. First-party, maintained by Microsoft |

## Official Microsoft Documentation

- [Describe features and tools for managing and deploying Azure resources](https://learn.microsoft.com/en-gb/training/modules/describe-features-tools-manage-deploy-azure-resources/) — MS Learn module for Episode 12
- [Azure Portal overview](https://learn.microsoft.com/en-us/azure/azure-portal/azure-portal-overview) — Web-based management interface
- [Azure CLI overview](https://learn.microsoft.com/en-us/cli/azure/what-is-azure-cli) — Command-line management
- [Azure PowerShell overview](https://learn.microsoft.com/en-us/powershell/azure/what-is-azure-powershell) — PowerShell-based management
- [Azure Arc overview](https://learn.microsoft.com/en-us/azure/azure-arc/overview) — Multi-cloud and hybrid management
- [ARM templates overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/templates/overview) — JSON infrastructure as code
- [Bicep overview](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) — Simplified ARM template language

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Resource Manager (ARM)** | The management layer that processes all deployment requests |
| **Azure Cloud Shell** | Browser-based access to CLI and PowerShell |
| **Azure Arc** | Extends Azure governance to non-Azure resources |
| **Azure DevOps** | CI/CD pipelines for automating ARM/Bicep deployments |
| **GitHub Actions** | Alternative CI/CD for automating Azure deployments |
| **Terraform** | Third-party IaC tool that also supports Azure (alternative to ARM/Bicep) |

## Exam Domain

**Azure Management and Governance (30-35%)** — Describe features and tools for managing and deploying Azure resources
