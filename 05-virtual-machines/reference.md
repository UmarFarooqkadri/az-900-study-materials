# Episode 05: Azure Virtual Machines — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Virtual Machine (VM)** | An IaaS compute resource that provides a full operating system running on shared physical hardware. You manage the OS, patches, and applications |
| **VM Scale Sets (VMSS)** | A service that lets you deploy and manage a group of identical, load-balanced VMs. Scale Sets automatically increase or decrease the number of instances based on demand or a defined schedule |
| **Availability Set** | A logical grouping of VMs within a datacenter that spreads VMs across fault domains and update domains to minimise downtime from hardware failures or planned maintenance |
| **Fault Domain** | A group of VMs that share a common power source and network switch. Spreading VMs across fault domains protects against physical hardware failures |
| **Update Domain** | A group of VMs that can be rebooted together during planned maintenance. Azure updates one update domain at a time |
| **Azure Virtual Desktop (AVD)** | A cloud-hosted desktop and application virtualisation service. Users access a full Windows desktop from any device. Azure manages the infrastructure |
| **VM Image** | A template containing the OS and optionally pre-installed software, used to create new VMs consistently |
| **VM Size / Series** | The hardware specification of a VM (CPU, RAM, storage, GPU). Azure offers general-purpose, compute-optimised, memory-optimised, storage-optimised, and GPU series |

## Official Microsoft Documentation

- [Describe Azure compute and networking services](https://learn.microsoft.com/en-gb/training/modules/describe-azure-compute-networking-services/) — MS Learn module covering VMs and networking
- [Azure Virtual Machines overview](https://learn.microsoft.com/en-us/azure/virtual-machines/overview) — Full VM documentation
- [VM Scale Sets overview](https://learn.microsoft.com/en-us/azure/virtual-machine-scale-sets/overview) — Autoscaling groups of VMs
- [Availability sets overview](https://learn.microsoft.com/en-us/azure/virtual-machines/availability-set-overview) — Fault and update domains
- [Azure Virtual Desktop overview](https://learn.microsoft.com/en-us/azure/virtual-desktop/overview) — Desktop virtualisation

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Load Balancer** | Distributes traffic across VMs in a Scale Set or availability set |
| **Azure Managed Disks** | Block storage for VMs (OS disk, data disks) |
| **Azure Bastion** | Secure RDP/SSH access to VMs without exposing public IP addresses |
| **Azure Virtual Network** | Required for VM networking — every VM needs a VNet and subnet |
| **Azure Spot VMs** | Unused Azure capacity at steep discounts, can be evicted at any time |
| **Azure Dedicated Host** | Physical server dedicated to your organisation for compliance requirements |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe Azure compute and networking services
