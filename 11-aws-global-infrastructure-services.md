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
