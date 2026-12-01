## AWS Application Integration Services

- Cloud integration in AWS connects applications, APIs, events, workflows, and data sources across AWS services, on-premises systems, and third-party SaaS platforms. It decouples components so systems can communicate reliably, scale independently, and stay secure.
- Application integration is a suite of services that enables communication between decoupled components within microservices, distributed systems, and serverless applications. Amazon Web Services (AWS) offers more than half a dozen application integration services to support a diverse set of workloads running in the cloud.
- Choosing an integration service that is the best fit for your organization and workloads can become difficult. This decision guide will help you ask the right questions to discover your requirements and provides clear guidance on how to evaluate and choose the right integration services for your workloads.
- Managed integration services reduce infrastructure work. You can compare the operating models to understand which responsibilities remain with your team :
  - _Serverless services_ : With EventBridge, Amazon SNS, Amazon SQS, Step Functions, and Amazon Data Firehose, AWS manages the underlying infrastructure. You configure the services and your applications.
  - _Fully managed services with capacity settings_ : Amazon Kinesis Data Streams and Amazon Managed Service for Apache Flink run on infrastructure operated by AWS. You choose capacity or processing parallelism (the number of tasks running at once).
  - _Managed open source services_ : Amazon MQ, Amazon MWAA, and Amazon Managed Streaming for Apache Kafka run ActiveMQ or RabbitMQ, Apache Airflow, and Apache Kafka, respectively. AWS operates the infrastructure. You choose capacity settings and supported software versions for provisioned resources.
  - _Self-managed brokers on Amazon EC2_ : You can run Apache Kafka, RabbitMQ, or ActiveMQ on Amazon EC2. You install, scale, patch, and secure both the brokers and their servers.

The following diagram shows these four operating models from left to right, in order of increasing operational responsibility for your team. The double-headed arrow represents a comparison, not message flow.

