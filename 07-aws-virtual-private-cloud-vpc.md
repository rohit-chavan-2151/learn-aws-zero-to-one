## AWS VPC (Virtual Private Cloud)

Amazon Virtual Private Cloud (Amazon VPC) is a service that lets you launch AWS resources in a logically isolated virtual network that you define. This virtual network closely resembles a traditional network that you'd operate in your own data center, with the benefits of using the scalable infrastructure of AWS.
It is a fundamental building block, allowing you to provision a logically isolated virtual network within the AWS cloud. By creating your own VPC, you gain full control over the networking environment, including the ability to define IP address ranges, subnets, routing tables, and connectivity options.

<ins>_**Features of VPC**_</ins> :-

1. **CIDR** : Classless Inter-Domain Routing (CIDR) is an IP address allocation method that improves data routing efficiency on the Internet. Every machine, server, and end-user device that connects to the internet can have a unique number, called an IP address, associated with it. Devices find and communicate with one another by using these IP addresses. Organizations use CIDR to allocate IP addresses flexibly and efficiently in their networks.

- (CIDR) addresses use variable length subnet masking (VLSM) to alter the ratio between the network and host address bits in an IP address. A subnet mask is a set of identifiers that returns the network address’s value from the IP address by turning the host address into zeroes.
- A VLSM sequence allows network administrators to break down an IP address space into subnets of various sizes. Each subnet can have a flexible host count and a limited number of IP addresses. A CIDR IP address appends a suffix value stating the number of network address prefix bits to a normal IP address.
- You can assign IP addresses, both IPv4 and IPv6, to your VPCs and subnets. You can also bring your public IPv4 addresses and IPv6 GUA addresses to AWS and allocate them to resources in your VPC, such as EC2 instances, NAT gateways, and Network Load Balancers.

- With Classless Inter-Domain Routing (CIDR), your have more flexibility in assigning IP addresses and routing data between devices.
  - Reduce IP address wastage : CIDR provides flexibility when you determine the network and host identifier assignments on an IP address. You can use CIDR to provision the required number of IP addresses for a particular network and reduce wastage. Besides, CIDR reduces routing table entries and simplifies data packet routing.
  - Simplify routing and network security : CIDR allows routers to organize IP addresses into multiple subnets more efficiently. A subnet is a smaller network that exists within a network. For example, all devices connected to a router are on the same subnet and have the same IP address prefix. With CIDR, you can create and consolidate multiple subnets. This allows data to reach the destination address without taking unnecessary paths. You can also use CIDR for network security by using the 10.0.0.0/8 notation to restrict traffic to internal traffic only.
  - Create a Virtual Private Cloud : A virtual private cloud (VPC) is a private digital space hosted within the cloud. It allows your organization to provision workloads in an isolated and secure environment. A VPC uses CIDR IP addresses when it transfers data packets between connected devices.
  - Create supernets flexibly : A supernet is a group of subnets with similar network prefixes. CIDR allows flexibility in creating supernets, which isn’t possible in conventional masking architecture. For example, you can combine IP addresses into a single network block using a notation like this: 192.168.0.0/23. This covers both the 192.168.0.1 and 192.168.0.0 subnets. This notation applies a subnet mask of 255.255.254.0 to the IP address, which returns the first 23 bits as the network address. The router needs only one routing table entry to manage data packets between devices on the subnets.

- Classless Inter-Domain Routing (CIDR) format of these addresses is as follows :
  - An individual IPv4 address is 32 bits, with 4 groups of up to 3 decimal digits, 0-255. For example, 10.0.1.0.
  - An IPv4 CIDR block has an IPv4 address followed by a slash and a number from 0 to 32. For example, 10.0.0.0/16 represents 65,536 IPv4 addresses from 10.0.0.0 to 10.0.255.255.
  - An individual IPv6 address is 128 bits, with 8 segments of 4 hexadecimal digits. For example, 2001:0db8:85a3:0000:0000:8a2e:0370:7334. It is not necessary to include the leading zeros in a segment. You can also replace consecutive all-zero segments with double colons (::) one time in an address. Therefore, the example address can be compressed as 2001:db8:85a3::8a2e:370:7334.

2. **IP addressing** : An IP address (Internet Protocol address) is a unique numerical label assigned to every device connected to a computer network that uses the Internet Protocol for communication, acting like a digital return address for sending and receiving data.

- An IP address has two parts :
  - The network address is a series of numerical digits pointing to the network's unique identifier
  - The host address is a series of numbers indicating the host or individual device identifier on the network

- **IP Address Versions** :
  - IPv4 (Internet Protocol version 4) : The traditional standard using 32-bit numeric addresses written in dot-decimal format (e.g., 192.168.1.1), supporting around 4.3 billion unique addresses.
  - IPv6 (Internet Protocol version 6) : The modern standard using 128-bit alphanumeric addresses separated by colons (e.g., 2001:0db8:...), created to support trillions of connected devices.

