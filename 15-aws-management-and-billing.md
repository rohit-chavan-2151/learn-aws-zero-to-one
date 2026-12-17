### AWS Organizations

AWS Organizations is a free account-management and governance service that lets you centrally manage and govern multiple AWS accounts from one place. It helps you group accounts into hierarchies, enforce permission guardrails, and combine billing across your AWS environment

AWS Organizations helps you centrally manage and govern your environment as you grow and scale your AWS resources. Using Organizations, you can create accounts and allocate resources, group accounts to organize your workflows, apply policies for governance, and simplify billing by using a single payment method for all of your accounts. Organizations is integrated with other AWS services so you can define central configurations, security mechanisms, audit requirements, and resource sharing across accounts in your organization.

**Features for AWS Organizations** :

- _Manage your AWS accounts_ : AWS accounts are natural boundaries for permission, security, costs, and workloads. Using a multi-account environment is a recommended best-practice when scaling your cloud environment. You can simplify account creation by programmatically creating new accounts using the AWS Command Line Interface (AWS CLI), SDKs, or APIs, and centrally provision recommended resources and permissions to those accounts with AWS CloudFormation StackSets.
- _Define and manage your organization_ : As you create new accounts, you can group them into organizational units (OUs), or groups of accounts that serve a single application or service. Apply tag policies to classify or track resources in your organization, and provide attribute-based access control for users or applications. In addition, you can delegate responsibility for supported AWS services to accounts so users can manage them on behalf of your organization.
- _Secure and monitor your accounts_ : You can centrally provide tools and access for your security team to manage security needs on behalf of the organization. For example, you can provide read-only security access across accounts, detect and mitigate threats with Amazon GuardDuty, review unintended access to resources with IAM Access Analyzer, and secure sensitive data with Amazon Macie.
- _Control access and permissions_ : Set up AWS IAM Identity Center to provide access to AWS accounts and resources using your active directory, and customize permissions based on separate job roles. You can also apply organization policies to users, accounts, or OUs. For example, service control policies (SCPs) enable you to control access to AWS resources, services, and Regions within your organization. Resource control policies (RCPs) enable you to centrally prevent the unintended use of your AWS resources. Chat applications policies enable you to control access to your organization's accounts from chat applications such as Slack and Microsoft Teams.
- _Share resources across accounts_ : You can share AWS resources within your organization using AWS Resource Access Manager (AWS RAM). For example, you can create your Amazon Virtual Private Cloud (Amazon VPC) subnets once and share them across your organization. You can also centrally agree to software licenses with AWS License Manager, and share a catalog of IT services and custom products across accounts with AWS Service Catalog.
- _Audit your environment for compliance_ : You can activate AWS CloudTrail across accounts, which creates a log of all activity in your cloud environment that cannot be turned off or modified by member accounts. In addition, you can set policies to enforce backups on your specified cadence with AWS Backup, or define recommended configuration settings for resources across accounts and AWS Regions with AWS Config.
- _Centrally manage billing and costs_ : Organizations provides you with a single consolidated bill. In addition, you can view usage from resources across accounts and track costs using AWS Cost Explorer, and optimize your usage of compute resources using AWS Compute Optimizer.

The following diagram shows an organization that consists of five accounts that are organized into four organizational units (OUs) under the root. The organization also has several policies that are attached to some of the OUs or directly to accounts.

