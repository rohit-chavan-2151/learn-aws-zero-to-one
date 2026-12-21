## <u>AWS Elastic Load Balancing & Auto Scaling Groups</u>

**Scalability** : Scalability refers to a system's ability to handle increasing workloads, users, or data by adding or adjusting resources while maintaining acceptable performance.

- Handling Increased Load : A scalable system can support more users, requests, or data as demand increases.
- Resource Expansion : Resources such as servers, computing power, memory, or storage can be added or adjusted to meet the increased demand.

Different approaches can be used depending on workload, architecture, and infrastructure requirements. These are categorized as : Horizontal scaling and vertical scaling are two approaches to increasing system capacity.

1. **Vertical Scaling** : Vertical scaling, also known as scaling up, increases the resources of an existing machine, such as CPU, memory, or storage. The same server is upgraded instead of adding more servers. More hardware components like RAM or CPU are added to the existing system to increase its capacity for stable performance. It is often simpler to implement because fewer architectural changes are required. It is commonly useful for smaller systems, databases, and applications that do not yet require distributed deployment.

- Advantages :
  - Simple to Implement : Usually requires fewer architectural changes than horizontal scaling.
  - Improved Capacity : More CPU, memory, or storage can increase the workload a machine can handle.
  - Lower Operational Complexity : Fewer machines may be easier to monitor and manage.
- Limitations :
  - Hardware Limits : Scaling is limited by the maximum capacity supported by the machine or platform.
  - Potential Downtime : Some upgrades may require restarting, resizing, or replacing the machine.
  - Limited Failure Isolation : If the workload depends heavily on a single machine, failure of that machine can affect availability unless redundancy is provided.
  - Cost at Higher Tiers : High-capacity machines can become expensive.

2. **Horizontal Scaling** : Horizontal scaling, also known as scaling out, increases system capacity by adding more machines or application instances. These multiple instances share the workload by distributing the traffic to each of the instances. A load balancer is commonly used to distribute incoming traffic. The application and its dependencies must support distributed operation.

- Advantages :
  - Higher Capacity : Additional nodes can process more requests or workloads.
  - Flexible Growth : New instances can be added as demand increases.
  - Improved Availability Potential : Traffic can be redirected to healthy instances when redundancy and failure handling are configured properly.
  - Independent Expansion : Distributed architectures can continue growing beyond the capacity of a single machine.
- Limitations :
  - Higher Complexity : Requires coordination across multiple machines or services.
  - Distributed Data Challenges : Replication, synchronization, and consistency may become more complex.
  - Network Overhead : Communication between distributed nodes introduces additional network dependency and latency.
  - Operational Overhead : Monitoring, deployment, configuration, and orchestration become more complex.