- **Key Types of IP Addresses** :
  1. Private IP addresses : Private IPv4 or IP addresses are not reachable over the internet, and can be used for communication between the instances in your VPC. When you launch an instance into a VPC, a primary private IP address from the IPv4 address range of the subnet is assigned to the primary network interface (for example, eth0) of the instance. Each instance is also given a private (internal) DNS hostname that resolves to the private IP address of the instance.

  2. Public IP addresses : An AWS public IP address allows resources like Amazon EC2 instances to communicate over the internet. A public IP address is mapped to the primary private IP address through network address translation (NAT). A public IP address is assigned from Amazon's pool of public IP addresses; it's not associated with your account. When a public IP address is disassociated from your instance, it's released back into the pool, and is no longer available for you to use. In certain cases, we release the public IP address from your instance, or assign it a new one.

- **Elastic IP Address** : If you require a persistent public IP address allocated to your account that can be assigned to and removed from instances as you require, use an Elastic IP address instead.
  - An Elastic IP address is a static IPv4 address designed for dynamic cloud computing. An Elastic IP address is allocated to your AWS account, and is yours until you release it. By using an Elastic IP address, you can mask the failure of an instance or software by rapidly remapping the address to another instance in your account. Alternatively, you can specify the Elastic IP address in a DNS record for your domain, so that your domain points to your instance.
  - It is a public IPv4 address, which is reachable from the internet. If you need to connect to an instance that does not have a public IPv4 address, you can associate an Elastic IP address with your instance to enable communication with the internet.

- The following are the basic characteristics of an Elastic IP address:
  - An Elastic IP address is static; it does not change over time.
  - An Elastic IP address is for use in a specific Region only, and cannot be moved to a different Region.
  - An Elastic IP address comes from Amazon's pool of IPv4 addresses, or from a custom IPv4 address pool that you have brought to your AWS account. AWS does not support Elastic IP addresses for IPv6.
  - To use an Elastic IP address, you first allocate one to your account, and then associate it with your instance or a network interface.
  - When you associate an Elastic IP address with an instance, it is also associated with the instance's primary network interface. When you associate an Elastic IP address with a network interface that is attached to an instance, it is also associated with the instance.
  - When you associate an Elastic IP address with an instance or its primary network interface, if the instance already has a public IPv4 address associated with it, that public IPv4 address is released back into Amazon's pool of public IPv4 addresses and the Elastic IP address is associated with the instance instead. You cannot reuse the public IPv4 address previously associated with the instance and you cannot convert that public IPv4 address to an Elastic IP address.
  - You can disassociate an Elastic IP address from a resource, and then associate it with a different resource. To avoid unexpected behavior, ensure that all active connections to the resource named in the existing association are closed before you make the change. After you have associated your Elastic IP address to a different resource, you can reopen your connections to the newly associated resource.
  - A disassociated Elastic IP address remains allocated to your account until you explicitly release it. You are charged for all Elastic IP addresses in your account, regardless of whether they are associated or disassociated with an instance.
  - When you associate an Elastic IP address with an instance that previously had a public IPv4 address, the public DNS host name of the instance changes to match the Elastic IP address.
    - A public DNS hostname in AWS is an external domain name automatically assigned to an Amazon EC2 instance that has a public IPv4 address. It resolve a public DNS host name to the public IPv4 address or the Elastic IP address of the instance outside the network of the instance, and to the private IPv4 address of the instance from within the network of the instance.
  - When you allocate an Elastic IP address from an IP address pool that you have brought to your AWS account, it does not count toward your Elastic IP address limits. By default, all AWS accounts have a quota of five (5) Elastic IP addresses per Region, because public (IPv4) internet addresses are a scarce public resource.
  - When you allocate the Elastic IP addresses, you can associate the Elastic IP addresses with a network border group. This is the location from which we advertise the CIDR block. Setting the network border group limits the CIDR block to this group. If you do not specify the network border group, we set the border group containing all of the Availability Zones in the Region (for example, us-west-2). An Elastic IP address is for use in a specific network border group only.

3. **Subnets** : A subnet is a range of IP addresses in your VPC. A subnet must reside in a single Availability Zone. After you add subnets, you can deploy AWS resources in your VPC. Basically, it is a large network divided into smaller network for better security, network organization, high availability, network management, and traffic management.

The following diagram shows a VPC with subnets in two Availability Zones and an internet gateway. Each Availability Zone has a public subnet and a private subnet.