![AWSIntegration](https://docs.aws.amazon.com/images/decision-guides/latest/decision-guides/images/operational-responsibility.png)

- **Common Integration Patterns** :
  - _Synchronous APIs_ : Clients call APIs over HTTP/GraphQL via API Gateway or AppSync when an immediate response is required.
  - _Asynchronous Messaging & Events_ : Producers publish events or queue messages (EventBridge, SNS, SQS) so consumers process work independently and handle traffic spikes or retries gracefully.
  - _Orchestration_ : Step Functions or MWAA sequences tasks, handles branching logic, and manages retries across distributed services.
  - _Batch & Streaming Data Pipelines_ : AppFlow, Glue, Kinesis, or MSK ingest and transform operational or SaaS data for analytics and storage

- **Core AWS Integration Services** :
  - _APIs_ : Amazon API Gateway creates, publishes, and secures REST, HTTP, and WebSocket APIs; AWS AppSync manages GraphQL and real-time APIs across data sources.
  - _Event-Driven & Messaging_ : Amazon EventBridge routes events between AWS services, custom apps, and SaaS tools; Amazon SQS provides durable message queues to decouple and buffer workloads; Amazon SNS delivers pub/sub messaging and notifications; Amazon MQ supports managed ActiveMQ and RabbitMQ brokers.
  - _Workflows_ : AWS Step Functions coordinates multi-step serverless workflows and state machines; Amazon MWAA runs managed Apache Airflow pipelines.
  - _Data & SaaS Integration_ : Amazon AppFlow moves data between SaaS applications and AWS without code; AWS Glue handles ETL/ELT discovery, cataloging, and transformation; Amazon Kinesis and Amazon MSK process real-time data streams.
  - _File & Transfer_ : AWS Transfer Family (SFTP, FTPS, FTP, AS2) and AWS DataSync move files and datasets into or out of AWS

| Service type | When would you use it?                                                                                                                                                                                                                                                                                                                        | What is it optimized for?                                                                                                              | Associated services                                                                                    |
| ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| Events       | Use when you need to decouple publishers and subscribers and send events to multiple subscribers simultaneously                                                                                                                                                                                                                               | Optimized for asynchronous event routing and delivery between loosely coupled publishers and subscribers                               | Amazon EventBridge, Amazon SNS                                                                         |
| Messaging    | Use when you need either pub/sub messaging to broadcast messages to multiple recipients simultaneously, or point-to-point messaging when you need reliable and asynchronous communication between components                                                                                                                                  | Optimized for high-throughput, scalable, and reliable asynchronous pub/sub and point-to-point messaging between distributed components | Amazon SNS, Amazon SQS, Amazon MQ, Amazon EventBridge                                                  |
| Streaming    | Use streaming services such as Amazon Kinesis Data Streams and Amazon Managed Streaming for Apache Kafka (MSK) in scenarios that involve handling and processing real-time streaming data                                                                                                                                                     | Optimized for streaming ingestion, replay, delivery, and processing of streaming data                                                  | Amazon Kinesis Data Streams, Amazon MSK, Amazon Data Firehose, Amazon Managed Service for Apache Flink |
| Workflows    | Use when you need to design, coordinate, and manage workflows or sequences of tasks in an organized and scalable manner                                                                                                                                                                                                                       | Optimized for coordinating dependent tasks, parallel steps, and conditional branches, with error handling and retries                  | AWS Step Functions, Amazon MWAA                                                                        |
| Scheduling   | Use scheduling when you need work to happen at a specific time for each customer, order, or account, such as an abandoned-cart reminder, a billing notice, or a deposit hold release. Create one-time or recurring schedules in each customer's time zone, scale to billions of them, and delete a schedule when the underlying state changes | Optimized for time-based tasks with retry controls and integration with AWS services                                                   | Amazon EventBridge Scheduler                                                                           |

---

#### Amazon SQS (Simple Queue Service)

Amazon Simple Queue Service (SQS) is a fully managed message queuing service that lets distributed software components send, store, and receive messages asynchronously without losing data. It decouples microservices, serverless functions, and background workers so they can scale independently.

Amazon Simple Queue Service (Amazon SQS) offers a secure, durable, and available hosted queue that lets you integrate and decouple distributed software systems and components. Amazon SQS offers common constructs such as dead-letter queues and cost allocation tags. It provides a generic web services API that you can access using any programming language that the AWS SDK supports.

- **Benefits of using Amazon SQS** :
  - _Security_ – You control who can send messages to and receive messages from an Amazon SQS queue. You can choose to transmit sensitive data by protecting the contents of messages in queues by using default Amazon SQS managed server-side encryption (SSE), or by using custom SSE keys managed in AWS Key Management Service (AWS KMS).
  - _Durability_ – For the safety of your messages, Amazon SQS stores them on multiple servers. Standard queues support at-least-once message delivery, and FIFO queues support exactly-once message processing and high-throughput mode.
  - _Availability_ – Amazon SQS uses redundant infrastructure to provide highly-concurrent access to messages and high availability for producing and consuming messages.
  - _Scalability_ – Amazon SQS can process each buffered request independently, scaling transparently to handle any load increases or spikes without any provisioning instructions.
  - _Reliability_ – Amazon SQS locks your messages during processing, so that multiple producers can send and multiple consumers can receive messages at the same time.
  - _Customization_ – Your queues don't have to be exactly alike—for example, you can set a default delay on a queue. You can store the contents of messages larger than 1 MiB using Amazon Simple Storage Service (Amazon S3) or Amazon DynamoDB, with Amazon SQS holding a pointer to the Amazon S3 object, or you can split a large message into smaller messages.

- **Queue Types** :
  - _Standard Queues_ : Offer nearly unlimited throughput, best-effort message ordering, and at-least-once delivery.
  - _FIFO (First-In-First-Out) Queues_ : Preserve strict message order within message groups and provide deduplication (exactly-once processing). They support high throughput (up to 300 messages/second, or 3,000/second with batching, and up to 30,000 TPS in high-throughput mode).

- **Basic Amazon SQS architecture** : This section describes the components of a distributed messaging system and explains the lifecycle of an Amazon SQS message.
  - _Distributed queues_ : There are three main parts in a distributed messaging system: the components of your distributed system, your queue (distributed on Amazon SQS servers), and the messages in the queue.
    - In the following scenario, your system has several producers (components that send messages to the queue) and consumers (components that receive messages from the queue). The queue (which holds messages A through E) redundantly stores the messages across multiple Amazon SQS servers.

  ![AmazonSQSDistributedQueues](https://docs.aws.amazon.com/images/AWSSimpleQueueService/latest/SQSDeveloperGuide/images/ArchOverview.png)

- **Message lifecycle** : The following scenario describes the lifecycle of an Amazon SQS message in a queue, from creation to deletion.
  - A producer (Component 1) sends message A to a queue, and the message is distributed across the Amazon SQS servers redundantly.
  - When a consumer (Component 2) is ready to process messages, it consumes messages from the queue, and message A is returned. While message A is being processed, it remains in the queue and isn't returned to subsequent receive requests for the duration of the visibility timeout.
  - The consumer (Component 2) deletes message A from the queue to prevent the message from being received and processed again when the visibility timeout expires.

  ![AmazonSQSLifecycle](https://docs.aws.amazon.com/images/AWSSimpleQueueService/latest/SQSDeveloperGuide/images/sqs-message-lifecycle-diagram.png)

> Amazon SQS automatically deletes messages that have been in a queue for more than the maximum message retention period. The default message retention period is 4 days. However, you can set the message retention period to a value from 60 seconds to 1,209,600 seconds (14 days) using the SetQueueAttributes action.

- **Key Mechanics & Features** :
  - _Message Lifecycle_ : Producers send messages to a queue. Consumers poll the queue, process a message, and explicitly delete it. Messages remain in the queue for a retention period (default 4 days; configurable from 60 seconds to 14 days).
  - _Visibility Timeout_ : When a consumer retrieves a message, SQS hides it from other consumers for a set window. If the consumer fails before deleting it, the message reappears for another consumer.
  - _Dead-Letter Queues (DLQ)_ : Route messages that fail processing after a set number of attempts to a separate queue for debugging and isolation.
  - _Polling & Batching_ : Supports long polling (up to 20 seconds) to reduce empty responses and batch operations (up to 10 messages per request) to lower costs.
  - _Payload Limits & Security_ : Standard message payloads support up to 256 KB (or 1 MiB in newer configurations/extended patterns via S3/DynamoDB for larger payloads). Includes IAM access control and encryption at rest (SSE-SQS or AWS KMS) and in transit.

---

#### Amazon SNS (Simple Notification Service )

Amazon Simple Notification Service (Amazon SNS) is a fully managed service that provides message delivery from publishers (producers) to subscribers (consumers). Publishers communicate asynchronously with subscribers by sending messages to a topic, which is a logical access point and communication channel.

- **How it works** : In SNS, publishers send messages to a topic, which acts as a communication channel. The topic acts as a logical access point, ensuring messages are delivered to multiple subscribers across different platforms.
  - Subscribers to an SNS topic can receive messages through different endpoints, depending on their use case, such as: Amazon SQS, Lambda, HTTP(S) endpoints, Email, Mobile push notifications, Mobile text messages (SMS), Amazon Data Firehose, Service providers (For example, Datadog, MongoDB, Splunk).

  ![AmazonSNSDeliveryProtocols](https://docs.aws.amazon.com/images/sns/latest/dg/images/sns-delivery-protocols.png)

SNS supports both Application-to-Application (A2A) and Application-to-Person (A2P) messaging, giving flexibility to send messages between different applications or directly to mobile phones, email addresses, and more. A2A supports Amazon SQS queues, AWS Lambda functions, and HTTP/HTTPS endpoints and A2P supports SMS text messages, email (and JSON email), and mobile push notifications (such as APNs and Firebase).

Topics: Publishers send messages to a named topic, which acts as a communication channel. SNS has different topic types such as, _Standard topics_ that offer high throughput and best-effort ordering, while _FIFO (First-In-First-Out) topics_ preserve strict message order and support deduplication.

- **Common Amazon SNS scenarios** : Following are some common Amazon SNS scenarios to implement scalable, event-driven architectures and ensure reliable, real-time communication between applications and users.
  - _Application integration_ :- The Fanout scenario is when a message published to an SNS topic is replicated and pushed to multiple endpoints, such as Firehose delivery streams, Amazon SQS queues, HTTP(S) endpoints, and Lambda functions. This allows for parallel asynchronous processing.
    - For example, you can develop an application that publishes a message to an SNS topic whenever an order is placed for a product. Then, SQS queues that are subscribed to the SNS topic receive identical notifications for the new order. An Amazon Elastic Compute Cloud (Amazon EC2) server instance attached to one of the SQS queues can handle the processing or fulfillment of the order. And you can attach another Amazon EC2 server instance to a data warehouse for analysis of all orders received.

    ![AmazonSNSApplicationIntegration](https://docs.aws.amazon.com/images/sns/latest/dg/images/sns-fanout.png)

  - _Application alerts_ : Application and system alerts are notifications that are triggered by predefined thresholds. Amazon SNS can send these notifications to specified users through SMS and email. For example, you can receive immediate notification when an event occurs, such as a specific change to your Amazon EC2 Auto Scaling group, a new file uploaded to an Amazon S3 bucket, or a metric threshold breached in Amazon CloudWatch.
  - _User notifications_ : Amazon SNS can send push email messages and text messages (SMS messages) to individuals or groups. For example, you could send e-commerce order confirmations as user notifications.
  - _Mobile push notifications_ : Mobile push notifications enable you to send messages directly to mobile apps. For example, you can use Amazon SNS to send update notifications to an app. The notification message can include a link to download and install the update.

- **Features and capabilities** : Amazon SNS offers a comprehensive set of features designed to enhance messaging between applications and users. These features enable seamless communication, secure message delivery, and robust message management, ensuring high availability, durability, and flexibility for a wide range of messaging use cases.
  - _Application-to-application messaging_ : Application-to-application messaging supports subscribers such as delivery streams, Lambda functions, Amazon SQS queues, HTTP/S endpoints, and AWS Event Fork Pipelines. This allows for efficient message delivery in event-driven architectures.
    - Amazon SNS simplifies application-to-application (A2A) messaging by separating publishers from subscribers, which supports microservices, distributed systems, and serverless applications. Messages are sent to Amazon SNS topics, where they can be filtered and delivered to subscribers like Lambda, Amazon SQS, or HTTP endpoints. If delivery fails, the messages are stored in a dead-letter queue for further analysis or reprocessing.

    ![ApplicationToApplicationMsg](https://docs.aws.amazon.com/images/sns/latest/dg/images/sns-a2a-overview.png)

  - _Application-to-person notifications_ : Application-to-person notifications provide user notifications to subscribers such as mobile applications, mobile phone numbers, and email addresses.
    - Amazon SNS application-to-person (A2P) messaging delivers notifications and alerts directly to your customers' mobile devices through SMS (Short Message Service). You can send push notifications to mobile apps, text messages to mobile phone numbers, and plain-text emails to email addresses. You can also use topics to reach multiple recipients at once, or publish directly to individual mobile endpoints for personalized communication.

    ![ApplicationToPersonMsg](https://docs.aws.amazon.com/images/sns/latest/dg/images/sns-a2p-overview.png)

  - _Standard and FIFO topics_ : FIFO topics ensure strict message ordering, message grouping, and deduplication, allowing FIFO and standard queues to subscribe for message processing. Standard topics are used when message ordering and possible duplication are not critical, supporting all delivery protocols for broader use cases.
  - _Message durability_ : Amazon SNS uses a number of strategies that work together to provide message durability :-
    - Published messages are stored across multiple, geographically separated servers and data centers.
    - If a subscribed endpoint isn't available, Amazon SNS runs a delivery retry policy. Amazon SNS defines a delivery policy for each delivery protocol. The delivery policy defines how Amazon SNS retries the delivery of messages when server-side errors occur (when the system that hosts the subscribed endpoint becomes unavailable). When the delivery policy is exhausted, Amazon SNS stops retrying the delivery and discards the message—unless a dead-letter queue is attached to the subscription.
    - To preserve any messages that aren't delivered before the delivery retry policy ends, you can create a dead-letter queue. A dead-letter queue is an Amazon SQS queue that an Amazon SNS subscription can target for messages that can't be delivered to subscribers successfully. Messages that can't be delivered due to client errors or server errors are held in the dead-letter queue for further analysis or reprocessing.
  - _Message archiving, replay, and analytics_ : You can archive messages with Amazon SNS in multiple ways including subscribing Firehose delivery streams to SNS topics, which allows you to send notifications to analytics endpoints such as Amazon Simple Storage Service (Amazon S3) buckets, Amazon Redshift tables, and more. Additionally, Amazon SNS FIFO topics support message archiving and replay as a no-code, in-place message archive that lets topic owners store (or archive) messages within their topic. Topic subscribers can then retrieve (or replay) the archived messages back to a subscribed endpoint.
  - _Message filtering_ : By default, each subscriber receives every message published to the topic. To receive a subset of the messages, a subscriber must assign a filter policy to the topic subscription. A subscriber can also define the filter policy scope to enable payload-based or attribute-based filtering. The default value for the filter policy scope is MessageAttributes. When the incoming message attributes match the filter policy attributes, the message is delivered to the subscribed endpoint. Otherwise, the message is filtered out. When the filter policy scope is MessageBody, filter policy attributes are matched against the payload.
  - _Message security_ : Server-side encryption protects the contents of messages that are stored in Amazon SNS topics, using encryption keys provided by AWS KMS. You can also establish a private connection between Amazon SNS and your virtual private cloud (VPC).

- **AWS services commonly used with Amazon SNS** : Integrate Amazon SNS with multiple AWS Cloud services to boost message handling, improve access control, enable event-driven processing, and automate resources. This integration optimizes performance, strengthens security, and streamlines operations.
  - _Amazon CloudWatch_ : Amazon CloudWatch provides monitoring and observability for Amazon SNS, helping you track message delivery, detect anomalies, and troubleshoot issues.
  - _Amazon SQS_ : Amazon SQS is a fully managed message queuing service that enables secure, durable, and scalable communication between distributed software components. It helps decouple application architecture by buffering messages, ensuring reliable delivery, and preventing system failures due to message loss.
  - _CloudFormation_ : CloudFormation automates the provisioning and management of AWS resources, including Amazon SNS topics and subscriptions, using infrastructure as code (IaC).
  - _AWS CloudTrail_ : CloudTrail provides visibility into API activity for Amazon SNS, helping you monitor and audit access to Amazon SNS topics, subscriptions, and messages.
  - _AWS Lambda_ : Amazon SNS integrates with Lambda by allowing you to subscribe a Lambda function to an Amazon SNS topic. When an Amazon SNS topic receives a message, it can trigger the Lambda function, enabling real-time processing, automation, and application logic execution. This integration is commonly used for :-
    - Event-driven processing – Automatically trigger functions in response to Amazon SNS messages.
    - Data transformation – Modify or filter Amazon SNS messages before forwarding them to other services.
    - Automated workflows – Process notifications for application alerts, system monitoring, or event orchestration.
  - _AWS Identity and Access Management (IAM)_ : IAM provides secure access control for AWS resources, allowing you to manage who can access your Amazon SNS topics, what actions they can perform, and under what conditions. With IAM, you can:
    - Authenticate users and services before they can interact with Amazon SNS topics.
    - Define fine-grained permissions to specify which Amazon SNS topics users or roles can publish to, subscribe to, or manage.
    - Use identity-based policies to enforce security best practices, such as restricting access to specific AWS accounts, IP addresses, or conditions.
  - _AWS Key Management Service (AWS KMS)_ : AWS KMS enhances the security of Amazon SNS by enabling server-side encryption (SSE) for message confidentiality. With AWS KMS, you can :-
    - Encrypt Amazon SNS messages at rest using AWS-managed or customer-managed encryption keys (CMKs).
    - Control access to Amazon SNS topics by defining fine-grained key policies that restrict who can publish or subscribe.
    - Ensure compliance with security and regulatory requirements by auditing key usage through AWS CloudTrail.
  - _AWS X-Ray_ : X-Ray provides tracing for Amazon SNS, helping you analyze and debug the flow of messages through your event-driven architecture. With X-Ray, you can :
    - Trace Amazon SNS message delivery across multiple AWS services, such as Lambda, Amazon SQS, and HTTP/S endpoints.
    - Identify latency bottlenecks by visualizing how long messages take to be published, delivered, and processed.
    - Detect errors and retries in Amazon SNS message flows to troubleshoot failed deliveries or slow processing times.

---

### Amazon Kinesis

Amazon Kinesis is a suite of fully managed AWS services for collecting, processing, and analyzing real-time streaming data and video at scale.

#### Amazon Kinesis Data Streams

You can use Amazon Kinesis Data Streams to collect and process large streams of data records in real time. You can create data-processing applications, known as consumers. A consumer reads data from a data stream as data records. You can send the processed records to dashboards, use them to generate alerts, dynamically change pricing and advertising strategies, or send data to a variety of other AWS services.

- A consumer is either a stream consumer, which reads the stream directly, or a queue consumer, which consumes the stream through a queue. The two suit different kinds of processing.
- A stream consumer reads the records of a shard in order, which suits stateful processing, where processing one record depends on the records before it, for use cases such as live analytics, personalization, and anomaly and pattern detection.
  - Each shard is processed by one stream consumer instance at a time, which preserves the order of the records in that shard so that the stream consumer can keep an accurate state.
- A queue consumer receives each record independently, which suits stateless processing, for use cases such as microservice integration, order processing, and per-record inference. Queue consumer instances do not lease shards, so you add instances to process more records in parallel.
  - A queue delivers each record at least once and does not necessarily deliver records in the order that producers wrote them to the stream, so design your queue consumer to be idempotent, so that processing the same record more than once is safe. One record that fails does not hold up the ones behind it.
- A stream and its queues carry the same records, so both kinds of consumer can process the same data at the same time. You can also have Kinesis Data Streams deliver the data for you, without running a consumer, to streaming tables on Apache Iceberg or to Amazon S3.

- **What can I do with Kinesis Data Streams?** : You can use Kinesis Data Streams for rapid and continuous data intake and aggregation. The type of data used can include IT infrastructure log data, application logs, social media, market data feeds, web clickstream data, and business events such as orders, payments, and sign-ups. Records are available to consumers within a second of being written, so you can process them in real time. The following are typical scenarios for using Kinesis Data Streams :-
  - _Accelerated log and data feed intake and processing_ : You can have producers push data directly into a stream. For example, push system and application logs and they are available for processing in seconds. This prevents the log data from being lost if the front end or application server fails. Kinesis Data Streams provides accelerated data feed intake because you don't batch the data on the servers before you submit it for intake.
  - _Real-time metrics and reporting_ : You can use data collected into Kinesis Data Streams for simple data analysis and reporting in real time. For example, your data-processing application can work on metrics and reporting for system and application logs as the data is streaming in, rather than wait to receive batches of data.
  - _Real-time data analytics_ : This combines the power of parallel processing with the value of real-time data. For example, process website clickstreams in real time, and then analyze site usability engagement using multiple different consumers running in parallel.
  - _Complex stream processing_ : You can create Directed Acyclic Graphs (DAGs) of consumers and data streams. This typically involves putting data from multiple consumers into another stream for downstream processing by a different consumer.
  - _Work distribution and background processing_ : You can consume a stream through a queue to distribute records as units of work across many workers. For example, handle each record as an order to fulfill, a background job to run, or a notification to send. A record that a worker cannot process does not hold up the records behind it.
  - _Continuous delivery to a data lake_ : You can have Kinesis Data Streams deliver records to streaming tables on Apache Iceberg or to general purpose Amazon S3 buckets, with no consumer to run and no infrastructure to manage. For example, land card transactions as queryable Iceberg tables for later analysis while a consumer processes the same records in real time.

#### Amazon Data Firehose

Amazon Data Firehose is a fully managed service for delivering real-time streaming data to destinations such as Amazon Simple Storage Service (Amazon S3), Amazon Redshift, Amazon OpenSearch Service, Amazon OpenSearch Serverless, Splunk, Apache Iceberg Tables, and any custom HTTP endpoint or HTTP endpoints owned by supported third-party service providers, including Datadog, Dynatrace, LogicMonitor, MongoDB, New Relic, Coralogix, and Elastic.

With Amazon Data Firehose, you don't need to write applications or manage resources. You configure your data producers to send data to Amazon Data Firehose, and it automatically delivers the data to the destination that you specified. You can also configure Amazon Data Firehose to transform your data before delivering it.

- **Some key concepts** :
  - _Firehose stream_ : The underlying entity of Amazon Data Firehose. You use Amazon Data Firehose by creating a Firehose stream and then sending data to it.
  - _Record_ : The data of interest that your data producer sends to a Firehose stream. A record can be as large as 1,000 KB.
  - _Data producer_ : Producers send records to Firehose streams. For example, a web server that sends log data to a Firehose stream is a data producer. You can also configure your Firehose stream to automatically read data from an existing Kinesis data stream, and load it into destinations.
  - _Buffer size and buffer interval_ : Amazon Data Firehose buffers incoming streaming data to a certain size or for a certain period of time before delivering it to destinations. Buffer Size is in MBs and Buffer Interval is in seconds.

#### Amazon Managed Service for Apache Flink

With Amazon Managed Service for Apache Flink, you can use Java, Scala, Python, or SQL to process and analyze streaming data. The service enables you to author and run code against streaming sources and static sources to perform time-series analytics, feed real-time dashboards, and metrics.

You can build applications with the language of your choice in Managed Service for Apache Flink using open-source libraries based on Apache Flink. Apache Flink is a popular framework and engine for processing data streams.

Managed Service for Apache Flink provides the underlying infrastructure for your Apache Flink applications. It handles core capabilities like provisioning compute resources, AZ failover resilience, parallel computation, automatic scaling, and application backups (implemented as checkpoints and snapshots). You can use the high-level Flink programming features (such as operators, functions, sources, and sinks) in the same way that you use them when hosting the Flink infrastructure yourself.

---

#### Amazon MQ

Amazon MQ is a managed message broker service for Apache ActiveMQ Classic and RabbitMQ that manages the setup, operation, and maintenance of message brokers. You can create a new Amazon MQ broker using industry standard messaging protocols, or migrate existing message brokers to Amazon MQ without rewriting messaging code.

A broker is a message broker environment running on Amazon MQ. It is the basic building block of Amazon MQ. A message broker allows software applications and components to communicate using various programming languages, operating systems, and formal messaging protocols. You can use Amazon MQ brokers for communication between large scale, cloud native applications and components.

- **Some key features** :
  - _Managed maintenance and version upgrades_ : Amazon MQ performs maintenance and version upgrades for a message broker during your scheduled maintenance window.
  - _Monitor brokers with CloudWatch_ : Amazon MQ is integrated with Amazon CloudWatch so you can view and analyze metrics for your brokers and queues. You can view and analyze metrics from the Amazon MQ console, the CloudWatch console, command line, and API. Metrics are automatically collected and pushed to CloudWatch every minute.
  - _Security_ : Amazon MQ provides encryption of your messages at rest and in transit. Connections to the broker use SSL, and access can be restricted to a private endpoint within your Amazon VPC. Additionally, you can use AWS Identity and Access Management (IAM) to control the actions your IAM users and groups can take on specific Amazon MQ brokers.
  - _Quorum queues for RabbitMQ on Amazon MQ_ : Quorum queues are a replicated queue type made up of a leader node (primary replica) and follower nodes (other replicas). Each node is in a different availability zone, so if one node is temporarily unavailable, message delivery continues with a newly elected leader replica in another availability zone. Quorum queues are useful for handling poison messages, which occur when a message fails and is requeued multiple times.
  - _Cross-Region data replication for ActiveMQ on Amazon MQ_ : Cross-Region data replication (CRDR) allows for asynchronous message replication from the primary broker in a primary AWS Region to the replica broker in a replica Region. By issuing a failover request to the Amazon MQ API, the current replica broker is promoted to the primary broker role, and the current primary broker is demoted to the replica role.

---

#### Difference between Amazon SQS, Amazon MQ, and Amazon SNS

| Feature            | Amazon SQS                                     | Amazon SNS                                                                         | Amazon MQ                                            |
| ------------------ | ---------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Messaging Model    | Point-to-Point (Queue)                         | Publish / Subscribe (Topic)                                                        | Both (Queues and Topics)                             |
| Delivery Mechanism | Pull-based (Consumers poll the queue)          | Push-based (Service pushes to subscribers)                                         | Push-based (Broker pushes to consumers)              |
| Message Retention  | Stored up to 14 days (4 days default)          | None (Delivered immediately; lost if subscriber is down, unless archived via FIFO) | Configurable (Stored until consumed or expired)      |
| Protocols          | Proprietary AWS API (HTTP/HTTPS, AWS SDK)      | Proprietary AWS API (HTTP/S, Email, SMS, Lambda, SQS)                              | Industry-standard (AMQP, MQTT, OpenWire, STOMP, JMS) |
| Infrastructure     | Fully serverless (Pay per request)             | Fully serverless (Pay per request)                                                 | Instance-based (Pay for broker instances & storage)  |
| Message Ordering   | Best-effort (Standard) or strict (FIFO queues) | Best-effort (Standard) or strict (FIFO topics)                                     | Guaranteed ordering within queues                    |

---
