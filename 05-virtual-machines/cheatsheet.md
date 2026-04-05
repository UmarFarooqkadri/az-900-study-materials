# Episode 05: Azure Virtual Machines — Cheatsheet

## One-Page Summary

Azure Virtual Machines provide IaaS compute with full OS-level control. When you need multiple identical VMs that scale automatically, use VM Scale Sets. To protect against hardware failure and planned maintenance within a datacenter, use Availability Sets (which spread VMs across fault domains and update domains). For cloud-hosted desktops accessible from any device, Azure Virtual Desktop provides a managed solution. VMs require supporting resources: a virtual network, a network interface, an OS disk, and optionally a public IP and data disks.

## Key Facts

- VMs are **IaaS** — you manage the OS, patches, and applications
- Every VM requires: **VNet + subnet, NIC, OS disk** (minimum)
- VM sizes determine CPU, RAM, storage, and GPU specs — pick the right series for your workload
- **VM Scale Sets** auto-scale identical VMs from 0 to 1,000 instances
- Scale Sets work with Azure Load Balancer or Application Gateway
- **Availability Sets** spread VMs across up to 3 fault domains and 20 update domains
- Fault domains protect against **hardware failure** (shared rack/power)
- Update domains protect against **planned maintenance** (rebooted one at a time)
- **Availability Zones** > Availability Sets for higher resilience (datacenter-level isolation)
- **Azure Virtual Desktop** supports multi-session Windows 11, reducing licensing costs
- AVD data can remain in the user's region for compliance

## Resources Required to Create a VM

| Resource | Required | Purpose |
|----------|----------|---------|
| Virtual Network + Subnet | Yes | Network connectivity |
| Network Interface (NIC) | Yes | Connects VM to the VNet |
| OS Disk (Managed Disk) | Yes | Boots the operating system |
| Public IP Address | No | Internet-facing access |
| Data Disks | No | Additional storage |
| Network Security Group | No (but recommended) | Firewall rules for the VM |

## Availability Options — Decision Framework

| Option | Protects Against | SLA | Use When |
|--------|-----------------|-----|----------|
| **Single VM (Premium SSD)** | Nothing (best effort) | 99.9% | Dev/test, non-critical workloads |
| **Availability Set** | Rack failure, planned maintenance | 99.95% | Multiple VMs in the same datacenter |
| **Availability Zones** | Entire datacenter failure | 99.99% | Production workloads needing high availability |
| **VM Scale Sets** | Demand changes | Varies | Auto-scaling identical workloads |

## VM Series Quick Reference

| Series | Optimised For | Example Use Case |
|--------|--------------|-----------------|
| **B-series** | Burstable, low-cost | Dev/test, small web servers |
| **D-series** | General purpose | Enterprise apps, databases |
| **E-series** | Memory optimised | In-memory analytics, large caches |
| **F-series** | Compute optimised | Batch processing, gaming servers |
| **N-series** | GPU | Machine learning, 3D rendering |
| **L-series** | Storage optimised | Big data, large databases |
