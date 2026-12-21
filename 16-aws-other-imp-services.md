### AWS Amplify

AWS Amplify is a full-stack app hosting and backend platform from Amazon Web Services that lets you deploy web and mobile apps from a Git push or command and scale them on AWS without rebuilding your stack.

AWS Amplify (Amplify Gen 3) builds, hosts, and scales your web app on AWS. It detects your framework, such as Next.js, Nuxt, or Astro, and sets up the build to match. You write the app, and Amplify handles the infrastructure, AWS Identity and Access Management (IAM), and credentials. When your app needs a backend, one command adds it: a managed Postgres database, user sign-in, and a Data API, all run by Amplify. As your app grows, connect services such as Amazon Aurora DSQL, Amazon S3, and Amazon Bedrock, or private resources in your VPC.

**Main characterstics of Amplify** :

- _Hosting & CI/CD_ : Auto-detects frameworks, handles SSR/SSG/ISR, branch previews, rollbacks, and global delivery.
- _Backend & Data_ : Adds authentication, databases, APIs, file storage, and real-time sync—with newer Amplify workflows leaning on PostgreSQL, Better Auth, and PostgREST-compatible APIs alongside AWS primitives (like S3, AppSync, Cognito, and Lambda).
- _Frameworks_ : Works with React, Next.js, Nuxt, Astro, SvelteKit, Angular, Vue, React Native, Flutter, Android, and Swift.
- _Agent-friendly workflows_ : Supports deploying and inspecting changes via coding agents and skills (such as Kiro, Claude Code, Codex, and Cursor).

**What is an app?** : An Amplify app is everything that runs your website: the environments your code is built and deployed in, the resources you connect to it, and the domain name your customers visit. You can add your own environments and integrations, and you can use your own domain name.

An app can have one backend, which Amplify runs for you. The backend has three parts behind a single endpoint :-

- Database : managed PostgreSQL.
- Auth : authentication, authorization, and user management, running on managed Better Auth.
- Data API : a PostgREST-compatible HTTPS API that reads and writes your tables.

**Key features** :

- _Deploy in less than a minute, redeploy in seconds_ – Go from code to a live URL without configuring AWS services, AWS Identity and Access Management (IAM) roles, or infrastructure templates.
- _Backends_ – Add a Postgres database, user sign-up and sign-in, and a Data API to your app. You define tables in SQL migrations. Your app has one backend, and each environment keeps its data in its own backend branches.
- _Framework-defined infrastructure_ – No CloudFormation, CDK, or IAM JSON. Amplify detects your framework and generates the right infrastructure from your code.
- _Native AWS integrations_ – Connect to Amazon Aurora DSQL, Amazon S3, and more through environment variables. No IAM configuration required.
- _Deploy from Git or from your machine_ – Connect a repository on GitHub (github.com) or GitLab (gitlab.com), and Amplify deploys when you push. You can’t connect other Git hosts, such as Bitbucket. Without a repository, deploy from your machine with the Amplify CLI.
- _Multiple environments_ – Every app starts with preview and production. Add custom environments as your workflow requires.
- _Server-side rendering_ – Amplify supports server-side rendering (SSR), incremental static regeneration (ISR), streaming, and image optimization. Server-rendered code runs in the AWS Region where you deploy your app.
- _Middleware_ – Run middleware before cached content is served, so you can redirect, rewrite, or add headers on every matching request.
- _A CLI built for agents and people_ – One CLI creates, deploys, and manages your app, its environments, integrations, and domains. Add --output json for output that a script or an agent can read. In an agent session, a command that needs your confirmation stops until you say yes.

**Core concepts** : Amplify is built around a small set of concepts :-

- _App_ – The top-level resource representing your web application.
- _Environments_ – Isolated deployment targets (preview, production, or custom) with their own URLs, integrations, and secrets.
- _Deployments_ – Immutable snapshots of your code released to an environment. Each gets a unique URL.
- _Integrations_ – Connections to AWS services that expose connection details, such as a bucket name or a database host, as environment variables. Access comes from the environment’s IAM role, so no credentials are stored in the variables.
- _Backends_ – A Postgres database, sign-in, and a Data API that Amplify manages for each environment.
- _Branches_ – Each environment keeps its backend data in its own branches. A branch is a separate database with its own sign-in users, so test data in preview never mixes with the data in production.

