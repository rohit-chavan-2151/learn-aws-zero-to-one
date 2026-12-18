## AWS Global Infrastructure

Amazon Web Services (AWS) Global Infrastructure is a worldwide network of data centers organized into 39 geographic Regions and 124 Availability Zones (with at least three per Region), supported by over 750 CloudFront Points of Presence (PoPs) and roughly 20 million kilometers of fiber optic cabling. It provides high availability, fault tolerance, low latency, and regional data compliance for cloud workloads

- Core Components of AWS GLobal Infra :
  - Regions : Independent geographic locations containing multiple isolated Availability Zones. You choose Regions based on user latency, pricing, service availability, and regulatory compliance.
  - Availability Zones (AZs) : One or more discrete data centers within a Region, each with redundant power, cooling, and networking. Spreading resources across multiple AZs protects applications from single-facility failures.
  - Edge Locations & Regional Edge Caches : Points of Presence in major cities that cache content and resolve DNS closer to end users. They power services like Amazon CloudFront and Route 53. Regional Edge Caches sit between origin servers and standard edge locations to hold content longer.
  - Local Zones : Extensions of AWS Regions placed in major metro areas to deliver single-digit millisecond latency for latency-sensitive workloads. AWS operates 46 Local Zones globally.
  - Wavelength Zones : Infrastructure embedded inside 5G telecom carrier networks to run ultra-low-latency mobile applications. AWS operates 33 Wavelength Zones.
  - AWS Outposts : AWS hardware installed inside on-premises data centers to run AWS services and APIs locally while connecting back to a parent Region.

### Amazon Route 53

Amazon Route 53 is a highly available and scalable Domain Name System (DNS) web service. You can use Route 53 to perform three main functions in any combination: domain registration, DNS routing, and health checking. Named after TCP/UDP port 53 (the standard DNS port), it translates human-readable domain names into IP addresses and routes traffic to AWS or external infrastructure.

- **Core Capabilities of AWS Route 53** :
  - DNS & Hosted Zones : Manages public and private hosted zones containing DNS records (such as A, AAAA(for IPv6), CNAME, and AWS-specific Alias records) across global name servers.
  - Domain Registration : Lets you register and manage domain names directly in AWS and configure their DNS settings.
  - Health Checks & Failover : Monitors endpoint health and automatically routes traffic away from unhealthy resources.
  - Routing Policies : Controls how DNS queries are answered using policies such as simple, weighted, latency-based, geolocation, geoproximity, IP-based, failover, and multi-value answer.
  - VPC Resolver : Get recursive DNS for your Amazon VPCs in AWS Regions, VPCs in AWS Outposts racks, or any other on-premises networks. Create conditional forwarding rules and Route 53 endpoints to resolve custom names in Route 53 private hosted zones or in your on-premises DNS servers.
  - Amazon Route 53 Resolver on Outposts : Connect VPC Resolver on Outpost racks with DNS servers in your on-premises data centers through Resolver endpoints. This resolves DNS queries between the Outposts racks and your other on-premises resources.
  - Resolver DNS Firewall : Protect your recursive DNS queries within the VPC Resolver. Create domain lists and build firewall rules that filter outbound DNS traffic against these rules.
  - Traffic Flow : Easy-to-use and cost-effective global traffic management: route end users to the best endpoint for your application based on geoproximity, latency, health, and other considerations.
  - Amazon Route 53 Profiles : With Route 53 Profiles, you can apply and manage DNS-related Route 53 configurations across many VPCs and in different AWS account.

- If you choose to use Route 53 for all three core functions of _domain registration_, _DNS routing_, and _health checking_, follow the order below :-
  - Register domain names : Your website needs a name, such as example.com. With Route 53, you can register a name for your website or web application, known as a domain name.
  - Route internet traffic to the resources for your domain : When a user opens a web browser and enters your domain name (example.com) or subdomain name (acme.example.com), Route 53 connects the browser with your website or web application.
  - Check the health of your resources : Route 53 sends automated requests over the internet to a resource, such as a web server, to verify that it's reachable, available, and functional. You can receive notifications when a resource becomes unavailable. You can also route internet traffic away from unhealthy resources.

  - **Domain Registration** : If you want to create a website or a web application, you start by registering the name of your website, known as a domain name. Your domain name is the name, such as example.com, that your users enter in a browser to display your website. [Read about how you can register a domain name with AWS](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/welcome-domain-registration.html)

#### How internet traffic is routed to your website or web application :

- All computers on the internet, from your smart phone or laptop to the servers that serve content for massive retail websites, communicate with one another by using numbers. These numbers, known as IP addresses, are in one of the following formats: IPv4 address or IPv6 address.
- When you open a browser and go to a website, you don't have to remember and enter a long string of characters like that. Instead, you can enter a domain name like example.com and still get to the right place. A DNS service such as Amazon Route 53 makes the connection between domain names and IP addresses.

- **Configure Amazon Route 53 to route internet traffic for your domain** :
  - You register the domain name that you want your users to use to access your content.
  - After you register your domain name, Route 53 automatically creates a public hosted zone that has the same name as the domain.
  - To route traffic to your resources, you create records, also known as resource record sets, in your hosted zone. Each record includes information about how to route traffic for your domain, such as the following :-
    - _Name_ : The name of the record corresponds with the domain name (example.com) or subdomain name (www.example.com, retail.example.com) that you want Route 53 to route traffic for. The name of every record in a hosted zone must end with the name of the hosted zone. For example, if the name of the hosted zone is example.com, all record names must end in example.com. The Route 53 console does this for you automatically.
    - _Type_ : The record type usually determines the type of resource that you want traffic to be routed to. For example, to route traffic to an email server, you specify MX for Type. To route traffic to a web server that has an IPv4 IP address, you specify A for Type.
    - _Value_ : Value is closely related to Type. If you specify MX for Type, you specify the names of one or more email servers for Value. If you specify A for Type, you specify an IP address in IPv4 format, such as 192.0.2.136.

