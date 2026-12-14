### AWS WAF Web Application Firewall

AWS WAF is a web application firewall that lets you monitor and manage web requests that are forwarded to protected AWS resources. With AWS WAF, you can protect resources such as Amazon CloudFront distributions, Amazon API Gateway REST APIs, Application Load Balancers, and AWS AppSync GraphQL APIs. You can use AWS WAF to inspect web requests for matches to conditions that you specify, such as the IP address that the requests originate from, the value of a specific request component, or the rate at which requests are being sent. AWS WAF can manage matching requests in a variety of ways, including counting them, blocking or allowing them, or sending challenges like CAPTCHA puzzles to the client user or browser.

You can use **AWS WAF**, **AWS Shield**, and **AWS Firewall Manager** together to create a comprehensive security solution. AWS WAF is a web application firewall that you can use to monitor web requests that your end users send to your applications and to control access to your content. Shield Advanced provides protection against distributed denial of service (DDoS) attacks for AWS resources, at the network and transport layers (layer 3 and 4) and the application layer (layer 7). AWS Firewall Manager provides management of protections like AWS WAF and Shield Advanced across accounts and resources, even as new resources are added.

- AWS WAF is a web application firewall that lets you monitor the HTTP and HTTPS requests that are forwarded to your protected web application resources. You can protect the following resource types :- Amazon CloudFront distribution, Amazon API Gateway REST API, Application Load Balancer, Elastic Load Balancing for Envoy proxy, AWS AppSync GraphQL API, Amazon Cognito user pool, AWS App Runner service, Amazon Bedrock AgentCore Gateway, AWS Verified Access instance, AWS Amplify Hosting app, AWS Amplify Gen 3 app.
- AWS WAF lets you control access to your content. Based on conditions that you specify, such as the IP addresses that requests originate from or the values of query strings, your protected resource responds to requests either with the requested content, with an HTTP 403 status code (Forbidden), or with a custom response.
- At the simplest level, AWS WAF lets you choose one of the following behaviors :
  - Allow all requests except the ones that you specify – This is useful when you want Amazon CloudFront, Amazon API Gateway, Application Load Balancer, Elastic Load Balancing for Envoy, AWS AppSync, Amazon Cognito, AWS App Runner, Amazon Bedrock AgentCore Gateway, or AWS Verified Access to serve content for a public website, but you also want to block requests from attackers.
  - Block all requests except the ones that you specify – This is useful when you want to serve content for a restricted website whose users are readily identifiable by properties in web requests, such as the IP addresses that they use to browse to the website.
  - Count requests that match your criteria – You can use the Count action to track your web traffic without modifying how you handle it. You can use this for general monitoring and also to test your new web request handling rules. When you want to allow or block requests based on new properties in the web requests, you can first configure AWS WAF to count the requests that match those properties. This lets you confirm your new configuration settings before you switch your rules to allow or block matching requests.
  - Run CAPTCHA or challenge checks against requests that match your criteria – You can implement CAPTCHA and silent challenge controls against requests to help reduce bot traffic to your protected resources.

Using AWS WAF has several benefits :-

- Additional protection against web attacks using criteria that you specify. You can define criteria using characteristics of web requests such as the following :
  - IP addresses that requests originate from.
  - Country that requests originate from.
  - Values in request headers.
  - Strings that appear in requests, either specific strings or strings that match regular expression (regex) patterns.
  - Length of requests.
  - Presence of SQL code that is likely to be malicious (known as SQL injection).
  - Presence of a script that is likely to be malicious (known as cross-site scripting).
- Rules that can allow, block, or count web requests that meet the specified criteria. Alternatively, rules can block or count web requests that not only meet the specified criteria, but also exceed a specified number of requests in a minute or in five minutes.
- Rules that you can reuse for multiple web applications.
- Managed rule groups from AWS and AWS Marketplace sellers.
- Real-time metrics and sampled web requests.
- Automated administration using the AWS WAF API.

**How AWS WAF works** : You use AWS WAF to control how your protected resources respond to HTTP(S) web requests. You do this by defining a web access control list (web ACL) and then associating it with one or more web application resources that you want to protect. The associated resources forward incoming requests to AWS WAF for inspection by the web ACL.

- Protection packs are the new location for web ACLs and simplify web ACL management in the console, but they don't change the underlying web ACL functionality. When using the standard console or the API, you'll still work directly with web ACLs.
- In your protection pack (web ACL), you create rules to define traffic patterns to look for in requests and to specify the actions to take on matching requests. The action choices include the following :
  - Allow the requests to go to the protected resource for processing and response.
  - Block the requests.
  - Count the requests.
  - Run CAPTCHA or challenge checks against requests to verify human users and standard browser use.