---

### AWS Infrastructure Composer

AWS Infrastructure Composer is a visual architecture tool for designing and configuring AWS applications backed by Infrastructure as Code (IaC) templates. AWS Infrastructure Composer allows you to visually compose modern applications on AWS. More specifically, you can use Infrastructure Composer to visualize, build, and deploy modern applications from all AWS services that are supported by AWS CloudFormation without needing to be an expert in CloudFormation.

---

### Disaster recovery strategies in AWS

Your workload must perform its intended function correctly and consistently. To achieve this, you must architect for resiliency. Resiliency is the ability of a workload to recover from infrastructure, service, or application disruptions, dynamically acquire computing resources to meet demand, and mitigate disruptions, such as misconfigurations or transient network issues.

_Disaster recovery (DR)_ is the set of plans, tools, and procedures used to restore IT systems, data, and critical operations after an unplanned disruption—such as a cyberattack, hardware failure, outage, or natural disaster. It usually sits under a broader business continuity strategy. It is an important part of your resiliency strategy and concerns how your workload responds when a disaster strikes (a disaster is an event that causes a serious negative impact on your business).

Your disaster recovery plan should be a subset of your organization’s business continuity plan (BCP), it should not be a standalone document. There is no point in maintaining aggressive disaster recovery targets for restoring a workload if that workload’s business objectives cannot be achieved because of the disaster’s impact on elements of your business other than your workload. For example an earthquake might prevent you from transporting products purchased on your eCommerce application – even if effective DR keeps your workload functioning, your BCP needs to accommodate transportation needs. Your DR strategy should be based on business requirements, priorities, and context.

**Business impact analysis and risk assessment** :

- A business impact analysis should quantify the business impact of a disruption to your workloads. It should identify the impact on internal and external customers of not being able to use your workloads and the effect that has on your business.
- The analysis should help to determine how quickly the workload needs to be made available and how much data loss can be tolerated. However, it is important to note that recovery objectives should not be made in isolation; the probability of disruption and cost of recovery are key factors that help to inform the business value of providing disaster recovery for a workload.
- Business impact may be time dependent. You may want to consider factoring this in to your disaster recovery planning. For example, disruption to your payroll system is likely to have a very high impact to the business just before everyone gets paid, but it may have a low impact just after everyone has already been paid.
- A risk assessment of the type of disaster and geographical impact along with an overview of the technical implementation of your workload will determine the probability of disruption occurring for each type of disaster.
- For highly critical workloads, you might consider deploying infrastructure across multiple Regions with data replication and continuous backups in place to minimize business impact.
  - For less critical workloads, a valid strategy may be not to have any disaster recovery in place at all. And for some disaster scenarios, it is also valid not to have any disaster recovery strategy in place as an informed decision based on a low probability of the disaster occurring.
  - Remember that Availability Zones within an AWS Region are already designed with meaningful distance between them, and careful planning of location, such that most common disasters should only impact one zone and not the others. Therefore, a multi-AZ architecture within an AWS Region may already meet much of your risk mitigation needs.
- The cost of the disaster recovery options should be evaluated to ensure that the disaster recovery strategy provides the correct level of business value considering the business impact and risk.

**Recovery objectives (RTO and RPO)** : When creating a Disaster Recovery (DR) strategy, organizations most commonly plan for the Recovery Time Objective (RTO) and Recovery Point Objective (RPO).

![RecoveryObjectives](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/recovery-objectives.png)

The Core metrics for disaster recovery are :-

