### Project Details :

_Client_ : ABC Manufacturing Pvt. Ltd. needs a vendor portal where suppliers submit compliance documents. Its existing
single-server application is unreliable during traffic spikes and stores files on the application server.
_Goal_ : Design, deploy, monitor and troubleshoot a highly available web application for a fictional manufacturing company.
Learn why each service is used, how the components work together, and explain the project in an interview.

_Current problems_ :

- The portal runs on one EC2 instance; if it fails, the website becomes unavailable.
- Traffic spikes make the application slow.
- Uploaded documents are stored locally and may be lost when the server is replaced.
- There is no automatic scaling or centralized monitoring.
- Application servers are directly exposed to unnecessary public network access.

_Requested outcome_ :

- Highly available web application across two Availability Zones.
- Automatic traffic distribution and EC2 scaling.
- Private, persistent document storage.
- Private application servers and controlled access.
- Basic monitoring and failure recovery.

| Client problem                       | AWS solution                      |
| ------------------------------------ | --------------------------------- |
| Single server failure                | EC2 Auto Scaling across two AZs   |
| Traffic overload                     | ALB + Auto Scaling                |
| Documents lost with instance         | Private S3 bucket                 |
| Application servers exposed          | Private subnets + Security Groups |
| Private servers need outbound access | NAT Gateway                       |
| Private S3 access                    | S3 Gateway VPC Endpoint           |
| No infrastructure visibility         | CloudWatch                        |

> _Request flow_ : Vendor visits ALB DNS -> ALB selects a healthy EC2 target -> application validates the form -> EC2 uses its IAM role to upload the file and JSON metadata to S3 through the Gateway Endpoint -> S3 stores the objects -> application returns a submission reference.

#### AWS services used - production perspective

1. **Amazon EC2 – compute** : EC2 provides virtual servers for websites, APIs, application services, automation tools and background jobs. In this project, EC2 runs the Python web application. In a company, DevOps engineers provision instances consistently with Launch Templates, configure them through User Data or prebuilt AMIs, attach IAM roles, monitor them and use Auto Scaling for capacity and recovery.

2. **Amazon S3 – object storage** : S3 stores objects in buckets. It is suitable for documents, images, backups, logs and deployment artifacts. Here it stores vendor documents independently of EC2, so replacing an instance does not delete submitted files. Keep the bucket private, enable Block Public Access, use encryption, and enable versioning when recovery from accidental overwrite or deletion is required.

3. **Elastic Load Balancing** : An Application Load Balancer (ALB) accepts HTTP/HTTPS traffic and forwards requests to healthy registered targets. It is appropriate for websites and HTTP APIs. Our ALB spans two public subnets and forwards requests to EC2 instances on port

4. **EC2 Auto Scaling** : An Auto Scaling Group (ASG) maintains desired EC2 capacity, replaces unhealthy instances and can scale in or out based on policies. Our lab uses minimum 2, desired 2, maximum 4 and CPU target tracking.

5. **Amazon VPC – network isolation** : A VPC is a logically isolated network. Subnets divide the address space by Availability Zone. Route tables control traffic paths. An Internet Gateway provides internet connectivity for public subnet routes; a NAT Gateway enables private IPv4 resources to initiate outbound internet connections.

| Component        | Purpose                                                     |
| ---------------- | ----------------------------------------------------------- |
| VPC / CIDR       | Isolated network: 10.20.0.0/16                              |
| Public subnets   | ALB nodes and NAT Gateway                                   |
| Private subnets  | Application EC2; no direct inbound internet access          |
| Internet Gateway | Internet connectivity for public subnet routes              |
| NAT Gateway      | Outbound internet access for private instances              |
| Security Groups  | Stateful resource-level traffic controls                    |
| S3 Gateway       | Endpoint Private VPC route to S3 without NAT for S3 traffic |
| CloudWatch       | Metrics, alarms and operational visibility                  |

## Highly Available Vendor Document Submission Portal on AWS

- Designed a multi-AZ VPC with public/private subnets, Internet Gateway, NAT Gateway and S3 Gateway VPC Endpoint.
- Deployed a Python web application on EC2 behind an Application Load Balancer.
- Configured EC2 Auto Scaling with a Launch Template and CPU target tracking.
- Integrated a private S3 bucket for persistent document storage, versioning and encryption.
- Implemented IAM roles with least-privilege S3 permissions and Systems Manager access.
- Configured ALB health checks and validated EC2 replacement through failure simulation.
- Used CloudWatch metrics to monitor EC2 utilization, ALB health and application availability.

