# Episode 5: Virtual Machines - Flashcards

### Q: What is an Azure Virtual Machine?
**A:** An Azure VM is an IaaS offering that provides a virtualised server you can use like a physical computer. You control the operating system, software, and configuration. VMs are ideal when you need full control over the computing environment.

### Q: What are Azure VM Scale Sets?
**A:** VM Scale Sets let you create and manage a group of identical, load-balanced VMs. The number of VM instances can automatically increase or decrease based on demand or a defined schedule, providing high availability and application resilience.

### Q: What are Azure availability sets?
**A:** Availability sets are a logical grouping of VMs that ensures they are distributed across separate fault domains and update domains within a datacenter. This protects against hardware failures and planned maintenance by ensuring not all VMs go offline at once.

### Q: What is a fault domain?
**A:** A fault domain is a group of VMs that share a common power source and network switch. By spreading VMs across multiple fault domains (up to 3), Azure protects your application from physical hardware failures affecting a single rack.

### Q: What is an update domain?
**A:** An update domain is a group of VMs that can be rebooted at the same time during planned maintenance. Azure cycles through update domains one at a time, so only a portion of your VMs are down during patching. You can have up to 20 update domains.

### Q: What is Azure Virtual Desktop?
**A:** Azure Virtual Desktop (AVD) is a desktop and app virtualisation service that runs in the cloud. It provides a full Windows desktop experience accessible from any device, with centralised security management and multi-session Windows 11/10 support.

### Q: What resources are needed when provisioning a VM?
**A:** When creating a VM, you also need associated resources: a virtual network (VNet) for connectivity, a network interface card (NIC), an OS disk (managed disk), optionally a public IP address, and a network security group (NSG) for firewall rules.

### Q: When should you use VMs instead of other compute options?
**A:** Use VMs when you need full control over the operating system, need to run custom software, require specific OS configurations, are performing lift-and-shift migrations from on-premises, or need to run legacy applications that require a specific environment.

### Q: What is the difference between availability zones and availability sets?
**A:** Availability zones protect against entire datacenter failures by placing VMs in physically separate datacenters within a region. Availability sets protect against hardware failures within a single datacenter by distributing VMs across fault domains and update domains.

### Q: How does VM Scale Set autoscaling work?
**A:** Autoscaling rules monitor metrics like CPU usage, memory, or queue length. When a defined threshold is exceeded (e.g., CPU > 75%), the scale set automatically adds VM instances. When demand drops below another threshold, instances are removed. This ensures performance while controlling costs.

### Q: What is a key advantage of Azure Virtual Desktop over traditional VDI?
**A:** AVD supports Windows 10/11 multi-session, allowing multiple users to share a single VM while each getting a full Windows desktop experience. This dramatically reduces infrastructure costs compared to traditional VDI, which requires one VM per user.