![Scaling](https://media.geeksforgeeks.org/wp-content/uploads/20260416101913435205/vertical_and_horizontal_scaling.webp)

**High Availability** : High availability ensures a system remains operational and accessible with minimal downtime, even when hardware or software components fail.

- Redundancy : Running duplicate or multiple instances of critical components.
- Load Balancing : Routing user requests strictly to healthy nodes while avoiding failed ones.
- Automatic Failover : Detecting crashes and shifting traffic or responsibilities to backup components.
- Multi-AZ / Multi-Region Deployment: Spreading applications across different data centers or geographic regions to survive localized outages.

**Cloud Elasticity** : Cloud elasticity refers to the ability of a cloud environment to dynamically and automatically expand or compress infrastructural resources based on sudden fluctuations in demand.

- Dynamic Adjustment : Automatically provisions extra compute, storage, or network resources (CPU, Memory, Bandwidth) when client access expands, and reduces them when traffic drops.
- Cost Efficiency : Maximizes resource utilization and minimizes infrastructure costs. It is most commonly associated with public cloud pay-per-use models where you only pay for the duration resources are consumed.
- Horizontal Scaling : Typically relies on scale-out arrangements (adding or removing instances dynamically) rather than upgrading existing hardware.
- Best For : Unpredictable workloads or scenarios where resource requirements fluctuate up and down suddenly for specific time intervals. It is not practical for environments requiring a persistent infrastructure for a constant heavy workload.
- Mission-Critical Performance : Ensures that applications maintain performance requirements during sudden spikes, preventing potential business losses due to downtime or latency.

---

### **AWS Elastic Load Balancing (ELB)**

- Elastic Load Balancing is a fully managed service that automatically distributes your incoming application traffic across multiple targets such as Amazon EC2 instances, containers (ECS), Lambda functions, and IP addresses. It helps to manage incoming requests by optimally routing traffic so that no one instance is overwhelmed.
  - By routing traffic across one or more Availability Zones (AZs), ELB prevents any single resource from being overwhelmed, ensuring your applications achieve high availability, fault tolerance, and seamless scalability.
  - It is a managed load balancer, which means AWS guarantees that it will be working, AWS takes care of upgrades, maintenance, high availability, and AWS provides only a few configuration knobs.

- To use Elastic Load Balancing with your Auto Scaling group, attach the load balancer to your Auto Scaling group. This registers the group with the load balancer, which acts as a single point of contact for all incoming web traffic to your Auto Scaling group.
  - When you use Elastic Load Balancing with your Auto Scaling group, it's not necessary to register individual EC2 instances with the load balancer. Instances that are launched by your Auto Scaling group are automatically registered with the load balancer. Likewise, instances that are terminated by your Auto Scaling group are automatically deregistered from the load balancer.
- Elastic Load Balancing creates a network interface for each Availability Zone you enable. Each load balancer node in the Availability Zone uses this network interface to get a static IP address. When you create an Internet-facing load balancer, you can optionally associate one Elastic IP address per subnet.
- You can add Elastic Load Balancing health checks to your Auto Scaling group so that Amazon EC2 Auto Scaling can identify and replace unhealthy instances based on these additional health checks. Otherwise, you can create a CloudWatch alarm that notifies you if the healthy host count of the target group is lower than allowed.

**Core Concepts** :

- Listeners : A listener checks for incoming connection requests on a specific protocol and port.
- Target Groups : A logical group of backend resources such as EC2 instances, containers, IP addresses, or Lambda functions. The load balancer sends traffic to the target group instead of directly to individual instances.
- Health Checks : ELB regularly checks the health of targets using a path like /health. If a target becomes unhealthy, ELB stops routing traffic to it until it recovers.
- Cross-Zone Load Balancing : Distributes traffic evenly across healthy targets in all enabled Availability Zones, helping prevent overload in a single zone.
- Expose a single point of access (DNS) to your application. This means giving your application one primary, human-readable web address (like app.example.com) that points to a central entry point (such as a load balancer, reverse proxy, or API gateway) instead of forcing users or clients to connect directly to individual backend servers or IP addresses.
- Seamlessly handle failures of downstream instances. When a instance or group of instances goes down, the traffic is routed to another instance which is available.

**Types of Load Balancers in AWS** : Elastic Load Balancing provides four types of load balancers that can be used with your Auto Scaling group: _Application Load Balancers_, _Network Load Balancers_, _Gateway Load Balancers_, and _Classic Load Balancers_ (Previous Generation).

There is a key difference in how the load balancer types are configured. With Application Load Balancers, Network Load Balancers, and Gateway Load Balancers, instances are registered as targets with a target group, and you route traffic to the target group. With Classic Load Balancers, instances are registered directly with the load balancer.

![LoadBalancer](https://miro.medium.com/1*2TfBNBKRjPZhbOvTiplGJQ.png)

- <ins>**Application Load Balancer**</ins> : Routes and load balances at the application layer (HTTP/HTTPS), and supports path-based routing. An Application Load Balancer can route requests to ports on one or more registered targets, such as EC2 instances, in your virtual private cloud (VPC).
  - A load balancer serves as the single point of contact for clients. The load balancer distributes incoming application traffic across multiple targets, such as EC2 instances, in multiple Availability Zones. This increases the availability of your application. You add one or more listeners to your load balancer.
  - Listener : A listener checks for connection requests from clients, using the protocol and port that you configure. The rules that you define for a listener determine how the load balancer routes requests to its registered targets. Each rule consists of a priority, one or more actions, and one or more conditions. When the conditions for a rule are met, then its actions are performed. You must define a default rule for each listener, and you can optionally define additional rules.
  - Target Groups : Target groups route requests to individual registered targets, such as EC2 instances, using the protocol and port number that you specify. You can register a target with multiple target groups. You can configure health checks on a per target group basis. Health checks are performed on all targets registered to a target group that is specified in a listener rule for your load balancer.
    - Each target group is used to route requests to one or more registered targets. When you create each listener rule, you specify a target group and conditions. When a rule condition is met, traffic is forwarded to the corresponding target group. You can create different target groups for different types of requests.
  - You can configure health checks on a per target group basis. Health checks are performed on all targets registered to a target group that is specified in a listener rule for your load balancer.
  - The following diagram illustrates the basic components. _Notice that each listener contains a default rule, and one listener contains another rule that routes requests to a different target group. One target is registered with two target groups._

  ![ApplicationLoadBalancer](https://docs.aws.amazon.com/images/elasticloadbalancing/latest/application/images/component_architecture.png)

- **Functioning of Application Load Balancer** : An Application Load Balancer functions at the application layer, the seventh layer of the Open Systems Interconnection (OSI) model.
  - After the load balancer receives a request, it evaluates the listener rules in priority order to determine which rule to apply, and then selects a target from the target group for the rule action.
  - You can configure listener rules to route requests to different target groups based on the content of the application traffic.
  - Routing is performed independently for each target group, even when a target is registered with multiple target groups. You can configure the routing algorithm used at the target group level.
  - The default routing algorithm is round robin; alternatively, you can specify the least outstanding requests routing algorithm.
  - Elastic Load Balancing scales your load balancer as traffic to your application changes over time. It can scale to the vast majority of workloads automatically.

- <ins>**Network Load Balancer**</ins> : Routes and load balances at the transport layer (TCP/UDP Layer-4), based on address information extracted from the Layer-4 header. Network Load Balancers can handle traffic bursts, retain the source IP of the client, and use a fixed IP for the life of the load balancer.
  - It also consists of a Load Balancer that serves as the single point of contact for clients to distribute traffic and a listener that checks for connection requests from clients using the protocol and port that you configure.
  - A target group routes requests to one or more registered targets, such as EC2 instances, using the protocol and the port number that you specify. Network Load Balancer target groups support the TCP, UDP, TCP_UDP, TLS, QUIC, and TCP_QUIC protocols.

- **Functioning of Network Load Balancer** : A Network Load Balancer functions at the fourth layer of the Open Systems Interconnection (OSI) model. It can handle millions of requests per second. After the load balancer receives a request from a client, it selects a target from a target group in the default action. It attempts to send the request to the selected target using the protocol and port that you specified.
  - When you enable an Availability Zone for the load balancer, Elastic Load Balancing creates a load balancer node in the Availability Zone. By default, each load balancer node distributes traffic across the registered targets in its Availability Zone only. If you enable cross-zone load balancing, each load balancer node distributes traffic across the registered targets in all enabled Availability Zones.
  - To increase the fault tolerance of your applications, you can enable multiple Availability Zones for your load balancer and ensure that each target group has at least one target in each enabled Availability Zone. For example, if one or more target groups does not have a healthy target in an Availability Zone, we remove the IP address for the corresponding subnet from DNS, but the load balancer nodes in the other Availability Zones are still available to route traffic. If a client doesn't honor the time-to-live (TTL) and sends requests to the IP address after it is removed from DNS, the requests fail.
    - _For TCP traffic_, the load balancer selects a target using a flow hash algorithm based on the protocol, source IP address, source port, destination IP address, destination port, and TCP sequence number. The TCP connections from a client have different source ports and sequence numbers, and can be routed to different targets. Each individual TCP connection is routed to a single target for the life of the connection.
    - _For UDP traffic_, the load balancer selects a target using a flow hash algorithm based on the protocol, source IP address, source port, destination IP address, and destination port. A UDP flow has the same source and destination, so it is consistently routed to a single target throughout its lifetime. Different UDP flows have different source IP addresses and ports, so they can be routed to different targets.
    - _For QUIC traffic_, the load balancer selects a target using the Server ID specified in the Connection ID (CID). For initial connection attempts that lack a Server ID, a flow hash algorithm based on the protocol, source IP address, source port, destination IP address, and destination port is used. Once a Connection ID is established traffic for this CID gets routed to the same target for the lifetime of the CID.

- <ins>**Gateway Load Balancer**</ins> : Distributes traffic to a fleet of appliance instances. Provides scale, availability, and simplicity for third-party virtual appliances, such as firewalls, intrusion detection and prevention systems, and other appliances. Gateway Load Balancers work with virtual appliances that support the GENEVE protocol.

- **Functioning of Gateway Load Balancer** : Gateway Load Balancers enable you to deploy, scale, and manage virtual appliances, such as firewalls, intrusion detection and prevention systems, and deep packet inspection systems. It combines a transparent network gateway (that is, a single entry and exit point for all traffic) and distributes traffic while scaling your virtual appliances with the demand.
  - A Gateway Load Balancer operates at the third layer of the Open Systems Interconnection (OSI) model, the network layer. It listens for all IP packets across all ports and forwards traffic to the target group that's specified in the listener rule.
  - It maintains flow stickiness to a specific target appliance using 5-tuple (default), 3-tuple, or 2-tuple. The Gateway Load Balancer and its registered virtual appliance instances exchange application traffic using the GENEVE protocol on port 6081.
  - Gateway Load Balancers use Gateway Load Balancer endpoints to securely exchange traffic across VPC boundaries. A Gateway Load Balancer endpoint is a VPC endpoint that provides private connectivity between virtual appliances in the service provider VPC and application servers in the service consumer VPC.
  - You deploy the Gateway Load Balancer in the same VPC as the virtual appliances. You register the virtual appliances with a target group for the Gateway Load Balancer.
  - Traffic to and from a Gateway Load Balancer endpoint is configured using route tables. Traffic flows from the service consumer VPC over the Gateway Load Balancer endpoint to the Gateway Load Balancer in the service provider VPC, and then returns to the service consumer VPC.
  - You must create the Gateway Load Balancer endpoint and the application servers in different subnets. This enables you to configure the Gateway Load Balancer endpoint as the next hop in the route table for the application subnet.

- **Classic Load Balancer** : Routes and load balances either at the transport layer (TCP/SSL), or at the application layer (HTTP/HTTPS).

| Load Balancer Type              | OSI Layer | Key Traffic Protocols | Best Use Case                                                               | Key Features                                                                                |
| ------------------------------- | --------- | --------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Application Load Balancer (ALB) | Layer 7   | HTTP, HTTPS, gRPC     | Modern web apps, microservices, and containerized APIs.                     | Path-based routing (e.g., /api vs /static), host-based routing, and SSL termination.        |
| Network Load Balancer (NLB)     | Layer 4   | TCP, UDP, TLS         | High-performance, ultra-low latency apps like gaming or financial platforms | Scales to millions of requests per second, provides static IP addresses per AZ.             |
| Gateway Load Balancer (GWLB)    | Layer 3   | IP packets            | Deploying and scaling third-party virtual appliances                        | Centralizes traffic routing through network security appliances like firewalls and IDS/IPS. |

- **Some algorithms used in Load Balancers** : Load balancing algorithms fall into two main categories - _static algorithms_ that follow fixed rules, and _dynamic algorithms_ that adapt to real-time server conditions
  - Static Algorithms :
    - Round Robin : Cycles sequentially through available servers in order. Best when servers have equal capacity and similar workloads.
    - Weighted Round Robin : Assigns weight values based on server capacity so stronger servers handle more requests.
    - IP / URL Hash : Uses a hash function on the client's IP address or request URL to map requests to a specific server. Useful for session persistence (sticky sessions) and caching.
    - Random : Picks an available server at random from the pool. Simple and effective under high traffic
  - Dynamic Algorithms :
    - Least Connections : Sends new requests to the server with the fewest active connections. Helpful when requests vary in processing time.
    - Weighted Least Connections : Combines active connection counts with assigned server weights to balance load across uneven hardware.
    - Least Response Time (or Weighted Response Time) : Routes traffic to the server with the fastest response time and lowest active load to minimize latency.
    - Resource-Based : Queries real-time server metrics—such as CPU, memory, or I/O—to distribute traffic based on actual available resources.
    - Least Bandwidth : Directs traffic to the server currently using the least network bandwidth.

---

### **AWS EC2 Auto Scaling & Auto Scaling Groups**

- Scaling is the ability to increase or decrease the compute capacity of your application. Scaling starts with an event, or scaling action, which instructs an Auto Scaling group to either launch or terminate Amazon EC2 instances.
- Amazon EC2 Auto Scaling helps you ensure that you have the correct number of Amazon EC2 instances available to handle the load for your application. You create collections of EC2 instances, called _Auto Scaling groups_.
- An Amazon EC2 Auto Scaling group is a collection of Amazon EC2 Auto Scaling instances that are managed and scaled automatically as a single unit.
- The goal of an Auto Scaling Group (ASG) is to:
  - Scale out (add EC2 instances) to match an increased load
  - Scale in (remove EC2 instances) to match a decreased load
  - Ensure we have a minimum and a maximum number of machines running
  - Automatically register new instances to a load balancer
  - Replace unhealthy instances

  ![AutoScalingGroup](https://docs.aws.amazon.com/images/autoscaling/ec2/userguide/images/asg-basic-arch.png)

**Core Concepts of Auto Scaling Groups** :

- Capacity Limits : You define a minimum size, maximum size, and desired capacity for the group. The group will never drop below the minimum or exceed the maximum limits.
  - Minimum Size : The minimum number of instances in each Auto Scaling group ensures that your group never goes below this size.
  - Maximum Size : The maximum number of instances in each Auto Scaling group ensures that your group never goes above this size.
  - Desired Capacity : The desired capacity, either when you create the group or at any time thereafter, ensures that your group has this many instances.
- Launch Templates : The group uses a launch template to specify instance configuration details, such as the Amazon Machine Image (AMI), instance type, security groups, and key pairs.
- Health Checks : Periodic health checks monitor instances and automatically terminate and replace any unhealthy instances to maintain the desired capacity.
- Availability Zones : Capacity spreads automatically across multiple Availability Zones (AZs) to improve application reliability and fault tolerance.
- Scaling Policies : Dynamic scaling policies, schedules, or manual adjustments launch or terminate instances in response to changing application traffic and CPU or memory load.
- Default Limits : By default, an Auto Scaling group can manage up to 200 EC2 instances, though this quota can be increased via AWS support.
- Automated replacement of Spot Instances : If your group includes Spot Instances, Amazon EC2 Auto Scaling can automatically request replacement Spot capacity if your Spot Instances are interrupted. Through Capacity Rebalancing, Amazon EC2 Auto Scaling can also monitor and proactively replace your Spot Instances that are at an elevated risk of interruption.
- Load balancing : You can use Elastic Load Balancing load balancing and health checks to ensure an even distribution of application traffic to your healthy instances. Whenever instances are launched or terminated, Amazon EC2 Auto Scaling automatically registers and deregisters the instances from the load balancer.
- Scalability : Amazon EC2 Auto Scaling also provides several ways for you to scale your Auto Scaling groups. Using auto scaling allows you to maintain application availability and reduce costs by adding capacity to handle peak loads and removing capacity when demand is lower. You can also manually adjust the size of your Auto Scaling group as needed.

_Some advanced features of EC2 Auto Scaling_ :

- Instance refresh : The instance refresh feature provides a mechanism to update instances in a rolling fashion when you update your AMI or launch template. You can also use a phased approach, known as a canary deployment, to test a new AMI or launch template on a small set of instances before rolling it out to the whole group.
- Lifecycle hooks : Lifecycle hooks are useful for defining custom actions that are invoked as new instances launch or before instances are terminated. This feature is particularly useful for building event-driven architectures, but it also helps you manage instances through their lifecycle.
- Support for stateful workloads : Lifecycle hooks also offer a mechanism for persisting state on shut down. To ensure continuity for stateful applications, you can also use scale-in protection or custom termination policies to prevent instances with long-running processes from terminating early.

  ![AutoScalingWithLoadBalancer](https://docs.aws.amazon.com/images/autoscaling/ec2/userguide/images/elb-tutorial-architecture-diagram.png)

**_Auto Scaling Groups – Scaling Strategies_** : An Auto Scaling Group (ASG) scaling strategy automatically adjusts the number of running instances to match application demand, balancing performance, availability, and cost. ([Read More about this](https://www.nops.io/blog/aws-auto-scaling-benefits-strategies/))

- Target Tracking Scaling : Maintains a specified metric—such as average CPU utilization (e.g., 50%) or request count per target—at a target value by adding or removing instances.
- Step and Simple Scaling : Triggers scaling actions based on CloudWatch alarms when static metric thresholds are crossed.
  - Simple scaling applies a specific adjustment (e.g., add 2 instances) and waits for a cooldown period.
  - Step scaling applies varying adjustments based on the size of the alarm breach.
- Scheduled Scaling : Proactively scales capacity up or down based on predictable time-and-date schedules (e.g., scaling out before a daily peak-hour traffic surge).
- Predictive Scaling : Uses machine learning to analyze historical traffic patterns and automatically provisions or deallocates instances before the demand spike occurs.
- Manual Scaling : Manually overrides and updates the group's minimum, maximum, or desired capacity directly via the console or CLI.

**Choose your scaling method** : Amazon EC2 Auto Scaling provides several ways for you to scale your Auto Scaling group.

- _Maintain a fixed number of instances_ : The default for an Auto Scaling group is to not have any attached scaling policies or scheduled actions, which causes it to maintain a fixed size. After you create your Auto Scaling group, it starts by launching enough instances to meet its desired capacity. If there are no scaling conditions attached to the group, it continues to maintain its desired capacity even if an instance becomes unhealthy. Amazon EC2 Auto Scaling monitors the health of each instance in your Auto Scaling group. When it finds that an instance has become unhealthy, it replaces it with a new instance.
- _Scale manually_ : Manual scaling is the most basic way to scale your Auto Scaling group. You can either update the desired capacity of the Auto Scaling group or terminate instances in the Auto Scaling group.
- _Scale based on a schedule_ : Scaling by schedule means that scaling actions are performed automatically as a function of date and time. This is useful when you know exactly when to increase or decrease the number of instances in your group, simply because the need arises on a predictable schedule.
- _Scale dynamically based on demand_ : A more advanced way to scale your resources, using dynamic scaling, lets you define a scaling policy that dynamically resizes your Auto Scaling group to meet changes in demand. For example, let's say that you have a web application that currently runs on two instances and you want the CPU utilization of the Auto Scaling group to stay at around 50 percent when the load on the application changes. This method is useful for scaling as traffic changes occur, when you don't know when the traffic will change. You can configure scaling policies to respond for you. There are multiple policy types (or a combination of them) that you can use to scale in response to traffic changes.
- _Scale proactively_ : You can also combine predictive scaling and dynamic scaling (proactive and reactive approaches, respectively) to scale your EC2 capacity faster. Use predictive scaling to increase the number of EC2 instances in your Auto Scaling group in advance of daily and weekly patterns in traffic flows.

**Set the default instance warmup for an Auto Scaling group** :

- CloudWatch collects and aggregates usage data, such as CPU and network I/O, across your Auto Scaling instances. You use these metrics to create scaling policies that adjust the number of instances in your Auto Scaling group as the selected metric's value increases and decreases.
- You can specify how long after an instance reaches the InService state it waits before contributing usage data to the aggregated metrics. This specified time is called the _default instance warmup_. This keeps dynamic scaling from being affected by metrics for individual instances that aren't yet handling application traffic and that might be experiencing temporarily high usage of compute resources.

**Scaling performance considerations** :

- It's useful for most applications to have one default instance warmup time that applies to all features, rather than different warmup times for different features. For example, if you don't set a default instance warmup, the instance refresh feature uses the health check grace period as the default warmup time.
  - If you have any target tracking and step scaling policies, they use the value set for the default cooldown as the default warmup time.
  - If you have any predictive scaling policies, they have no default warmup time.
- While instances are warming up, your dynamic scaling policies scale out only if the metric value from instances that are not warming up is greater than the policy's alarm high threshold (or the target utilization of a target tracking scaling policy). If demand decreases, dynamic scaling becomes more conservative to protect your application's availability. This blocks the scale in activities for dynamic scaling until the new instances finish warming up.
- While scaling out, Amazon EC2 Auto Scaling considers instances that are warming up as part of the capacity of the group when deciding how many instances to add to the group. Therefore, multiple alarm breaches that require a similar amount of capacity to be added result in a single scaling activity. The intention is to continuously scale out, without doing so excessively.

#### Manual scaling for Amazon EC2 Auto Scaling

You can manually adjust the number of EC2 instances in your Auto Scaling group at any time. This process of changing the instance count manually is referred to as manual scaling. Manual scaling is an alternative to auto scaling, especially if you want to make one-time capacity changes.

After you manually scale your group, Amazon EC2 Auto Scaling resumes normal auto scaling activities based on the scaling policies and scheduled actions that you defined. For groups with default instance warmup enabled, any new instances go through a warmup period before they start contributing to the metrics used for auto scaling. This warmup period assists in stabilizing the group at the new capacity.

Sometimes, you may want to temporarily disable scaling policies and scheduled actions before manually scaling a group. Doing so prevents conflicts from arising between manual scaling actions and automated scaling activities.

#### Scheduled scaling for Amazon EC2 Auto Scaling

With scheduled scaling, you can set up automatic scaling for your application based on predictable load changes. You create scheduled actions that increase or decrease your group's desired capacity at specific times.

For example, you experience a regular weekly traffic pattern where load increases midweek and declines toward the end of the week. You can configure a scaling schedule in Amazon EC2 Auto Scaling that aligns with this pattern :

- On Wednesday morning, one scheduled action increases capacity by increasing the previously set desired capacity of the Auto Scaling group.
- On Friday evening, another scheduled action decreases capacity by decreasing the previously set desired capacity of the Auto Scaling group.

These scheduled scaling actions allow you to optimize costs and performance. Your application has sufficient capacity to handle the midweek traffic peak, but does not over-provision unneeded capacity at other times.

You can use scheduled scaling and scaling policies together to get the benefits of both approaches to scaling. After a scheduled scaling action runs, the scaling policy can continue to make decisions about whether to further scale capacity. This helps you ensure that you have sufficient capacity to handle the load for your application. While your application scales to match demand, current capacity must fall within the minimum and maximum capacity that was set by your scheduled action.

**How scheduled scaling works** :

To use scheduled scaling, create scheduled actions, which tell Amazon EC2 Auto Scaling to perform scaling activities at specific times. When you create a scheduled action, you specify the Auto Scaling group, when the scaling activity should occur, the new desired capacity, and optionally a new minimum capacity and a new maximum capacity. You can create scheduled actions that scale one time only or that scale on a recurring schedule.

At the specified time, Amazon EC2 Auto Scaling scales based on the new capacity values, by comparing current capacity to the specified desired capacity.

- If current capacity is less than the specified desired capacity, Amazon EC2 Auto Scaling scales out, or adds instances, to the specified desired capacity.
- If current capacity is greater than the specified desired capacity, Amazon EC2 Auto Scaling scales in, or removes instances, to the specified desired capacity.

A scheduled action sets the group's desired, minimum, and maximum capacity at the date and time specified. You can create a scheduled action for only one of these capacities at a time, for example, desired capacity. However, there are some cases where you must include the minimum and maximum capacity to ensure that the desired capacity that you specified in the action is not outside of these limits.

#### Dynamic scaling for Amazon EC2 Auto Scaling

Dynamic scaling scales the capacity of your Auto Scaling group as traffic changes occur. Amazon EC2 Auto Scaling supports the following types of dynamic scaling policies :-

- _**Target tracking scaling**_ — Increase and decrease the current capacity of the group based on a Amazon CloudWatch metric and a target value. It works similar to the way that your thermostat maintains the temperature of your home—you select a temperature and the thermostat does the rest.
  - A target tracking scaling policy automatically scales the capacity of your Auto Scaling group based on a target metric value. It automatically adapts to the unique usage patterns of your individual applications. This allows your application to maintain optimal performance and high utilization for your EC2 instances for better cost efficiency without manual intervention.
  - With target tracking, you select a metric and a target value to represent the ideal average utilization or throughput level for your application. Amazon EC2 Auto Scaling creates and manages the CloudWatch alarms that invoke scaling events when the metric deviates from the target. As an example, this is similar to how a thermostat maintains a target temperature.
  - For example, let's say that you currently have an application that runs on two instances, and you want the CPU utilization of the Auto Scaling group to stay at around 50 percent when the load on the application changes. This gives you extra capacity to handle traffic spikes without maintaining an excessive number of idle resources.
  - You can meet this need by creating a target tracking scaling policy that targets an average CPU utilization of 50 percent. Then, your Auto Scaling group will scale out, or increase capacity, when CPU exceeds 50 percent to handle increased load. It will scale in, or decrease capacity, when CPU drops below 50 percent to optimize costs during periods of low utilization.

- _**Step scaling**_ — Increase and decrease the current capacity of the group based on a set of scaling adjustments, known as step adjustments, that vary based on the size of the alarm breach.
  - Step scaling and simple scaling policies scale the capacity of your Auto Scaling group in predefined increments based on CloudWatch alarms. You can define separate scaling policies to handle scaling out (increasing capacity) and scaling in (decreasing capacity) when an alarm threshold is breached.
  - Auto Scaling group capacity is measured in terms of instances or capacity units if you are using instance weights. Also, there is a difference between desired capacity and current capacity.
    - Desired capacity – The number of instances (or capacity units) that you want to have in your group. Desired capacity can be adjusted manually or automatically using scaling policies.
    - Current capacity – The number of instances (or capacity units) in your group that have passed their warmup and cooldown periods and are running and ready to be used.
  - With step scaling and simple scaling, you create and manage the CloudWatch alarms that invoke the scaling process. When an alarm is breached, Amazon EC2 Auto Scaling initiates the scaling policy associated with that alarm.
  - Use target tracking scaling policies to scale on metrics like average CPU utilization or average request count per target. Metrics that decrease when capacity increases and increase when capacity decreases can be used to proportionally scale out or in the number of instances using target tracking. This helps ensure that Amazon EC2 Auto Scaling follows the demand curve for your applications closely.
- _How step scaling policies work_ : To use step scaling, you first create a CloudWatch alarm that monitors a metric for your Auto Scaling group. Define the metric, threshold value, and number of evaluation periods that determine an alarm breach. Then, create a step scaling policy that defines how to scale your group when the alarm threshold is breached. You can use a percentage of the current capacity of your Auto Scaling group or capacity units for the scaling adjustment type.
  - Add the step adjustments in the policy. You can define different step adjustments based on the breach size of the alarm. For example :
    - Scale out by 10 instances if the alarm metric reaches 60 percent
    - Scale out by 30 instances if the alarm metric reaches 75 percent
    - Scale out by 40 instances if the alarm metric reaches 85 percent
  - When the alarm threshold is breached for the specified number of evaluation periods, Amazon EC2 Auto Scaling will apply the step adjustments defined in the policy. The adjustments can continue for additional alarm breaches until the alarm state returns to OK.
  - Each instance has a warmup period to prevent scaling activities from being too reactive to changes that occur over short periods of time. You can optionally configure the warmup period for your scaling policy.

- _**Simple scaling**_ — Increase and decrease the current capacity of the group based on a single scaling adjustment, with a cooldown period between each scaling activity.

With target tracking, your Auto Scaling group scales in direct proportion to the actual load on your application. That means that in addition to meeting the immediate need for capacity in response to load changes, a target tracking policy can also adapt to load changes that take place over time, for example, due to seasonal variations.

Target tracking policies also remove the need to manually define CloudWatch alarms and scaling adjustments. Amazon EC2 Auto Scaling handles this automatically based on the target you set.

- _**Scaling cooldowns for Amazon EC2 Auto Scaling**_ :

> As a best practice, use simple scaling policies and scaling cooldowns. A target tracking scaling policy or a step scaling policy is better for scaling performance. For a scaling policy that changes the size of your Auto Scaling group proportionally as the value of the scaling metric decreases or increases, its recommended to use target tracking over either simple scaling or step scaling.

- When you create simple scaling policies for your Auto Scaling group, we recommend that you configure the scaling cooldown at the same time.
- After your Auto Scaling group launches or terminates instances, it waits for a cooldown period to end before any further scaling activities initiated by simple scaling policies can start.
  - The intention of the cooldown period is to let your Auto Scaling group stabilize and prevent it from launching or terminating additional instances before the effects of the previous scaling activity are visible.
- Suppose, for example, that a simple scaling policy for CPU utilization recommends launching two instances. Amazon EC2 Auto Scaling launches two instances and then pauses the scaling activities until the cooldown period ends. After the cooldown period ends, any scaling activities initiated by simple scaling policies can resume. If CPU utilization breaches the alarm high threshold again, the Auto Scaling group scales out again, and the cooldown period takes effect again. However, if two instances were enough to bring the metric value back down, the group remains at its current size.

**How dynamic scaling policies work** :

- A dynamic scaling policy instructs Amazon EC2 Auto Scaling to track a specific CloudWatch metric, and it defines what action to take when the associated CloudWatch alarm is in ALARM. The metrics that are used to invoke the alarm state are an aggregation of metrics coming from all of the instances in the Auto Scaling group.
- For example, let's say you have an Auto Scaling group with two instances where one instance is at 60 percent CPU and the other is at 40 percent CPU. On average, they are at 50 percent CPU. When the policy is in effect, Amazon EC2 Auto Scaling adjusts the group's desired capacity up or down when the threshold of an alarm is breached.
- When a dynamic scaling policy is invoked, if the capacity calculation produces a number outside of the minimum and maximum size range of the group, Amazon EC2 Auto Scaling ensures that the new capacity never goes outside of the minimum and maximum size limits.
- Capacity is measured in one of two ways: using the same units that you chose when you set the desired capacity in terms of instances, or using capacity units (if instance weights are applied).
  - Example 1: An Auto Scaling group has a maximum capacity of 3, a current capacity of 2, and a dynamic scaling policy that adds 3 instances. When invoking this policy, Amazon EC2 Auto Scaling adds only 1 instance to the group to prevent the group from exceeding its maximum size.
  - Example 2: An Auto Scaling group has a minimum capacity of 2, a current capacity of 3, and a dynamic scaling policy that removes 2 instances. When invoking this policy, Amazon EC2 Auto Scaling removes only 1 instance from the group to prevent the group from becoming less than its minimum size.
- When the desired capacity reaches the maximum size limit, scaling out stops. If demand drops and capacity decreases, Amazon EC2 Auto Scaling can scale out again.
- The exception is when you use instance weights. In this case, Amazon EC2 Auto Scaling can scale out above the maximum size limit, but only by up to your maximum instance weight. Its intention is to get as close to the new desired capacity as possible but still adhere to the allocation strategies that are specified for the group. The allocation strategies determine which instance types to launch. The weights determine how many capacity units each instance contributes to the desired capacity of the group based on its instance type.
  - Example 3: An Auto Scaling group has a maximum capacity of 12, a current capacity of 10, and a dynamic scaling policy that adds 5 capacity units. Instance types have one of three weights assigned: 1, 4, or 6. When invoking the policy, Amazon EC2 Auto Scaling chooses to launch an instance type with a weight of 6 based on the allocation strategy. The result of this scale-out event is a group with a desired capacity of 12 and a current capacity of 16.

#### Predictive scaling for Amazon EC2 Auto Scaling

Predictive scaling works by analyzing historical load data to detect daily or weekly patterns in traffic flows. It uses this information to forecast future capacity needs so Amazon EC2 Auto Scaling can proactively increase the capacity of your Auto Scaling group to match the anticipated load.

Predictive scaling is well suited for situations where you have :

- Cyclical traffic, such as high use of resources during regular business hours and low use of resources during evenings and weekends
- Recurring on-and-off workload patterns, such as batch processing, testing, or periodic data analysis
- Applications that take a long time to initialize, causing a noticeable latency impact on application performance during scale-out events

In general, if you have regular patterns of traffic increases and applications that take a long time to initialize, you should consider using predictive scaling. Predictive scaling can help you scale faster by launching capacity in advance of forecasted load, compared to using only dynamic scaling, which is reactive in nature. Predictive scaling can also potentially save you money on your EC2 bill by helping you avoid the need to over provision capacity.

For example, consider an application that has high usage during business hours and low usage overnight. At the start of each business day, predictive scaling can add capacity before the first influx of traffic. This helps your application maintain high availability and performance when going from a period of lower utilization to a period of higher utilization. You don't have to wait for dynamic scaling to react to changing traffic. You also don't have to spend time reviewing your application's load patterns and trying to schedule the right amount of capacity using scheduled scaling.

**How predictive scaling works** : To use predictive scaling, create a predictive scaling policy that specifies the CloudWatch metric to monitor and analyze. For predictive scaling to start forecasting future values, this metric must have at least 24 hours of data.

- After you create the policy, predictive scaling starts analyzing metric data from up to the past 14 days to identify patterns.
- It uses this analysis to generate an hourly forecast of capacity requirements for the next 48 hours.
- The forecast is updated every 6 hours using the latest CloudWatch data.
- As new data comes in, predictive scaling is able to continuously improve the accuracy of future forecasts.

When you first enable predictive scaling, it runs in forecast only mode. In this mode, it generates capacity forecasts but does not actually scale your Auto Scaling group based on those forecasts. This allows you to evaluate the accuracy and suitability of the forecast. You can view forecast data by using the GetPredictiveScalingForecast API operation or the AWS Management Console.

After you review the forecast data and decide to start scaling based on that data, switch the scaling policy to forecast and scale mode. In this mode:

- If the forecast expects an increase in load, Amazon EC2 Auto Scaling will increase capacity by scaling out.
- If the forecast expects a decrease in load, it will not scale in to remove capacity. If you want to remove capacity that is no longer needed, you must create dynamic scaling policies.

By default, Amazon EC2 Auto Scaling scales your Auto Scaling group at the start of each hour based on the forecast for that hour. You can optionally specify an earlier start time by using the SchedulingBufferTime property in the PutScalingPolicy API operation or the Pre-launch instances setting in the AWS Management Console. This causes Amazon EC2 Auto Scaling to launch new instances ahead of the forecasted demand, giving them time to boot and become ready to handle traffic.

- **Maximum capacity limit** : Auto Scaling groups have a maximum capacity setting that limits the maximum number of EC2 instances that can be launched for the group. By default, when scaling policies are set, they cannot increase capacity higher than its maximum capacity.
  - Alternatively, you can allow the group's maximum capacity to be automatically increased if the forecast capacity approaches or exceeds the maximum capacity of the Auto Scaling group. To enable this behavior, use the MaxCapacityBreachBehavior and MaxCapacityBuffer properties in the PutScalingPolicy API operation or the Max capacity behavior setting in the AWS Management Console.

**Configure an Auto Scaling group to use instance weights** : When you use multiple instance types, you can specify how many units to associate with each instance type, and then specify the capacity of your group with the same unit of measurement. This capacity specification option is known as weights.

For example, let's say that you run a compute-intensive application that performs best with at least 8 vCPUs and 15 GiB of RAM. If you use c5.2xlarge as your base unit, any of the following EC2 instance types would meet your application needs.

| Instance type | vCPU | Memory (GiB) |
| ------------- | ---- | ------------ |
| c5.2xlarge    | 8    | 16           |
| c5.4xlarge    | 16   | 32           |
| c5.12xlarge   | 48   | 96           |
| c5.18xlarge   | 72   | 144          |
| c5.24xlarge   | 96   | 192          |

By default, all instance types have equal weight regardless of size. In other words, whether Amazon EC2 Auto Scaling launches a large or small instance type, each instance counts the same toward the desired capacity of the Auto Scaling group.

With weights, however, you assign a number value that specifies how many units to associate with each instance type. For example, if the instances are of different sizes, a c5.2xlarge instance could have the weight of 2, and a c5.4xlarge (which is two times bigger) could have the weight of 4, and so on. Then, when Amazon EC2 Auto Scaling scales the group, these weights translate into the number of units that each instance counts toward your desired capacity.

- _Instance weight behaviors_ : When you use instance weights, Amazon EC2 Auto Scaling behaves in the following way :-
  - Current capacity will either be at the desired capacity or above it. Current capacity can exceed the desired capacity if instances launched that exceed the remaining desired capacity units. For example, suppose that you specify two instance types, c5.2xlarge and c5.12xlarge, and you assign instance weights of 2 for c5.2xlarge and 12 for c5.12xlarge. If there are five units remaining to fulfill the desired capacity, and Amazon EC2 Auto Scaling provisions a c5.12xlarge, the desired capacity is exceeded by seven units.
  - When launching instances, Amazon EC2 Auto Scaling prioritizes distributing capacity across Availability Zones and respecting allocation strategies over exceeding the desired capacity.
  - Amazon EC2 Auto Scaling can exceed the maximum capacity limit to maintain balance across Availability Zones, using your preferred allocation strategies. The hard limit enforced by Amazon EC2 Auto Scaling is your desired capacity plus your largest weight.

#### Health checks for instances in an Auto Scaling group :

Amazon EC2 Auto Scaling continuously monitors the health status of instances in an Auto Scaling group to maintain the desired capacity.

- All instances in an Auto Scaling group start with a Healthy status. Instances are assumed to be healthy unless Amazon EC2 Auto Scaling receives notification that they are unhealthy. It can receive notifications from various sources when an instance becomes unhealthy and must be replaced. These sources include the following : Amazon EC2, Elastic Load Balancing, VPC Lattice, Amazon EBS, Custom health checks that you define.
- When Amazon EC2 Auto Scaling determines that an InService instance is unhealthy, it replaces it with a new instance to maintain the desired capacity of the group. The new instance launches using the current settings of the Auto Scaling group and its associated launch template or launch configuration.
- The following flow diagram illustrates the process of launching a new instance in an Auto Scaling group. It begins by launching the instance. If the launch succeeds, the instance gets added to the Auto Scaling group. Then, Amazon EC2 Auto Scaling performs health checks on the instance by using the built-in Amazon EC2 status checks, and after a grace period, any optional health checks that you enabled for the group. These health checks continue periodically. If any of the health checks fail, the instance is replaced.

![AutoScalingHealthChecks](https://docs.aws.amazon.com/images/autoscaling/ec2/userguide/images/how-health-checks-work.png)

- Unhealthy instances can also occur when an instance terminates unexpectedly, such as from a Spot Instance interruption or manual termination by a user. Again, Amazon EC2 Auto Scaling will automatically launch a replacement instance in these cases to maintain the desired capacity.

- _Health check types_ : Amazon EC2 Auto Scaling can determine the health status of an InService instance by using one or more of the following health checks :-

| Health check type                             | What it checks                                                                                                                                                                                                     |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Amazon EC2 status checks and scheduled events | 1. Checks that the instance is running. 2. Checks for underlying hardware or software issues that might impair the instance. This is the default health check type for an Auto Scaling group.                      |
| Elastic Load Balancing health checks          | Checks whether the load balancer reports the instance as healthy, confirming whether the instance is available to handle requests. To run this health check type, you must turn it on for your Auto Scaling group. |
| VPC Lattice health checks                     | Checks whether VPC Lattice reports the instance as healthy, confirming whether the instance is available to handle requests. To run this health check type, you must turn it on for your Auto Scaling group.       |
| Amazon EBS health checks                      | Checks whether EBS volumes are reachable and passing I/O status checks. To run this health check type, you must turn it on for your Auto Scaling group.                                                            |
| Custom health checks                          | Checks for any other problems that might indicate instance health issues, according to your custom health checks.                                                                                                  |

**Elastic Load Balancing health checks** : When you turn on Elastic Load Balancing health checks for your Auto Scaling group, Amazon EC2 Auto Scaling can use the results of those health checks to determine the health status of an instance. Before you can turn on Elastic Load Balancing health checks for your Auto Scaling group, you must configure an Elastic Load Balancing load balancer and configure a health check for it to determine if your instances are healthy.

After you attach the load balancer to your Auto Scaling group, the following occurs :

- Amazon EC2 Auto Scaling registers the instances in the Auto Scaling group with the load balancer.
- After an instance finishes registering, it enters the InService state and becomes available for use with the load balancer.

By default, Amazon EC2 Auto Scaling ignores the results of the Elastic Load Balancing health checks. After you turn on these health checks for your Auto Scaling group, when Elastic Load Balancing reports a registered instance as Unhealthy, Amazon EC2 Auto Scaling marks the instance Unhealthy on its next periodic health check and replaces it.

If connection draining (deregistration delay) is enabled for your load balancer, Amazon EC2 Auto Scaling waits for either in-flight requests to complete or the maximum timeout to expire before it terminates unhealthy instances.

#### Resilience in Amazon EC2 Auto Scaling

The AWS global infrastructure is built around AWS Regions and Availability Zones. AWS Regions provide multiple physically separated and isolated Availability Zones, which are connected with low-latency, high-throughput, and highly redundant networking. With Availability Zones, you can design and operate applications and databases that automatically fail over between zones without interruption. Availability Zones are more highly available, fault tolerant, and scalable than traditional single or multiple data center infrastructures.

To benefit from the geographic redundancy of the Availability Zone design, do the following :

- Span your Auto Scaling group across multiple Availability Zones.
- Maintain at least one instance in each Availability Zone.
- Attach a load balancer to distribute incoming traffic across the same Availability Zones. If you use an Application Load Balancer, make sure that each EC2 instance gets a similar amount of traffic by keeping cross-zone load balancing enabled. This helps limit the impact of increased load on existing instances during a failover event and results in greater resiliency than without cross-zone load balancing.
- Make sure that the Elastic Load Balancing health checks are configured correctly, and also that they are enabled on the Auto Scaling group. Then, if an instance fails its health check, Elastic Load Balancing stops sending traffic to it and reroutes traffic to healthy instances, while Amazon EC2 Auto Scaling replaces the unhealthy instance.

Amazon EC2 Auto Scaling helps support your application resiliency needs in the following ways :

- Checks instances for health and reachability issues. When an instance becomes unhealthy, it automatically terminates the instance and launches a new one.
- If dynamic scaling policies are in effect, automatically scales capacity according to incoming traffic.
- Detects issues in the reliability of the Amazon CloudWatch metrics that support scaling policies and pauses scale-in activities when reliable metrics are not available, such as when data points are missing.
- Tries to maintain equivalent numbers of instances in each enabled Availability Zone as your group scales.
- Uses Availability Zones to maintain high availability. When an Availability Zone becomes unhealthy, Amazon EC2 Auto Scaling does the following :-
  - Launches new instances in different Availability Zones enabled for your Auto Scaling group.
  - Redistributes instances across all enabled Availability Zones when the unhealthy Availability Zone returns to a healthy state.
  - Keeps trying to launch instances in other enabled Availability Zones if an instance fails to launch in a given Availability Zone.
- Automatically registers and deregisters instances with the load balancers associated with your Auto Scaling group. This way, you don't need to register and deregister instances separately.
- Control plane outages for the Amazon EC2 Auto Scaling service APIs will not affect the scaling of existing Auto Scaling Groups.

---