- _Recovery Time Objective (RTO)_ : It is is the maximum acceptable delay between the interruption of service and restoration of service. This objective determines what is considered an acceptable time window when service is unavailable and is defined by the organization. In short, it is _the maximum acceptable downtime before the disruption causes serious harm._
- _Recovery Point Objective (RPO)_ : It is the maximum acceptable amount of time since the last data recovery point. This objective determines what is considered an acceptable loss of data between the last recovery point and the interruption of service and is defined by the organization. In short, it is _the maximum acceptable amount of data loss, measured in time (for example, up to 15 minutes of lost transactions)_.

- AWS disaster recovery (DR) strategies balance Recovery Time Objective (RTO)—how fast you recover—and Recovery Point Objective (RPO)—how much data loss you can tolerate—against cost and operational complexity.
- Depending on how critical the applications in your organization are to your business, you might decide on a uniform strategy for all applications or develop a more complex DR strategy based on the criticality of each application.
- Your organization might tolerate a downtime of several hours before all applications are brought up in the DR site. In this case, you can opt for a cost-effective DR strategy based on backup and restore for all databases.
- On the other hand, your organization's business might depend on some critical services or applications becoming available rapidly, with more aggressive RPO and RTO requirements, whereas other applications might tolerate less stringent RPO and RTO needs. In this case, you will need to assign the right DR strategy for each tier of applications and databases.

**The 4 Core AWS DR Strategies** :

- _Backup and restore_ : Store point-in-time backups/snapshots (often cross-Region) and recreate infrastructure on demand with Infrastructure as Code (IaC). Lowest cost and complexity, longest RTO/RPO.
- _Pilot light_ : Keep core data replication/databases running and minimal infrastructure in place while compute/app layers stay off until failover. Targets tens of minutes to hours depending on automation.
- _Warm standby_ : Run a scaled-down, always-on copy of your stack in a secondary Region and scale up (e.g., Auto Scaling) during failover. Faster recovery, higher ongoing cost.
- _Multi-site active/active (or hot standby)_ : Serve live traffic across multiple Regions (or full-scale passive ready to switch), aiming for near-zero RTO and zero/near-zero RPO. Highest cost and complexity.

The following table describes four DR options for workloads that run in the AWS Cloud, to help you determine and define your organization's DR strategy. The RPO and RTO documented in this table are for a full stack that includes both application and database components.

| Recovery option             | RPO             | RTO                | Infrastructure tasks in DR Region                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Cost   |
| --------------------------- | --------------- | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Backup and restore          | Hours           | Less than 24 hours | Provision all required application resources in the DR Region and restore the database from a copied snapshot                                                                                                                                                                                                                                                                                                                                                                                                                                        | Low    |
| Pilot light                 | Tens of minutes | Tens of minutes    | Provision a copy of your application infrastructure and switch the resources in the application stack off. Replicate your data from one Region to another. Keep the databases always on and synchronized with primary databases. Provision the resources on demand during the failover and testing event. You also need to deploy infrastructure changes and application changes to both Regions simultaneously. You can simplify this by building automation pipelines that can synchronize code and infrastructure in both primary and DR Regions. | Medium |
| Warm standby                | Minutes         | Minutes            | Provision a copy of the entire application infrastructure in the DR Region, but keep the copy scaled down compared with the primary Region. The DR Region will be able to accept traffic at a smaller volume compared with the primary Region.                                                                                                                                                                                                                                                                                                       | High   |
| Multi-site or active/active | Near zero       | Zero or near zero  | Provision a complete copy of your infrastructure into the DR Region. All resources in the DR Region will be equivalent to the resources in the primary Region and will be able to serve traffic at the same scale as the primary Region. Because there is no break in the traffic flow, this option doesn't require a failover task as part of your DR plan.                                                                                                                                                                                         | Higher |

![AWSDisasterRecovery](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/disaster-recovery-strategies.png)

- For a disaster event based on disruption or loss of one physical data center for a well-architected, highly available workload, you may only require a backup and restore approach to disaster recovery.
- If your definition of a disaster goes beyond the disruption or loss of a physical data center to that of a Region or if you are subject to regulatory requirements that require it, then you should consider Pilot Light, Warm Standby, or Multi-Site Active/Active.
- When choosing your strategy, and the AWS resources to implement it, keep in mind that within AWS, we commonly divide services into the data plane and the control plane. The data plane is responsible for delivering real-time service while control planes are used to configure the environment.
- For maximum resiliency, you should use only data plane operations as part of your failover operation. This is because the data planes typically have higher availability design goals than the control planes.

