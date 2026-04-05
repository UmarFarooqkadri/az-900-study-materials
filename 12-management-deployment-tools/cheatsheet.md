# Episode 12: Management & Deployment Tools — Cheatsheet

## One-Page Summary

Azure provides multiple ways to manage resources. The Azure Portal is a web GUI for visual management. Azure CLI and Azure PowerShell are command-line tools for scripting and automation. Azure Cloud Shell provides a browser-based terminal with both tools pre-installed. Azure Arc extends Azure management to on-premises and multi-cloud resources. For infrastructure as code, ARM templates (JSON) and Bicep (simplified DSL) define infrastructure declaratively, ensuring repeatable and consistent deployments.

## Key Facts

- **Azure Portal** is best for visual exploration, one-off tasks, and dashboards
- **Azure CLI** uses `az` commands — popular with Linux/macOS developers and Bash scripting
- **Azure PowerShell** uses `Az` cmdlets — popular with Windows admins and existing PowerShell workflows
- **Cloud Shell** requires no local installation — runs in the browser with persistent storage
- Cloud Shell supports both **Bash** (CLI) and **PowerShell** modes
- **Azure Arc** brings Azure Policy, RBAC, and Azure Monitor to non-Azure servers and Kubernetes clusters
- **ARM templates** are JSON, declarative, and idempotent — rerunning produces the same result
- **Bicep** compiles to ARM JSON but is shorter, more readable, and supports modules
- Bicep is **not a separate service** — it is a language that produces ARM templates
- All management tools (Portal, CLI, PowerShell, SDK) go through the **ARM API** layer

## Management Tools — Decision Table

| Tool | Best For | Interface |
|------|----------|-----------|
| **Azure Portal** | Visual management, dashboards, learning Azure | Web GUI |
| **Azure CLI** | Scripting, automation, Linux/macOS workflows | Command line (`az`) |
| **Azure PowerShell** | Scripting, automation, Windows admin workflows | Command line (`Az` module) |
| **Azure Cloud Shell** | Quick access without local setup | Browser-based terminal |
| **Azure Mobile App** | Monitoring alerts and basic tasks on the go | Mobile app |

## Azure CLI vs PowerShell

| Aspect | Azure CLI | Azure PowerShell |
|--------|-----------|-----------------|
| Syntax | `az vm create --name myVM` | `New-AzVM -Name myVM` |
| Platform | Windows, macOS, Linux | Windows, macOS, Linux |
| Shell | Bash, Cmd, PowerShell | PowerShell |
| Background | Linux/developer-focused | Windows admin-focused |
| Output format | JSON (default), table, tsv | PowerShell objects |

## ARM Templates vs Bicep

| Aspect | ARM Templates | Bicep |
|--------|--------------|-------|
| Language | JSON | Domain-specific language |
| Readability | Verbose, deeply nested | Concise, clean syntax |
| Tooling | Mature, widely documented | VS Code extension, first-party |
| Modularity | Linked/nested templates | Native module support |
| Learning curve | Higher (JSON syntax) | Lower |
| Output | JSON (native) | Compiles to ARM JSON |
| Microsoft support | Fully supported | Fully supported (recommended) |

## Azure Arc — What It Extends

| Capability | On-Premises / Multi-Cloud |
|-----------|--------------------------|
| **Azure Policy** | Enforce governance rules on non-Azure servers |
| **Azure RBAC** | Manage access to non-Azure resources |
| **Azure Monitor** | Collect metrics and logs from anywhere |
| **Azure Update Manager** | Patch non-Azure servers from Azure |
| **Azure Defender** | Security monitoring for hybrid resources |

## IaC Benefits

- **Consistency** — same template, same result every time
- **Version control** — track changes in Git like application code
- **Automation** — deploy via CI/CD pipelines, not manual clicks
- **Idempotency** — rerunning a deployment does not create duplicates
- **Documentation** — the template itself documents the infrastructure
