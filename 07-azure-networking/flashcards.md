# Episode 7: Azure Networking - Flashcards

### Q: What is an Azure Virtual Network (VNet)?
**A:** A VNet is a fundamental building block for your private network in Azure. It enables Azure resources to securely communicate with each other, the internet, and on-premises networks. VNets are scoped to a single region but can be connected across regions using peering.

### Q: What is a subnet in Azure networking?
**A:** A subnet is a range of IP addresses within a VNet that segments the network into smaller sections. Subnets let you organise resources, apply network security group (NSG) rules, and control traffic flow between different parts of your network.

### Q: What is VNet peering?
**A:** VNet peering connects two Azure VNets so that resources in each network can communicate with each other. Traffic between peered VNets uses the Microsoft backbone network (not the public internet). Peering can work within a region or across regions (global peering).

### Q: What is Azure DNS?
**A:** Azure DNS is a hosting service for DNS domains that provides name resolution using Microsoft Azure infrastructure. It supports both public DNS (resolving internet domain names) and private DNS zones (name resolution within VNets).

### Q: What is Azure VPN Gateway?
**A:** VPN Gateway is a virtual network gateway that sends encrypted traffic between an Azure VNet and an on-premises network over the public internet, or between Azure VNets. It supports site-to-site, point-to-site, and VNet-to-VNet connections.

### Q: What is Azure ExpressRoute?
**A:** ExpressRoute provides a private, dedicated connection between your on-premises network and Azure that does not traverse the public internet. It offers higher bandwidth, lower latency, and more reliability than typical internet connections, ideal for enterprise workloads.

### Q: What is the difference between VPN Gateway and ExpressRoute?
**A:** VPN Gateway sends encrypted traffic over the public internet and is more cost-effective for moderate bandwidth needs. ExpressRoute uses a private connection through a connectivity provider, offering higher bandwidth (up to 100 Gbps), lower latency, and greater reliability, but at a higher cost.

### Q: What is a public endpoint in Azure?
**A:** A public endpoint is an IP address accessible from the internet, allowing external users and services to connect to an Azure resource. By default, many Azure PaaS services (like Storage and SQL) have public endpoints.

### Q: What is a private endpoint in Azure?
**A:** A private endpoint is a network interface that uses a private IP address from your VNet to connect to an Azure PaaS service. It effectively brings the service into your VNet, eliminating exposure to the public internet.

### Q: What is a Network Security Group (NSG)?
**A:** An NSG contains security rules that allow or deny inbound and outbound network traffic to Azure resources. NSGs can be associated with subnets or individual network interfaces, acting as a basic firewall for controlling traffic flow.

### Q: What is a point-to-site VPN connection?
**A:** A point-to-site (P2S) VPN connects an individual client computer to an Azure VNet. It is useful for remote workers who need to connect to Azure resources from a home or remote location without needing a full site-to-site VPN appliance.

### Q: What is a site-to-site VPN connection?
**A:** A site-to-site (S2S) VPN connects an entire on-premises network to an Azure VNet through an IPsec/IKE tunnel. It requires a VPN device on-premises and an Azure VPN Gateway, enabling all on-premises users to access Azure resources.