#### 1. Backup and restore

- Backup and restore is a suitable approach for mitigating against data loss or corruption. This approach can also be used to mitigate against a regional disaster by replicating data to other AWS Regions, or to mitigate lack of redundancy for workloads deployed to a single Availability Zone.
- In addition to data, you must redeploy the infrastructure, configuration, and application code in the recovery Region. To enable infrastructure to be redeployed quickly without errors, you should always deploy using infrastructure as code (IaC) using services such as AWS CloudFormation or the AWS Cloud Development Kit (AWS CDK). Without IaC, it may be complex to restore workloads in the recovery Region, which will lead to increased recovery times and possibly exceed your RTO.
- In addition to user data, be sure to also back up code and configuration, including Amazon Machine Images (AMIs) you use to create Amazon EC2 instances. You can use AWS CodePipeline to automate redeployment of application code and configuration.

  ![AWSDRBackupAndRestore](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/backup-restore-architecture.png)

#### 2. Pilot Light

- With the pilot light approach, you replicate your data from one Region to another and provision a copy of your core workload infrastructure. Resources required to support data replication and backup, such as databases and object storage, are always on. Other elements, such as application servers, are loaded with application code and configurations, but are "switched off" and are only used during testing or when disaster recovery failover is invoked.
- In the cloud, you have the flexibility to deprovision resources when you do not need them, and provision them when you do. A best practice for “switched off” is to not deploy the resource, and then create the configuration and capabilities to deploy it (“switch on”) when needed.
- Unlike the backup and restore approach, your core infrastructure is always available and you always have the option to quickly provision a full scale production environment by switching on and scaling out your application servers.

  ![AWSDRPilotLight](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/pilot-light-architecture.png)

- A pilot light approach minimizes the ongoing cost of disaster recovery by minimizing the active resources, and simplifies recovery at the time of a disaster because the core infrastructure requirements are all in place. This recovery option requires you to change your deployment approach.
- You need to make core infrastructure changes to each Region and deploy workload (configuration, code) changes simultaneously to each Region. This step can be simplified by automating your deployments and using infrastructure as code (IaC) to deploy infrastructure across multiple accounts and Regions (full infrastructure deployment to the primary Region and scaled down/switched-off infrastructure deployment to DR regions).
- It is recommended you use a different account per Region to provide the highest level of resource and security isolation (in the case compromised credentials are part of your disaster recovery plans as well).
- With this approach, you must also mitigate against a data disaster. Continuous data replication protects you against some types of disaster, but it may not protect you against data corruption or destruction unless your strategy also includes versioning of stored data or options for point-in-time recovery. You can back up the replicated data in the disaster Region to create point-in-time backups in that same Region.

**AWS Elastic Disaster Recovery** :

- AWS Elastic Disaster Recovery (DRS) continuously replicates server-hosted applications and server- hosted databases from any source into AWS using block-level replication of the underlying server.
- Elastic Disaster Recovery enables you to use a Region in AWS Cloud as a disaster recovery target for a workload hosted on-premises or on another cloud provider, and its environment. It can also be used for disaster recovery of AWS hosted workloads if they consist only of applications and databases hosted on EC2 (that is, not RDS).
- Elastic Disaster Recovery uses the Pilot Light strategy, maintaining a copy of data and “switched-off” resources in an Amazon Virtual Private Cloud (Amazon VPC) used as a staging area. When a failover event is triggered, the staged resources are used to automatically create a full-capacity deployment in the target Amazon VPC used as the recovery location.

  ![AWSDRElasticDisasterRecovery](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/disaster-recovery-architecture.png)

#### 3. Warm standby

The warm standby approach involves ensuring that there is a scaled down, but fully functional, copy of your production environment in another Region. This approach extends the pilot light concept and decreases the time to recovery because your workload is always-on in another Region. This approach also allows you to more easily perform testing or implement continuous testing to increase confidence in your ability to recover from a disaster.