![SubnetForVPC](https://docs.aws.amazon.com/images/vpc/latest/userguide/images/subnet-diagram.png)

- Subnet routing : Each subnet must be associated with a route table, which specifies the allowed routes for outbound traffic leaving the subnet. Every subnet that you create is automatically associated with the main route table for the VPC. You can change the association, and you can change the contents of the main route table.
- Subnet settings : All subnets have a modifiable attribute that determines whether a network interface created in that subnet is assigned a public IPv4 address and, if applicable, an IPv6 address. This includes the primary network interface (for example, eth0) that's created for an instance when you launch an instance in that subnet. Regardless of the subnet attribute, you can still override this setting for a specific instance during launch.
- Subnet security : To protect your AWS resources, you can use private subnets. Use a bastion host or NAT device to provide internet access to resources, such as EC2 instances, in a private subnet. AWS provides features that you can use to increase security for the resources in your VPC. Security groups allow inbound and outbound traffic for associated resources, such as EC2 instances. Network ACLs allow or deny inbound and outbound traffic at the subnet level. By design, each subnet must be associated with a network ACL. Every subnet that you create is automatically associated with the default network ACL for the VPC. The default network ACL allows all inbound and outbound traffic. You can update the default network ACL, or create custom network ACLs and associate them with your subnets.

- **Types of subnet** :
  - Public subnet – The subnet has a direct route to an internet gateway. Resources in a public subnet can access the public internet. Traffic is routed directly to an Internet Gateway, allowing resources inside to communicate with the public internet. These typically host load balancers, bastion hosts, and NAT gateways.
  - Private subnet – The subnet does not have a direct route to an internet gateway. Resources in a private subnet require a NAT device to access the public internet. You can use a NAT device to allow resources in private subnets to connect to the internet, other VPCs, or on-premises networks. These instances can communicate with services outside the VPC, but they cannot receive unsolicited connection requests.
    - For example, the following diagram shows a NAT device in a public subnet that allows the EC2 instances in a private subnet to connect to the internet through an internet gateway. The NAT device replaces the source IPv4 address of the instances with the address of the NAT device. When sending response traffic to the instances, the NAT device translates the addresses back to the original source IPv4 addresses.

    ![NATDeviceForPrivateSubnet](https://docs.aws.amazon.com/images/vpc/latest/userguide/images/nat-device-overview.png)

  - VPN-only subnet - Traffic is routed to a Virtual Private Gateway for an AWS Site-to-Site VPN connection rather than the public internet.
  - Isolated subnet – The subnet has no routes to destinations outside its VPC. Resources in an isolated subnet can only access or be accessed by other resources in the same VPC.

4. **Routing** : A route table serves as the traffic controller for your virtual private cloud (VPC). Each route table contains a set of rules, called routes, that determine where network traffic from your subnet or gateway is directed.

- When you create a VPC, we also create the main route table for the VPC. You can create additional route tables for your VPC, so that you have more granular control over the network paths for your VPC.
- You can use route tables to specify which networks your VPC can communicate with, such as other VPCs or on-premises networks.
- In an AWS VPC route table, every route rule consists of two core components that control network traffic: Destination (where the traffic wants to go) and Target (the path or resource AWS uses to send it there). Each route specifies a destination (CIDR block or prefix list) and a target (such as an internet gateway, NAT gateway, VPC peering connection, or VPN connection).
  - Destination (The Final Endpoint) : The Destination is the range of IP addresses that outbound network traffic is trying to reach. AWS checks the destination IP address on outgoing data packets against this field to find a matching rule.
  - Target (The Next Hop) : The Target is the specific gateway, network interface, or connection through which AWS sends the traffic to reach its destination. Think of it as the immediate next hop on the network path.
    - Local (local) : Every route table includes a default local target that allows resources within the same VPC to communicate with each other.
    - Internet Gateway (igw-id) : Routes traffic from public subnets out to the public internet.
    - NAT Gateway (nat-id) : Allows instances in private subnets to reach the internet for updates while blocking inbound internet connections.
    - VPC Peering (pcx-id) or Transit Gateway (tgw-id) : Connects traffic privately to other VPCs or on-premises networks.
    - VPC Endpoint (vpce-id) : Directs traffic privately to supported AWS services without traversing the public internet.
- Traffic is routed to targets based on its destination IP address. Route tables enable you to create complex networking architectures that include public subnets, private subnets, VPN-only subnets, and isolated subnets.
- When multiple routes match a packet's IP address, AWS always uses the most specific match (longest prefix match). For example, traffic heading to 10.0.1.5 matches both 0.0.0.0/0 and 10.0.0.0/16, so AWS sends it to local instead of the internet.

5. **Gateway** : You can connect your virtual private cloud (VPC) to other networks, such as other VPCs, the internet, or your on-premises network.

![GatewaysToConnectToOtherNetwork](https://docs.aws.amazon.com/images/vpc/latest/userguide/images/connectivity-overview.png)

- The diagram demonstrates some of these connectivity options. VPC A is connected to the internet through an internet gateway, and the EC2 instance in the private subnet can connect to the internet using a NAT gateway in the public subnet. VPC B is also connected to the internet, but through a direct internet gateway, allowing the EC2 instance in the public subnet to access the internet.
- Moreover, VPC A and VPC B are connected to each other through a VPC peering connection and a transit gateway. The transit gateway has a VPN attachment to a data center, and VPC B has an Direct Connect connection to the same data center. This interconnectivity enables organizations to integrate their cloud resources with on-premises infrastructure, creating a hybrid cloud environment.
- Connecting VPCs to other networks is an important aspect of building cloud infrastructure within AWS. It offers organizations flexibility and control over their networking configurations, allowing them to design VPC architectures that align with their business requirements and security needs. These connectivity options help efficient data flow between various components of a distributed IT landscape, whether they are within the cloud or on-premises.
- AWS provides a range of tools and features to enable these VPC connections, including internet gateways, NAT gateways, VPC peering, transit gateways, and Direct Connect. By using these capabilities, organizations can create secure and integrated cloud environments that seamlessly integrate with their existing IT infrastructure.

- **Internet Gateway** : An internet gateway is a horizontally scaled, redundant, and highly available VPC component that allows communication between your VPC and the internet. It supports IPv4 and IPv6 traffic. It does not cause availability risks or bandwidth constraints on your network traffic. To use an internet gateway, you must attach it to a VPC and configure routing.
  - An internet gateway enables resources in your public subnets (such as EC2 instances) to connect to the internet if the resource has a public IPv4 address or an IPv6 address. Similarly, resources on the internet can initiate a connection to resources in your subnet using the public IPv4 address or IPv6 address. For example, an internet gateway enables you to connect to an EC2 instance in AWS using your local computer.
  - An internet gateway provides a target in your VPC route tables for internet-routable traffic. For communication using IPv4, the internet gateway also performs network address translation (NAT).
  - Routing configuration : If a subnet is associated with a route table that has a route to an internet gateway, it's known as a public subnet. If a subnet is associated with a route table that does not have a route to an internet gateway, it's known as a private subnet.
    - In your public subnet's route table, you can specify a route for the internet gateway to all destinations not explicitly known to the route table (0.0.0.0/0 for IPv4 or ::/0 for IPv6). Alternatively, you can scope the route to a narrower range of IP addresses; for example, the public IPv4 addresses of your company's public endpoints outside of AWS, or the Elastic IP addresses of other Amazon EC2 instances outside your VPC.

  ![InternetGateway](https://docs.aws.amazon.com/images/vpc/latest/userguide/images/internet-gateway-basics.png)
  - In the following diagram, the subnet in Availability Zone A is a public subnet because its route table has a route that sends all internet-bound IPv4 traffic to the internet gateway. The instances in the public subnet must have public IP addresses or Elastic IP addresses to enable communication with the internet over the internet gateway. For comparison, the subnet in Availability Zone B is a private subnet because its route table does not have a route to the internet gateway. Because there is no route to the internet gateway, instances in the private subnet can't communicate with the internet, even if they have public IP addresses.

  - IP addresses and NAT : To enable communication over the internet for IPv4, your instance must have a public IPv4 address. You can either configure your VPC to automatically assign public IPv4 addresses to your instances, or you can assign Elastic IP addresses to your instances.
    - Your instance is only aware of the private (internal) IP address space defined within the VPC and subnet. The internet gateway logically provides the one-to-one NAT on behalf of your instance, so that when traffic leaves your VPC subnet and goes to the internet, the reply address field is set to the public IPv4 address or Elastic IP address of your instance, and not its private IP address.
    - Conversely, traffic that's destined for the public IPv4 address or Elastic IP address of your instance has its destination address translated into the instance's private IPv4 address before the traffic is delivered to the VPC.
    - To enable communication over the internet for IPv6, your VPC and subnet must have an associated IPv6 CIDR block, and your instance must be assigned an IPv6 address from the range of the subnet. IPv6 addresses are globally unique, and therefore public by default.

- **NAT Gateway** : A NAT gateway is a Network Address Translation (NAT) service. You can use a NAT gateway so that instances in a private subnet can connect to services outside your VPC but external services can't initiate a connection with those instances.
  - When you create a NAT gateway, you specify one of the following connectivity types :
    - Public NAT Gateway – (Default) Instances in private subnets can connect to the internet through a public NAT gateway, but the instances can't receive unsolicited inbound connections from the internet. You create a public NAT gateway in a public subnet and must associate an Elastic IP address with the NAT gateway at creation. You route traffic from the NAT gateway to the internet gateway for the VPC. Alternatively, you can use a public NAT gateway to connect to other VPCs or your on-premises network. In this case, you route traffic from the NAT gateway through a transit gateway or a virtual private gateway.
    - Private NAT Gateway – Instances in private subnets can connect to other VPCs or your on-premises network through a private NAT gateway, but the instances can't receive unsolicited inbound connections from the other VPCs or the on-premises network. You can route traffic from the NAT gateway through a transit gateway or a virtual private gateway. You can't associate an Elastic IP address with a private NAT gateway. You can attach an internet gateway to a VPC with a private NAT gateway, but if you route traffic from the private NAT gateway to the internet gateway, the internet gateway drops the traffic.

  - Both private and public NAT gateways map the source private IPv4 address of the instances to the private IPv4 address of the NAT gateway. For a public NAT gateway, the internet gateway then maps the private IPv4 address of the public NAT gateway to the Elastic IP address associated with the NAT gateway.
  - When sending response traffic to the instances, whether it's a public or private NAT gateway, the NAT gateway translates the address back to the original source IP address.
  - Protocols & Performance : It supports TCP, UDP, and ICMP. It handles IPv4 and IPv6 (via NAT64/DNS64). It starts at 5 Gbps and automatically scales up to 100 Gbps (up to 10 million packets per second).
  - High Availability : You can deploy separate NAT gateways across multiple Availability Zones (AZs) for fault tolerance, or use the regional NAT gateway mode to automatically expand and contract across AZs.

- **VPC Endpoint** : Accessing AWS services through AWS PrivateLink. You access an AWS service using an endpoint. The default service endpoints are public interfaces, so you must add an internet gateway to your VPC so that traffic can get from the VPC to the AWS service. If this configuration doesn't work with your network security requirements, you can use AWS PrivateLink to connect your VPC to AWS services as if they were in your VPC, without the use of an internet gateway. You can privately access the AWS services that integrate with AWS PrivateLink using VPC endpoints. You can build and manage all layers of your application stack without using an internet gateway.
  - Access through public service endpoints : The following diagram shows how instances access AWS services through the public service endpoints. Traffic to an AWS service from an instance in a public subnet is routed to the internet gateway for the VPC and then to the AWS service. Traffic to an AWS service from an instance in a private subnet is routed to a NAT gateway, then to the internet gateway for the VPC, and then to the AWS service. While this traffic traverses the internet gateway, it does not leave the AWS network.
    ![PublicServiceEndpoint](https://docs.aws.amazon.com/images/vpc/latest/privatelink/images/access-with-igw.png)

  - Connect through AWS PrivateLink : AWS PrivateLink is a highly available and scalable networking technology that provides private connectivity between Virtual Private Clouds (VPCs), supported AWS services, other AWS accounts, and AWS Marketplace partner services without using internet gateways, NAT devices, public IPs, or VPNs.
    - You do not need to use an internet gateway, NAT device, public IP address, Direct Connect connection, or AWS Site-to-Site VPN connection to allow communication with the service or resource from your private subnets. Therefore, you control the specific API endpoints, sites, services, and resources that are reachable from your VPC.
    - In the following diagram, the VPC on the left has several Amazon EC2 instances in a private subnet and five VPC endpoints - three interface VPC endpoints, a resource VPC endpoint and a service-network VPC endpoint. The first interface VPC endpoint connects to an AWS service. The second interface VPC endpoint connects to a service hosted by another AWS account (a VPC endpoint service). The third interface VPC endpoint connects to an AWS Marketplace partner service. The resource VPC endpoint connects to a database. The service network VPC endpoint connects to a service network.

      ![AWSPrivateLink](https://docs.aws.amazon.com/images/vpc/latest/privatelink/images/use-cases.png)

- **VPC Peering** : A VPC peering connection is a networking connection between two VPCs that enables you to route traffic between them using private IPv4 addresses or IPv6 addresses. Instances in either VPC can communicate with each other as if they are within the same network. You can create a VPC peering connection between your own VPCs, or with a VPC in another AWS account. The VPCs can be in different Regions (also known as an inter-Region VPC peering connection).

  ![VPCPeering](https://docs.aws.amazon.com/images/vpc/latest/peering/images/peering-intro-diagram.png)
  - AWS uses the existing infrastructure of a VPC to create a VPC peering connection; it is neither a gateway nor a VPN connection, and does not rely on a separate piece of physical hardware. There is no single point of failure for communication or a bandwidth bottleneck.
  - A VPC peering connection helps you transfer the data. For example, if you have more than one AWS account, you can peer the VPCs across those accounts to create a file sharing network. You can also use a VPC peering connection to allow other VPCs to access resources you have in one of your VPCs.
  - When you establish peering relationships between VPCs across different AWS Regions, resources in the VPCs (for example, EC2 instances and Lambda functions) in different AWS Regions can communicate with each other using private IP addresses, without using a gateway, VPN connection, or network appliance. The traffic remains in the private IP address space.
  - All inter-Region traffic is encrypted before leaving AWS facilities with no single point of failure, or bandwidth bottleneck. Traffic always stays on the global AWS backbone, and never traverses the public internet, which reduces threats, such as common exploits, and DDoS attacks. Inter-Region VPC peering provides a simple and cost-effective way to share resources between Regions or replicate data for geographic redundancy.

- **AWS Virtual Private Network** : You can connect your VPC to remote networks and users using the following VPN connectivity options.
  - AWS Site-to-Site VPN : You can create an IPsec VPN connection between your VPC and your remote network. On the AWS side of the Site-to-Site VPN connection, a virtual private gateway or transit gateway provides two VPN endpoints (tunnels) for automatic failover. You configure your customer gateway device on the remote side like on-premises of the Site-to-Site VPN connection. You can configure the customer gateway on on-premises side of network, and then you can configure Virtual Private Gateway on the AWS VPC side of network. Once these two are provisioned and created, you can establish a site-to-site VPN to connect them.
  - AWS Client VPN : AWS Client VPN is a managed client-based VPN service that enables you to securely access your AWS resources or your on-premises network. With AWS Client VPN, you configure an endpoint to which your users can connect to establish a secure TLS VPN session. This enables clients to access resources in AWS or on-premises from any location using an OpenVPN-based VPN client.

- **AWS Transit Gateway** : AWS Transit Gateway is a cloud router that connects multiple Amazon Virtual Private Clouds (VPCs), AWS accounts, and on-premises networks through a central hub. It replaces complex, full-mesh VPC peering relationships with a simple hub-and-spoke model. It provides a hub and spoke design for connecting VPCs and on-premises networks as a fully managed service without requiring you to provision third-party virtual appliances. No VPN overlay is required, and AWS manages high availability and scalability.

  ![AWSTransitGateway](https://docs.aws.amazon.com/images/whitepapers/latest/building-scalable-secure-multi-vpc-network-infrastructure/images/hub-and-spoke-design.png)
  - One of the key benefits of using a transit gateway is the ability to centralize and simplify the management of connectivity between your VPCs and on-premises networks. Rather than configuring multiple VPN connections or Direct Connect links, you can use the transit gateway as a single point of integration, which can help reduce the overall complexity and operational overhead of your network architecture.
  - Hub-and-Spoke Architecture : Connects thousands of VPCs, AWS Site-to-Site VPNs, AWS Direct Connect gateways, and third-party SD-WAN appliances to a single gateway.
  - Transitive Routing : Allows direct traffic flow between any attached networks without needing point-to-point connections for every pair.
  - Multi-Account Support : Shares the transit gateway across different AWS accounts using AWS Resource Access Manager (RAM).
  - Traffic Segmentation : Uses custom route tables to isolate traffic and control communication between production and development environments.
  - High Scale & Performance : Supports up to 5,000 VPC attachments per gateway and large Maximum Transmission Unit (MTU) sizes up to 8,500 bytes for VPCs

  > A hub-and-spoke architecture is a network design where a central connection point (the hub) links multiple separate networks or systems (the spokes). Instead of connecting every network directly to every other network in a complex web, all traffic flows through the central hub.

- **VPC Flow Logs** : VPC Flow Logs is a feature that enables you to capture information about the IP traffic going to and from network interfaces in your VPC. Flow log data can be published to the following locations: Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose.
  - The configured delivery path and permissions that enable network traffic logs to be sent to a destination like CloudWatch Logs or S3 are referred to as subscriptions. After you create a flow log, you can retrieve and view the flow log records in the log group, bucket, or delivery stream that you configured.
  - Flow logs can help you with a number of tasks, such as:
    - Diagnosing overly restrictive security group rules
    - Monitoring the traffic that is reaching your instance
    - Determining the direction of the traffic to and from the network interfaces
  - Flow log data is collected outside of the path of your network traffic, and therefore does not affect network throughput or latency. You can create or delete flow logs without any risk of impact to network performance.

---

### **Security in VPC - NACL (Network Access Control List)**

A network access control list (ACL) allows or denies specific inbound or outbound traffic at the subnet level. You can use the default network ACL for your VPC, or you can create a custom network ACL for your VPC with rules similar to your security group rules. Custom network ACLs add an additional layer of security to your VPC.

- **Core Characteristics of AWS NACLs** :
  - Subnet-Level Security : NACLs wrap around an entire subnet rather than individual instances. A subnet can be associated with only one NACL at a time, though a single NACL can be shared across multiple subnets.
  - Stateless Filtering : Unlike security groups, NACLs are stateless. If you allow an inbound packet, you must explicitly create a matching outbound rule to allow the response to leave.
  - Numbered Evaluation Order : NACLs evaluate rules in ascending numerical order (from low to high). Processing stops at the first rule that matches the packet.
  - Allow and Deny Actions : Unlike security groups (which only support allow rules), NACLs support both allow and deny rules.
  - Default Rules : Every NACL includes an un-deletable wildcard default rule (designated with an asterisk \*) at the very end that denies any traffic not explicitly matched.

![NACL](https://miro.medium.com/v2/resize:fit:708/0*0aLr31yyJWEND2ck.png)

- The following diagram shows a VPC with two subnets. Each subnet has a network ACL.
  - When traffic enters the VPC (for example, from a peered VPC, VPN connection, or the internet), the router sends the traffic to its destination.
  - Network ACL A determines which traffic destined for subnet 1 is allowed to enter subnet 1, and which traffic destined for a location outside subnet 1 is allowed to leave subnet 1.
  - Similarly, network ACL B determines which traffic is allowed to enter and leave subnet 2.

- **Network ACL basics** : The following are the basic things to know about network ACLs before you begin.
- _Network ACL associations_ : Each subnet in your VPC must be associated with a network ACL. If you don't explicitly associate a subnet with a network ACL, the subnet is automatically associated with the default network ACL.
  - You can create a custom network ACL and associate it with a subnet to allow or deny specific inbound or outbound traffic at the subnet level.
  - You can associate a network ACL with multiple subnets. However, a subnet can be associated with only one network ACL at a time. When you associate a network ACL with a subnet, the previous association is removed.
- _Network ACL rules_ : A network ACL has inbound rules and outbound rules. Each rule can either allow or deny traffic.
  - Each rule has a number from 1 to 32766. We evaluate the rules in order, starting with the lowest numbered rule, when deciding whether allow or deny traffic.
  - If the traffic matches a rule, the rule is applied and we do not evaluate any additional rules.
  - The network ACL rules are evaluated, when traffic enters and leaves the subnet, not as it is routed within a subnet.
  - NACLs are stateless, which means that information about previously sent or received traffic is not saved. If, for example, you create a NACL rule to allow specific inbound traffic to a subnet, responses to that traffic are not automatically allowed. You have to explicitly allow the rules for outbound traffic as well.
  - This is in contrast to how security groups work. Security groups are stateful, which means that information about previously sent or received traffic is saved. If, for example, a security group allows inbound traffic to an EC2 instance, responses are automatically allowed regardless of outbound security group rules.

#### Difference between Security Groups and NACL's

| Feature              | Security Groups                                                           | Network ACLs (NACLs)                                                                |
| -------------------- | ------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Scope                | Resource / Elastic Network Interface (ENI) level (e.g., EC2, RDS, ALB)    | Subnet level (applies automatically to every resource inside the subnet)            |
| Statefulness         | Stateful — return traffic for allowed requests is automatically permitted | Stateless — return traffic must be explicitly allowed in the opposite direction     |
| Rule Actions         | Allow rules only (everything not explicitly allowed is implicitly denied) | Allow and Deny rules (supports explicit IP/port blacklisting)                       |
| Rule Evaluation      | Evaluates all rules together before deciding whether to allow traffic     | Evaluates rules in numerical order from lowest to highest; stops at the first match |
| Source / Destination | Supports CIDR blocks, IP addresses, and other Security Group IDs          | Supports CIDR blocks and IP addresses only                                          |
| Default Behavior     | Custom SGs deny all inbound traffic and allow all outbound traffic        | Default NACL allows all inbound/outbound; custom NACLs deny everything by default   |

- _**Real-World Example 1: Public Web Server (HTTPS Traffic)**_ : When hosting a public web server on EC2, you must allow users on the internet to connect over HTTPS (port 443) and receive responses back.
  - _Security Group Rules (WebServer-SG)_ : Because Security Groups are stateful, you only need an inbound rule for port 443. AWS automatically permits the outbound response.
    - Inbound Rule : Allow Type HTTPS | Protocol TCP | Port 443 | Source 0.0.0.0/0 (All IPv4)
    - Outbound Rule : Leave at default (or restrict to internal backend services); return traffic to the user is handled automatically
  - _Custom NACL Rules (PublicSubnet-NACL)_ : Because NACLs are stateless, allowing port 443 inbound is not enough. When a client browser connects to port 443, it expects the reply on a temporary ephemeral port (typically 1024–65535). One point of agreement among users on AWS re:Post is that both inbound and outbound rules in a NACL must explicitly account for these ephemeral port ranges so response packets are not dropped.
    - Inbound Rule (#100) : ALLOW | Protocol TCP | Port 443 | Source 0.0.0.0/0 (Allows incoming web requests)
    - Inbound Rule (\*) : DENY | All Traffic | Source 0.0.0.0/0 (Default catch-all deny)
    - Outbound Rule (#100) : ALLOW | Protocol TCP | Port Range 1024–65535 | Destination 0.0.0.0/0 (Allows return traffic to client browsers)
    - Outbound Rule (\*) : DENY | All Traffic | Destination 0.0.0.0/0 (Default catch-all deny)

- _**Real-World Example 2: Blocking a Malicious IP Address**_ : Suppose your application logs show a DDoS attack or brute-force scan coming from 198.51.100.25/32, while you still want legitimate users (0.0.0.0/0) to reach your site.
  - Why Security Groups cannot do this : Security Groups only support ALLOW rules. You cannot add a rule to block a single IP while keeping 0.0.0.0/0 open.
  - How a NACL solves it : NACLs support explicit DENY rules and process rules in numerical order. You add a lower-numbered rule to block the attacker before the general allow rule runs:
    - Inbound Rule (#50) : DENY | All Traffic | Source 198.51.100.25/32 (Evaluated first — drops malicious traffic immediately)
    - Inbound Rule (#100) : ALLOW | Protocol TCP | Port 443 | Source 0.0.0.0/0 (Evaluated second — lets normal users through)

- _**Real-World Example 3: Multi-Tier Database Isolation**_ : In a three-tier architecture, your database subnet (10.0.3.0/24) should only communicate with your application tier (10.0.2.0/24) on PostgreSQL port 5432.
  - Security Group Chaining (Database-SG) : Instead of hardcoding private IP addresses that change as Auto Scaling launches or terminates servers, you reference the application tier's Security Group ID directly:
    - Inbound Rule : Allow Type PostgreSQL | Protocol TCP | Port 5432 | Source sg-0abc12345app (Application Tier SG)
  - Subnet-Wide Guardrail (DatabaseSubnet-NACL) : Even if an administrator accidentally opens a Security Group rule to 0.0.0.0/0 on a database instance, the NACL acts as a hard boundary restricting traffic to the application subnet CIDR :
    - Inbound Rule (#100) : ALLOW | Protocol TCP | Port 5432 | Source 10.0.2.0/24 (App Subnet CIDR)
    - Outbound Rule (#100) : ALLOW | Protocol TCP | Port Range 1024–65535 | Destination 10.0.2.0/24 (Return traffic to App Subnet)

---

#### DHCP

- DHCP (Dynamic Host Configuration Protocol) is a network management (application layer) protocol that automatically assigns IP configuration to devices connected to a network.
- Whenever a computer, server, laptop, or virtual machine joins a network, it needs certain network configuration details to communicate with other devices. These details typically include : IP address, Subnet mask, Default gateway, DNS server addresses, Lease duration, Other optional network configuration parameters.
- Without DHCP, an administrator would need to manually configure these settings on every device. DHCP automates this process. With DHCP, the administrator configures a DHCP server and defines an IP address pool. So whenever a device connects, DHCP automatically provides the required network configuration.
- DHCP uses UDP (User Datagram Protocol). The DHCP Server uses UDP 67 port where it receives client requests, and DHCP Client uses UDP 68 port where it receives server responses.
- _Why does DHCP use UDP instead of TCP?_ : DHCP needs to configure a device that may not yet have an IP address. TCP requires connection establishment and IP-level communication, which makes it unsuitable for initial address assignment. UDP allows DHCP clients to send broadcast requests without first establishing a connection.
- _How DHCP works and assigns IP addresses_ : When a client connects to a network without an IP address, it broadcasts a DHCP Discover message. The DHCP server responds with an Offer containing an available IP address and configuration parameters. The client selects an offer and sends a Request. Finally, the server sends an Acknowledgment confirming the allocation. This four-step process is called DORA (Discover, Offer, Request, Acknowledge)
- _Types of DHCP allocation_ : DHCP supports three important address allocation methods :
  - _Dynamic allocation_ : The DHCP server dynamically assigns an available IP address from its configured pool for a specific lease duration. When a lease expires and an address becomes available, it can be allocated again. Use cases - Employee laptops, Wi-Fi networks, temporary machines.
  - _Automatic allocation_ : The DHCP server automatically assigns an IP address to a client, generally retaining that assignment permanently. Unlike dynamic allocation, the address is not intended to be reused simply because a lease expires. Use cases : Networks requiring automatically managed but relatively persistent assignments.
  - _Manual allocation (DHCP reservation)_ : The administrator associates a particular client identity, commonly its MAC address or client identifier, with a specific IP address. Whenever this client requests an IP address, the DHCP server provides its reserved address. Use cases : Printers, infrastructure devices, monitoring servers, and network appliances.

#### ICMP

- ICMP (Internet Control Message Protocol) is a network-layer control and diagnostic protocol used by network devices to communicate error conditions and operational information.
- ICMP is a network-layer protocol used by hosts and routers to report network errors and provide diagnostic information. It is commonly used by tools such as ping and traceroute to troubleshoot connectivity and routing problems.
- One of the most familiar uses of ICMP is the ping command. ICMP is primarily used to :
  - Report network communication errors.
  - Test connectivity between devices.
  - Identify unreachable destinations.
  - Identify routing and packet delivery problems.
  - Determine whether packets are taking a particular path through a network.

---
