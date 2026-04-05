# Episode 07: Azure Networking — Cheatsheet

## One-Page Summary

Azure Virtual Networks (VNets) provide isolated networking for your cloud resources. VNets are divided into subnets for segmentation and security. VNet peering connects two VNets privately over the Microsoft backbone. Azure DNS handles name resolution for both public domains and private VNet resources. To connect on-premises networks to Azure, use VPN Gateway (encrypted over the internet) for cost-effective connectivity or ExpressRoute (private dedicated connection) for higher bandwidth and reliability.

## Key Facts

- **VNets** are scoped to a single region but can peer across regions (global peering)
- Resources in the **same VNet** can communicate by default
- Resources in **different VNets** cannot communicate unless you set up peering, VPN, or a gateway
- VNet peering is **non-transitive** — if A peers with B and B peers with C, A cannot reach C unless A also peers with C
- **NSGs** filter traffic at the subnet or NIC level using priority-based rules (lower number = higher priority)
- **VPN Gateway** encrypts traffic over the public internet — cheaper, but variable latency
- **ExpressRoute** is a private connection — higher bandwidth, consistent latency, but more expensive
- ExpressRoute does **not** encrypt traffic by default (it's a private circuit, not a VPN)
- **Azure DNS** supports both public zones (internet-facing) and private zones (VNet-internal)
- **Private endpoints** bring Azure services (Storage, SQL, etc.) into your VNet with a private IP

## Connectivity Options — Decision Table

| Option | Use When | Traffic Path | Bandwidth |
|--------|----------|-------------|-----------|
| **VNet Peering** | Connecting two Azure VNets | Microsoft backbone | High (network limits) |
| **VPN Gateway (S2S)** | Connecting on-prem to Azure | Encrypted over internet | Up to 10 Gbps |
| **VPN Gateway (P2S)** | Individual devices to Azure | Encrypted over internet | Limited per client |
| **ExpressRoute** | High-bandwidth, reliable on-prem to Azure | Private circuit | 50 Mbps to 100 Gbps |

## VPN Gateway vs ExpressRoute

| Aspect | VPN Gateway | ExpressRoute |
|--------|-------------|-------------|
| Connection type | Encrypted tunnel over internet | Private dedicated circuit |
| Encryption | Built-in (IPsec/IKE) | Not by default (add VPN over ER) |
| Bandwidth | Up to 10 Gbps | Up to 100 Gbps |
| Latency | Variable (internet) | Predictable (private) |
| Cost | Lower | Higher |
| Setup time | Minutes | Weeks (provider provisioning) |
| Best for | Dev/test, small workloads | Production, large data transfers |

## Network Security Layers

| Layer | Tool | Scope |
|-------|------|-------|
| **Subnet / NIC** | Network Security Group (NSG) | Port/IP-level filtering |
| **VNet** | Azure Firewall | Centralised traffic filtering |
| **Application** | Application Gateway + WAF | HTTP/HTTPS protection |
| **Global** | Azure DDoS Protection | Volumetric attack mitigation |
| **Access** | Azure Bastion | Secure RDP/SSH without public IP |

## VNet Design Checklist

- Define an address space that does not overlap with on-premises or other VNets
- Create subnets for different workload tiers (web, app, data)
- Apply NSGs to each subnet with least-privilege rules
- Use Private Endpoints for Azure PaaS services (Storage, SQL)
- Set up Azure DNS private zones for internal name resolution
