# Episode 07: Azure Networking — Reference

## Key Terms and Definitions

| Term | Definition |
|------|-----------|
| **Azure Virtual Network (VNet)** | A logically isolated network in Azure where you deploy resources. VNets have their own address space, subnets, and security rules. Resources within a VNet can communicate by default |
| **Subnet** | A range of IP addresses within a VNet. Used to segment resources and apply network security rules. Each subnet can have its own Network Security Group (NSG) |
| **VNet Peering** | A connection between two VNets that enables resources in each to communicate using private IP addresses. Traffic stays on the Microsoft backbone — no public internet. Works across regions (global peering) |
| **Azure DNS** | A hosting service for DNS domains, using Microsoft's global network of name servers. Provides name resolution for resources within VNets and for public-facing domains |
| **Private DNS Zone** | A DNS zone used for name resolution within VNets, so resources can find each other by name instead of IP address |
| **Network Security Group (NSG)** | A set of security rules that filter inbound and outbound network traffic to resources in a VNet. Rules are based on source/destination IP, port, and protocol |
| **Azure VPN Gateway** | A gateway that sends encrypted traffic between an Azure VNet and an on-premises network over the public internet (Site-to-Site VPN) or to individual devices (Point-to-Site VPN) |
| **Azure ExpressRoute** | A private, dedicated connection between your on-premises network and Azure that does not traverse the public internet. Provides higher bandwidth, lower latency, and more reliability than VPN |
| **Public Endpoint** | A resource accessible over the public internet via a public IP address |
| **Private Endpoint** | A network interface with a private IP in your VNet, connecting to an Azure service over a private link. Traffic stays on the Microsoft network |

## Official Microsoft Documentation

- [Describe Azure compute and networking services](https://learn.microsoft.com/en-gb/training/modules/describe-azure-compute-networking-services/) — MS Learn module for Episode 07
- [Azure Virtual Network overview](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-networks-overview) — VNet fundamentals
- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview) — Connecting VNets
- [Azure DNS overview](https://learn.microsoft.com/en-us/azure/dns/dns-overview) — DNS hosting in Azure
- [VPN Gateway overview](https://learn.microsoft.com/en-us/azure/vpn-gateway/vpn-gateway-about-vpngateways) — Encrypted tunnels to on-premises
- [ExpressRoute overview](https://learn.microsoft.com/en-us/azure/expressroute/expressroute-introduction) — Private connectivity to Azure
- [Private Link overview](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) — Private endpoints for Azure services

## Related Azure Services

| Service | Relevance |
|---------|-----------|
| **Azure Firewall** | Cloud-native firewall for filtering traffic across VNets |
| **Azure Application Gateway** | Layer 7 load balancer with WAF capabilities |
| **Azure Load Balancer** | Layer 4 load balancer for distributing traffic |
| **Azure DDoS Protection** | Protection against distributed denial-of-service attacks |
| **Azure Bastion** | Secure RDP/SSH access to VMs without public IPs |
| **Azure Front Door** | Global load balancing and CDN for web applications |
| **Network Watcher** | Network diagnostics and monitoring tools |

## Exam Domain

**Azure Architecture and Services (35-40%)** — Describe Azure compute and networking services