**AWS WAF components** : The following are the central components of AWS WAF :-

- _web ACLs_ – You use a web access control list (web ACL) to protect a set of AWS resources. You create a web ACL and define its protection strategy by adding rules. Rules define criteria for inspecting web requests and they specify the action to take on requests that match their criteria. You also set a default action for the web ACL that indicates whether to block or allow through any requests that the rules haven't already blocked or allowed.
- _Protection pack (Web ACL)s_ – In the new console, protection packs are the new location for your web ACLs. During setup, you provide information about your apps and resources. AWS WAF reccomends a protection pack tailored to your scenario, and then creates a web ACL that contains rules, rule groups, and actions defined by the protection pack (web ACL) you choose.
  - A protection pack (web ACL) is an AWS WAF resource.
- _Rules_ – Each rule contains a statement that defines the inspection criteria, and an action to take if a web request meets the criteria. When a web request meets the criteria, that's a match. You can configure rules to block matching requests, allow them through, count them, or run bot controls against them that use CAPTCHA puzzles or silent client browser challenges.
  - A rule is not an AWS WAF resource. It only exists in the context of a protection pack (web ACL) or rule group.
- _Rule groups_ – You can define rules directly inside a protection pack (web ACL) or in reusable rule groups. AWS Managed Rules and AWS Marketplace sellers provide managed rule groups for your use. You can also define your own rule groups.
  - A rule group is an AWS WAF resource.
- _web ACL capacity units (WCUs)_ – AWS WAF uses WCUs to calculate and control the operating resources that are required to run your rules, rule groups, protection packs (web ACLs), or web ACLs.
  - A WCU is not an AWS WAF resource. It only exists in the context of a protection pack (web ACL), rule, or rule group.

AI traffic monetization – AWS WAF enables content and API providers to charge AI bots and agents for access to protected resources. By configuring monetization on your web ACL, you define pricing per request. Payments are verified and settled at the edge using an open payment protocol, with funds delivered directly to your configured wallet.

#### AWS Shield

Protection against Distributed Denial of Service (DDoS) attacks is of primary importance for your internet-facing applications. When you build your application on AWS, you can make use of protections that AWS provides at no additional cost. Additionally, you can use the AWS Shield Advanced managed threat protection service to improve your security posture with additional DDoS detection, mitigation, and response capabilities.

When you build your application on AWS, you receive automatic protection by AWS against common volumetric DDoS attack vectors, like UDP reflection attacks and TCP SYN floods. You can leverage these protections to ensure the availability of the applications that you run on AWS by designing and configuring your architecture for DDoS resiliency.

