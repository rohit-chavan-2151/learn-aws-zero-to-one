## Amazon CloudWatch

Amazon CloudWatch monitors your Amazon Web Services (AWS) resources and the applications you run on AWS in real time, and offers many tools to give you system-wide observability of your application performance, operational health, and resource utilization.

### Operational visibility with metrics, alarms, and dashboards

Metrics collect and track key performance data at user-defined intervals. CloudWatch provides two types of metrics: _**OpenTelemetry Metrics**_ (recommended) and CloudWatch Metrics (Classic). Many AWS services automatically report metrics into CloudWatch, and you can also publish your own custom metrics, either with _**OpenTelemetry (OTLP)**_ or with the PutMetricData API.

Dashboards offer a unified view of your resources and applications with visualizations of your metrics and logs in a single location. You can also share dashboards across accounts and Regions for enhanced operational awareness. CloudWatch provides curated automatic dashboards for many AWS services, so that you don't have to build them yourself.

You can set up alarms that continuously monitor CloudWatch metrics against user-defined thresholds. They can automatically alert you to breaches of the thresholds, and can also automatically respond to changes in your resources' behavior by triggering automated actions.

- **Metrics** : Metrics are data about the performance of your systems. Amazon CloudWatch collects metrics through two paths: AWS vended metrics from services such as Amazon EC2, Amazon EBS, and Amazon RDS, and custom metrics that you publish using the OpenTelemetry Protocol (OTLP) or the CloudWatch API.

#### 1. Collect and send telemetry

CloudWatch provides multiple methods to collect and send telemetry data from your applications and infrastructure. For new work, use OpenTelemetry. You send OpenTelemetry metrics, logs, and traces to the CloudWatch OTLP endpoints, either from the CloudWatch agent or from an OpenTelemetry collector.

You can also use the CloudWatch agent to collect metrics, logs, and traces from Amazon EC2 instances and on-premises servers. Separately, embedded metric format generates metrics from structured log data, CloudWatch Pipelines transform and route telemetry at scale, and managed Prometheus collectors discover and scrape Prometheus-compatible metrics from your AWS resources without running an agent.