### Project Overview

- I have completed a 2-tier architecture mini project. I have deployed a production-style Vendor Document Submission Portal using AWS services, which is a Python web application on EC2 behind an Application Load Balancer.
- The business requirement was to build a highly available web application where vendors could submit documents securely, while ensuring the application remained available during traffic spikes and individual server failures.
- I have designed a VPC across two Availability Zones, with public subnets hosting an Application Load Balancer and private subnets hosting EC2 application servers. I have created 2 public subnets and 2 private subnet in different availability zones to ensure high availability.
- I have configured an EC2 Auto Scaling Group with a Launch Template and a target tracking policy to automatically manage application capacity. The launch template has all the necessary configurations required for the application server and script for user data to be applied during initialization.
- I have created an application load balancer that resides in the public subnet. The ALB distributes incoming HTTP requests across healthy EC2 instances using target group health checks. The application is placed in the private subnets in different availability zones.
  - This ensures two things, the servers are not exposed to the public directly and the traffic routes through the ALB and then to the servers. Second it avoids the single point of failure.
- For persistent document storage, I integrated a private S3 bucket. EC2 instances access S3 using IAM roles and an S3 Gateway VPC Endpoint, so application data does not depend on individual server storage. I have created an IAM role and attached a JSON policy to it to access the S3 bucket. To connect the application to S3 bucket, i have used VPC endpoint for secure access.
- I also implemented NAT Gateway connectivity for outbound internet access for application servers and used Systems Manager for managing private instances.
- Finally, I used CloudWatch to monitor infrastructure metrics and tested failure scenarios, including terminating an EC2 instance and stopping the application service to verify automatic recovery.

![LiveProjectUI](/images/vendor-project-aws.png)

---

#### Interview Questions

- Q: Why use an Application Load Balancer?
  - Ans : The application uses HTTP. ALB distributes requests across healthy EC2 targets and supports application-level routing
    and health checks.
- Q: Why are EC2 instances in private subnets?
  - Ans : They do not need direct inbound internet connections. Only the ALB is public, reducing direct exposure.
- Q: Internet Gateway vs NAT Gateway?
  - Ans : An Internet Gateway enables internet connectivity for appropriately routed public resources. NAT Gateway allows private
    IPv4 resources to initiate outbound internet connections without accepting unsolicited inbound connections.
- Q: What happens if EC2 crashes?
  - Ans : The ASG detects lost capacity and launches a replacement to maintain desired capacity.
- Q: What if EC2 runs but the application crashes?
  - Ans : ALB health checks detect the failing endpoint. With ELB health checks enabled on the ASG, the group can replace the
    unhealthy instance.
- Q: How does EC2 access S3 securely?
  - Ans : The instance role provides temporary credentials and restricted S3 permissions. No permanent access keys are stored.
- Q: Why use an S3 Gateway Endpoint?
  - Ans : It provides a VPC route to S3 and avoids sending S3 traffic through NAT. Gateway endpoints have no additional endpoint
    charge.
- Q: Why not store documents on EC2?
  - Ans : Instances can be replaced or terminated. S3 stores documents independently and makes them available regardless of
    which instance handles a request.
- Q: How is Auto Scaling configured?
  - Ans : Minimum 2, desired 2, maximum 4, with a CPU target-tracking policy at 50 percent.
- Q: How would you deploy a new version?
  - Ans : Upload a versioned release, create a new Launch Template version, update the ASG and perform Instance Refresh. Verify
    new instances are healthy before considering rollout complete.

#### Strategies for different company requirements

| Requirement                   | Possible strategy                          | Reason                              |
| ----------------------------- | ------------------------------------------ | ----------------------------------- |
| Small internal tool           | Single EC2 if downtime acceptable          | Simple, lower complexity            |
| Public business website       | ALB + multiple EC2                         | Traffic distribution and resilience |
| Variable traffic              | ALB + Auto Scaling                         | Adjust capacity with demand         |
| Predictable peak hours        | Scheduled scaling                          | Prepare capacity in advance         |
| Higher availability           | Multi-AZ ASG and AZ-resilient dependencies | Reduce single-AZ dependencies       |
| Private customer documents    | Private S3 bucket                          | Durable separate object storage     |
| Recover overwritten files     | S3 versioning                              | Restore earlier object versions     |
| Private S3 access             | S3 Gateway Endpoint                        | Avoid NAT for S3 traffic            |
| Private servers need internet | NAT Gateway                                | Outbound IPv4 connectivity          |

---
