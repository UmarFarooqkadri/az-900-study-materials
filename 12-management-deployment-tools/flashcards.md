# Episode 12: Management and Deployment Tools - Flashcards

### Q: What is the Azure Portal?
**A:** The Azure Portal is a web-based, graphical user interface for managing Azure resources. It provides dashboards, guided wizards, and a unified console for building, managing, and monitoring everything from simple web apps to complex cloud deployments.

### Q: What is Azure Cloud Shell?
**A:** Azure Cloud Shell is a browser-based shell experience hosted in Azure that provides a pre-configured environment for managing Azure resources. It supports both Bash (with Azure CLI) and PowerShell (with Azure PowerShell module), and requires no local installation.

### Q: What is the Azure CLI?
**A:** Azure CLI is a cross-platform command-line tool for managing Azure resources. Commands use a `az` prefix (e.g., `az vm create`). It can be installed locally on Windows, macOS, and Linux, or used through Azure Cloud Shell.

### Q: What is Azure PowerShell?
**A:** Azure PowerShell is a set of cmdlets for managing Azure resources directly from the PowerShell command line. It uses verb-noun commands (e.g., `New-AzVM`). It is available on Windows, macOS, and Linux, and is also accessible via Cloud Shell.

### Q: What is the main difference between Azure CLI and Azure PowerShell?
**A:** Both tools manage the same Azure resources and can perform the same tasks. Azure CLI uses a Bash-style syntax (`az vm create`), while Azure PowerShell uses PowerShell cmdlet syntax (`New-AzVM`). The choice typically depends on which shell environment you are most comfortable with.

### Q: What is Azure Arc?
**A:** Azure Arc extends Azure management and governance to resources outside of Azure, including on-premises servers, Kubernetes clusters, and databases running in other clouds. It lets you manage hybrid and multi-cloud resources using the same Azure tools, policies, and RBAC.

### Q: What is Infrastructure as Code (IaC)?
**A:** IaC is the practice of managing and provisioning infrastructure through machine-readable configuration files rather than manual processes. It enables consistent, repeatable deployments, version control of infrastructure, and reduces configuration drift.

### Q: What are ARM templates?
**A:** Azure Resource Manager (ARM) templates are JSON files that define the infrastructure and configuration for Azure deployments. They are declarative, meaning you specify what you want and ARM handles the how. Templates support parameters, variables, functions, and dependencies.

### Q: What is Bicep?
**A:** Bicep is a domain-specific language (DSL) for deploying Azure resources declaratively. It is a simpler, more readable alternative to ARM JSON templates. Bicep files are compiled into ARM templates before deployment, so they have full feature parity with ARM.

### Q: What are the benefits of ARM templates over manual deployment?
**A:** ARM templates provide repeatable, consistent deployments (idempotent). They can be version-controlled in source repositories, validated before deployment, support parallel resource creation, and can orchestrate complex deployments with dependencies.

### Q: What resources can Azure Arc manage?
**A:** Azure Arc can manage servers (Windows and Linux machines outside Azure), Kubernetes clusters (running anywhere), Azure data services (running on any infrastructure), SQL Server instances, and virtual machines on other platforms (like VMware or Azure Stack HCI).

### Q: What is declarative versus imperative deployment?
**A:** Declarative deployment (ARM templates, Bicep) specifies the desired end state and the tool figures out how to achieve it. Imperative deployment (CLI, PowerShell scripts) specifies the exact step-by-step commands to execute. ARM templates and Bicep are declarative; CLI and PowerShell are imperative.
