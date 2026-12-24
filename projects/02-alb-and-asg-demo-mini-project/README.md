### Production-grade Mini Project for demonstrating AWS services - EC2, Custom VPC with Public & Private subnets, ELB and ASG

This is a mini project demostrating the features of Application Load Balancer and Auto Scaling group. For this project, i have performed hands-on labs to implement features of load balancing and auto scaling.

![ProjectArchitecture](https://docs.aws.amazon.com/images/vpc/latest/userguide/images/vpc-example-private-subnets.png)

#### Project Overview

- I have created a custom VPC with CIDR range of 17.0.0.0/16. The VPC has 2 public subnets and 2 private subnets in two different Availability Zones.
- Each public subnet contains a NAT gateway and a load balancer node.
- The application servers run in the private subnets, are launched and terminated by using an Auto Scaling group, and receive traffic from the load balancer. The servers can connect to the internet by using the NAT gateway.
- The servers can connect to Amazon S3 by using a gateway VPC endpoint.

#### Steps for project

1. Create a custom VPC. Create 2 AZ's. Create 2 public subnets & 2 private subnets. Then you need 1 NAT gateway in each AZ. (This is created with automated VPC & more option)
2. Create a application load balancer. Create a target group to select one. In TG, continue with default settings as per project. Do not choose any targets as pending. (Since the targets will be automatically added from the auto scaling group)
3. Create a autoscaling group. First create a launch template for that.
4. For launch template, give name. Select AMI, instance type, key pair. Create a new security group and allow SSH & HTTP traffic in it. Select the custom VPC created. Add userdata in advanced details.
5. Select the launch template in creating ASG. Then select your VPC, and in AZ's select both private subnets. Select the newly created load balancer as existing load balancer. Set your desired capacity. (set the Target tracking policy if wanted, to test the load - optional). next->next. Click create auto scaling group.
6. Try to access the servers with alb DNS name. Check whether load balancer is routing traffic correctly to all instances.
7. Cleanup → delete auto scaling group, delete load balancer. in VPC, first release EIP’s. then delete the VPC.

To access any service or resource from instance in private subnet in your AWS account, use EndPoint.

1. Go to endpoints in VPC and click create endpoint. Give name and select type of endpoint. Here, select AWS services to connect to a S3 bucket.
2. In services, search for s3 and select gateway type s3 service. In network settings, select your VPC and select the private route table.
3. In policy, you can give full access or custom access to client. Click create endpoint.