![AWSOrganizations](https://docs.aws.amazon.com/images/organizations/latest/userguide/images/AccountOuDiagram.png)

**Available feature sets** :

- _All features (Recommended)_ : All features is the default feature set that is available to AWS Organizations. You can set central policies and configuration requirements for an entire organization, create custom permissions or capabilities within the organization, manage and organize your accounts under a single bill, and delegate responsibilities to other accounts on behalf of the organization. You can also use integrations with other AWS services to define central configurations, security mechanisms, audit requirements, and resource sharing across all member accounts in your organization. All features mode provides all the capabilities of consolidated billing along with the administrative capabilities.
- _Consolidated billing_ : Consolidated billing is the feature set that provide shared billing functionality, but doesn't include the more advanced features of AWS Organizations. For example, you can't enable other AWS services to integrate with your organization to work across all of its accounts, or use policies to restrict what users and roles in different accounts can do.

**Organization structure** :

- _Organization_ : An organization is a collection of AWS accounts that you can manage centrally and organize into a hierarchical, tree-like structure with a root at the top and organizational units nested under the root. Each account can be directly in the root, or placed in one of the OUs in the hierarchy. Each organization consists of : A management account, Zero or more member accounts, Zero or more organizational units (OUs), Zero or more policies. An organization has the functionality that is determined by the feature set that you enable.
- _Root_ : An administrative root (root) is contained in the management account and is the starting point for organizing your AWS accounts. The root is the top-most container in your organization’s hierarchy. Under this root, you can create organizational units (OUs) to logically group your accounts and organize these OUs into a hierarchy that best matches your needs.
  - If you apply a declarative policy to the root, it applies to all organizational units (OUs) and accounts, including the management account for the organization.
  - If you apply an authorization policy (for example, a service control policy (SCP)), to the root, it applies to all organizational units (OUs) and member accounts in the organization. It does not apply to the management account in the organization.
  - You can have only one root. AWS Organizations automatically creates the root for you when you create an organization.
- _Organizational unit (OU)_ : An organizational unit (OU) is a group of AWS accounts within an organization. An OU can also contain other OUs enabling you to create a hierarchy. For example, you can group all accounts that belong to the same department into a departmental OU. Similarly, you can group all accounts running security services into a security OU.
  - OUs are useful when you need to apply the same controls to a subset of accounts in your organization. Nesting OUs enables smaller units of management. For example, you can create OUs for each workload, then create two nested OUs in each workload OU to divide production workloads from pre-production.
  - These OUs inherit the policies from the parent OU in addition to any controls assigned directly to the team-level OU. Excluding the root and AWS accounts created in the lowest OUs, your hierarchy can be five levels deep.
- _AWS account_ : An AWS account is a container for your AWS resources. You create and manage your AWS resources in an AWS account, and the AWS account provides administrative capabilities for access and billing.
  - Using multiple AWS accounts is a best practice for scaling your environment, as it provides a billing boundary for costs, isolates resources for security, gives flexibility or individuals and teams, in addition to being adaptable for new processes.
  - There are two types of accounts in an organization: a single account that is designated as the management account and one or more member accounts.
  - _Management account_ : A management account is the AWS account you use to create your organization. From the management account, you can do the following :-
    - Create other accounts in your organization
    - Invite and manage invitations for other accounts to join your organization
    - Designate delegated administrator accounts
    - Remove accounts from your organization
    - Attach policies to entities such as roots, organizational units (OUs), or accounts within your organization
    - Enable integration with supported AWS services to provide service functionality across all of the accounts in the organization.
  - The management account is the ultimate owner of the organization, having final control over security, infrastructure, and finance policies. This account has the role of a payer account and is responsible for paying all charges accrued by the accounts in its organization.
  - You cannot change which account in your organization is the management account. The management account does not have to be directly under the root, it can be placed anywhere in the organization.
  - _Member account_ : A member account is an AWS account, other than the management account, that is part of an organization. From the management account, you can create member accounts in the organization and invite existing accounts to join the organization. You also can apply policies to member accounts. Creating member accounts and inviting existing accounts to join the organization can be done only from the management account, not from a delegated administrator account.
    - A member account can belong to only one organization at a time. You can designate member accounts to be delegated administrator accounts.
- _Delegated administrator_ : We recommend that you use the management account and its users and roles only for tasks that must be performed by that account. We recommend that you store your AWS resources in other member accounts in the organization and keep them out of the management account. This is because security features like Organizations service control policies (SCPs) do not restrict any users or roles in the management account. Separating your resources from your management account can also help you understand the charges on your invoices. From the organization's management account, you can designate one or more member accounts as a delegated administrator account to help you implement this recommendation. There are two types of delegated administrators :-
  - _Delegated administrator for Organizations_ : From these accounts, you can manage organization policies and attach policies to entities (roots, OUs, or accounts) within the organization. The management account can control delegation permissions at granular levels.
  - _Delegated administrator for an AWS service_ : From these accounts, you can manage AWS services that integrate with Organizations. The management account can register different member accounts as delegated administrators for different services as needed. These accounts have administrative permissions for a specific service, as well as permissions for Organizations read-only actions.

**Invitations and handshakes** :

- _Invitation_ : An invitation is a request made by the management account of an organization to another account. For example, the process of asking a standalone account to join an organization is an invitation.
  - Invitations are implemented as handshakes. You might not see handshakes when you work in the AWS Organizations console. But if you use the AWS CLI or AWS Organizations API, you must work directly with handshakes.
- _Handshake_ : A handshake is the secure exchange of information between two AWS accounts: a sender and a recipient.

**Organization policies** : A policy is a "document" with one or more statements that define the controls that you want to apply to a group of AWS accounts. AWS Organizations supports authorization policies and declarative policies.

- _Authorization policies_ : Authorization policies help you to centrally manage the security of AWS accounts across an organization.
  - _Service control policy (SCP)_ : A service control policy is a type of policy that offers central control over the maximum available permissions for IAM users and IAM roles in an organization.
    - This means that SCPs specify principal-centric controls. SCPs create a permissions guardrail, or set limits on the maximum permissions available to principals in your member accounts. You use an SCP when you want to centrally enforce consistent access controls on principals in your organization.
    - This can include specifying which services your IAM users and IAM roles can access, which resources they can access, or the conditions under which they can make requests (for example, from specific regions or networks).
  - _Resource control policy (RCP)_ : A resource control policy is a type of policy that offers central control over the maximum available permissions for resources in an organization.
    - This means that RCPs specify resource-centric controls. RCPs create a permissions guardrail, or set limits, on the maximum permissions available for resources in your member accounts. Use an RCP when you want to centrally enforce consistent access controls across resources in your organization.
    - This can include restricting access to your resources so that they can only be accessed by identities that belong to your organization, or specifying the conditions under which identities external to your organization can access your resources.
- _Declarative policies_ : Declarative policies help you centrally configure and manage AWS services and their features across an organization.

---

### AWS Resource Access Manager

AWS Resource Access Manager (AWS RAM) lets you securely share supported AWS resources across AWS accounts, within an AWS Organization or organizational units (OUs), and with specific IAM roles or users. It is free to use—you only pay for the underlying AWS resources you share.

AWS Resource Access Manager (AWS RAM) helps you securely share your resources across AWS accounts, within your organization or organizational units (OUs), and with AWS Identity and Access Management (IAM) roles and users for supported resource types.

If you have multiple AWS accounts, you can create a resource once and use AWS RAM to make that resource usable by those other accounts. If your account is managed by AWS Organizations, you can share resources with all the other accounts in the organization or only those accounts contained by one or more specified organizational units (OUs). You can also share with specific AWS accounts by account ID, regardless of whether the account is part of an organization

**Benefits of AWS RAM** : It offers the following benefits :-

- _Reduces your operational overhead_ – Create a resource once, and then use AWS RAM to share that resource with other accounts. This eliminates the need to provision duplicate resources in every account, which reduces operational overhead. Within the account that owns the resource, AWS RAM simplifies granting access to every role and user in that account without having to use identity-based permission policies.
- _Provides security and consistency_ – Simplify security management for your shared resources by using a single set of policies and permissions. If you were to instead create duplicate resources in all your separate accounts, you would have the task of implementing identical policies and permissions, and then have to keep them identical across all those accounts. Instead, all users of an AWS RAM resource share are managed by a single set of policies and permissions. AWS RAM offers a consistent experience for sharing different types of AWS resources.
- _Provides visibility and auditability_ – View the usage details for your shared resources through the integration of AWS RAM with Amazon CloudWatch and AWS CloudTrail. AWS RAM provides comprehensive visibility into shared resources and accounts.

**Cross-account access with resource-based policies** : You can share some types of AWS resources with other AWS accounts by attaching a resource-based policy that identifies AWS Identity and Access Management (IAM) principals (IAM roles and users) outside of your AWS account. However, sharing a resource by attaching a policy doesn't take advantage of the additional benefits that AWS RAM provides. By using AWS RAM you get the following features :-

- You can share with an organization or an organizational unit (OU) without having to enumerate every one of the AWS account IDs.
- Users can see the resources shared with them directly in the originating AWS service console and API operations as if those resources were directly in the user's account. For example, if you use AWS RAM to share an Amazon VPC subnet with another account, users in that account can see the subnet in the Amazon VPC console and in the results of Amazon VPC API operations performed in that account. Resources shared by attaching a resource-based policy aren't visible this way; instead, you have to discover and explicitly refer to the resource by its Amazon Resource Name (ARN).
- The owners of a resource can see which principals have access to each individual resource that they have shared.
- If you share resources with an account that isn't part of your organization, then AWS RAM initiates an invitation process. The recipient must accept the invitation before that principal can access the shared resources. After you turn on the ability to share within your organization, sharing with accounts in the organization doesn't require invitations.

**How resource sharing works** : When you share a resource in the owning account with another AWS account, the consuming account, you are granting access for principals in the consuming account to the shared resource. Any policies and permissions that apply to roles and users in the consuming account also apply to the shared resource. The resources in the share look like they're native resources in the AWS accounts you shared them with.

---

### Billing and Costing Tools

#### 1. Estimating costs in the cloud

**AWS Pricing Calculator** : AWS Pricing Calculator is a free web-based planning tool that you can use to create cost estimates for using AWS services. You can use AWS Pricing Calculator for the following use cases - Model your solutions before building them, Explore AWS service price points, Review the calculations behind your estimates, Plan your AWS spend, Find cost saving opportunities.

AWS Pricing Calculator is a free tool to use. It provides an estimate of your AWS fees and charges, but the estimate doesn't include any taxes that might apply. AWS Pricing Calculator provides pricing details for only the information you enter. If the prices on the marketing pages are different from the prices on AWS Pricing Calculator, AWS uses the prices from the marketing pages when generating your estimates.

**Features of AWS Pricing Calculator** : With AWS Pricing Calculator, you can do the following tasks :-

- _View transparent prices_ – View the calculations behind the estimated prices for your service configurations. You can view price estimates by service or by groups of services to analyze your architecture costs.
- _Use groups for hierarchical estimates_ – Sort your estimates into groups to align with your architecture for clear service cost analysis.
- _Save your estimates_ – Save the link to each estimate to share or revisit at a later time. Estimates are saved to the AWS public servers.
- _Export your estimates_ – Export your estimates in CSV or PDF format to share locally with your stakeholders.

AWS provides two separate Pricing Calculator experiences: the in-console AWS Pricing Calculator and the public Pricing Calculator website. One of the main differences between the in-console version and the public version is that the public version doesn't require you to create an AWS account. The in-console Pricing Calculator is a feature of the AWS Billing and Cost Management service in the AWS console and has its own set of APIs, so it requires you to create an AWS account.

- The in-console AWS Pricing Calculator has more advanced features that allow you to do the following :-
  - Model your future usage changes by importing your existing usage. This eliminates the need to manually input historical usage data.
  - Model purchase commitment changes such as Savings Plans and Reserved Instances. Analyze the cost impact of changes to your existing commitments or adding new commitments.
  - You can use both public On-Demand rates and after discount rates. This gives you a realistic estimate based on your existing usage tier.
  - You can generate cost estimates for specific applications or workloads that you model. Alternatively, you can generate cost estimates for your consolidated billing family which takes into account your modeled usage and commitments. This automatically layers your existing usage and active commitments.

- The in-console Pricing Calculator consists of two main estimate types :-
  - _Workload estimate_ : Allows you to estimate the cost of specific workloads, applications, resources, and architectural changes.
    - This type of estimate is available to all account types (standalone, management, and member accounts).
    - Management accounts can configure the effective rate type that is available for use by their member accounts. The rate types available are Before discounts, After discounts, and After discounts and purchase commitments.
    - Workload estimates are available immediately upon running the estimate.
  - _Bill estimate_ : Allows you to estimate the cost of applying any modeled usage and commitment changes to your entire consolidated bill across your AWS organization.
    - This type of estimate is only available to management or standalone account users.
    - The bill estimate automatically includes your last month's consolidated billing usage. It also includes your existing commitments like Savings Plans and Reserved Instances.
    - You can model new usage changes as well as modifications to your existing commitments without affecting your current commitments. For example, you can add new usage, make a change to existing usage, and remove an existing commitment to see how these configurations affect costs without affecting your bill.

#### 2. Tracking costs in the cloud

**AWS Billing and Cost Management** : The AWS Billing and Cost Management console gives you a centralized view of your spending, invoices, budgets, and cost trends across AWS services and regions. You can open it directly from the AWS Billing Console or sign in to the AWS Management Console and search for Billing and Cost Management

**AWS Cost Allocation Tags** : AWS cost allocation tags are key-value labels applied to AWS resources (or accounts) that you explicitly activate in Billing and Cost Management so they appear in cost reports, budgets, and analytics. Unlike ordinary resource tags used purely for operations or access control, cost allocation tags power showback and chargeback breakdowns across teams, projects, or environments

**AWS Cost and Usage Reports** : AWS Cost and Usage Reports (AWS CUR) contains the most comprehensive set of cost and usage data available. You can use Cost and Usage Reports to publish your AWS billing reports to an Amazon Simple Storage Service (Amazon S3) bucket that you own. You can receive reports that break down your costs by the hour, day, or month, by product or product resource, or by tags that you define yourself. AWS updates the report in your bucket once a day in comma-separated value (CSV) format. You can view the reports using spreadsheet software such as Microsoft Excel or Apache OpenOffice Calc, or access them from an application using the Amazon S3 API.

- AWS Cost and Usage Reports tracks your AWS usage and provides estimated charges associated with your account. Each report contains line items for each unique combination of AWS products, usage type, and operation that you use in your AWS account. You can customize the AWS Cost and Usage Reports to aggregate the information either by the hour, day, or month.

**AWS Cost Explorer** : AWS Cost Explorer is a tool that enables you to view and analyze your costs and usage. You can explore your usage and costs using the main graph, the Cost Explorer cost and usage reports, or the Cost Explorer RI reports.

- You can also ask questions about your costs using suggested prompts or the Ask question button to ask in your own words, and receive detailed insights in AWS assistant while Cost Explorer automatically updates its charts, tables, and report parameters including filters, groupings, and dates to reflect the analysis.
- For a deeper dive, choose Analyze with AWS assistant on any cost report to receive comprehensive explanations covering your cost trends, top drivers, and anomalies based on your exact filters and time period. You can view data for up to the last 13 months, forecast how much you're likely to spend for the next 18 months, and get recommendations for what Reserved Instances to purchase.
- You can use Cost Explorer to identify areas that need further inquiry and see trends that you can use to understand your costs.

#### 3. Monitoring costs in Cloud

**Billing Alarms** : An AWS billing alarm uses Amazon CloudWatch to monitor your estimated monthly charges in USD and notify you via Amazon SNS when spending crosses a set limit. You can monitor your estimated AWS charges by using Amazon CloudWatch. When you enable the monitoring of estimated charges for your AWS account, the estimated charges are calculated and sent several times daily to CloudWatch as metric data.

- Billing metric data is stored in the US East (N. Virginia) Region and represents worldwide charges. This data includes the estimated charges for every service in AWS that you use, in addition to the estimated overall total of your AWS charges.
- The alarm triggers when your account billing exceeds the threshold you specify. It triggers only when the current billing exceeds the threshold. It doesn't use projections based on your usage so far in the month.
- If you create a billing alarm at a time when your charges have already exceeded the threshold, the alarm goes to the ALARM state immediately.

**AWS Budgets** : AWS Budgets is an AWS cost management service that lets you set custom spending, usage, and commitment thresholds and get alerts—or trigger automated actions—when actual or forecasted costs cross your limits.

You can use AWS Budgets to track and take action on your AWS costs and usage. You can use AWS Budgets to monitor your aggregate utilization and coverage metrics for your Reserved Instances (RIs) or Savings Plans. You can use AWS Budgets to enable simple-to-complex cost and usage tracking. Some examples include :-

- Setting a monthly cost budget with a fixed target amount to track all costs associated with your account. You can choose to be alerted for both actual (after accruing) and forecasted (before accruing) spends.
- Setting a monthly cost budget with a variable target amount, with each subsequent month growing the budget target by 5 percent. Then, you can configure your notifications for 80 percent of your budgeted amount and apply an action. For example, you could automatically apply a custom IAM policy that denies you the ability to provision additional resources within an account.
- Setting a monthly usage budget with a fixed usage amount and forecasted notifications to help ensure that you are staying within the service limits for a specific service.
- Setting a daily utilization or coverage budget to track your RI or Savings Plans. You can choose to be notified through email and Amazon SNS topics when your utilization drops below 80 percent for a given day.
- Setting a custom period budget that aligns with your fiscal year, project duration, or grant period. For example, you can create a budget for April 15th, 2025 through July 15th, 2025 to track a three-month project.

AWS Budgets information is updated up to three times a day. Updates typically occur 8–12 hours after the previous update. Budgets can track your blended, unblended, net unblended, amortized, and net amortized costs. Budgets can include or exclude charges such as discounts, refunds, support fees, and taxes. AI cost budgets are updated within minutes of usage.

You can create the following types of budgets :-

- _Cost budgets_ : Set spending limits for services and receive alerts when costs approach or exceed your defined threshold.
- _Usage budgets_ : Establish usage limits for one or more services and get notified when usage approaches or exceeds your set threshold.
- _RI utilization budgets_ : Define a utilization threshold for your RIs and receive alerts when usage falls below this level, helping you identify unused or under-utilized RIs.
- _RI coverage budgets_ : Set a coverage threshold and get alerted when the percentage of your instance hours covered by RIs falls below this level, enabling you to monitor how much of your usage is reservation-covered.
- _Savings Plans utilization budgets_ : Establish a utilization threshold for your Savings Plans and receive notifications when usage drops below this level, allowing you to identify unused or under-utilized Savings Plans.
- _Savings Plans coverage budgets_ : Define a coverage threshold and get alerted when the percentage of your eligible usage covered by Savings Plans falls below this level, helping you track how much of your usage is covered by Savings Plans.
- _AI cost budgets_ : Set spending limits for Amazon Bedrock, Kiro, and AWS Quick, get alerts within minutes of usage, and block new Amazon Bedrock requests at the limit

You can set up optional notifications that warn you if you exceed, or are forecasted to exceed, your budgeted amount for cost or usage budgets. Or if you fall below your target utilization and coverage for RI or Savings Plans budgets. You can have notifications sent to an Amazon SNS topic, to an email address, or to both.

---

#### AWS Cost Anomaly Detection

AWS Cost Anomaly Detection is a free machine learning feature in AWS Cost Management that spots unusual spending spikes and flags their root causes. Unlike static budget alerts, it learns your normal usage patterns—including weekly/monthly seasonality and natural growth—so you don't have to guess fixed thresholds for every service. AWS Cost Anomaly Detection is a feature that uses machine learning models to detect and alert on anomalous spend patterns in your deployed AWS services.

Using AWS Cost Anomaly Detection includes the following benefits :

- You receive alerts individually in aggregated reports either in an email message or an Amazon SNS topic.
- For Amazon SNS topics, create an Amazon Q Developer in chat applications configuration that maps the Amazon SNS topic to a Slack channel or an Amazon Chime chat room.
- You can evaluate your spend patterns using machine learning methods to minimize false positive alerts. For example, you can evaluate weekly or monthly seasonality and natural growth.
- You can investigate the root causes of the anomaly, ranked by their dollar impact and split across four dimensions: AWS service, AWS account, Region, or usage type.
- You can configure how to evaluate your costs. Choose whether you want to analyze all of your AWS services independently or analyze specific member accounts, cost allocation tags, or cost categories.

After your billing data is processed, AWS Cost Anomaly Detection runs approximately three times a day in order to monitor for anomalies in your net unblended cost data (that is, net costs after all applicable discounts are calculated). You might experience a slight delay in receiving alerts. Cost Anomaly Detection uses data from Cost Explorer, which has a delay of up to 24 hours. As a result, it can take up to 24 hours to detect an anomaly after a usage occurs. If you create a new monitor, it can take 24 hours to begin detecting new anomalies. For a new service subscription, 10 days of historical service usage data is needed before anomalies can be detected for that service.

**How It Works** :

- _Cost Monitors_ : Define what spend to watch. AWS managed monitors automatically track top values (up to 5,000) across dimensions like AWS services, linked accounts, cost allocation tags, or cost categories, while customer-managed monitors let you group up to 10 values together (excluding AWS services).
- _Root Cause Analysis_ : Ranks cost spikes by dollar impact across AWS services, accounts, Regions, and usage types so you can see what drove the increase.
- _Alert Subscriptions_ : Send individual alerts via Amazon SNS (which can route to Slack, Microsoft Teams, or Amazon Chime) or daily/weekly summaries via email, filtered by a dollar impact threshold.

![AWSCostAnomalyDetection](https://d2908q01vomqb2.cloudfront.net/972a67c48192728a34979d9a35164c1295401b71/2023/09/12/Picture-1.jpg)

---

#### AWS Service Quotas

AWS service quotas (formerly called limits) cap how many resources, operations, or API requests your account can use per AWS Region—or globally for account-level quotas. You can view them, track utilization, and request increases for adjustable quotas in the AWS Service Quotas console, via the AWS CLI, or through AWS Support.

**Key Concepts** :

- _Default vs. applied quotas_ : Default values are AWS's baseline; applied values reflect approved increases (overrides). New or low-activity accounts can start below defaults.
- _Regional vs. global_ : Most quotas are per Region, while global quotas apply account-wide and must be requested from us-east-1 (in the standard AWS partition).
- _Adjustable vs. hard limits_ : Only some quotas can be raised; others are fixed.
- _Automatic Management_ : Available at no extra cost in commercial Regions, it monitors usage (80% and 95% thresholds), sends alerts, and can adjust supported resource quotas automatically.

For all the quotas for AWS services, refer the following page : [AWS Service Endpoints and Quotas](https://docs.aws.amazon.com/general/latest/gr/aws-service-information.html)

---

### AWS Support Plans

AWS offers four main support tiers—Basic Support, Business Support+, Enterprise Support, and Unified Operations—billed monthly (either a flat minimum or a percentage of gross AWS spend, whichever is greater).

**Features of AWS Support Plans** : Basic Support offers assistance for account and billing questions and service quota increases. The other plans offer a number of technical support cases with pay-by-the-month pricing and no long-term contracts.

- All AWS customers automatically have 24x7 access to these features of Basic Support :-
  - One-on-one responses to account and billing questions
  - Support forums
  - Service health checks
  - Documentation, technical papers, and best practice guides

- Customers with a Business Support+ plan have access to these additional features :-
  - Real time and contextual responses through generative AI.
  - 24x7 phone, web, and chat access to Cloud Support Engineers.
  - Less than 30 minutes human engagement for business critical system down cases.
  - More than 500 checks with AWS Trusted Advisor.
  - The AWS Support API to interact with Support Center and Trusted Advisor. You can use the AWS Support API to automate support case management and Trusted Advisor operations.
  - Third-party software support – Help with Amazon Elastic Compute Cloud (Amazon EC2) instance operating systems and configuration. Also, help with the performance of the most popular third-party software components on AWS.
  - Supports an unlimited number of support cases that can be opened by any user with permissions.

- Customers with an Enterprise Support plan have all of the benefits available with the AWS Business Support+, plan plus the following additional benefits :-
  - A designated Technical Account Manager (TAM).
  - Up to 15 minute production-critical case response.
  - Access to AWS Security Incident Response, a service that helps you quickly prepare for, respond to, and receive guidance to help recover from security incidents. This includes incidents like account takeovers, data breaches, and ransomware attacks.
  - Strategic business reviews with AWS experts.
  - Access to AWS Countdown event management. AWS Countdown provides specialized TAM-led support to help you succeed during critical business events.

- Customers with an AWS Unified Operations plan have access to the following benefits :-
  - Application architecture guidance – Consultative guidance on how services fit together to meet your specific use case, workload, or application.
  - Infrastructure event management – Short-term engagement with AWS Support to get a deep understanding of your use case. After analysis, provide architectural and scaling guidance for an event.
  - Designated AWS Technical Account Manager (TAM) and Domain Specialist Engineer (DSE) for your specific use cases and applications.
  - One recurring subscription to AWS Countdown Premium.
  - Critical workload reviews and personalized runbooks and operational procedures.

---