![AWSDRWarmStandby](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/warm-standby-architecture.png)

The difference between pilot light and warm standby can sometimes be difficult to understand. Both include an environment in your DR Region with copies of your primary Region assets. The distinction is that pilot light cannot process requests without additional action taken first, whereas warm standby can handle traffic (at reduced capacity levels) immediately. The pilot light approach requires you to “turn on” servers, possibly deploy additional (non-core) infrastructure, and scale up, whereas warm standby only requires you to scale up (everything is already deployed and running). Use your RTO and RPO needs to help you choose between these approaches.

#### 4. Multi-site active/active

You can run your workload simultaneously in multiple Regions as part of a multi-site active/active or hot standby active/passive strategy. Multi-site active/active serves traffic from all regions to which it is deployed, whereas hot standby serves traffic only from a single region, and the other Region(s) are only used for disaster recovery.

With a multi-site active/active approach, users are able to access your workload in any of the Regions in which it is deployed. This approach is the most complex and costly approach to disaster recovery, but it can reduce your recovery time to near zero for most disasters with the correct technology choices and implementation (however data corruption may need to rely on backups, which usually results in a non-zero recovery point).

Hot standby uses an active/passive configuration where users are only directed to a single region and DR regions do not take traffic. Most customers find that if they are going to stand up a full environment in the second Region, it makes sense to use it active/active. Alternatively, if you do not want to use both Regions to handle user traffic, then Warm Standby offers a more economical and operationally less complex approach.