- **How Amazon Route 53 routes traffic for your domain** : After you configure Amazon Route 53 to route your internet traffic to your resources, such as web servers or Amazon S3 buckets, here's what happens in a few milliseconds when someone requests content for www.example.com :-

  ![TrafficRoutingInRoute53](https://docs.aws.amazon.com/images/Route53/latest/DeveloperGuide/images/how-route-53-routes-traffic.png)

1. A user opens a web browser, enters www.example.com in the address bar, and presses Enter.
2. The request for www.example.com is routed to a DNS resolver, which is typically managed by the user's internet service provider (ISP), such as a cable internet provider, a DSL broadband provider, or a corporate network.
3. The DNS resolver for the ISP forwards the request for www.example.com to a DNS root name server.
4. The DNS resolver forwards the request for www.example.com again, this time to one of the TLD name servers for .com domains. The name server for .com domains responds with the names of the four Route 53 name servers associated with the example.com domain. The DNS resolver caches (stores) the four Route 53 name servers. The next time someone browses to example.com, the resolver skips steps 3 and 4 because it already has the name servers for example.com. The name servers are typically cached for two days.
5. The DNS resolver chooses a Route 53 name server and forwards the request for www.example.com to that name server.
6. The Route 53 name server looks in the example.com hosted zone for the www.example.com record, gets the associated value, such as the IP address for a web server, 192.0.2.44, and returns the IP address to the DNS resolver.
7. The DNS resolver now has the IP address that the user needs. The resolver returns that value to the web browser.
8. The web browser sends a request for www.example.com to the IP address that it got from the DNS resolver. This is where your content is, for example, a web server running on an Amazon EC2 instance or an Amazon S3 bucket that's configured as a website endpoint.
9. The web server or other resource at 192.0.2.44 returns the web page for www.example.com to the web browser, and the web browser displays the page.

- **How Amazon Route 53 checks the health of your resources** : Amazon Route 53 health checks monitor the health of your resources such as web servers and email servers. You can configure Amazon CloudWatch alarms for your health checks so that you receive notification when a resource becomes unavailable.

Here's an overview of how health checking works if you want to be notified when a resource becomes unavailable :-

![Route53HealthCheck](https://docs.aws.amazon.com/images/Route53/latest/DeveloperGuide/images/how-health-checks-work.png)

- You create a health check and specify values that define how you want the health check to work, such as the following:
  - The IP address or domain name of the endpoint, such as a web server, that you want Route 53 to monitor. (You can also monitor the status of other health checks, or the state of a CloudWatch alarm.)
  - The protocol that you want Amazon Route 53 to use to perform the check: HTTP, HTTPS, or TCP.
  - How often you want Route 53 to send a request to the endpoint. This is the request interval.
  - How many consecutive times the endpoint must fail to respond before Route 53 considers it unhealthy. This is the failure threshold.
  - Optionally, how you want to be notified when Route 53 detects that the endpoint is unhealthy. When you configure notification, Route 53 sets a CloudWatch alarm. CloudWatch uses Amazon SNS to notify users that an endpoint is unhealthy.
- Route 53 starts to send requests to the endpoint at the interval that you specified in the health check.
  - If the endpoint responds to the requests, Route 53 considers the endpoint to be healthy and takes no action.
- If the endpoint doesn't respond to a request, Route 53 starts to count the number of consecutive requests that the endpoint doesn't respond to:
  - If the count reaches the value that you specified for the failure threshold, Route 53 considers the endpoint unhealthy.
  - If the endpoint starts to respond again before the count reaches the failure threshold, Route 53 resets the count to 0, and CloudWatch doesn't contact you.
- If Route 53 considers the endpoint unhealthy and if you configured notification for the health check, Route 53 notifies CloudWatch. If you didn't configure notification, you can still see the status of your Route 53 health checks in the Route 53 console.
- If you configured notification for the health check, CloudWatch triggers an alarm and uses Amazon SNS to send notification to the specified recipients.

- In addition to checking the health of a specified endpoint, you can configure a health check to check the health of one or more other health checks. This lets you know when a specified number of resources, such as two web servers out of five, are unavailable. You can also configure a health check to check the status of a CloudWatch alarm so that you can be notified based on a broad range of criteria, not just whether a resource is responding to requests.

- If you have multiple resources that perform the same function, for example, web servers or database servers, you can configure DNS failover. Associate a health check with each record for that resource. If a health check determines that the underlying resource is unhealthy, Route 53 routes traffic away from the associated record.

_**Amazon Route 53 concepts**_ :

- <ins>**Domain registration concepts**</ins> : Here's an overview of the concepts that are related to domain registration.
  - _domain name_ : The name, such as example.com, that a user types in the address bar of a web browser to access a website or a web application. To make your website or web application available on the internet, you start by registering a domain name.
  - _domain registrar_ : A company that is accredited by ICANN (Internet Corporation for Assigned Names and Numbers) to process domain registrations for specific top-level domains (TLDs).
  - _domain registry_ : A company that owns the right to sell domains that have a specific top-level domain. A domain registry defines the rules for registering a domain, such as residency requirements for a geographic TLD. A domain registry also maintains the authoritative database for all of the domain names that have the same TLD. The registry's database contains information such as contact information and the name servers for each domain.
  - _domain reseller_ : A company that sells domain names for registrars such as Amazon Registrar. Amazon Route 53 is a domain reseller for Amazon Registrar and for our registrar associate, Gandi.
  - _top-level domain (TLD)_ : The last part of a domain name, such as .com, .org, or .ninja. There are two types of top-level domains:
    - _Generic top-level domains_ : These TLDs typically give users an idea of what they'll find on the website. For example, domain names that have a TLD of .bike often are associated with websites for motorcycle or bicycle businesses or organizations. With a few exceptions, you can use any generic TLD you want, so a bicycle club could use the .hockey TLD for their domain name.
    - _Geographic top-level domains_ : These TLDs are associated with geographic areas such as countries or cities. Some registries for geographic TLDs have residency requirements, while others, such as .io (British Indian Ocean Territory), allow or even encourage use as a generic TLD.

- <ins>**Domain Name System (DNS) concepts**</ins> : Here's an overview of the concepts that are related to the Domain Name System (DNS).
  - _alias record_ : A type of record that you can create with Amazon Route 53 to route traffic to AWS resources such as Amazon CloudFront distributions and Amazon S3 buckets.
  - _authoritative name server_ : A name server that has definitive information about one part of the Domain Name System (DNS). It responds to requests from a DNS resolver by returning the applicable information. For example, an authoritative name server for the .com top-level domain (TLD) knows the names of the name servers for every registered .com domain. When a .com authoritative name server receives a request from a DNS resolver for example.com, it responds with the names of the name servers for the DNS service for the example.com domain.
    - Route 53 name servers are the authoritative name servers for every domain that uses Route 53 as the DNS service. The name servers know how you want to route traffic for your domain and subdomains based on the records that you created in the hosted zone for the domain. (Route 53 name servers store the hosted zones for the domains that use Route 53 as the DNS service.)
    - For example, if a Route 53 name server receives a request for www.example.com, it finds that record and returns the IP address, such as 192.0.2.33, that is specified in the record.
  - _CIDR block_ : A CIDR block is an IP range used with IP-based routing. In Route 53, you can specify a CIDR block from /0 to /24 for IPv4 and /0 to /48 for IPv6. For example, a /24 IPv4 CIDR block includes 256 contiguous IP addresses. You can group CIDR blocks (or IP ranges) into CIDR locations, which are then grouped into reusable CIDR collections.
  - _DNS query_ : A request that is submitted by a device, such as a computer or a smart phone, to the Domain Name System (DNS) for a resource associated with a domain name. The most common example of a DNS query is when a user opens a browser and types the domain name in the address bar. The response to a DNS query is typically the IP address associated with a resource such as a web server. The device that initiated the request uses the IP address to communicate with the resource. For example, a browser can use the IP address to get a web page from a web server.
  - _DNS resolver_ : A DNS server, often managed by an internet service provider (ISP), that acts as an intermediary between user requests and DNS name servers. When you open a browser and enter a domain name in the address bar, your query goes first to a DNS resolver. The resolver communicates with DNS name servers to get the IP address for the resource, such as a web server.
    - A DNS resolver is also known as a recursive name server because it sends requests to a sequence of authoritative DNS name servers until it gets the response (typically an IP address) that it returns to the user's device, for example, a web browser on a laptop.
  - _Domain Name System (DNS)_ : A worldwide network of servers that help computers, smart phones, tablets, and other IP-enabled devices to communicate with one another. The Domain Name System translates easily understood names such as example.com into the numbers, known as IP addresses, that allow computers to find each other on the internet.
  - _hosted zone_ : A container for records that include information about how to route traffic for a domain (such as example.com) and all of its subdomains (such as www.example.com, retail.example.com, and seattle.accounting.example.com). A hosted zone has the same name as the domain.
    - For example, the hosted zone for example.com might include a record that has information about routing traffic for www.example.com to a web server that has the IP address 192.0.2.243, and a record that has information about routing email for example.com to two email servers, mail1.example.com and mail2.example.com. Each email server also requires its own record.
  - _IP address_ : A number that is assigned to a device on the internet—such as a laptop, a smart phone, or a web server—that allows the device to communicate with other devices on the internet. IP addresses are in one of the following formats:
    - Internet Protocol version 4 (IPv4) format, such as 192.0.2.44
    - Internet Protocol version 6 (IPv6) format, such as 2001:0db8:85a3:0000:0000:abcd:0001:2345
  - Route 53 supports both IPv4 and IPv6 addresses for the following purposes:
    - You can create records that have a type of A, for IPv4 addresses, or a type of AAAA, for IPv6 addresses.
    - You can create health checks that send requests either to IPv4 or to IPv6 addresses.
    - If a DNS resolver is on an IPv6 network, it can use either IPv4 or IPv6 to submit requests to Route 53.
  - _name servers_ : Servers in the Domain Name System (DNS) that help to translate domain names into the IP addresses that computers use to communicate with one another. Name servers are either recursive name servers (also known as DNS resolver) or authoritative name server.
  - _private DNS_ : A local version of the Domain Name System (DNS) where you can route traffic for a domain and its subdomains to Amazon EC2 instances within one or more Amazon virtual private clouds (VPCs).
  - _record (DNS record)_ : An object in a hosted zone that you use to define how you want to route traffic for the domain or a subdomain. For example, you might create records for example.com and www.example.com that route traffic to a web server that has an IP address of 192.0.2.234.
  - _reusable delegation set_ : A set of four authoritative name servers that you can use with more than one hosted zone. By default, Route 53 assigns a random selection of name servers to each new hosted zone. To make it easier to migrate DNS service to Route 53 for a large number of domains, you can create a reusable delegation set. Then associate the reusable delegation set with new hosted zones. (You can't change the name servers that are associated with an existing hosted zone.)
  - _routing policy_ : A setting for records that determines how Route 53 responds to DNS queries. Route 53 supports these routing policies:
    - Simple routing policy – Use to route internet traffic to a single resource that performs a given function for your domain, for example, a web server that serves content for the example.com website.
    - Failover routing policy – Use when you want to configure active-passive failover.
    - Geolocation routing policy – Use when you want to route internet traffic to your resources based on the location of your users.
    - Geoproximity routing policy – Use when you want to route traffic based on the location of your resources and, optionally, shift traffic from resources in one location to resources in another location.
    - Latency routing policy – Use when you have resources in multiple locations and you want to route traffic to the resource that provides the best latency.
    - IP-based routing policy – Use when you want to route traffic based on the location of your users, and have the IP addresses that the traffic originates from.
    - Multivalue answer routing policy – Use when you want Route 53 to respond to DNS queries with up to eight healthy records selected at random.
    - Weighted routing policy – Use to route traffic to multiple resources in proportions that you specify.
    - AZ-affinity routing policy – Use when you want to route traffic to resources in the same Availability Zone (AZ), Zone Group, or AWS Region that the query comes from, with automatic fallback to a less specific location.
  - _subdomain_ : A domain name that has one or more labels prepended to the registered domain name. For example, if you register the domain name example.com, then www.example.com is a subdomain. If you create the hosted zone accounting.example.com for the example.com domain, then seattle.accounting.example.com is a subdomain.
    - To route traffic for a subdomain, create a record that has the name that you want, such as www.example.com, and specify the applicable values, such as the IP address of a web server.
  - _time to live (TTL)_ : The amount of time, in seconds, that you want a DNS resolver to cache (store) the values for a record before submitting another request to Route 53 to get the current values for that record. If the DNS resolver receives another request for the same domain before the TTL expires, the resolver returns the cached value.
    - A longer TTL reduces your Route 53 charges, which are based in part on the number of DNS queries that Route 53 responds to. A shorter TTL reduces the time that DNS resolvers route traffic to older resources after you change the values in a record, for example, by changing the IP address for the web server for www.example.com.

- **Types of records in Route53** : Amazon Route 53 supports 17 standard DNS record types plus Alias records, an AWS-specific extension used to route traffic directly to AWS resources and other records in a hosted zone. Some of the main records are mentioned below :
  - _A record_ : Maps a domain or subdomain to an IPv4 address.
  - _AAAA record_ : Maps a domain or subdomain to an IPv6 address.
  - _CNAME record_ : (Canonical Name) Points a non-root domain or subdomain to another domain name. Cannot be used at the zone apex (root domain) and incurs query charges.
  - _Alias_ : Route 53–specific record that routes traffic to AWS resources (like CloudFront, S3 static websites, ELB, and API Gateway) or same-type records in the hosted zone. Works at the zone apex and is free for AWS resource queries.
  - _MX record_ : Directs incoming email to mail servers along with priority values.
  - _TXT record_ : Stores text values used for domain verification, SPF, DKIM, and DMARC.
  - _NS record_ : Lists the authoritative name servers for the hosted zone (auto-created).
  - _SOA record_ : Stores administrative metadata about the hosted zone (auto-created).

- <ins>**Control and data plane concepts**</ins> : Here's an overview of the concepts that are related to how Amazon Route 53 divides its functionality into a control and a data plane. Like most AWS services, Route 53 includes a control plane and a data plane.
  - The control plane enables you to perform management operations such as creating, updating, and deleting resources.
  - The data plane provides the service's core functionality. Both are built to be reliable.
  - The control planes are optimized for data consistency, whereas the data planes are optimized for availability. The data plane's resilient design allows it to maintain availability even during rare disruptive events, during which the control plane might become unavailable. For this reason, use data plane functions where availability is important.
  - For Route 53 public and private DNS and health checks, the control plane is located in the us-east-1 AWS Region and the data planes are globally distributed.
  - Amazon Route 53 is divided into control and data planes as follows :-
    - For Route 53 public and private DNS, the control plane consists of the Route 53 APIs, which allow you to manage DNS entries. This includes both the Route 53 and Traffic Flow APIs. The Route 53 console is located in the us-east-1 AWS Region, but if AWS determines that there is an impairment in that Region, the Route 53 console is served by the us-west-2 AWS Region. The data plane is the authoritative DNS service. It runs across over 200 Points of Presence (PoP) locations, answering DNS queries based on your hosted zones and health check data.
    - For Route 53 health checks, the control plane consists of the Route 53 APIs that you can use to create, update, and delete health checks. The Route 53 health checks console is located in the us-east-1 AWS Region, but if AWS determines that there is an impairment in that Region, the Route 53 health checks console is served by the us-west-2 AWS Region. The data plane is the globally distributed service that performs health checks, aggregates the results, and delivers them to the data planes of Route 53 public and private DNS and AWS Global Accelerator.
    - For Route 53 VPC Resolver, the control plane consists of the VPC Resolver APIs that allow you to manage Amazon VPC settings, Resolver rules, query logging policies, and DNS Firewall policies. The data plane is the DNS resolver service. It answers DNS queries in your VPC, forwards queries to other resolvers through endpoints, and applies DNS Firewall policies to filter DNS queries. VPC Resolver is a Regional service. Its control and data planes run independently in each AWS Region.
    - Route 53 domain registrations are managed only on the control plane in the us-east-1 AWS Region.

- <ins>**Health Check concepts**</ins> : Here's an overview of the concepts that are related to Amazon Route 53 health checking.
  - _DNS failover_ : A method for routing traffic away from unhealthy resources and to healthy resources. When you have more than one resource performing the same function—for example, more than one web server or mail server—you can configure Route 53 health checks to check the health of your resources. Then configure records in your hosted zone to route traffic only to healthy resources.
  - _endpoint_ : The resource, such as a web server or an email server, that you configure a health check to monitor the health of. You can specify an endpoint by IPv4 address (192.0.2.243), by IPv6 address (2001:0db8:85a3:0000:0000:abcd:0001:2345), or by domain name (example.com).
  - _health check_ : A Route 53 component that you can use to do the following:
    - Monitor whether a specified endpoint, such as a web server, is healthy
    - Optionally, get notified when an endpoint becomes unhealthy
    - Optionally, configure DNS failover, so you can reroute internet traffic from an unhealthy resource to a healthy resource

---

### AWS Cloudfront CDN

- Amazon CloudFront is a global content delivery network (CDN) web service that speeds up distribution of your static and dynamic web content, such as .html, .css, .js, and image files, to your users. CloudFront delivers your content through a worldwide network of data centers called edge locations. When a user requests content that you're serving with CloudFront, the request is routed to the edge location that provides the lowest latency (time delay), so that content is delivered with the best possible performance. Cloudfront operates on Layer 7 (Application Layer) of OSI model.
  - If the content is already in the edge location with the lowest latency, CloudFront delivers it immediately.
  - If the content is not in that edge location, CloudFront retrieves it from an origin that you've defined—such as an Amazon S3 bucket, a MediaPackage channel, or an HTTP server (for example, a web server) that you have identified as the source for the definitive version of your content.
- As an example, suppose that you're serving an image from a traditional web server, not from CloudFront. For example, you might serve an image, sunsetphoto.png, using the URL https://example.com/sunsetphoto.png.
- Your users can easily navigate to this URL and see the image. But they probably don't know that their request is routed from one network to another—through the complex collection of interconnected networks that comprise the internet—until the image is found.
- CloudFront speeds up the distribution of your content by routing each user request through the AWS backbone network to the edge location that can best serve your content. Typically, this is a CloudFront edge server that provides the fastest delivery to the viewer. Using the AWS network dramatically reduces the number of networks that your users' requests must pass through, which improves performance. Users get lower latency—the time it takes to load the first byte of the file—and higher data transfer rates.
- You also get increased reliability and availability because copies of your files (also known as objects) are now held (or cached) in multiple edge locations around the world.

- **Points of Presence (PoPs)** : A global network of edge locations and regional edge caches for content delivery. Amazon has 400+ Points of Presence (400+ Edge Locations & 10+ Regional Caches) in 90+ cities across 40+ countries. Content is delivered to end users with lower latency.
  - Each PoP is isolated from the others, which means a failure affecting a single PoP or metropolitan area doesn’t impact the rest of the global network. The AWS network peers with thousands of Tier 1, 2, and 3 telecom carriers globally, is well connected with all major access networks for optimal performance, and has hundreds of terabits of deployed capacity.
  - Edge locations are seamlessly connected to AWS Regions through the fully redundant AWS network backbone. This backbone is composed of multiple 400 GbE parallel fibers across the globe and interfaces with tens of thousands of networks.

  [AWSCloudfrontGlobalEdgeNetwork](https://docs.aws.amazon.com/images/AmazonCloudFront/latest/DeveloperGuide/images/how-you-configure-cf.png)

- **AWS Edge Locations** : An AWS Edge Location (also called a Point of Presence, or PoP) is a global network site where AWS caches content, terminates TLS connections, and routes traffic closer to end users to lower latency. Unlike AWS Regions and Availability Zones, edge locations do not run general-purpose compute instances like EC2; instead, they support edge networking and delivery services. Edge Locations Work for the following :-
  - _Content caching_ : When a user requests content through a service like Amazon CloudFront, the nearest edge location checks its local cache. If cached, it responds immediately; if not, it fetches the file from the origin (such as S3 or EC2), stores a copy, and serves it.
  - _Regional Edge Caches (RECs)_ : Larger cache sites positioned between standard edge locations and origin servers hold less-frequently accessed objects longer to keep cache hit rates high.
  - _Global scale_ : AWS operates over 700 PoPs and Regional Edge Caches worldwide, connected to AWS Regions over AWS's private fiber backbone.

- **AWS Embedded Points of Presence (PoPs)** : They are compact, AWS-owned caching appliances deployed directly inside Internet Service Provider (ISP) and mobile network operator (MNO) networks to deliver high-volume, cacheable content closer to end users. They extend Amazon CloudFront beyond standard edge locations by serving traffic from inside the viewer's own ISP network, reducing peering congestion, backbone usage, and latency. Some few Key characteristics are :-
  - _Deployment inside ISP/MNO networks_ : Unlike traditional CloudFront PoPs located within AWS's edge network that peer with ISPs, embedded PoPs sit inside ISP infrastructure—often as compact rack-unit appliances—closer to the "last mile".
  - _Scale_ : AWS has expanded its embedded PoP footprint to more than 1,550 embedded PoPs globally (in addition to 750+ standard CloudFront edge locations).
  - _Turnkey & remotely managed_ : Appliances are owned by AWS, self-register and activate once powered and connected, and are remotely monitored and managed by AWS operations.
  - _Tiered caching integration_ : Embedded PoPs work alongside CloudFront edge locations, Regional Edge Caches (RECs), and Origin Shield to pull and cache objects on demand.

- **How They Differ from Standard CloudFront PoPs** :
  - _Location_ : Embedded PoPs reside inside ISP networks; standard CloudFront PoPs reside in AWS edge facilities and peer externally with ISPs.
  - _Traffic path_ : Content served from an embedded PoP avoids crossing external peering links, transit links, or internet exchange points (IXPs) when already cached inside the subscriber's ISP.
  - _Compliance note_ : Because embedded PoPs run on third-party ISP infrastructure, content served through them is excluded from certain CloudFront compliance scopes (such as PCI, HIPAA, and SOC).

- **Set up a CloudFront to deliver content** : You create a CloudFront distribution to tell CloudFront where you want content to be delivered from, and the details about how to track and manage content delivery. Then CloudFront uses computers—edge servers—that are close to your viewers to deliver that content quickly when someone wants to see it or use it.

  ![SetupCloudfrontCDN](https://docs.aws.amazon.com/images/AmazonCloudFront/latest/DeveloperGuide/images/how-you-configure-cf.png)

- How you configure CloudFront to deliver your content :-
  - You specify origin servers, like an Amazon S3 bucket or your own HTTP server, from which CloudFront gets your files which will then be distributed from CloudFront edge locations all over the world.
  - An origin server stores the original, definitive version of your objects. If you're serving content over HTTP, your origin server is either an Amazon S3 bucket or an HTTP server, such as a web server. Your HTTP server can run on an Amazon Elastic Compute Cloud (Amazon EC2) instance or on a server that you manage; these servers are also known as custom origins.
  - You upload your files to your origin servers. Your files, also known as objects, typically include web pages, images, and media files, but can be anything that can be served over HTTP.
  - If you're using an Amazon S3 bucket as an origin server, you can make the objects in your bucket publicly readable, so that anyone who knows the CloudFront URLs for your objects can access them. You also have the option of keeping objects private and controlling who accesses them.
  - You create a CloudFront distribution, which tells CloudFront which origin servers to get your files from when users request the files through your web site or application. At the same time, you specify details such as whether you want CloudFront to log all requests and whether you want the distribution to be enabled as soon as it's created.
  - CloudFront assigns a domain name to your new distribution that you can see in the CloudFront console, or that is returned in the response to a programmatic request, for example, an API request. If you like, you can add an alternate domain name to use instead.
  - CloudFront sends your distribution's configuration (but not your content) to all of its edge locations or points of presence (POPs)— collections of servers in geographically-dispersed data centers where CloudFront caches copies of your files.
  - As you develop your website or application, you use the domain name that CloudFront provides for your URLs. For example, if CloudFront returns d111111abcdef8.cloudfront.net as the domain name for your distribution, the URL for logo.jpg in your Amazon S3 bucket (or in the root directory on an HTTP server) is https://d111111abcdef8.cloudfront.net/logo.jpg.
    - Or you can set up CloudFront to use your own domain name with your distribution. In that case, the URL might be https://www.example.com/logo.jpg.
  - Optionally, you can configure your origin server to add headers to the files, to indicate how long you want the files to stay in the cache in CloudFront edge locations. By default, each file stays in an edge location for 24 hours before it expires. The minimum expiration time is 0 seconds; there isn't a maximum expiration time.

- **How CloudFront delivers content** : After some initial setup, CloudFront works together with your website or application and speeds up delivery of your content. This section explains how CloudFront serves your content when viewers request it.

- After you configure CloudFront to deliver your content, here’s what happens when users request your objects :-
  - A user accesses your website or application and sends a request for an object, such as an image file or an HTML file.
  - DNS routes the request to the CloudFront POP (edge location) that can best serve the request, typically the nearest CloudFront POP in terms of latency.
  - CloudFront checks its cache for the requested object. If the object is in the cache, CloudFront returns it to the user. If the object is not in the cache, CloudFront does the following:
    - CloudFront compares the request with the specifications in your distribution and forwards the request to your origin server for the corresponding object—for example, to your Amazon S3 bucket or your HTTP server.
    - The origin server sends the object back to the edge location.
    - As soon as the first byte arrives from the origin, CloudFront begins to forward the object to the user. CloudFront also adds the object to the cache for the next time someone requests it.

  ![CloudfrontRoutingTraffic](https://docs.aws.amazon.com/images/AmazonCloudFront/latest/DeveloperGuide/images/how-cloudfront-delivers-content.png)

- **How CloudFront works with regional edge caches** : CloudFront points of presence (also known as POPs or edge locations) make sure that popular content can be served quickly to your viewers. CloudFront also has regional edge caches that bring more of your content closer to your viewers, even when the content is not popular enough to stay at a POP, to help improve performance for that content.
- Regional edge caches help with all types of content, particularly content that tends to become less popular over time. Examples include user-generated content, such as video, photos, or artwork; e-commerce assets such as product photos and videos; and news and event-related content that might suddenly find new popularity.

- _How regional caches work_ : Regional edge caches are CloudFront locations that are deployed globally, close to your viewers. They’re located between your origin server and the POPs—global edge locations that serve content directly to viewers. As objects become less popular, individual POPs might remove those objects to make room for more popular content.
  - Regional edge caches have a larger cache than an individual POP, so objects remain in the cache longer at the nearest regional edge cache location. This helps keep more of your content closer to your viewers, reducing the need for CloudFront to go back to your origin server, and improving overall performance for viewers.
  - When a viewer makes a request on your website or through your application, DNS routes the request to the POP that can best serve the user’s request. This location is typically the nearest CloudFront edge location in terms of latency.
  - In the POP, CloudFront checks its cache for the requested object. If the object is in the cache, CloudFront returns it to the user. If the object is not in the cache, the POP typically goes to the nearest regional edge cache to fetch it. For more information about when the POP skips the regional edge cache and goes directly to the origin, see the following note.
    - In the regional edge cache location, CloudFront again checks its cache for the requested object. If the object is in the cache, CloudFront forwards it to the POP that requested it. As soon as the first byte arrives from regional edge cache location, CloudFront begins to forward the object to the user. CloudFront also adds the object to the cache in the POP for the next time someone requests it.
    - For objects not cached at either the POP or the regional edge cache location, CloudFront compares the request with the specifications in your distributions and forwards the request to the origin server. After your origin server sends the object back to the regional edge cache location, it is forwarded to the POP, and then CloudFront forwards it to the user.
    - In this case, CloudFront also adds the object to the cache in the regional edge cache location in addition to the POP for the next time a viewer requests it. This makes sure that all of the POPs in a region share a local cache, eliminating multiple requests to origin servers. CloudFront also keeps persistent connections with origin servers so objects are fetched from the origins as quickly as possible.
  - The following diagram illustrates how requests and responses flow through CloudFront edge locations and regional edge caches.

  ![CloudfrontRegionalCache](https://docs.aws.amazon.com/images/AmazonCloudFront/latest/DeveloperGuide/images/regional-edge-caches.png)

> Edge servers in Asia-Pacific
>
> > Points of Presence (PoPs) in Asia-Pacific INDIA : (Total - 7) Bengaluru, Chennai, Hyderabad, Kolkata, Mumbai, New Delhi, Pune
>
> > Embedded Points of Presence (PoPs) in Asia-Pacific INDIA : (Total - 46) Ahmedabad, Ambala, Asansol, Bengaluru, Bhiwani, Bhopal, Bhubaneswar, Chandigarh, Chennai, Coimbatore, Ernakulam, Guwahati, Hosur, Hyderabad, Jaipur, Jammu, Kanpur, Kolkata, Kozhikode, Lucknow, Ludhiana, Mangaluru, Meerut, Mohali, Moradabad, Mumbai, Nagpur, Nellore, New Delhi, Palghar, Patna, Pune, Raipur, Rajamahendravaram, Rajkot, Ranchi, Shillong, Shimla, Srinagar, Surat, Thiruvananthapuram, Thrissur, Vadodara, Vijayawada, Visakhapatnam, Warangal

---

#### AWS Global Accelerator

AWS Global Accelerator is a networking service that routes user traffic over the AWS global network to improve application availability, latency, and performance. Users connect to the nearest AWS edge location via static Anycast IP addresses, then travel over AWS's private backbone to healthy endpoints instead of traversing the public internet. It is a service in which you create accelerators to improve the performance of your applications for local and global users. Depending on the type of accelerator you choose, you can gain additional benefits :

- With a standard accelerator, you can improve availability of your internet applications that are used by a global audience. With a standard accelerator, Global Accelerator directs traffic over the AWS global network to endpoints in the nearest Region to the client.
- With a custom routing accelerator, you can map one or more users to a specific destination among many destinations.
- Global Accelerator is a global service that supports endpoints in multiple AWS Regions.
- By default, Global Accelerator provides you with static IP addresses that you associate with your accelerator. The static IP addresses are anycast from the AWS edge network. For IPv4, Global Accelerator provides two static IPv4 addresses. For dual-stack, Global Accelerator provides a total of four addresses: two static IPv4 addresses and two static IPv6 addresses.
- For IPv4, instead of using the addresses that Global Accelerator provides, you can configure these entry points to be IPv4 addresses from your own IP address ranges that you bring to Global Accelerator (BYOIP).
- For standard accelerators, Global Accelerator uses the AWS global network to route traffic to the optimal regional endpoint based on health, client location, and policies that you configure, which increases the availability of your applications. Endpoints for standard accelerators can be Network Load Balancers, Application Load Balancers, Amazon EC2 instances, or Elastic IP addresses that are located in one AWS Region or multiple Regions.

- **Anycast IP Addresses** : Anycast, also known as IP Anycast or Anycast routing, is an IP network addressing scheme that allows multiple servers to share the same IP address, allowing for multiple physical destination servers to be logically identified by a single IP address.
  - Based on the location of the user request, the anycast routers send it to the server in the network based on a least-cost analysis that includes assessing the number of hops, shortest distance, lowest transit cost, and minimum latency measurements to optimize the selection of a destination server.
  - CDN service providers use Anycast to efficiently distribute content for faster network access in CDN networks. An anycast-enabled CDN assigns the same IP address to multiple edge servers, relying on IP routing to deliver requests to the servers that are nearby in the network to the clients originating the requests. Another CDN anycast methodology used is where anycast-based CDN load balancing provides access to replicated media content. In conjunction with routing protocols, Anycast can optimally route content requests to any one of the replicated content server nodes to maintain service scalability.

  - **How It Works** :
    - Shared address : Multiple nodes advertise the same IP address or IP prefix from different regions.
    - Path selection : Routers pick a destination based on metrics like hop count, network distance, latency, and routing policies.
    - Automatic failover : If a server or location goes down or stops advertising the route, traffic shifts to the next closest available node.
  - **Common use cases** :
    - Public DNS services : Resolvers such as Google Public DNS (8.8.8.8) and Cisco Umbrella (208.67.222.222) use anycast so queries reach a nearby server.
    - Content Delivery Networks (CDNs) and edge networks : Providers like Cloudflare use anycast to route web and edge traffic to distributed data centers.
    - DNS root servers : Root name servers (A through M) rely on anycast to serve global DNS infrastructure reliably

- **Components of AWS Global Accelerator** : AWS Global Accelerator includes the following components :-
  - _Static IP addresses_ : By default, Global Accelerator provides you with static IP addresses that you associate with your accelerator. The static IP addresses are anycast from the AWS edge network. For IPv4, Global Accelerator provides two static IPv4 addresses. For dual-stack, Global Accelerator provides a total of four addresses: two static IPv4 addresses and two static IPv6 addresses. If you bring your own IP address range to AWS (BYOIP) to use with Global Accelerator (IPv4 only), you can instead assign IPv4 addresses from your own pool to use with your accelerator.
    - The IP addresses serve as single fixed entry points for your clients. If you already have Elastic Load Balancing load balancers, Amazon EC2 instances, or Elastic IP address resources set up for your applications, you can easily add those to a standard accelerator in Global Accelerator. This allows Global Accelerator to use static IP addresses to access the resources.
    - The static IP addresses remain assigned to your accelerator for as long as it exists, even if you disable the accelerator and it no longer accepts or routes traffic. However, when you delete an accelerator, you lose the static IP addresses that are assigned to it, so you can no longer route traffic by using them. You can use IAM policies, such as tag-based permissions, with Global Accelerator to limit the users who have permissions to delete an accelerator.
  - _Accelerator_ : An accelerator directs traffic to endpoints over the AWS global network to improve the performance of your internet applications. Each accelerator includes one or more listeners. There are two types of accelerators:
    - A standard accelerator directs traffic to the optimal AWS endpoint based on several factors, including the user’s location, the health of the endpoint, and the endpoint weights that you configure. This improves the availability and performance of your applications. Endpoints can be Network Load Balancers, Application Load Balancers, Amazon EC2 instances, or Elastic IP addresses.
    - A custom routing accelerator lets you deterministically route multiple users to a specific EC2 destination behind your accelerator, as is required for some use cases. You do this by directing users to a unique IP address and port on your accelerator, which Global Accelerator has mapped to the destination. Note that custom routing accelerators do not support dual-stack for IP addresses.
  - _DNS name_ : Global Accelerator assigns each accelerator a default Domain Name System (DNS) name, similar to a1234567890abcdef.awsglobalaccelerator.com, that points to the static IP addresses that Global Accelerator assigns to you or that you choose from your own IP address range. If you have a dual-stack accelerator, Global Accelerator also assigns you a dual-stack DNS name, similar to a1234567890abcdef.dualstack.awsglobalaccelerator.com that points to the four static IP addresses for your dual-stack accelerator.
  - _Network zone_ : Similar to an AWS Availability Zone, a network zone is an isolated unit with its own set of physical infrastructure. When you create an accelerator, Global Accelerator provides you with a set of static IP addresses: two static IPv4 addresses for an accelerator with an IPv4 IP address type or four static IP addresses for a dual-stack accelerator (two IPv4 addresses and two IPv6 addresses).
    - Global Accelerator serves one static IP address per network zone from a unique IP subnet for each IP address family. If one address from a network zone becomes unavailable, due to IP address blocking by certain client networks or network disruptions, client applications can retry on the healthy static IP address from the other isolated network zone.
  - _Listener_ : A listener processes inbound connections from clients to Global Accelerator, based on the port (or port range) and protocol (or protocols) that you configure. A listener can be configured for TCP, UDP, or both TCP and UDP protocols.
    - Each listener has one or more endpoint groups associated with it, and traffic is forwarded to endpoints in one of the groups. You associate endpoint groups with listeners by specifying the Regions that you want to distribute traffic to.
    - With a standard accelerator, traffic is distributed to optimal endpoints within the endpoint groups associated with a listener.
  - _Endpoint group_ : Each endpoint group is associated with a specific AWS Region. Endpoint groups include one or more endpoints in the Region. With a standard accelerator, you can increase or reduce the percentage of traffic that would be otherwise directed to an endpoint group by adjusting a setting called a traffic dial.
    - The traffic dial lets you easily do performance testing or blue/green deployment testing, for example, for new releases across different AWS Regions.
  - _Endpoint_ : An endpoint is the resource that Global Accelerator directs traffic to. Endpoints for standard accelerators can be Network Load Balancers, Application Load Balancers, EC2 instances, or Elastic IP addresses.
    - An Application Load Balancer endpoint can be internet-facing or internal. Traffic for standard accelerators is routed to endpoints based on the health of the endpoint along with configuration options that you choose, such as endpoint weights.
    - For each endpoint, you can configure weights, which are numbers that you can use to specify the proportion of traffic to route to each one.

- **How AWS Global Accelerator works** : The static IP addresses provided by AWS Global Accelerator serve as single fixed entry points for your clients.
  - When you set up your accelerator with Global Accelerator, you associate the static IP addresses to regional endpoints in one or more AWS Regions.
  - For standard accelerators, the endpoints are Network Load Balancers, Application Load Balancers, Amazon EC2 instances, or Elastic IP addresses.
  - For custom routing accelerators, endpoints are Amazon VPC (VPC) subnets with one or more EC2 instances. The static IP addresses accept incoming traffic onto the AWS global network from the edge location that is closest to your users.
  - From the edge location, traffic for your application is routed based on the type of accelerator that you configure.
    - For standard accelerators, traffic is routed to the optimal AWS endpoint based on several factors, including the user’s location, the health of the endpoint, and the endpoint weights that you configure.
    - For custom routing accelerators, each client is routed to a specific Amazon EC2 instance and port in a VPC subnet, based on the external static IP address and listener port that you provide.

- **Difference between Amazon CloudFront and AWS Global Accelerator** : Amazon CloudFront and AWS Global Accelerator both use the AWS global edge network, but they operate at different OSI layers, handle different protocols, and serve distinct architectural purposes.

| Feature                       | Amazon CloudFront                                                                            | AWS Global Accelerator                                                                                          |
| ----------------------------- | -------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Primary Purpose               | Content Delivery Network (CDN) for caching and accelerating web content                      | Network-layer traffic manager for low-latency routing and fast failover                                         |
| OSI Layer                     | Layer 7 (Application Layer)                                                                  | Layer 4 (Transport Layer)                                                                                       |
| Supported Protocols           | HTTP, HTTPS, WebSockets                                                                      | TCP, UDP                                                                                                        |
| Content Caching               | Yes (caches static and dynamic content at edge locations)                                    | No (proxies packets directly to the origin without caching)                                                     |
| IP Addresses                  | Dynamic IP addresses (or paid Dedicated IP Custom SSL)                                       | Two static Anycast IP addresses (BYOIP also supported)                                                          |
| TLS/SSL Termination           | Terminates TLS at edge locations Terminates                                                  | TCP at the edge; TLS terminates at your origin/load balancer                                                    |
| Health Checks & Failover      | Relies on DNS-based failover or Origin Groups (subject to DNS TTL)                           | Continuous endpoint health checks with deterministic sub-second to 30-second failover without DNS changes       |
| Traffic Routing Control       | Geo-restriction, signed URLs/cookies, header/cookie forwarding                               | Traffic dials (0–100% per endpoint group) and endpoint weights                                                  |
| Edge Compute                  | CloudFront Functions and Lambda@Edge                                                         | None                                                                                                            |
| Security Integration          | Native integration with AWS WAF, AWS Shield Standard/Advanced, and Geo-blocking              | AWS Shield Standard/Advanced (does not directly integrate with AWS WAF; attach WAF to an ALB behind it instead) |
| Supported Origins / Endpoints | S3, ALB, NLB, EC2, API Gateway, MediaPackage, custom HTTP servers                            | ALB, NLB, EC2 instances, Elastic IP addresses                                                                   |
| Pricing Model                 | Pay-as-you-go for data transfer out and HTTP/HTTPS requests (includes a permanent Free Tier) | Fixed hourly fee per accelerator plus a Data Transfer-Premium (DT-Premium) fee (no Free Tier)                   |
| Ideal Use Cases               | Websites, video streaming, static S3 assets, REST/GraphQL APIs, edge authentication          | Online gaming (UDP), VoIP, IoT (MQTT), static IP allowlisting, multi-region disaster recovery                   |

---

#### AWS Outposts

AWS Outposts is a fully managed service that extends AWS infrastructure, services, APIs, and tools to customer premises. By providing local access to AWS managed infrastructure, AWS Outposts enables customers to build and run applications on premises using the same programming interfaces as in AWS Regions, while using local compute and storage resources for lower latency and local data processing needs. It lets you run AWS compute and storage locally while staying connected to a parent AWS Region.

An Outpost is a pool of AWS compute and storage capacity deployed at a customer site. AWS operates, monitors, and manages this capacity as part of an AWS Region. You can create subnets on your Outpost and specify them when you create AWS resources such as EC2 instances, EBS volumes, ECS clusters, and RDS instances. Instances in Outpost subnets communicate with other instances in the AWS Region using private IP addresses, all within the same VPC.

- **Form Factors of AWS Outposts** :
  - _Outposts racks_ : Standard 42U racks delivered and installed by AWS for data centers or colocation spaces, scaling from a single rack up to 96 racks.
  - _Outposts servers_ : Compact 1U (AWS Graviton2) and 2U (Intel Xeon Scalable) servers designed for spaces with limited room, such as retail stores, clinics, or branch offices

- **Key Capabilities & Services** :
  - _Consistent hybrid operations_ : Extend an Amazon VPC onto your Outpost using dedicated subnets and manage resources with familiar AWS tools, APIs, and console workflows.
  - _Local AWS services_ : Run core services locally—including Amazon EC2, ECS, EKS, EBS, S3, and RDS—depending on your form factor and generation.
  - _AWS-managed hardware_ : AWS handles hardware monitoring, patching, and maintenance while connecting back to the AWS Region over a service link (such as AWS Direct Connect or VPN).

- **Common Use Cases** :
  - _Low-latency workloads_ : Real-time manufacturing, financial trading, or local system integrations that cannot tolerate round-trip delays to a cloud region.
  - _Local data processing_ : Processing large datasets on-site before syncing or archiving data in the cloud.
  - _Data residency_ : Keeping sensitive or regulated data physically on-premises while using cloud-native tools

---

### AWS Local Zones

AWS Local Zones extend an AWS Region to bring compute, storage, database, networking, and AI/ML services closer to specific metropolitan areas for single-digit millisecond latency. Managed by AWS across 30+ metros globally, they let you run latency-sensitive or local workloads using the same APIs and tools as a standard AWS Region without building or managing on-premises data centers. You can use Local Zones to provide your users with low-latency access to your applications.

- Here are some reasons to use AWS Local Zones :
  - _Run low-latency applications at the edge_ — Build and deploy applications close to end users to enable real-time gaming, live streaming, augmented and virtual reality (AR/VR), virtual workstations, and more.
  - _Simplify hybrid cloud migrations_ — Migrate your applications to a nearby AWS Local Zone, while still meeting the low-latency requirements of hybrid deployment.
  - _Meet stringent data residency requirements_ — Comply with state and local data residency requirements in sectors such as healthcare, financial services, iGaming, and government.

- **How AWS Local Zones work** :
  - A Local Zone is an extension of an AWS Region in geographic proximity to your users. Local Zones have their own connections to the internet and support Direct Connect, so that resources created in a Local Zone can serve applications that require low latency.
  - To use a Local Zone, you must first enable it. Next, you create a subnet in the Local Zone. Finally, you launch resources in the Local Zone subnet.
  - The following diagram illustrates an account with a VPC in the AWS Region us-west-2 that is extended to the Local Zone us-west-2-lax-1. Each zone in the VPC has one subnet, and each subnet has one EC2 instance.

    ![AWSLocalZones](https://docs.aws.amazon.com/images/local-zones/latest/ug/images/region-with-lzs.png)

- _VPC extension_ : You enable a Local Zone and extend your parent Region's Virtual Private Cloud (VPC) into it by creating a subnet mapped to that Local Zone.
- _Management_ : Configured and managed through the AWS Management Console, AWS CLI, or SDKs, with control plane operations tied to the parent Region.
- _Networking_ : Supports local internet access and AWS Direct Connect (which can bypass the parent Region to reach the Local Zone directly). Note that some networking features—such as AWS Site-to-Site VPN and certain VPC endpoints or Transit Gateway/Cloud WAN attachments—are unavailable or behave differently in Local Zone subnets.
- _Pricing_ : There is no extra fee just to enable a Local Zone; you pay for the resources you run, and instance/resource pricing can differ from the parent Region. For Asia-Pacific region in India, we have 2 local zones in Delhi (ap-south-1-del-1a) and in Kolkata (ap-south-1-ccu-1a).

- **Key Use Cases** :
  - _Low-latency applications_ : Real-time gaming, live streaming, AR/VR, virtual workstations, and financial trading.
  - _Data residency and compliance_ : Keeping data processing and storage within specific jurisdictions for healthcare, financial services, iGaming, or government rules.
  - _AI/ML workloads_ : Distributed AI/ML inference across locations, plus large-scale training and fine-tuning in select metros.
  - _Hybrid cloud migration_ : Connecting local systems or modernizing legacy apps with low-latency access to AWS.

---