- **OpenTelemetry** : OpenTelemetry (OTel) is a vendor-neutral, open-source observability framework maintained by the Cloud Native Computing Foundation (CNCF) that standardizes how software generates, collects, processes, and exports telemetry data. Created by merging OpenTracing and OpenCensus, it is not a monitoring dashboard or database itself, but a set of APIs, SDKs, protocols, and tools that send data to observability backends of your choice.
  - Amazon CloudWatch supports OpenTelemetry natively across all three signal types: metrics queryable with PromQL for flexible analytics, logs searchable with Logs Insights, and traces explorable with Transaction Search. Because all three signals share a common data model with consistent attributes, you can correlate across metrics, logs, and traces to move from detection to root cause faster.
  - You can send custom OTel metrics directly to CloudWatch and query them using PromQL alongside AWS vended metrics. PromQL gives you flexible and scalable analytics, so you can build dashboards, set CloudWatch Alarms, and explore metrics in Query Studio, the native PromQL console experience. OpenTelemetry metrics also carry rich semantic labels and support higher granularity than traditional CloudWatch metrics. This granularity enables precise filtering, aggregation, and analysis across your applications and infrastructure. OTel logs that you send to CloudWatch are also available in LiveTail for real-time streaming.
  - For application performance monitoring, CloudWatch Application Signals provides a unified, application-centric view of your services and dependencies. Application Signals uses OTLP traces to help you monitor application health, triage issues, and identify the impact on end users. With Transaction Search, you can explore OTLP spans interactively, find transactions using attributes such as customer identifiers or order numbers, correlate transactions to business events such as failed payments, and trace interactions between application components to establish root cause.

  ![OpenTelemetry](https://docs.aws.amazon.com/images/AmazonCloudWatch/latest/monitoring/images/OpenTelemetry.png)

- **Collect metrics, logs, and traces using the CloudWatch agent** : The CloudWatch agent is a software component that collects metrics, logs, and traces from your Amazon EC2 instances, on-premises servers, and containerized applications. It enables you to monitor your infrastructure and applications more comprehensively than the basic monitoring provided by default. The CloudWatch agent is built on the OpenTelemetry Collector, so it can receive OpenTelemetry data and send it to the CloudWatch OTLP endpoints.
- The agent supports three configuration models :-
  - _Classic_ – The agent publishes metrics as CloudWatch metrics in a namespace, CWAgent by default, which are billed as custom metrics. The Classic configuration also provides StatsD, collectd, procstat, JMX, NVIDIA GPU, EFA, NVMe, and network performance metrics, and CloudWatch Application Signals.
  - _Curated OpenTelemetry_ (recommended) – You configure the opentelemetry section of the agent JSON configuration file. The agent collects metrics, logs, and traces and sends them to the CloudWatch OpenTelemetry Protocol (OTLP) endpoints. Metrics use OpenTelemetry semantic conventions, keep their labels, and are queried with PromQL. They're billed per GB ingested.
  - _Native OpenTelemetry (YAML)_ – You provide a standard OpenTelemetry Collector configuration in YAML, appended to the agent configuration file (the agent requires at least one JSON configuration file). This exposes the full OpenTelemetry Collector receiver set, including receivers that the opentelemetry section doesn't expose, such as collectd and statsd, and sends the data to the CloudWatch OTLP endpoints.

- **CloudWatch pipelines** : CloudWatch pipelines is a fully managed data collector that ingests, transforms, and routes telemetry data—including logs and metrics—from AWS services, third-party applications, and custom sources to CloudWatch. Built-in processors let you enrich, filter, and standardize logs into formats like OCSF—without managing infrastructure or third-party tools. For metrics, CloudWatch pipelines processes and enriches OpenTelemetry (OTel) metrics inline during ingestion into CloudWatch.
  - CloudWatch pipelines is fully integrated with the logs management experience, enabling you to consistently process and enrich log data across related log groups through data-source and data-type specification. This unlocks use cases such as :
    - Automatic log categorization – Logs processed through pipelines are automatically tagged with data source information, enabling service-centric discovery and querying across your infrastructure
    - Expanding third-party support – Aggregate and normalize logs from a growing library of third-party sources for unified analytics and compliance
  - For metrics, CloudWatch pipelines enables the following use cases :
    - Enrichment – Add business context such as team, cost center, or environment to metrics from sources you cannot modify
    - Cost optimization – Strip high-cardinality attributes to reduce storage costs
    - Standardization – Rename metrics and attributes to enforce naming conventions
  - Output from pipelines is fully compatible with CloudWatch Logs features including Logs Insights queries, Logs Anomaly Detection, and Live Tail. CloudWatch pipelines works with both Standard and Infrequent Access log classes and is backwards compatible with Log Transformers.
  - For metrics pipelines, processed metrics are fully queryable through PromQL in Query Studio and compatible with CloudWatch Alarms and Anomaly Detection.

- **Amazon CloudWatch managed Prometheus collectors** : Amazon CloudWatch managed Prometheus collectors provides a fully managed, agentless scraper, or collector, that automatically discovers and pulls Prometheus-compatible metrics. With Amazon CloudWatch managed Prometheus collectors, you eliminate the operational overhead of running and scaling your own metric collection infrastructure.
  - The collectors automatically discover targets in your VPC, scrape Prometheus-compatible metrics, and deliver them to CloudWatch. You don't have to manage, install, patch, or maintain agents, collectors or scrapers for Prometheus metrics. Managed collectors automatically scale to provide highly available, reliable metric collection for your AWS infrastructure.
  - A managed collector creates an Elastic Network Interface (ENI) for each subnet that you specify when you create the scraper. The collector scrapes metrics through these ENIs using OpenTelemetry Protocol (OTLP). It delivers the metrics to your CloudWatch dataset through a VPC endpoint. The scraped data never travels on the public internet. You can query metrics in CloudWatch with PromQL (Prometheus Query Language) for flexible and scalable analytics.

#### 2. Amazon CloudWatch Dashboards

Amazon CloudWatch includes automatic pre-built dashboards and also enables you to create your own dashboards. Dashboards help you to monitor your resources in a single view, even those resources that are spread across different Regions. You can use CloudWatch dashboards to create customized views of the telemetry data for your AWS resources.

- With customizable dashboards, you can create the following :-
  - A single view for selected metrics and alarms to help you assess the health of your resources and applications across one or more Regions. You can select the color used for each metric on each graph, so that you can easily track the same metric across multiple graphs.
  - An operational playbook that provides guidance for team members during operational events about how to respond to specific incidents.
  - A common view of critical resource and application measurements that can be shared by team members for faster communication flow during operational events.

If you have multiple AWS accounts, you can set up CloudWatch cross-account observability and then create rich cross-account dashboards in your monitoring accounts. You can seamlessly search, visualize, and analyze your metrics, logs, and traces without account boundaries.

- With CloudWatch cross-account observability, you can do the following in a dashboard in a monitoring account :-
  - Search, view, and create graphs of metrics that reside in source accounts. A single graph can include metrics from multiple accounts.
  - Create alarms in the monitoring account that watch metrics in source accounts.
  - View the log events from log groups located in source accounts, and run CloudWatch Logs Insights queries of log groups in source accounts. A single CloudWatch Logs Insights query in a monitoring account can query multiple log groups in multiple source accounts at once.
  - View nodes from source accounts in a trace map in X-Ray. You can then filter the map to specific source accounts.

#### 3. Amazon CloudWatch Metrics

Metrics are data about the performance of your systems. Amazon CloudWatch collects metrics through two paths: AWS vended metrics from services such as Amazon EC2, Amazon EBS, and Amazon RDS, and custom metrics that you publish using the OpenTelemetry Protocol (OTLP) or the CloudWatch API.

CloudWatch supports OpenTelemetry as the recommended path for metric ingestion and querying. You can use vendor-agnostic, open-source instrumentation to send metrics to CloudWatch – the same OTel SDKs and collectors that work with Prometheus, Grafana, and other backends work with CloudWatch out of the box.

- With OpenTelemetry metrics in CloudWatch, you get :
  - _No vendor lock-in_ – Instrument once with OTel SDKs, send to CloudWatch or any OTel-compatible backend. Switch destinations with a config change, not a code change.
  - _Open-source native metric names_ – Use community-standard metric names (for example, container_cpu_usage_seconds_total from cAdvisor) instead of proprietary names. Existing PromQL dashboards and runbooks work as-is.
  - _PromQL querying_ – Query with the industry-standard Prometheus Query Language. No proprietary query syntax needed.
  - _High cardinality at low cost_ – Up to 150 labels per data point with per-GB pricing. No penalty for adding pod names, request IDs, or custom tags.
  - _Unified telemetry pipeline_ – The same OTel Collector that collects your metrics can also collect logs and traces, simplifying your observability stack.

#### 4. Profiles in Amazon CloudWatch

A profile is a continuous recording of resource usage at the code level. It samples the call stacks (stack traces) of your running code to show which functions consume CPU, memory, or other resources during execution.

- You send profile data to Amazon CloudWatch Profiles over the OpenTelemetry Protocol (OTLP). OTLP is the same open standard that CloudWatch uses for logs, metrics, and traces. You can send data from an OTLP-compatible profiler in the following ways:
  - Through the CloudWatch agent or an OpenTelemetry Collector
  - Directly to the CloudWatch OTLP endpoint
- A client that sends directly to the endpoint authenticates in one of two ways. It signs each request with AWS Signature Version 4 (SigV4), or it sends a CloudWatch API key as a bearer token in the Authorization: Bearer header.
- You can view the profile data that you send to CloudWatch in an account and Region in the CloudWatch console. If you use CloudWatch Omni, the same data is also available by default in the Omni space for that account and Region.
- To send profile data from your applications, you need a profiler that produces OTLP profile data. You also need a way to send that data to CloudWatch, such as the CloudWatch agent, an OpenTelemetry Collector, or a direct request to the CloudWatch OTLP endpoint.

- In Amazon CloudWatch Profiles, a profile is a collection of samples and associated metadata that shows where your application consumes resources during execution. Each sample records the call stack observed at a point in time, along with the resource value measured at that instant (for example, CPU time or bytes allocated). Aggregated over a time window, these samples form a flame graph that reveals the relative cost of every function in your code.
- _Sampling call stacks_ : A profiler doesn't record every function call. Instead, it records the call stacks of your threads at a fixed interval. A profiler collects samples over a period of time, the aggregation window, before it sends them. Profilers use one of the following sampling techniques :
  - CPU sampling samples threads only while they run on the CPU.
  - Wall-clock sampling (also known as wall) samples every thread at a fixed interval, whether the thread is running or waiting.
- _Aggregating samples_ : Profilers aggregate samples over a period of time, for example 5 minutes, into one profile before they send it to CloudWatch. This period is the aggregation window. You configure the aggregation window in your profiler.
  - When you aggregate more samples into each profile, you send fewer ingestion requests and less data. When you keep samples apart (for example, for each trace, as the ADOT Java agent can), you send more data. There is no charge for CloudWatch Profiles during the preview. The amount of data that you send also affects your ingestion request rate and how long queries take.
- _Profile types_ : The profile types available for your application depend on its language runtime and the profiler that you use. Amazon CloudWatch Profiles supports the following profile types :-
  - **CPU** : Records the stack traces of your code over time, collected with CPU or wall-clock sampling. Use CPU profiles to find the functions behind high processor use or latency.
  - **Heap (memory)** : Records stack traces of code that has allocated memory still in use. Use heap profiles to find memory leaks or unexpectedly large live data sets.
  - **Allocations (memory)** : Records sampled allocation call sites, whether or not the memory was later freed. Use allocation profiles to identify code paths that create high garbage-collection pressure.
- _How profiles complement other signals_ : Each observability signal answers a different question about your system. The following table lists each signal and the question that it answers.
  - Profiles are most useful when you combine them with other signals. For example, when a metric shows a CPU spike, query the profile of that service for the same time range to find the functions that used the CPU. When a trace shows a slow request, look at the profile of the service that served it for the same time range to see which code was running.

| Signal   | Question it answers                                                        |
| -------- | -------------------------------------------------------------------------- |
| Logs     | What discrete events occurred in my system?                                |
| Metrics  | What is the overall state of my system (for example, is CPU usage at 90%)? |
| Traces   | How did a request travel through my distributed system?                    |
| Profiles | Which specific lines of code are consuming resources?                      |

#### 5. Amazon CloudWatch alarms

You can create alarms that watch metrics and send notifications or automatically make changes to the resources you are monitoring when a threshold is breached. For example, you can monitor the CPU usage and disk reads and writes of your Amazon EC2 instances and then use that data to determine whether you should launch additional instances to handle increased load. You can also use this data to stop under-used instances to save money. _You can create both metric and composite alarms in Amazon CloudWatch._

- You can create alarms on Metrics Insights queries that use AWS resource tags to filter and group metrics.
  - A metric alarm watches a single CloudWatch metric or the result of a math expression based on CloudWatch metrics. The alarm performs one or more actions based on the value of the metric or expression relative to a threshold over a number of time periods. The action can be sending a notification to an Amazon SNS topic, performing an Amazon EC2 action or an Amazon EC2 Auto Scaling action, starting an investigation in CloudWatch investigations, or creating an OpsItem or incident in Systems Manager.
  - A PromQL alarm monitors metrics using a Prometheus Query Language (PromQL) instant query on metrics ingested through the CloudWatch OTLP endpoint. The alarm tracks individual breaching time series as contributors and uses duration-based pending and recovery periods to control state transitions.
  - A log alarm monitors the results of a CloudWatch Logs Insights query that runs on a schedule. The alarm evaluates aggregated query results against a threshold using M-out-of-N evaluation on recent query executions. Use log alarms to detect patterns, errors, or threshold breaches directly in your log data without creating metric filters.
  - A composite alarm includes a rule expression that takes into account the alarm states of other alarms that you have created. The composite alarm goes into ALARM state only if all conditions of the rule are met. The alarms specified in a composite alarm's rule expression can include metric alarms and other composite alarms.
    - Using composite alarms can reduce alarm noise. You can create multiple metric alarms, and also create a composite alarm and set up alerts only for the composite alarm. For example, a composite might go into ALARM state only when all of the underlying metric alarms are in ALARM state.
    - Composite alarms can send Amazon SNS notifications when they change state, and can create investigations, Systems Manager OpsItems, or incidents when they go into ALARM state, but can't perform EC2 actions or Auto Scaling actions.
  - You can add alarms to dashboards, so you can monitor and receive alerts about your AWS resources and applications across multiple regions. After you add an alarm to a dashboard, the alarm turns gray when it's in the INSUFFICIENT_DATA state and red when it's in the ALARM state. The alarm is shown with no color when it's in the OK state.
  - An alarm invokes actions only when the alarm changes state. The exception is for alarms with Auto Scaling actions. For Auto Scaling actions, the alarm continues to invoke the action once per minute that the alarm remains in the new state.

- **Common features of CloudWatch alarms** : The following features apply to all CloudWatch alarms,
  - There is no limit to the number of alarms that you can create. To create or update an alarm, you use the CloudWatch console, the PutMetricAlarm or PutLogAlarm API actions, or the corresponding commands in the AWS CLI.
  - Alarm names must contain only UTF-8 characters, and can't contain ASCII control characters
  - You can list any or all of the currently configured alarms, and list any alarms in a particular state by using the CloudWatch console, the DescribeAlarms API action, or the describe-alarms command in the AWS CLI.
  - You can disable and enable alarm actions by using the DisableAlarmActions and EnableAlarmActions API actions, or the disable-alarm-actions and enable-alarm-actions commands in the AWS CLI.
  - You can test an alarm by setting it to any state using the SetAlarmState API action or the set-alarm-state command in the AWS CLI. This temporary state change lasts only until the next alarm comparison occurs.
  - You can create an alarm for a custom metric before you've created that custom metric. For the alarm to be valid, you must include all of the dimensions for the custom metric in addition to the metric namespace and metric name in the alarm definition. To do this, you can use the PutMetricAlarm API action, or the put-metric-alarm command in the AWS CLI.
  - You can view an alarm's history using the CloudWatch console, the DescribeAlarmHistory API action, or the describe-alarm-history command in the AWS CLI. CloudWatch preserves alarm history for 30 days. Each state transition is marked with a unique timestamp. In rare cases, your history might show more than one notification for a state change. The timestamp enables you to confirm unique state changes.
  - You can favorite alarms from the Favorites and recents option in the CloudWatch console navigation pane by hovering over the alarm that you want to favorite and choosing the star symbol next to it.
  - Alarms have an evaluation period quota. The evaluation period is calculated by multiplying the alarm period by the number of evaluation periods used.
    - The maximum evaluation period is seven days for alarms with a period of at least one hour (3600 seconds).
    - The maximum evaluation period is one day for alarms with a shorter period.
    - The maximum evaluation period is one day for alarms that use the custom Lambda data source.

### Application performance monitoring (APM)

With Application Signals you can automatically detect and monitor your applications' key performance indicators like latency, error rates, and request rates without manual instrumentation or code changes. Application Signals also provides curated dashboards so you can begin monitoring with a minimum of setup.

- **Application Signals** : CloudWatch Application Signals helps you monitor and improve application performance on AWS. It automatically collects data from your applications running on services like Amazon EC2, Amazon ECS, and Lambda.
  - You can use CloudWatch Application Signals for the following :-
    - Monitor application health in real time
    - Track performance against business goals
    - View relationships between services and dependencies
    - Quickly identify and resolve performance issues
  - Enable Application Signals to automatically collect metrics and traces from your applications, and display key metrics such as call volume, availability, latency, faults, and errors. Quickly see and triage current operational health, and whether your applications are meeting their longer-term performance goals, without writing custom code or creating dashboards.
  - Create and monitor service-level objectives (SLOs) with Application Signals. Easily create and track status of SLOs related to CloudWatch metrics, including the new standard application metrics that Application Signals collects.
  - See a map of your application topology that Application Signals automatically discovers, that gives you a visual representation of your applications, dependencies, and their connectivity.

CloudWatch Synthetics complements this by enabling you to proactively monitor your endpoints and APIs through configurable scripts called canaries that simulate user behavior and alert you to availability issues or performance degradation before they impact real users. You can also use CloudWatch RUM to gather performance data from real user sessions.

- **Synthetic monitoring (canaries)** : You can use Amazon CloudWatch Synthetics to create canaries, configurable scripts that run on a schedule, to monitor your endpoints and APIs. Canaries follow the same routes and perform the same actions as a customer, which makes it possible for you to continually verify your customer experience even when you don't have any customer traffic on your applications. By using canaries, you can discover issues before your customers do.
  - Canaries are scripts written in Node.js, Python, or Java. They create Lambda functions in your account that use Node.js, Python, or Java as the runtime. Canaries work over both HTTP and HTTPS protocols. Canaries use Lambda layers that contain the CloudWatch Synthetics library. The library includes CloudWatch Synthetics implementations for NodeJS, Python, and Java.
  - Canaries in Node.js and Python runtimes offer programmatic access to headless browsers through Playwright, Puppeteer, or Selenium Webdriver. Multiple browsers are supported, including a headless Google Chrome browser, and Mozilla Firefox.
  - Canaries check the availability and latency of your endpoints and can store load time data and screenshots of the UI. They monitor your REST APIs, URLs, and website content, and they can check for unauthorized changes from phishing, code injection and cross-site scripting.
  - CloudWatch Synthetics is integrated with Application Signals, which can discover and monitor your application services, clients, Synthetics canaries, and service dependencies. Use Application Signals to see a list or visual map of your services, view health metrics based on your service level objectives (SLOs), and drill down to see correlated X-Ray traces for more detailed troubleshooting.
  - You can run a canary once or on a regular schedule. Canaries can run as often as once per minute. You can use both cron and rate expressions to schedule canaries.

Use Service Level Objectives (SLOs) in CloudWatch to define, track, and alert on specific reliability targets for your applications, helping you maintain service quality commitments by setting error budgets and monitoring SLO compliance over time.

### Generative AI Observability

With Amazon CloudWatch, you can observe generative AI workloads, including Amazon Bedrock AgentCore agents, and gain insights into AI performance, health, and accuracy. CloudWatch provides pre-configured views into latency, usage, and errors of your AI workloads, allowing you to detect issues faster in components like models and agents.

End-to-end prompt tracing helps you quickly identify issues in components such as knowledge bases, tools, and models. CloudWatch's AI monitoring capabilities are compatible with popular generative AI orchestration frameworks such as AWS Strands, LangChain, and LangGraph, offering flexibility with your choice of framework.

- CloudWatch generative AI observability enables you to :-
  - Assess AI application quality and accuracy at scale through automated monitoring, reducing manual review requirements by capturing model outputs, response quality metrics, and end-user interactions
  - Monitor model invocations, Agents (managed, self-hosted, and third-party), knowledge bases, guardrails, and tools
  - Progress from agent experimentation to production of innovative generative AI applications while ensuring superior quality, performance, and reliability.
  - Identify source of errors quickly using end-to-end prompt tracing, curated metrics, and logs
  - Troubleshoot issues across your entire generative AI application and underlying infrastructure, leveraging existing CloudWatch observability tools such as Application Signals, Alarms, Dashboards, Sensitive data protection, and Logs Insights
  - Access prompt traces while using Amazon Bedrock, and send structured traces of third-party models to CloudWatch using ADOT SDK.

- CloudWatch generative AI observability provides two pre-built capabilities :-
  - _Model Invocations_ – Detailed metrics dashboard on model usage, token consumption, and a curated invocation logs table to view detailed input and output content of model inferences
  - _Amazon Bedrock AgentCore agents_ – Performance and decision metrics for primitives of Amazon Bedrock AgentCore such as Agents, Memory, Built-in Tools, Gateways, and Identity

- Key metrics available in these dashboards include :- Total and average invocations, Token usage (total, average per query, input, output), Latency (average, P90, P99), Error rates and throttling events, Cost attribution by application, user role, or specific user
- CloudWatch generative AI observability allows you to monitor Model Invocations performance. You can track metrics such as invocation count, token usage, and errors using out-of-box views.

### Collect, store, and query logs

CloudWatch Logs offers a suite of powerful features for comprehensive log management and analysis. Logs ingested from AWS services and custom applications are stored in log groups and streams for easy organization.

Use CloudWatch Logs Insights to perform interactive, fast queries on your log data, with a choice of three query languages including SQL and PPL.

- With CloudWatch Logs Insights, you can interactively search and analyze your log data in Amazon CloudWatch Logs. You can perform queries to help you more efficiently and effectively respond to operational issues. In addition to querying using log groups, you can query using facets, data source, and data type.
- If an issue occurs, you can use CloudWatch Logs Insights to identify potential causes and validate deployed fixes. You are limited to 100 concurrent CloudWatch Logs Insights QL per account, including queries added to dashboards. Additionally, you can run 15 concurrent queries for either OpenSearch Service PPL or OpenSearch Service SQL.

Use log anomaly detection to find unusual patterns in log events in a log group, which can indicate issues. Create metric filters to extract numerical values from logs and generate CloudWatch metrics, which you can use for alerting and dashboards. Set up subscription filters to process and analyze logs in real-time or route them to other services like Amazon S3 or Firehose.

#### Amazon CloudWatch Logs

You can use Amazon CloudWatch Logs to monitor, store, and access your log files from Amazon Elastic Compute Cloud (Amazon EC2) instances, AWS CloudTrail, Route 53, and other sources.

- CloudWatch Logs enables you to centralize the logs from all of your systems, applications, and AWS services that you use, in a single, highly scalable service. You can then easily view them, search them for specific error codes or patterns, filter them based on specific fields, or archive them securely for future analysis. CloudWatch Logs enables you to see all of your logs, regardless of their source, as a single and consistent flow of events ordered by time.
- CloudWatch Logs also supports querying your logs with a powerful query language, auditing and masking sensitive data in logs, and generating metrics from logs using filters or an embedded log format.
- CloudWatch Logs supports two log classes. Log groups in the CloudWatch Logs Standard log class support all CloudWatch Logs features. Log groups in the CloudWatch Logs Essentials log class (formerly Infrequent Access) incur lower ingestion charges and support a subset of the Standard class capabilities.

- **Features of Amazon CloudWatch Logs** :
  - _Two log classes for flexibility_ – CloudWatch Logs offers two log classes so that you can have a cost-effective option for logs that you access infrequently. You also have a full-featured option for logs that require real-time monitoring or other features.
  - _Query your log data_ – You can use CloudWatch Logs Insights to interactively search and analyze your log data. You can perform queries to help you more efficiently and effectively respond to operational issues. CloudWatch Logs Insights includes a purpose-built query language with a few simple but powerful commands. We provide sample queries, command descriptions, query autocompletion, and log field discovery to help you get started. Sample queries are included for several types of AWS service logs.
  - _Create field indexes to make queries more efficient_ – You can create field indexes of fields in your log events. When you then use a field index in a CloudWatch Logs Insights query, the query attempts to skip processing log events that are known to not include the indexed field. This query reduces the scan volume of your queries, making it possible to return results faster.
  - _Detect and debug using Live Tail_ – You can use Live Tail to quickly troubleshoot incidents by viewing a streaming list of new log events as they are ingested. You can view, filter, and highlight ingested logs in near real time, helping you to detect and resolve issues quickly. You can filter the logs based on terms you specify, and also highlight logs that contain specified terms to help you quickly find what you are looking for.
  - _Monitor logs from Amazon EC2 instances_ – You can use CloudWatch Logs to monitor applications and systems using log data. For example, CloudWatch Logs can track the number of errors that occur in your application logs and send you a notification whenever the rate of errors exceeds a threshold you specify.
    - CloudWatch Logs uses your log data for monitoring; so, no code changes are required. For example, you can monitor application logs for specific literal terms (such as "NullReferenceException") or count the number of occurrences of a literal term at a particular position in log data (such as "404" status codes in an Apache access log). When the term you are searching for is found, CloudWatch Logs reports the data to a CloudWatch metric that you specify. Log data is encrypted while in transit and while it is at rest.
  - _Monitor AWS CloudTrail logged events_ – You can create alarms in CloudWatch and receive notifications of particular API activity as captured by CloudTrail and use the notification to perform troubleshooting.
  - _Audit and mask sensitive data_ – If you have sensitive data in your logs, you can help safeguard it with data protection policies. These policies let you audit and mask the sensitive data. If you enable data protection, then by default, sensitive data that matches the data identifiers you select is masked.
  - _Log retention_ – By default, logs are kept indefinitely and never expire. You can adjust the retention policy for each log group, keeping the indefinite retention, or choosing a retention period between 10 years and one day. You can also use account-level retention policies to set the retention period for all log groups in the account, or for log groups whose names start with a prefix that you specify.
  - _Deletion protection_ – A safeguard that prevents accidental deletion of log groups and their log streams. When enabled on a log group, deletion protection blocks all deletion operations until it is explicitly disabled. By default, deletion protection is not enabled. This optional feature helps protect critical operational and compliance data from unintended removal, such as log groups that contain audit data, and production application logs for troubleshooting and analysis.
  - _Archive log data_ – You can use CloudWatch Logs to store your log data in highly durable storage. The CloudWatch Logs agent makes it easy to quickly send both rotated and non-rotated log data off of a host and into the log service. You can then access the raw log data when you need it.
  - _Centralize logs across accounts and regions_ – You can use CloudWatch Logs Centralization to define cross-account and cross-region centralization rules that replicate log data ingested across multi-account and region environments into a central region and account. You can configure a backup region within the central account for increased resiliency, define encryption settings for newly created log groups in the central account, and create metric and subscription filters on log events from specific source accounts and regions with enhanced filtering capabilities.

### Network Monitoring

It describe CloudWatch network and internet monitoring capabilities provided by Performance Monitor, Network Flow Monitor, Internet Monitor, and Network Synthetic Monitor. These services help you to gain operational visibility into the network and internet performance and availability of your applications hosted on AWS.

- Performance Monitor monitors the traffic of the VPCs that you select to determine whether the AWS network is causing issues for your workloads. Performance Monitor measures network degradation across paths between Availability Zones, across Regions, and to AWS services such as Amazon S3 and Amazon DynamoDB. Performance Monitor uses an impact score, a normalized metric from 0 to 100, to help you identify which network paths are experiencing unusual degradation.
- Network Flow Monitor provides near real-time visibility into network performance, such as packet loss and latency, for traffic between Amazon EC2 instances, as well as traffic toward other AWS services, such as Amazon S3 and Amazon DynamoDB.
  - Network Flow Monitor works by using data from lightweight software agents that you install to run on your instances. These fully-managed agents gather performance statistics from TCP connections and send them to the Network Flow Monitor backend.
  - By creating monitors for specific agents and then using Network Flow Monitor dashboards, you can quickly visualize packet loss and latency of your network connections, and use attribution information to determine where to focus your troubleshooting efforts to improve your end users’ experience.
- Internet Monitor uses the connectivity data that AWS captures from its global networking footprint to calculate a baseline of performance and availability for internet-facing traffic. You can see a global view of traffic patterns and health events, and easily drill down into information about events. You can also get alerts for internet health events that affect your application clients.
  - In addition, you can use insights that Internet Monitor provides to explore potential improvements to your client experience, by using Amazon CloudFront or routing through different AWS Regions.
- Network Synthetic Monitor uses fully-managed agents to enable you to track and visualize latency and packet loss for hybrid network connections. To gather measurements and enable Network Synthetic Monitor to create health event alerts for your application, you create probes that are sent from your resources hosted on AWS to on-premises destination IP addresses.
  - You don't need to install additional agents to monitor your network performance. As with Internet Monitor, you can set alerts and thresholds, get information to help you quickly troubleshoot issues, and then take action to improve your end user experience.

### CloudWatch Omni

CloudWatch Omni is an AI-powered observability experience in Amazon CloudWatch for your applications and AI agents, either alone or together. You reach Omni through a dedicated URL for your organization and sign in with the identities you already manage; Omni is accessible outside the AWS Management Console.

- _Your applications and your agents, together_ - Omni is built on OpenTelemetry. Telemetry you already send to CloudWatch appears in Omni with nothing to reconfigure, and any other workload you instrument with OpenTelemetry sends its telemetry to an OpenTelemetry Protocol (OTLP) endpoint. Work in the Omni web UI, or in the IDE extension for VS Code, Kiro, and Cursor while you develop AI agents.
- _Answers before you build a query_ - Without manual configuration, Omni discovers your services and their dependencies from your telemetry and reports the RED metrics (the request rate, errors, and duration) of each one. Ask a question in plain language and Omni writes the query for you, in SQL or PromQL (Prometheus Query Language).
  - The Omni agent is Omni's built-in AI assistant, and it answers those questions from your own telemetry. When an alert fires, you can start an investigation with the AWS DevOps Agent to find the root cause. Alerts reach your team in Slack, or any destination of your choice through Amazon Simple Notification Service (Amazon SNS).
- _Quality signals for agents, alongside the operational ones_ - Omni scores your agents' responses with evaluators — continuously in production, and on demand against a dataset. This catches failures that error rates do not show: an agent can return a well-formed response that is wrong. The scores appear alongside latency, errors, and token usage on the same trace. You can bring your own evaluators, including custom criteria scored by a judge model.

- **How CloudWatch Omni is organized** : Three concepts determine where your telemetry lives and who can reach it.
  - Domain — your organization's entry point. You choose a domain name during setup, and that name becomes your team's sign-in URL, in the format "https://<domain-name>.cloudwatch-omni.global.app.aws". Record your domain name and its URL — the name is what identifies your domain when you sign in. Your identity provider connects at the domain, not per space.
  - Space — where you work. A space gives you access to telemetry from the account and Region in which the space is hosted, and controls who can see it. Because a space maps to one account and Region, that boundary is what separates spaces, rather than a filter applied when you query. You create a space inside your domain, and one domain can contain multiple spaces.
  - CloudWatch Dataset — how Omni brings your telemetry together. A Dataset makes your logs, metrics, and traces queryable and correlated across signals in one place. You continue to manage ingestion and storage through existing CloudWatch endpoints and resources (for example, log groups). Enabling Omni creates one Dataset for your space.

  ![CLoudWatchOmni](https://docs.aws.amazon.com/images/AmazonCloudWatch/latest/monitoring/images/omni-concepts-domain-space-dataset-reskin.png)

---

### Amazon EventBridge

Amazon EventBridge is a serverless service that uses events to connect application components together, making it easier for you to build scalable event-driven applications. Event-driven architecture is a style of building loosely-coupled software systems that work together by emitting and responding to events. Event-driven architecture can help you boost agility and build reliable, scalable applications.

It is a serverless event bus service that ingests, filters, transforms, and routes events between AWS services, custom applications, and third-party SaaS tools. It helps you build loosely coupled, event-driven architectures without managing servers.

- EventBridge includes two ways to process and deliver events: event buses and pipes.
  - Event buses are routers that receive events and delivers them to zero or more targets. Use EventBridge to route events from sources such as home-grown applications, AWS services, and third-party software to consumer applications across your organization. They are well-suited for routing events from many sources to many targets, with optional transformation of events prior to delivery to a target.
  - EventBridge offers two event buses. The _Custom Event Bus_ routes events to subscribers that you create, retains events for a period that you set, and supports ordered delivery, replay, and non-JSON payloads. _Custom Event Bus - Classic_ routes events using rules and targets that you write. For new applications, start with the Custom Event Bus.
- EventBridge Pipes is intended for point-to-point integrations; each pipe receives events from a single source for processing and delivery to a single target. Pipes also include support for advanced transformations and enrichment of events prior to delivery to a target.
- Pipes and event buses are often used together. A common use case is to create a pipe with an event bus as its target; the pipe sends events to the event bus, which then sends those events on to multiple targets. For example, you could create a pipe with a DynamoDB stream for a source, and an event bus as the target. The pipe receives events from the DynamoDB stream and sends them to the event bus, which then sends them on to multiple targets according to the rules you've specified on the event bus.
- In addition, EventBridge provides _EventBridge Scheduler_, a serverless scheduler that allows you to create, run, and manage tasks from one central, managed service. With EventBridge Scheduler, you can create schedules using cron and rate expressions for recurring patterns, or configure one-time invocations. You can set up flexible time windows for delivery, define retry limits, and set the maximum retention time for failed API invocations.

  ![AWSEventBridge](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/service_eventbridge_conceptual.svg)

- **Event Buses** : A Classic event bus is a router that receives events and delivers them to zero or more destinations, or targets. Use an event bus when you need to route events from many sources to many targets, with optional transformation of events prior to delivery to a target.
  - Your account includes a default event bus that automatically receives events from AWS services. You can also :
    - Create additional event buses, called custom event buses, and specify which events they receive.
    - Create partner event buses, which receive events from SaaS partners.
  - Common use cases for event buses include :-
    - Using an event bus as a broker between different workloads, services, or systems.
    - Using multiple event buses in your applications to divide up the event traffic. For example, creating a bus to process events containing personal identification information (PII), and another bus for events that don't.
    - Aggregating events by sending events from multiple event buses to a centralized event bus. This centralized bus can be in the same account as the other buses, but can also be in a different account or Region.

  ![AWSEventBus](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/bus-overview-types_eventbridge_conceptual.svg)

- **Events** : At its simplest, an EventBridge event is a JSON object sent to an event bus or pipe. In the context of event-driven architecture (EDA), an event often represents an indicator of a change in a resource or environment.
- **Event sources** : EventBridge can receive events from event sources including - AWS services, Custom applications, Software as a service (SaaS) partners
- **Rules** : A rule receives incoming events and sends them as appropriate to targets for processing. You can specify how each rule invokes their target(s) based on either :-
  - An event pattern, which contains one or more filters to match events. Event patterns can include filters that match on :-
    - _Event metadata_ – Data about the event, such as the event source, or the account or Region in which the event originated.
    - _Event data_ – The properties of the event itself. These properties vary according to event.
    - _Event content_ – The actual property values of the event data.
  - A schedule to invoke the target(s) at regular intervals.
  - Each rule is defined for a specific event bus, and only apply to events on that event bus.
  - A single rule can send an event to up to five targets.
  - By default, you can configure up to 300 rules per event bus.
  - You can customize how events are received in your account by creating event buses with different permissions for different services.
- **Targets** : A target is a resource or endpoint to which EventBridge sends an event when the event matches the event pattern defined for a rule. A target can receive multiple events from multiple event buses.

#### Amazon EventBridge event bus (Custom)

The EventBridge Custom Event Bus is an event bus that routes events to subscribers and retains them for a period that you choose. Producers publish events to the bus. Consumers create subscribers on the bus. Each subscriber filters the events, optionally transforms them, and delivers each matching event to one target. Because the bus retains events, a subscriber can deliver events in order, start from a point in the past, and pause and resume without losing events.

It is a serverless event bus that one team runs and many teams and accounts use. You publish events to it with PutEvents or PutRawEvents. It routes each event to the subscribers whose filters match it, and it keeps a copy of every event for a retention period that you set on the bus. You share the bus with other accounts through AWS Resource Access Manager (AWS RAM), and each of those accounts attaches its own subscribers. The bus owner writes no routing on their behalf.

- **Key features** :
  - Cross-account sharing through AWS RAM, with four managed permissions that let a consumer account publish, subscribe, attach event sources, or all three.
  - Retention of every event for 1 to 365 days, set on the bus.
  - Ordered (FIFO) delivery within an event group, per subscriber.
  - A starting position for each subscriber, so a new subscriber can read retained events and a paused subscriber can resume without loss.
  - Deduplication at publish time, by content or by a key that you supply, within a 5-minute window.
  - PutRawEvents for JSON, Avro, Protobuf, or raw bytes, with schema registry deserialization for filtering.
  - Universal targets that call any state-changing AWS API action directly, alongside the bespoke targets.
  - Webhook Events, to receive events from an external system over HTTPS without running or operating an endpoint.

- **Resources** : You work with three resources :-
  - _Event bus_ : The event bus receives the events you publish with PutEvents or PutRawEvents, routes them to subscribers, and retains them. You set the retention period, an optional AWS KMS key, and optional cross-account sharing on the bus. For the states a bus moves through, see Bus states and what each allows.
  - _Subscriber_ : A subscriber names the events you want, with filters, and the one target that receives them. You create it with CreateSubscriber. It watches one bus, keeps the events that match its filters, optionally transforms each one, and delivers it to exactly one target. To send an event to several targets, create one subscriber for each target.
  - _Event source_ : An event source ingests events onto a bus from an origin you do not produce yourself: an AWS service, a software-as-a-service (SaaS) partner, or an external system that sends events over HTTPS (a webhook event source). You create it with CreateEventSource, naming the destination bus (and, for an AWS service or partner source, the origin), and EventBridge moves the events for you.

- The bus routes each event to matching subscribers as it arrives. The bus also retains the event for the number of days that you configure. Retention makes two capabilities possible.
  - A subscriber can start from a point in the past. That is how you replay retained events, and how a subscriber that you create today reads events that were published yesterday.
  - A subscriber can pause and later resume without losing events.

- **Use cases** :
  - A platform team runs one orders bus and shares it with the accounts of the fulfillment, billing, and analytics teams. Each team attaches its own subscribers; the platform team never edits routing for them.
  - A payments service publishes with an EventGroupId per account number and a FIFO subscriber delivers each account's events to a queue in order.
  - A new analytics consumer is created with a starting position 30 days back and reads a month of retained events before it catches up to live traffic.

#### Amazon EventBridge event bus (default and Classic)

A Classic event bus is a router that receives events and delivers them to zero or more destinations, or targets. Classic event buses are well-suited for routing events from many sources to many targets, with optional transformation of events prior to delivery to a target.

![AWSEventBridgeClassic](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/bus_eventbridge_conceptual.svg)

Rules associated with the event bus evaluate events as they arrive. Each rule checks whether an event matches the rule's pattern. If the event does match, EventBridge sends the event. You associate a rule with a specific event bus, so the rule only applies to events received by that event bus.

- **How event buses work in EventBridge** : Event buses enable you to route events from multiple sources to multiple destinations, or targets. At a high level, here's how it works :-
  - An event source, which can be an AWS service, your own custom application, or a SaaS provider, sends an event to an event bus.
  - EventBridge then evaluates the event against each rule defined for that event bus.
    - For each event that matches a rule, EventBridge then sends the event to the targets specified for that rule. Optionally, as part of the rule, you can also specify how EventBridge should transform the event prior to sending it to the target(s).
    - An event might match multiple rules, and each rule can specify up to five targets. (An event may not match any rules, in which case EventBridge takes no action.)

  ![AWSEventBuses](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/bus-overview_eventbridge_conceptual.svg)

#### Amazon EventBridge Pipes

Amazon EventBridge Pipes connects sources to targets. Pipes are intended for point-to-point integrations between supported sources and targets, with support for advanced transformations and enrichment. It reduces the need for specialized knowledge and integration code when developing event-driven architectures, fostering consistency across your company’s applications. To set up a pipe, you choose the source, add optional filtering, define optional enrichment, and choose the target for the event data.

- **How EventBridge Pipes work** : At a high level, here's how EventBridge Pipes works :-
  - You create a pipe in your account. This includes -
    - Specifying one of the supported event sources from which you want your pipe to receive events.
    - Optionally, configuring a filter so that the pipe only processes a subset of the events it receives from the source.
    - Optionally, configuring an enrichment step that enhances the event data before sending it to the target.
    - Specifying one of the supported targets to which you want your pipe to send events.
  - The event source begins sending events to the pipe, and the pipe processes the event before sending it to the target.
    - If you have configured a filter, the pipe evaluates the event and only sends it to the target if it matches that filter. You are only charged for those events that match the filter.
    - If you have configured an enrichment, the pipe performs that enrichment on the event before sending it to the target.
    - If the events are batched, the enrichment maintains the ordering of the events in the batch.

  ![AWSEventBridgePipes](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/pipes-overview_eventbridge_architectural.svg)

- **Key concepts of EventBridge Pipes** :
  - _Pipe_ : A pipe routes events from a single source to a single target. The pipe also includes the ability to filter for specific events, and to perform enrichments on the event data before it is sent to the target.
  - _Source_ : EventBridge Pipes receives event data from a variety of sources, applies optional filters and enrichment to that data, and sends it to a target. If a source enforces order to the events sent to pipes, that order is maintained throughout the entire process to the target.
  - _Filters_ : A pipe can filter a given source’s events and then process only a subset of those events. To configure filtering on a pipe, you define an event pattern the pipe uses to determine which events to send to the target. You are only charged for those events that match the filter.
  - _Enrichment_ : With the enrichment step of EventBridge Pipes, you can enhance the data from the source before sending it to the target. For example, you might receive Ticket created events that don’t include the full ticket data. Using enrichment, you can have a Lambda function call the get-ticket API for the full ticket details. The pipe can then send that information to a target.
  - _Target_ : After the event data has been filtered and enriched, you can send it to a specific target, such as an Amazon Kinesis stream or an Amazon CloudWatch log group.
    - You can transform the data after it’s enhanced and before it’s sent by the pipe to the target.
    - Multiple pipes, each with a different source, can send events to the same target.
  - You can also use pipes and event buses together to send events to multiple targets. A common use case is to create a pipe with an event bus as its target; the pipe sends events to the event bus, which then sends those events on to multiple targets.
  - For example, you could create a pipe with a DynamoDB stream for a source, and an event bus as the target. The pipe receives events from the DynamoDB stream and sends them to the event bus, which then sends them on to multiple targets according to the rules you've specified on the event bus.

#### Amazon EventBridge Scheduler

Amazon EventBridge Scheduler is a serverless scheduler that allows you to create, run, and manage tasks from one central, managed service. With EventBridge Scheduler, you can create schedules using cron and rate expressions for recurring patterns, or configure one-time invocations. You can set up flexible time windows for delivery, define retry limits, and set the maximum retention time for failed API invocations.

![AWSEventBridgeScheduler](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/schedule-types_eventbridge_conceptual.svg)

When you create a new schedule, EventBridge Scheduler must have permission to invoke its target API operation on your behalf. You grant these permissions to EventBridge Scheduler using an execution role. The permission policy you attach to your schedule's execution role defines the required permissions. These permissions depend on the target API you want EventBridge Scheduler to invoke.

#### Amazon EventBridge schemas

A schema defines the structure of events that are sent to EventBridge. EventBridge provides schemas for all events that are generated by AWS services. You can also create or upload custom schemas or infer schemas directly from events on an event bus. Once you have a schema for an event, you can download code bindings for popular programming languages and speed up development. You can work with code bindings for schemas and manage schemas from the EventBridge console, by using the API, or directly in your IDE by using the AWS toolkits. To build serverless apps that use events, use AWS Serverless Application Model.

#### Amazon EventBridge event patterns

Chances are you won't want to process every single event that gets delivered to a given event bus or pipe. Rather, you'll likely want to select a subset of all the events delivered, based on the source of the event, the event type, and/or attributes of those events.

To specify which events to send to a target, you create an event pattern. An event pattern defines the data EventBridge uses to determine whether to send the event to the target. If the event pattern matches the event, EventBridge sends the event to the target. Event patterns have the same structure as the events they match. An event pattern either matches an event or it doesn't.

- **Event patterns for event buses** : For event buses, you can specify an event pattern for each rule you create for the bus. In this way, you can select which events to send to specific targets. Event patterns for event buses can match against the event source, event metadata, and/or event detail values.

  ![AWSEventPatternsForBuses](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/event-pattern-bus_eventbridge_architecture.svg)

- **Event patterns for EventBridge Pipes** : For EventBridge Pipes, you can specify event patterns to filter the events from the pipe source that you want delivered to the pipe target. Since each pipe has a single event source, event patterns for pipes can match against event metadata and/or detail values.

  ![AWSEventPatternsForPipes](https://docs.aws.amazon.com/images/eventbridge/latest/userguide/images/event-pattern-pipes_eventbridge_architecture.svg)

---

#### AWS CloudTrail

AWS CloudTrail is an AWS service that helps you enable operational and risk auditing, governance, and compliance of your AWS account. Actions taken by a user, role, or an AWS service are recorded as events in CloudTrail. Events include actions taken in the AWS Management Console, AWS Command Line Interface, and AWS SDKs and APIs.

- CloudTrail provides three ways to record events :
  - _Event history_ – The Event history provides a viewable, searchable, downloadable, and immutable record of the past 90 days of management events in an AWS Region. You can search events by filtering on a single attribute. You automatically have access to the Event history when you create your account. There are no CloudTrail charges for viewing the Event history.
  - _CloudTrail Lake_ – AWS CloudTrail Lake is a managed data lake for capturing, storing, accessing, and analyzing user and API activity on AWS for audit and security purposes. CloudTrail Lake converts existing events in row-based JSON format to Apache ORC format.
    - ORC is a columnar storage format that is optimized for fast retrieval of data. Events are aggregated into event data stores, which are immutable collections of events based on criteria that you select by applying advanced event selectors. You can keep the event data in an event data store for up to 3,653 days (about 10 years) if you choose the One-year extendable retention pricing option, or up to 2,557 days (about 7 years) if you choose the Seven-year retention pricing option.
    - You can create an event data store for a single AWS account or for multiple AWS accounts by using AWS Organizations. You can import any existing CloudTrail logs from your S3 buckets into an existing or new event data store. You can also visualize top CloudTrail event trends with Lake dashboards.
  - _Trails_ – Trails capture a record of AWS activities, delivering and storing these events in an Amazon S3 bucket, with optional delivery to CloudWatch Logs and Amazon EventBridge. You can input these events into your security monitoring solutions. You can also use your own third-party solutions or solutions such as Amazon Athena to search and analyze your CloudTrail logs. You can create trails for a single AWS account or for multiple AWS accounts by using AWS Organizations.

---

#### AWS Health Dashboard

The AWS Health Dashboard shows the current and historical operational status of AWS services across regions, along with personalized alerts and scheduled maintenance for your AWS account or organization.

AWS Health is the authoritative data source for events and changes affecting your AWS cloud resources. Through a centralized view across your organization, AWS Health integrates with 200+ AWS services to aggregate important information in a timely manner. AWS Health notifies you about service events, planned changes, and other account matters to help you manage your resources and take actions where necessary.

- The CID Health Events Dashboard uses data collected from AWS Health Organizational View API and creates a variety of visualizations for your past, current, and upcoming AWS Health events. The dashboard’s charts allow you to analyze individual or multiple events to raise awareness and facilitate your operational planning. Some of the features of this dashboard include :-
  - Drill down from summary views to granular details - See the most impactful events and drill down to lists of affected resources
  - Deprecating versions tracking - Analyze and plan for deprecating versions of different AWS services, such as RDS and Lambda
  - Upcoming event timeline - See the scope and dates of future events to facilitate operational planning
  - Consolidation - Centralized view of all accounts in an organization or across multiple payer accounts

- Some key features :
  - _Service health_ : Displays global or regional operational status and incident history for AWS services.
  - _Account health (Personal Health Dashboard)_ : Highlights events, affected resources, and remediation steps specific to your AWS account.
  - _Organizational view_ : Aggregates health events across accounts managed in AWS Organizations.

**Architecture of AWS Health Dashboard**

![AWSHealthDashboard](https://docs.aws.amazon.com/images/guidance/latest/cloud-intelligence-dashboards/images/aws-health-archi.png)

- The Data Collection Stack provides an Amazon Lambda function that assumes a role in one or multiple Management accounts to retrieve daily the AWS Health Data and store it on Amazon S3. The Lambda only pulls data that has been updated since the last retrieval. The stack also provides AWS Glue Tables to query collected data.
- Cloud Intelligence Dashboards provide Amazon Athena views for querying data directly from the S3 bucket using an AWS Glue tables and Amazon Quick Sight Datasets and Dashboards, allowing Operations Teams to access AWS Health data. Access can be secured through AWS IAM, IIC (SSO), and optional Row Level Security.

**Demo Dashboard**

![DemoDashboard](https://docs.aws.amazon.com/images/guidance/latest/cloud-intelligence-dashboards/images/he_dashboard.png)

---