![AWSDRMultiSite](https://docs.aws.amazon.com/images/whitepapers/latest/disaster-recovery-workloads-on-aws/images/multi-site-active-active-architecture.png)

With multi-site active/active, because the workload is running in more than one Region, there is no such thing as failover in this scenario. Disaster recovery testing in this case would focus on how the workload reacts to loss of a Region: Is traffic routed away from the failed Region? Can the other Region(s) handle all the traffic? Testing for a data disaster is also required. Backup and recovery are still required and should be tested regularly.

It should also be noted that recovery times for a data disaster involving data corruption, deletion, or obfuscation will always be greater than zero and the recovery point will always be at some point before the disaster was discovered. If the additional complexity and cost of a multi-site active/active (or hot standby) approach is required to maintain near zero recovery times, then additional efforts should be made to maintain security and to prevent human error to mitigate against human disasters.

---

### AWS DataSync

AWS DataSync is a managed data transfer service that automates and accelerates moving large datasets between on-premises storage, other cloud providers, and AWS storage services (like Amazon S3, EFS, and FSx).

DataSync works with the following on-premises storage systems :- Network File System (NFS), Server Message Block (SMB), Hadoop Distributed File Systems (HDFS), Object storage.

DataSync works with the following AWS storage services :- Amazon S3, Amazon EFS, Amazon FSx for Windows File Server, Amazon FSx for Lustre, Amazon FSx for OpenZFS, Amazon FSx for NetApp ONTAP

- These are some of the main use cases for DataSync :
  - _Migrate data_ – Transfer active datasets rapidly over the network into AWS storage services. DataSync includes automatic encryption and data integrity validation to help make sure that your data arrives securely, intact, and ready to use.
  - _Archive cold data_ – Move cold data stored in on-premises storage directly to durable and secure long-term storage classes such as S3 Glacier Flexible Retrieval or S3 Glacier Deep Archive. Doing so can free up on-premises storage capacity and help you shut down legacy systems.
  - _Replicate data_ – Copy data into most Amazon S3 storage classes, choosing the most cost-effective one for your needs. You can also send data to Amazon EFS or Amazon FSx for a standby file system.
  - _Transfer data for timely in-cloud processing_ – Transfer data in or out of AWS for processing. This approach can speed up critical hybrid cloud workflows across many industries. These include machine learning in the life-sciences industry, video production in media and entertainment, big-data analytics in financial services, and seismic research in the oil and gas industry.

- By using DataSync, you can get the following benefits :
  - _Automate data movement_ – DataSync makes it easier to transfer data over the network between storage systems and services. DataSync automates both the management of data-transfer processes and the infrastructure required for high performance and secure data transfers.
  - _Transfer data securely_ – DataSync provides end-to-end security, including encryption and data integrity validation, to help ensure that your data arrives securely, intact, and ready to use. DataSync accesses your AWS storage through built-in AWS security mechanisms, such as AWS Identity and Access Management (IAM) roles. It also supports virtual private cloud (VPC) endpoints, giving you the option to transfer data without traversing the public internet and further increasing the security of data copied online.
  - _Move data faster_ – DataSync uses a purpose-built network protocol and a parallel, multi-threaded architecture to accelerate your transfers. This approach speeds up migrations, recurring data-processing workflows for analytics and machine learning, and data-protection processes.

**DataSync transfer architecture**

_Transferring between on-premises storage and AWS_ : The following diagram shows a high-level overview of DataSync transferring files between self-managed, on-premises storage systems and AWS services.

![on-premisesStorageTransfer](https://docs.aws.amazon.com/images/datasync/latest/userguide/images/DataSync-chart-on-prem.png)

- The diagram illustrates a common DataSync use case :
  - A DataSync agent copying data from an on-premises storage system.
  - Data moving into AWS, encrypted using Transport Layer Security (TLS).
  - DataSync copying data to a supported AWS storage service.

_Transferring between AWS storage services_ : The following diagram shows a high-level overview of DataSync transferring files between AWS services in the same AWS account.

![AWSStorageTransfer](https://docs.aws.amazon.com/images/datasync/latest/userguide/images/DataSync-chart-agentless.png)

- The diagram illustrates a common DataSync use case :
  - DataSync copying data from a supported AWS storage service.
  - Data moving across AWS Regions, encrypted using TLS.
  - DataSync copying data to a supported AWS storage service.

- When transferring between AWS storage services in the same account (whether in the same AWS Region or across AWS Regions in the same partition), no agent is required. Your data remains in the AWS network and doesn't traverse the public internet.

_Transferring between AWS storage services and storage systems in other clouds_ : With DataSync, you can transfer data between other cloud storage systems and AWS services. In this context, cloud storage systems can include :-

- Self-managed storage systems, such as an NFS file server in your virtual private cloud (VPC) within AWS.
- Storage systems or services hosted by another cloud provider.

  ![OtherStorageTransfer](https://docs.aws.amazon.com/images/datasync/latest/userguide/images/datasync-diagram-other-clouds.png)

**AWS DataSync Concepts** :

- _Agent_ : An agent is a virtual machine (VM) appliance that DataSync uses to read from and write to storage during a transfer. DataSync provides two types of agents, with one handling Basic mode tasks and another handling Enhanced mode tasks.
  - You can deploy an agent in your storage environment on VMware ESXi, Linux Kernel-based Virtual Machine (KVM), Nutanix AHV (using the KVM agent image), or Microsoft Hyper-V hypervisors. For storage in a virtual private cloud (VPC) in AWS, you can deploy an agent as an Amazon EC2 instance.
- _Location_ : A location describes where you're copying data from or to. Each DataSync transfer (also known as a task) has a source and destination location.
- _Task_ : A task describes a DataSync transfer. It identifies a source and destination location along with details about how to copy data between those locations. You also can specify how a task handles metadata, deleted files, and permissions.
- _Task execution_ : A task execution is an individual run of a DataSync transfer task. There are several phases involved in a task execution.
- _Task Modes_ :
  - _Basic mode_ : Transfers files/objects between supported locations with standard quotas (up to 50 million files per task in typical setups).
  - _Enhanced mode_ : Built for high-scale object transfers (such as S3-to-S3), removing file-count limits and adding parallel operations and richer reporting.
- _Security & Networking_ : Supports in-flight encryption, end-to-end data validation, IPv6, Kerberos authentication for SMB, and VPC endpoints via AWS PrivateLink.

---