- Security is a shared responsibility between AWS and you. The shared responsibility model describes this as security of the cloud and security in the cloud :-
  - _Security of the cloud_ – AWS is responsible for protecting the infrastructure that runs AWS services in the AWS Cloud. AWS also provides you with services that you can use securely.
  - _Security in the cloud_ – Your responsibility is determined by the AWS service that you use. You are also responsible for other factors including the sensitivity of your data, your organization’s requirements, and applicable laws and regulations.

  ![SharedResponsibilityModel](https://docs.aws.amazon.com/images/waf/latest/developerguide/images/shared-responsibility-model.png)

**How AWS Shield and Shield Advanced work**

AWS Shield Standard and AWS Shield Advanced provide protections against Distributed Denial of Service (DDoS) attacks for AWS resources at the network and transport layers (layer 3 and 4) and the application layer (layer 7). A DDoS attack is an attack in which multiple compromised systems try to flood a target with traffic. A DDoS attack can prevent legitimate end users from accessing the target services and can cause the target to crash due to overwhelming traffic volume.

- AWS Shield provides protection against a wide range of known DDoS attack vectors and zero-day attack vectors. Shield detection and mitigation is designed to provide coverage against threats even if they are not explicitly known to the service at the time of detection.
- Shield Standard is provided automatically and at no extra charge when you use AWS. For higher levels of protection against attacks, you can subscribe to AWS Shield Advanced.
- Classes of attacks that Shield detects include the following :-
  - _Network volumetric attacks (layer 3)_ – This is a sub category of infrastructure layer attack vectors. These vectors attempt to saturate the capacity of the targeted network or resource, to deny service to legitimate users.
  - _Network protocol attacks (layer 4)_ – This is a sub category of infrastructure layer attack vectors. These vectors abuse a protocol to deny service to the targeted resource. A common example of a network protocol attack is a TCP SYN flood, which can exhaust connection state on resources like servers, load balancers, or firewalls. A network protocol attack can also be volumetric. For example, a larger TCP SYN flood may intend to saturate the capacity of a network while also exhausting the state of the targeted resource or intermediate resources.
  - _Application layer attacks (layer 7)_ – This category of attack vector attempts to deny service to legitimate users by flooding an application with queries that are valid for the target, such as web request floods.

- **AWS Shield Standard** : AWS Shield is a managed threat protection service that protects the perimeter of your application. The perimeter is the first point of entry for application traffic coming from outside the AWS network.
  - To determine where your application perimeter lies, consider how users access your application from the internet. If the first point of entry is in an AWS Region, then the application perimeter is your Amazon Virtual Private Cloud (VPC). If users are directed to your application by Amazon Route 53, and first access the application using Amazon CloudFront or AWS Global Accelerator, then the application perimeter begins at the edge of the AWS network.
  - Shield provides DDoS detection and mitigation benefits for all applications running on AWS, but the decisions that you make when you design your application architecture will influence your level of DDoS resiliency. DDoS Resiliency is your application’s ability to continue operating within expected parameters during an attack.
  - All AWS customers benefit from the automatic protection of Shield Standard, at no additional charge. Shield Standard defends against the most common, frequently occurring network and transport layer DDoS attacks that target your website or applications.
  - While Shield Standard helps protect all AWS customers, you get particular benefit with Amazon Route 53 hosted zones, Amazon CloudFront distributions, and AWS Global Accelerator standard accelerators. These resources receive comprehensive availability protection against all known network and transport layer attacks.

- **AWS Shield Advanced** : AWS Shield Advanced is a managed service that helps you protect your application against external threats, like DDoS attacks, volumetric bots, and vulnerability exploitation attempts. For higher levels of protection against attacks, you can subscribe to AWS Shield Advanced.
  - When you subscribe to Shield Advanced and add protection to your resources, Shield Advanced provides expanded DDoS attack protection for those resources. The protections that you receive from Shield Advanced can vary depending on your architecture and configuration choices.
  - Shield Advanced subscriptions and AWS WAF costs - Your Shield Advanced subscription covers the costs of using standard AWS WAF capabilities for resources that you protect with Shield Advanced. The standard AWS WAF fees that are covered by your Shield Advanced protections are the cost per protection pack (web ACL), the cost per rule, and the base price per million requests for web request inspection, up to 1,500 WCUs and up to the default body size.
    - Enabling Shield Advanced automatic application layer DDoS mitigation adds a rule group to your protection pack (web ACL) that uses 150 web ACL capacity units (WCUs). These WCUs count against the WCU usage in your protection pack (web ACL).

#### AWS Firewall Manager

AWS Firewall Manager simplifies your administration and maintenance tasks across multiple accounts and resources for a variety of protections, including AWS WAF, AWS Shield Advanced, Amazon VPC security groups and network ACLs, AWS Network Firewall, and Amazon Route 53 Resolver DNS Firewall. With Firewall Manager, you set up your protections just once and the service automatically applies them across your accounts and resources, even as you add new accounts and resources.

Firewall Manager is particularly useful when you want to protect your entire organization rather than a small number of specific accounts and resources, or if you frequently add new resources that you want to protect. Firewall Manager also provides centralized monitoring of DDoS attacks across your organization.

Firewall Manager provides these benefits :-

- Helps to protect resources across accounts
- Helps to protect all resources of a particular type, such as all Amazon CloudFront distributions
- Helps to protect all resources with specific tags
- Automatically adds protection to resources that are added to your account
- Allows you to subscribe all member accounts in an AWS Organizations organization to AWS Shield Advanced, and automatically subscribes new in-scope accounts that join the organization
- Allows you to apply security group rules to all member accounts or specific subsets of accounts in an AWS Organizations organization, and automatically applies the rules to new in-scope accounts that join the organization
- Lets you use your own rules, or purchase managed rules from AWS Marketplace

---

#### DDoS attack

- A distributed denial-of-service (DDoS) attack is a malicious attempt to disrupt the normal traffic of a targeted server, service, or network by overwhelming the target or its surrounding infrastructure with a flood of Internet traffic.
- DDoS attacks achieve effectiveness by utilizing multiple compromised computer systems as sources of attack traffic. Exploited machines can include computers and other networked resources such as IoT devices.
- From a high level, a DDoS attack is like an unexpected traffic jam clogging up the highway, preventing regular traffic from arriving at its destination.

  ![DDOSAttack](https://cf-assets.www.cloudflare.com/slt3lc6tev37/1FIBEeoyzoa64lVGlWKaRV/3b878bb03df1729b48cd3f667cdfe3de/amplification_ddos_example.png)

**How does a DDoS attack work?**

- DDoS attacks are carried out with networks of Internet-connected machines. These networks consist of computers and other devices (such as IoT devices) which have been infected with malware, allowing them to be controlled remotely by an attacker. These individual devices are referred to as bots (or zombies), and a group of bots is known as a botnet.
- Once a botnet has been established, the attacker is able to direct an attack by sending remote instructions to each bot. When a victim's server or network is targeted by the botnet, each bot sends requests to the target's IP address, potentially causing the server or network to become overwhelmed, resulting in a denial-of-service to normal traffic.

**Common types of DDoS attacks** : Different DDoS attack vectors target varying components of a network connection. A network connection on the Internet is composed of many different components or "layers."

- _Volumetric attacks_ : This category of attacks attempts to create congestion by consuming all available bandwidth between the target and the larger Internet. Large amounts of data are sent to a target by using a form of amplification or another means of creating massive traffic, such as requests from a botnet.
- _Protocol attacks_ : Protocol attacks cause a service disruption by over-consuming server resources and/or the resources of network equipment like firewalls and load balancers. Protocol attacks utilize weaknesses in layer 3 and layer 4 of the protocol stack to render the target inaccessible.
- _Application layer attacks_ : These attacks are aimed at the layer where web pages are generated on the server and delivered in response to HTTP requests. The goal is to overwhelm the target with requests, since a single HTTP request can be expensive for the target server to respond to.

**How is a DDoS attack mitigated?** : The key concern in mitigating a DDoS attack is differentiating between attack traffic and normal traffic. Several strategies exist :-

- Rate limiting : Limiting the number of requests a server will accept over a certain time window
- Web Application Firewall (WAF) : A tool that filters traffic based on a series of rules
- Anycast network diffusion : Using an Anycast network to scatter the attack traffic across a distributed network
- Blackhole routing : Creating a blackhole route and funneling traffic into it

---

### AWS Network Firewall

AWS Network Firewall is a stateful, managed, network firewall and intrusion detection and prevention service for your virtual private cloud (VPC). With Network Firewall, you can filter traffic at the perimeter of your VPC. This includes traffic entering or leaving your VPC through an internet gateway, NAT gateway, transit gateway, Cloud WAN, or virtual private gateway, or over a VPN or Direct Connect connection, as long as the traffic is routed to a firewall endpoint. You can also filter traffic between subnets.

Network Firewall offers two kinds of firewall policy -

- A Next Generation policy is a single policy that inspects your traffic in two sequential stages—first a firewall engine for access control (drop by default), then an IPS engine for threat detection and prevention—and provides a simplified rule-authoring model and dynamic rule capacity.
- Classic Network Firewall policies, which filter traffic with a stateless rules engine and a stateful rules engine, remain fully supported for existing firewalls.

You can use Network Firewall to automatically protect the internet traffic that enters and leaves your VPCs by enabling automated internet firewall. Automated internet firewall applies a managed firewall at your internet gateway and is managed centrally through Network Security Manager, with no changes to your routes.

- Network Firewall uses the open source intrusion prevention system (IPS), Suricata, for stateful inspection, and supports Suricata compatible rules.
- You can use Network Firewall to monitor and protect your Amazon VPC traffic in a number of ways, including the following :-
  - Allowlist only trusted destinations, such as AWS service domains or IP address endpoints (for example, Amazon S3).
  - deny custom or managed lists of known malicious destinations.
  - Inspect the full contents of packets (not just headers) entering or leaving your VPC.
  - Use stateful protocol detection to filter protocols like HTTPS, independent of the port used.

- When you create a firewall, you choose one of the following firewall capabilities :-
  - _Routed firewall_ – The firewall receives traffic from the firewall endpoint, filters it, and sends the filtered traffic back through the firewall endpoint to its destination. The original source and destination IP addresses are preserved throughout inspection. You steer traffic to the firewall through VPC route tables, and you can route outbound traffic through your own NAT gateway or internet gateway. This capability supports all protocols (TCP, UDP, and ICMP), supports VPC and transit gateway attachments, and is designed for general network security use cases like intrusion prevention, domain-based filtering, and east-west or north-south traffic inspection.
  - _NAT/Proxy firewall_ – Network Firewall creates a NAT gateway and a firewall endpoint in each Availability Zone that you add. The firewall endpoint receives traffic, the firewall filters it, and the filtered traffic exits through the NAT gateway, which uses the NAT gateway's IP address as the source in place of the client source IP address. The firewall also acts as an explicit forward proxy: clients send HTTP and HTTPS requests directly to the firewall's proxy hostname, without route table changes. Other traffic reaches the firewall endpoint through your VPC route tables.

**AWS Network Firewall​ AWS resources** : Network Firewall manages the following AWS resource types -

- _Firewall_ – An AWS resource that holds the traffic-filtering logic for a VPC. A firewall is associated with a single firewall policy, and defines the VPC that it protects and a firewall endpoint subnet in each Availability Zone.
- _VpcEndpointAssociation_ – Provides additional firewall endpoints across other VPCs so that your workloads in other VPCs can access the Firewall.
- _RuleGroup_ – Defines a set of rules to match against VPC traffic, and the actions to take when Network Firewall finds a match. Network Firewall uses stateless and stateful rule group types, each with its own Amazon Resource Name (ARN). A referenced rule group is a reusable resource that you can share across multiple policies and whose capacity is pre-allocated when you create it; embedded rules are authored directly in a policy (native to the policy) and don't require an upfront capacity allocation.
- _FirewallPolicy_ – It is a top level container where you can stack your rule groups in order of priority. Your traffic is filtered against the rules in your policy.

**AWS Network Firewall concepts** : AWS Network Firewall is a firewall service for Amazon Virtual Private Cloud (Amazon VPC). The following are the key concepts for Network Firewall.

- _Virtual private cloud (VPC)_ – A virtual network dedicated to your AWS account.
- _Internet gateway_ – A gateway that you attach to a VPC to enable communication between resources in the VPC and the internet.
- _Subnet_ – It is a subnetwork containing a specific contiguous and immutable range of IP addresses inside your VPC where you provision your AWS resources. Network Firewall creates firewall endpoints in subnets inside your VPC, to filter network traffic.
- _Firewall subnet_ – A subnet that you've designated for exclusive use by Network Firewall for a firewall endpoint. A firewall endpoint cannot filter traffic coming into or going out of the firewall endpoint subnet in which it resides, so do not use your firewall subnets for anything other than Network Firewall.
- _Route table_ – A set of rules, called routes, that are used to determine where network traffic is directed. You modify your VPC route tables in Amazon VPC to direct traffic through your firewalls for filtering.
- _Stateless rules_ – Criteria for inspecting a single network traffic packet, without the context of the other packets in the traffic flow, the direction of flow, or any other information that's not provided by the packet itself. Stateless rules apply to Classic Network Firewall policies only; Next Generation policies don't use stateless rule groups.
- _Firewall rule groups_ – Access-control rules that a Next Generation policy's firewall engine evaluates.
- _IPS rule groups_ – Intrusion prevention rules that a Next Generation policy's IPS engine evaluates.
- _Stateful rules_ – Criteria for inspecting network traffic packets in the context of their traffic flow.
- _Flows_ – Network traffic that is monitored by a firewall, either by stateful or stateless rules. For traffic to be considered part of a flow, it must share Destination, DestinationPort, Direction, Protocol, Source, and SourcePort with other traffic. Flows that are processed by the firewall are tracked in the firewall state table and are visible in flow logs.
- _Firewall state table_ – Table where Network Firewall tracks and maintains information about network traffic flows. The firewall state table tracks flows that are processed by stateful rules—or, for a Next Generation policy, by firewall engine and IPS engine rules. When traffic matches the criteria in one of these rules, the firewall creates a flow entry in the firewall state table. These entries persist until they are either removed using a flow flush operation, naturally terminate, or time out due to inactivity. You can manage the firewall state table using specific operations. This is also known as the firewall table or state table.

**How AWS Network Firewall works** : The firewall protects the subnets within your VPC by filtering traffic going between the subnets and locations outside of your VPC. The following example figure depicts the placement of a firewall in a very simple architecture.

![NetworkFirewall](https://docs.aws.amazon.com/images/network-firewall/latest/developerguide/images/arch-igw-simple.png)

**Firewall components in AWS Network Firewall** : The AWS Network Firewall firewall runs stateless and stateful traffic inspection rules engines. The engines use rules and other settings that you configure inside a firewall policy.

You install the firewall endpoints on a per-Availability Zone basis in your VPC. For each Availability Zone where you want to use the firewall, you choose a subnet to host the primary firewall endpoint. As needed, you can create VPC endpoint associations to provide additional subnets as firewall endpoints. A firewall endpoint can protect any subnet in your VPC except for the one in which it's located.

You manage Network Firewall firewalls with the following central components.

- _Rule group_ – Holds a reusable collection of criteria for inspecting traffic and for handling packets and traffic flows that match the inspection criteria. For example, you can choose to drop or pass a packet or all packets in a traffic flow based on the inspection criteria. Some rule groups fully define the behavior and some use lower-level rules that provide more detail. Rule groups are either stateless or stateful. A Next Generation policy uses two rule group types: firewall rule groups and IPS rule groups.
- _Firewall policy_ – Defines the network traffic filtering behavior for a firewall. A Classic Network Firewall policy uses stateless and stateful rule groups; a Next Generation policy uses firewall and IPS rule groups. Both include policy-level behavior settings. You can use a single firewall policy in multiple firewalls.
- _Firewall_ – Connects the inspection rules in the firewall policy to the primary VPC that the rules protect. Each firewall requires one firewall policy. The firewall additionally defines settings like how to log information about your network traffic and the firewall's stateful traffic filtering.
- _NAT gateway_ – For a NAT/Proxy firewall, Network Firewall creates one NAT gateway in each Availability Zone that the firewall runs in. The firewall sends filtered traffic out through the NAT gateway in the same Availability Zone.
- _VPC endpoint association_ – Implements a firewall's protections in additional firewall endpoints.

---

### AWS Key Management Service

AWS Key Management Service (AWS KMS) is an AWS managed service that makes it easy for you to create and control the keys used to encrypt and sign your data. The AWS KMS keys that you create in AWS KMS are protected by FIPS 140-3 Security Level 3 validated hardware security modules (HSM)

When you encrypt data, you need to protect your encryption key. If you encrypt your key, you need to protect its encryption key. Eventually, you must protect the highest level encryption key (known as a root key) in the hierarchy that protects your data. That's where AWS KMS comes in. AWS KMS protects your root keys. KMS keys are created, managed, used, and deleted entirely within AWS KMS. They never leave the service unencrypted. To use or manage your KMS keys, you call AWS KMS.

![KMSKey](https://docs.aws.amazon.com/images/kms/latest/developerguide/images/key-hierarchy-kms-key.png)

AWS Key Management Service (AWS KMS) provides a web interface to generate and manage cryptographic keys and operates as a cryptographic service provider for protecting data. AWS KMS offers traditional key management services integrated with AWS services to provide a consistent view of customers’ keys across AWS, with centralized management and auditing.

- AWS KMS includes a web interface through the AWS Management Console, command line interface, and RESTful API operations to request cryptographic operations of a distributed fleet of FIPS 140-3 validated hardware security modules (HSMs).
- The AWS KMS HSM is a multichip standalone hardware cryptographic appliance designed to provide dedicated cryptographic functions to meet the security and scalability requirements of AWS KMS.
- You can establish your own HSM-based cryptographic hierarchy under keys that you manage as AWS KMS keys. These keys are made available only on the HSMs and only in memory for the necessary time needed to process your cryptographic request.
- You can create multiple KMS keys, each represented by its key ID. Only under AWS IAM roles and accounts administered by each customer can customer managed KMS keys be created, deleted, or used to encrypt, decrypt, sign, or verify data.
- You can define access controls on who can manage and/or use KMS keys by creating a policy that is attached to the key. Such policies allow you to define application-specific uses for your keys for each API operation.

In addition, most AWS services support encryption of data at rest using KMS keys. This capability allows customers to control how and when AWS services can access encrypted data by controlling how and when KMS keys can be accessed.

![EncryptionInKMS](https://docs.aws.amazon.com/images/kms/latest/developerguide/images/kms-key-architecture-updated.png)

- AWS KMS is a tiered service consisting of web-facing AWS KMS hosts and a tier of HSMs. The grouping of these tiered hosts forms the AWS KMS stack.
- All requests to AWS KMS must be made over the Transport Layer Security protocol (TLS) and terminate on an AWS KMS host.
- AWS KMS hosts only allow TLS with a ciphersuite that provides perfect forward secrecy.
- AWS KMS authenticates and authorizes your requests using the same credential and policy mechanisms of AWS Identity and Access Management (IAM) that are available for all other AWS API operations.

**AWS KMS design goals** : AWS KMS is designed to meet the following requirements -

- _Durability_ : The durability of cryptographic keys is designed to equal that of the highest durability services in AWS. A single cryptographic key can encrypt large volumes of your data that has accumulated over a long time.
- _Trustworthy_ : Use of keys is protected by access control policies that you define and manage. There is no mechanism to export plaintext KMS keys. The confidentiality of your cryptographic keys is crucial. Multiple Amazon employees with role-specific access to quorum-based access controls are required to perform administrative actions on the HSMs.
- _Low-latency and high throughput_ : AWS KMS provides cryptographic operations at latency and throughput levels suitable for use by other services in AWS.
- _Independent Regions_ : AWS provides independent Regions for customers who need to restrict data access in different Regions. Key usage can be isolated within an AWS Region.
- _Secure source of random numbers_ : Because strong cryptography depends on truly unpredictable random number generation, AWS KMS provides a high-quality and validated source of random numbers.
- _Audit_ : AWS KMS records the use and management of cryptographic keys in AWS CloudTrail logs. You can use AWS CloudTrail logs to inspect use of your cryptographic keys, including the use of keys by AWS services on your behalf.

To achieve these goals, the AWS KMS system includes a set of AWS KMS operators and service host operators (collectively, “operators”) that administer “domains.” A domain is a Regionally defined set of AWS KMS servers, HSMs, and operators. Each AWS KMS operator has a hardware token that contains a private and public key pair that is used to authenticate its actions. The HSMs have an additional private and public key pair to establish encryption keys that protect HSM state synchronization.

**AWS KMS keys** : The KMS keys that you create and manage for use in your own cryptographic applications are of a type known as customer managed keys. Customer managed keys can also be used in conjunction with AWS services that use KMS keys to encrypt the data the service stores on your behalf. Customer managed keys are recommended for customers who want full control over the lifecycle and usage of their keys. There is a monthly cost to have a customer managed key in your account.

There are cases where a customer might want an AWS service to encrypt their data, but they don’t want the overhead of managing keys and don’t want to pay for a key. An AWS managed key is a KMS key that exists in your account, but can only be used under certain circumstances. Specifically, it can only be used in the context of the AWS service you’re operating in and it can only be used by principals within the account that the key exists. You cannot manage anything about the lifecycle or permissions of these keys.

- Think of an AWS managed key that is scoped down for use only by users in your account for resources in your account. You cannot share resources encrypted under an AWS managed key with other accounts. While an AWS managed key is free to exist in your account, you are charged for any use of this key type by the AWS service that is assigned to the key.

An AWS owned key is a KMS key that is in an account managed by the AWS service, so the service operators have the ability to manage its lifecycle and usage permissions. By using AWS owned keys, AWS services can transparently encrypt your data and allow for easy cross-account or cross-region sharing of data without you needing to worry about key permissions.

- Use AWS owned keys for encryption-by-default workloads that provide easier, more automated data protection. Because these keys are owned and managed by AWS, you are not charged for their existence or their usage, you cannot change their policies, you cannot audit activities on these keys, and you cannot delete them.
- Use customer managed keys when control is important, but use AWS owned keys when convenience is most important.

**Customer managed keys** : The KMS keys that you create are customer managed keys. Customer managed keys are KMS keys in your AWS account that you create, own, and manage. You have full control over these KMS keys, including establishing and maintaining their key policies, IAM policies, and grants, enabling and disabling them, rotating their cryptographic material, adding tags, creating aliases that refer to the KMS keys, and scheduling the KMS keys for deletion.

**AWS managed keys** : AWS managed keys are KMS keys in your account that are created, managed, and used on your behalf by an AWS service integrated with AWS KMS. Some AWS services let you choose an AWS managed key or a customer managed key to protect your resources in that service. In general, unless you are required to control the encryption key that protects your resources, an AWS managed key is a good choice. You don't have to create or maintain the key or its key policy, and there's never a monthly fee for an AWS managed key.

- You have permission to view the AWS managed keys in your account, view their key policies, and audit their use in AWS CloudTrail logs. However, you cannot change any properties of AWS managed keys, rotate them, change their key policies, or schedule them for deletion. And, you cannot use AWS managed keys in cryptographic operations directly; the service that creates them uses them on your behalf.

**AWS owned keys** : AWS owned keys are a collection of KMS keys that an AWS service owns and manages for use in multiple AWS accounts. Although AWS owned keys are not in your AWS account, an AWS service can use an AWS owned key to protect the resources in your account.

- Some AWS services let you choose an AWS owned key or a customer managed key. In general, unless you are required to audit or control the encryption key that protects your resources, an AWS owned key is a good choice. AWS owned keys are completely free of charge (no monthly fees or usage fees), they do not count against the AWS KMS quotas for your account, and they're easy to use. You don't need to create or maintain the key or its key policy.

---

### AWS Certificates Manager

AWS Certificate Manager (ACM) is an AWS service that provisions, manages, and renews public and private SSL/TLS certificates for encrypting traffic across AWS, hybrid, and multicloud workloads. It removes manual certificate renewals and works natively with AWS services like Elastic Load Balancing, Amazon CloudFront, and Amazon API Gateway

AWS Certificate Manager (ACM) handles the complexity of creating, storing, and renewing public and private SSL/TLS X.509 certificates and keys that protect your AWS websites and applications. You can provide certificates for your integrated AWS services either by issuing them directly with ACM or by importing third-party certificates into the ACM management system.

ACM certificates can secure singular domain names, multiple specific domain names, wildcard domains, or combinations of these. ACM wildcard certificates can protect an unlimited number of subdomains. You can also export both public certificates issued as exportable and certificates signed by AWS Private CA to use anywhere, including Amazon EC2 instances, containers, and on-premises hosts.

**Key Capabilities of AWS Certificate Manager** :

- _Public certificates at no extra cost_ : Issue free publicly trusted TLS certificates for single domains, multiple domains, or wildcards (\*.example.com).
- _Private certificates_ : Issue internal certificates via AWS Private Certificate Authority (Private CA) for internal apps, devices, and hybrid setups (Private CA charges apply).
- _Automated renewals_ : ACM automatically renews eligible public certificates when validated via DNS and attached to integrated AWS services.
- _Import & export_ : Import third-party certificates (note: imported certificates do not auto-renew) or export eligible certificates for custom workloads.
- _Centralized inventory_ : Track certificate status and expirations across AWS accounts and Regions.

---

### AWS Secrets Manager

AWS Secrets Manager helps you manage, retrieve, and rotate database credentials, application credentials, OAuth tokens, API keys, and other secrets throughout their lifecycles. Many AWS services store and use secrets in Secrets Manager.

Secrets Manager helps you improve your security posture, because you no longer need hard-coded credentials in application source code. Storing the credentials in Secrets Manager helps avoid possible compromise by anyone who can inspect your application or the components. You replace hard-coded credentials with a runtime call to the Secrets Manager service to retrieve credentials dynamically when you need them.

With Secrets Manager, you can configure an automatic rotation schedule for your secrets. This enables you to replace long-term secrets with short-term ones, significantly reducing the risk of compromise. Since the credentials are no longer stored with the application, rotating credentials no longer requires updating your applications and deploying changes to application clients.

**Key Features of Secrets Manager** :

- _Runtime retrieval_ : Apps fetch secrets dynamically over TLS via API or SDK instead of reading plaintext config or .env files.
- _Automatic rotation_ : Rotates credentials on a schedule or on demand, with built-in support for services like Amazon RDS, DocumentDB, and Redshift, plus custom rotation via AWS Lambda.
- _Encryption & access control_ : Encrypts secrets at rest with AWS KMS (using the free aws/secretsmanager key or a Customer Managed Key) and restricts access with fine-grained IAM policies.
- _Auditing & replication_ : Logs access and changes in AWS CloudTrail, triggers alerts via CloudWatch/EventBridge, and replicates secrets across AWS Regions.

---

### AWS Config

AWS Config is a fully managed AWS service that tracks your resource inventory, records configuration changes over time, and checks whether your resources comply with desired settings. You can see how resources relate to one another and audit what a resource looked like at any point in time.

**Key Features & Concepts** :

- _Configuration Items (CIs)_ : Point-in-time snapshots of a resource's attributes, metadata, relationships, and related events whenever a change happens.
- _Configuration Recorder_ : Captures changes for supported resources in a region (note that AWS Config is regional and only tracks changes after you enable it).
- _Delivery Channel_ : Sends configuration history and snapshots to an Amazon S3 bucket and publishes change or compliance notifications to Amazon SNS.
- _Config Rules & Conformance Packs_ : Evaluates resources against desired configurations—either individually via managed/custom rules or bundled together as conformance packs—and flags non-compliant items.
- _Remediation & Aggregators_ : Lets you trigger automated or manual fixes for non-compliant resources, run SQL-like Advanced Queries, and roll up data across multiple accounts and regions using aggregators.

---
