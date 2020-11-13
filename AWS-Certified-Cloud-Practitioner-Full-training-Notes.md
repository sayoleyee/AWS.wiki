

3 distinct options in AWS to interact with AWS cloud platform:
•	AWS mgt console
•	AWS command line interface(CLI)
•	AWS SDK
Customer data is not AWS responsibility
Anything related to Optimize = AWS trusted advisor*
Authenticate then authorize AWS service. 
AWS Cost and Usage Reports” and “AWS Cost Explorer”. Think of “AWS Cost and Usage Reports” as a cost management tool providing the most detailed cost and usage data for your AWS account. It can provide reports that break down your costs by the hour into your S3 bucket. On the other hand, “AWS Cost Explorer” is more of a high-level cost management tool that helps you visualize the costs and usage associated with your AWS account.

Running container applications – ECS
 (ECR) can be used to store, manage, and deploy Docker container images.

IAM, WAF, AWS cloud front – global services
Lamda and rakognition – regional service

 online analytical processing – Redshift
 example of Software as a Service (SaaS) – s3

Trade capital expense for variable expense
•	 Each AWS Region consists of two or more Availability Zones
Just remember that only S3 and DynamoDB support VPC Endpoint Gateway.
 run commands, configure and patch servers at scale – systems manager
 Each Availability Zone (AZ) consists of one or more discrete data centers
EBS volume can be attached to a single instance in the same Availability Zone whereas EFS file system can be mounted on instances across multiple Availability Zones
AWS Support plan provides architectural guidance contextual to your specific use-cases – business plan
The AWS Well-Architected Framework is based on five pillars — Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.
A VPC spans all of the Availability Zones in the Region whereas a subnet spans only one Availability Zone in the Region
While the Service Health Dashboard displays the general status of AWS services, Personal Health Dashboard gives you a personalized view of the performance and availability of the AWS services underlying your AWS resources.

Whitepapers:
Pricing:
You pay as you go, pay for what you use, pay less as you use more, and pay even less when you reserve capacity
AWS Free Tier
The following free-tier offers are only available to new AWS customers, and are available for 12 months following your AWS sign-up date:
•	EC2: 750 hours per month of Linux, RHEL, or SLES t2.micro instance usage or 750 hours per month of Windows t2.micro instance usage
•	S3: 5 GB of Amazon S3 standard storage, 20,000 Get Requests, and 2,000 Put Requests
•	Relational DB: 20 GB of database storage
•	Cloud front(collection of edge locations & is a CDN): 50 GB Data Transfer Out and 2,000,000 HTTP and HTTPS Requests each month 
Following are free forever:
•	Dynamo DB: Up to 200 million requests per month
•	Glacier: Retrieve up to 10 GB of your Amazon Glacier data per month for free
•	Lambda: 1 million free requests per month
AWS offers several pricing models depending on product. These include:
•	On Demand means you pay for compute or database capacity with no long-term commitments or upfront payments. 
•	Dedicated Instances (available with Amazon Elastic Compute Cloud (Amazon EC2)) run in a virtual private cloud (VPC) on hardware that’s dedicated to a single customer.
•	 Spot Instances are an Amazon EC2 pricing mechanism that lets you purchase spare computing capacity with no upfront commitment at discounted hourly rates. 
•	Reservations provide you with the ability to receive a greater discount, up to 75 percent, by paying for capacity ahead of time. More detail is provided in the section, “Optimizing costs with reservations.” 
•	Reservation options include: 
o Amazon EC2 Reserved Instances 
o Amazon DynamoDB Reserved Capacity 
o Amazon ElastiCache Reserved Nodes
o Amazon Relational Database Service Reserved Instances
o Amazon Redshift Reserved Nodes


Types of cloud services:
1.	IAAS: leasing the services example a car & EC2. Highest level for flexibility.
2.	PASS: Example: get a taxi & AWS Lambda. 
3.	SAAS: Example: get a bus & Gmail. Run by service provider. 
Cloud deployment models:
1.	On-premises/private: run everything on your pc. E.g: VMware, openstack, hyper-V.
2.	Hybrid: run some of your apps in your data-centre and some in AWS public cloud. 
3.	Public Cloud: run all apps in AWS public cloud.
Advantages of AWS cloud computing:
1.	Pay as u go
2.	Auto-scaling
3.	Increased speed and agility of developers
4.	No Maintains of datacentres
5.	Lower latency and better experience at low cost. Global coverage.
Core services:
EC2 (Elastic compute cloud)/virtual instances:
Elastic = it can increase or decrease the amount of servers based on need/requirement.
Compute cloud = servers on cloud
Aka amazon EC2 instances. 
AMI (AMAZON Machine Images) – are available to choose from preconfigured template for ec2 instances.
AWS stores the public key & we store the private key.
Instance types = different configurations of cpu, memory, storage and networking capacity.
 Ways to pay for ec2 instances:
On-demand = pay as u go
Reserved = For apps that have predictable usage. Provides upto 75% discount compared to on-demand instance. Best for customers that commit to using ec2 over 1-3 year term to reduce their total cost.
Spot = request unused/spare aws ec2 computing capacity for upto 90% off the on-demand price. E.g: based on price, urgent user needs. 
Dedicated = dedicated host in a physical ec2 server dedicated for your use. Can use existing software licenses. Also helps in meeting compliance requirements. 
Admin rights cmd: sudo su
To check updates: Yum update –y


Benefits:
Pay as u go
Hardware to choose from
Global hosting
Security using aws built in firewall & security groups. 
Elasticity, adaptability and scalable. 

EC2 demo:
1.	Login to aws
2.	Choose region
3.	Launch EC2 wizard
4.	Select AMI – amazon machine instance
5.	Select instance type (h/w)
6.	Configure network
7.	Configure storage
8.	Configure key pairs
9.	Launch & connect

EBS volume – Elastic block service:
Provides block level storage volumes for use with EC2.
They are persistent storage units/volumes for EC2 instances. The amount of space that you provide in EC2.
It takes backup automatically by replicating the data on multiple servers available.
Provides two volume types:
1.	SSD: high performance /IOPS
a.	General purpose SSD(gp2) – balance b/w price & performance
b.	Provisioned IOPS SSD(iol) – highest performance SSD vloume
2.	HDD: high storage/throughput
a.	Throughput optimized HDD(st1) – low cost HDD volume for frequent access and high storage workloads
b.	Cold HDD: low cost HDD volume designed for less frequently accessed workloads
Benefits:
data can be encrypted between EC2 and EBS. 
Can be changed from HDD to SDD.
Can increase the size without stopping the EC2 instances. 

Points to remember:
1.	While increasing & creating the size the AZ should be same. 
2.	Volume needs to be encrypted
3.	Ensure security for data in-transit/inprogress
4.	Can take snapshots/backups – which means that it will take backup of only last modified data. 
5.	Independent from EC2
Pricing:
1.	Charged on total storage of all EBS volumes, charged GB/month.
2.	Total snapshot storage consumed in AWS s3
3.	EBS snapshot copying b/w regions is charged
4.	Data transfer – inbound is free, outbound is charged. 


S3-simple storage service: 

What is amazon s3?
It is for high durability – no data loss. 
Managed cloud storage service
Store virtually unlimited number of objects. Cannot store o/s and this is what EBS is for to store o/s.
Access anytime, from any where
Rich security controls

Points covered:
Bucket creation – bucket names are unique. 
Copying files
 
Storage class in s3:
1.	Std storage class: is used for performance sensitive data and frequently accessed data. AZ zone >=3. Min storage = none.
2.	Std IA(In frequently access data) – designed for long lived and infrequently accessed data.
a.	Charges a retrieval fee for these objects. 
b.	Atleast 128kb billage price and for 30 days
c.	Stored in multiple AZ, >=3.
d.	Min storage = 30 days
3.	Onezone – IA((In frequently access data)) - – designed for long lived and infrequently accessed data.
a.	Stores object in only one AZ, however data is affected if one AZ is loss
b.	Min storage = 30 days
c.	Billage obj size = 128kb

Low cost data archiving objects:
1.	Glacier = min storage duration period of 90days and can be accessed in 1-5 min after retrival. Min storage duration = none.
2.	Deep archive = min storage duration period of 180days and default retrival time of 12hrs. Min storage duration = none.Lowest cost storage option in AWS.
Intelligent_tiering = long lived data with changing or unknown access patterns. AZ >=3 & min storage=30 days.

Transfer acceleration: 
1.	Enables fast, easy and secure transfer of files over long distances b/w your client and s3 bucket using cloundfront’s globally distributed edge locations. 
Cross region replication:
1.	Enables auto copying of objects across buckets in different aws regions/AZ.
E.g: if copied in usa then will be copied in Australia AZ too. 
Points to remember:
1.	Bucket creation – 
a.	bucket names are unique globally. So cant use same name by anyone else.
b.	Name must be between 3-63 char.
2.	Key=name
3.	Provides read-after-write consistency for all object data. Means you can access the object immediately after it was copied from anywhere. Also same for update/delete, it will delete every regions around the world.
4.	Does not require region selection
5.	Can enable versioning & encryption
Pricing:
1.	Pay only for storage u use, no min cost. 
2.	Storage class = Stad to std-IA & move to Glacier
3.	Number and size of objects
4.	GET request comes with charges
5.	Data transfer – amt of data transferred out of aws s3 region. 
6.	Glacier = starts at 0.004/gb/month, allows to archive large amt of data. 
a.	No min or upfront fees
b.	Incoming is free
7.	Aws snowball(hard disk)l = per data transfer job and cost of shipping the appliances
•	10 days of on site usage for free. 
•	Data transfer – amt of data transferred out of aws s3 region. 
•	Incoming free
•	Snowball 50TB = 200$, 80TB: 250$


AWS global infrastructure:

1.	Regions- 2 or more availability zones(AZ). All are isolated from eachother. 
a.	AZ in same regions are connected through low latency links.
b.	22 regions
2.	Availability zones = 1 DC. It is collection of data centres in a multiple availability zone. Are in isolated locations.
a.	69 AZ & 245 countries
3.	Edge locations/cloud front – They are AWS endpoints that cache content locally. Example: website user in USA request 1st time from Australia then if more users requests same thing then it will be given from usa only. 

VPC- Virtual private cloud:

1.	A private virtual network in the AWS cloud
2.	Allows complete control of network configuration. (full control of what to share)
3.	Offers several layers of security controls

VPC - Built upon regions & availability zones
An account and region can have multiple VPC.
 
AWS >> region >> VPC >>select subnet single/public & private/private with hardware/public & private both with hardware?? Ec2 instance >> deploy in AZ1 & AZ2(different ip)>>AZ communication is done through router(private subnet) & outside VPC is done by internet gateway(public subnet).
Traffic from any specific subnet that leaves and connect through internet gateway = public subnet
Public and private subnet with hardware = for hybrid apps. Half in cloud and half in local dc.
Elastic ip can be assigned to EC2 instances. 
Security groups:
By default Inbound traffic is denied (e.g: only http & https will be allowed, then add those in inbound) & outbound traffic is allowed. 
Provide virtual firewalls at instance level and not subnet level. 
Can only specify allow rules and no deny rules. By default all outbound traffic is permitted. 
Control access to instances through rules
Cloud trail will record every api calls made for authentication. 
Inbound rules configurable fields are protocol, port range and traffic source ip
For outbound rules, you would have to define destination of traffic (and no the source)
Integrated services:
Application load balancer:
 
There are 3 types of Elastic load balancer services:
1.	Classic
2.	Application – Only this will be discussed here.  Distributes incoming traffic.  E.g:  to configure it to analyse unhealthy EC2 instances.
3.	Network
Enhanced features:
1.	Supported protocols 
2.	Cloud watch metrics
3.	Access logs
4.	Health checks
5.	Path and host based routing (alternative routing) – provides rules that frwd requests to different target groups. Host based can be used to define rules that frwd request to different target groups on host name (multiple domains to different target grps). 
6.	Native IP6 support -vpc
7.	AWS WAF – web app firewalls
8.	Dynamic ports – Amazon ECS integrates with app load balancer to expose dynamic port utilized by scheduled containers. 
9.	Deletion protection & request tracing – request tracing can be used to track http request from clients to target. 

Usage:
Ability to use containers to host micro services and route to those apps from a single load balancer. It allows you to route different request to same instance based on port. Can distribute traffic.

Listeners: A listener is a process that checks for connection requests, using the protocol and port that you configure. The rules that you define for a listener determine how the load balancer routes requests to the targets in one or more target groups. 
Target: destination for traffic based on listener rules
Target group: health checks can be configured on a per target group basis. A target can be registered with multiple target groups. 

Auto scaling:

It helps you ensure that you have the correct number of amazon EC2 instances available to handle the load for your application. Specially for fluctuating performance requirements, thus minimizes costs. 
ASG contains a collection of amazon EC2 instances that are treated as a logical grouping for the purposes of automatic scaling and management. And maintaining the number of instances in ASG automatically is the core functionalities of AmazonEC2 ASG.
Helps in optimizing the costs as it monitors the ASG group of min & max  EC2 instances
Size of ASG depends on desired capacity set by the user e.g: 3 ec2 instances. 
On demand EC2 instances – automate it. 
Scaling in – launch instances
Scaling out – terminate instances
EC2 instances are grouped into minimum, desired, and maximum number of EC2 instances. 
Cloud watch can monitor when to increase the instance and when to decrease like an alarm clock.

Launch auto scaling group includes(same as EC2 instance):
1.	AMI ID(amazon machine image)
2.	Instance type
3.	Key pair
4.	Security group
5.	Block(volume)

Route 53:

It is a DNS(domain name system – default port = 53) service for a website. It is like a phonebook for internet- as for internet it contains IP address.
Domain name and bucket name should be same 
Public and private DNS services. Can be used to register new domains. 
Both IPV4/6
Integrated with other AWS services
Pricing based on hosted zones and queries per month

Amazon RDS:

Supports: Amazon aurora, mysql, sql server, postgre sql, mariaDB & oracle
Available in multiple availability zones(AZ)
Read replicas
SSD back storage options
No down time


Lambda:

Let’s you run code without managing it. It is a connecting tissue between different AWS apps.  
Configure > upload > run(event driven). 

Pricing:
Pay only for the compute time & not when code is not running. 
Charges based on the number of requests for your  functions and the time it takes for your code to execute.

AWS elastic beanstalk(EBS):
With Elastic Beanstalk, you can quickly deploy and manage applications in the AWS without having to learn about the infrastructure that runs those applications
You simply upload your application and Elastic Beanstalk automatically handles the details of capacity provisioning, load balancing, scaling and application health monitoring Elastic Beanstalk will provision one or more AWS resources, (i.e. Amazon EC2 instances) to run your App
Pricing:
You pay only for the underlying AWS resources that your application consumes For example, if deploying the App with Elastic Beanstalk fires up one or several EC2 instances, You will pay for EC2 usage only and not for Elastic Beanstalk

Benefits:
1.	Paas(platform as a service)
2.	Quick deployment
3.	Reduces mgt complexity
4.	Can choose instance type, DB and auto scaling
5.	Can access server logs & https support
6.	Large range of platforms
7.	Easy update version

Amazon simple notification service(SNS):

Fully flexible managed pub/sub msging & mobile communication service. You can set an event on which the notification will be sent like cloud watch,email, s3 bucket, lambda, etc.
Two types of clients:
Publishers and subscribers aka producers and consumers.
Publishers communicated asynchronously  with the subscribers.
Cloud watch – Log aggregation:
It is a monitoring tool 
Can be used in:
•	EC2 autoscaling
•	Cloud trail(Deep Visibility) – writes log files to S3 bucket
•	Amazon SNS
It is like an alarm or to do things when “X” occurs(triggers an event).
1.	Collect & track metrics (single metric – can perform one or more actions at a time)
2.	Collect & monitor log files
3.	Set alarms – like billing alarm. 
4.	Auto react to changes ()
5.	Dashboards
6.	API, take screenshots, logs, SNS
7.	Schedule automated actions that self-trigger at certain times using cron job or rate expressions.

Cloud front/regional edge locations:
Amazon CloudFront is a web service that speeds up distribution of your static and dynamic web content. CloudFront delivers your content through a worldwide network of data centers called edge locations. When a user requests content that you're serving with CloudFront, the user is routed to the edge location that provides the lowest latency (time delay), so that content is delivered with the best possible performance
Content delivery network which helps deliver content faster to end users.
Cloud front help improving the speed of content delivery network(Edge location and regional edge location cache) to the end user. 
Price:
1.	50 GB of data transfer out of aws
2.	2,000,000 http or https requests each month of 1 year
After 1 year price:
First 10TB – 0.085 in USD
Benefits:
1.	Global network
2.	Secure content at the edge
3.	Deep integration with Key AWS services- firewall, s3, others.
4.	After u create cloud front distribution- website - High performance –increases the speed/latency. 
5.	Cost effective
6.	Easy to use
7.	Can be used in log monitoring
Origin = s3 bucket or endpoints of app(server)
Behaviour = Url pattern
Example: user requests from a website through DNS(route 53) to the edge location. 
•	It will check for cache data if not then it will ask for regional edge cache. 
•	If not in regional edge cache -  then will ask in aws s3 bucket were it was received through webserver. 
Regional edge cache store even more cache locally then edge locations. 

Cloud formation:

It simplifies the task of repeatedly and predictably creating groups of related resources that power your applications. It create, update and delete services in stack/env. 
All about resource provisioning. 
Can use same template to create different stack/env. 
Call the API & tell the methods what to do. Like, create VPC , EC2 instance or create s3 bucket.
Template can be designed by drag and drop services like EC2, VPC, etc. Format is just like JSON. Auto added to S3 bucket. 

AWS Architecture:
Well architecture framework:

Benefits:
1.	Access and improve architectures
2.	Understand how design decisions impact business
3.	Learn the five pillars and design principles 
Design principles:
1.	Stateless: The key difference between stateful and stateless applications is that stateless applications don’t “store” any data and connections are independent from one another A stateless application is an application that needs no knowledge of previous interactions and stores no session information; i.e. app provides the same response, to any user with the same input
Stateless applications are a great candidate for horizontal scaling; simply add more EC2 instances in order to run your app and terminate EC2 instances when no longer needed
The easiest and most popular way to distribute traffic to the EC2 fleet is through an Elastic Load Balancer (ELB)
Example: real-time multiplayer online gaming, users are connected to the same server (low latency and best experience this way)

2.	Disposable resources: Disposable resources mean temporary resources, easy available; one time use resources
3.	Amazon EC2 Auto recovery: Monitor EC2 instance and if it fails, create an identical EC2 instance
4.	 Auto Scaling: Scale EC2 fleet capacity up or down depending of conditions you define (auto scaling policy) 
5.	Amazon CloudWatch Alarms: Define alarms that can trigger other actions as well
6.	Amazon Lambda Scheduled Events: Execute a task at a specific time of day 
7.	AWS OpsWorks Lifecycle Events Supports continuous configuration through events; i.e. update your instances configuration as a result of an event (trigger)
8.	Breaking your application into smaller pieces or components in such a way that they are little to no dependent on each other leads to a loose coupling system
As an example, think of Load Balancers, you can call a load balancer by using the endpoint name
9.	If two services can work independently of each other, but together as a system, this means that the system is asynchronous As an example, service A is the SNS (email), service B could be the SQS (queuing system)

Security: protect information and assets along with risk assessment and mitigation plan.
Reliability: recover and anticipate and respond and prevent to issues and failures. 
Performance efficiency: select customizable solutions, review, monitor services (sqs,lambda,cloudwatch) and trade-off
Cost optimization
Operational excellence

Fault tolerance and High availability:

Fault Tolerance: 
Ability of a system to remain operational
Tools:
SQS: help to ensure queue is always available
S3
Relational DB

Built in redundancy of an application’s components

High availability: 
No down time and less human intervention
Tools: 
Elastic load balancers
Elastic IP addresses: access app if any instance fails and static IPS
Route 53: translate domain names to IP addresses. 
Auto scaling
Cloud watch

Web hosting:

Cost effective and scalable 
Servers on demand – only during traffic 

AWS Security:
sqsIntro to AWS security:

Shared responsibility model:
 
Security and compliance is shared responsibility model b/w AWS and Customer. 
Customer/in the cloud: 
User data
App
Firefall
Guest os
Hypervisor – above this is EC2 instance. From here its AWS part & above user part to take care. 
Network – like VPC
Physical
Patch Management

AWS:
Takes care of cloud/of the cloud
AWS Key management Service(KMS):
It allows us to create and control the encryption keys used to encrypt data
It is integrated with Cloud Trail for logging. 
Identity and Access Management(IAM):
Authentications(uname & pwd – like login) & authorization(on application side like permissions). 
It can belong to multiple groups and rights are defined on global basis. 
Access type:
Programmatic access – CLI & SDK
Set permissions in create group:
Add policies in it 
•	Create user. 
AWS Mgt console – login through pwd. 
No region selection required during giving permissions.
A role is an operator just like user. It can be a human or aws service with temp access.  
Inspector:

Agent – monitors behaviour of EC2 instances, including network, file system and process activity. 
Helps identify security vulnerabilities & deviations. It is agent(small software pkg) based, api based and delivered as a service. 
Deployment vulnerabilities
2 types:
Host assessment
Network assessment
Shield:

It is a managed Distributed Denial of Service (DDoS) protection service that safeguards applications running on AWS. 
Shield standard: auto protection & quick detection always on. Inline attack – on. 
Shield advanced: auto protection & quick detection always on. Inline attack – on, monitoring (53,cloudfront, ELB, EIP) – on , enhanced detection and DDOS cost protection. It will detect app layer too.

Security Compliance:

3 components:
Risk mgt
Control env
Information security

WAF(web Application Firewall):
WAFs understand traffic from the application perspective; with WAF you can monitor HTTP and HTTPS traffic, which is more that just TCP protocol and 80/443 port numbers
A WAF is a protocol layer 7 defense (OSI model) and is not designed to defend against all types of attacks
E.g: cross-site forgery, cross-site-scripting (XSS), file inclusion, and SQL injection

Deploying a WAF in front of a web application, literally means installing a shield between the web application and the Internet users

AWS Firewall Manager:
AWS Firewall Manager simplifies your AWS WAF administration and maintenance tasks across multiple accounts and resources With AWS Firewall Manager, you set up your firewall rules just once The service automatically applies your rules across your accounts and resources, even as you add new resources
AWS Pricing and Support:
Fundamentals of pricing:

Pay as u go pricing
Reserved instances(save 75%) as compared to on-demand instance: 
Full up-front
Partia up-front
None 
Also has a free usage tier for a year. 
Pricing Is monthly.
Pricing details:

Compute - Compute is paid by minute per hour
Storage - Storage is per GB
Outbound data transfer - Outbound is charged and inbound is free. 
No charge for inbound data transfer or inside the region. 
AWS offerings:
1.	EC2 – web service – resizable compute capacity in cloud. Charges only for capacity used. 
Pricing varies with:
•	Region
•	OS
•	Instance type
•	Instance size

2.	S3 -  pricing based on data transferred out of AWS and GET requests
3.	EBS -  
•	General purpose(included in price)
•	Magnetic(charged by number of requests)
•	Provisioned IPOS (charged by the amount you provision in IOPS)
•	Snapshots – cost per GB month of data
4.	RDS –  billing incur charges when running. 
•	On demand: charged by hour
•	Reserved database instances require up-front payment for database instances reserved. 
Multiple DB instances to handle peak load. 

No charge for backups storage.
5.	CloudFront – webservice for content delivery to distribute content to the user at low latency and high data frequency.
Pricing based on:
•	Requests
•	Data transfer out

Trusted Advisors:

•	Cost optimization
•	Performance
•	Security
•	Fault tolerance
•	Service limits
Support plans:

Basic plan
Premium plan 
•	Developer 
•	Business
•	Enterprise
o	Technical a/c mgt
o	Training
o	a/c assistance
AWS Services Overview:
AWS EC2 Container Registry/Service (ECR/ECS):
Makes it easy for developers to store, manage and deploy docker container images and run it from anywhere. 
 




AWS Light sail(Compute service):
Lightsail includes everything you need to launch your project quickly: a virtual machine, SSD-based storage, data transfer, DNS management, and a static IP – for a low, predictable price
AWS Batch(Compute service):
Batch jobs are jobs that can run without user interaction. Batch processing is for frequently used programs that can be run with minimal human interaction
AWS EBS(Compute service):
AWS Elastic Beanstalk helps you deploy, monitor and scale an application quickly and easily You can simply upload your code written in Java, .NET, PHP, Node.js, Python, Ruby, Go, and Docker and run it on servers like IIS, Apache and others Elastic Beanstalk automatically handles the deployment, from capacity provisioning, load balancing and auto scaling to app health monitoring
AWS Glacier(Storage service):
Amazon Glacier is a secure, durable, and extremely low-cost storage service for data archiving and longterm backup
AWS ElasticCache (Database  Services):
Amazon ElastiCache supports two open-source in-memory caching engines: Redis and Memcached
The service improves the performance of web applications by allowing you to retrieveinformation from fast, managed, in-memory caches, instead of relying entirely on slower disk-based DBs
Amazon RDS : 
Amazon RDS is a web service that makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while managing time-consuming database administration tasks, so you can focus on your applications and business
Amazon Aurora 
Amazon DynamoDB:
is a fast and flexible NoSQL database service for all applications that need consistent, single-digit millisecond latency at any scale. It is a fully managed cloud database and supports both document and key-value store models.
Global Tables replicates your Amazon DynamoDB tables automatically across your choice of AWS regions
AWS Application Discovery Service(Migration Service):
It is an inventory mgt tool.
AWS ADS collects configuration and usage data from servers, storage, and networking equipment to develop a list of applications, how they perform, and how they are interdependent
 AWS Database Migration Service(Migration Service): 
AWS Database Migration Service helps you migrate databases to AWS easily and securely
AWS Database Migration Service can also be used for continuous data replication with high availability
AWS Server Migration Service (Migration Service):
AWS SMS allows you to automate, schedule, and track incremental replications of live server volumes, making it easier for you to coordinate large-scale server migrations
AWS Snowball(Migration Service):
AWS Snowball Services are AWS data transport solutions that use secure appliances to transfer large amounts of data into and out of AWS Think of Snowball as extremely large USB Sticks You use AWS Snowball services when the time it takes to transfer data between on-prem DC and AWS it’s insanely big and the goal is to minimize the data migration time
 AWS Snowball Edge(Migration Service):
AWS Snowball Edge is a 100 TB data transfer device with on-board storage and compute capabilities
 AWS Snowmobile(Migration Service):
AWS Snowmobile is exabyte-scale data transfer service used to move extremely large amounts of data to AWS You can transfer up to 100 PB per Snowmobile, secure, fast, and cost effective
AWS Directory Service (Security service):
AWS Directory Services = Microsoft AD
Amazon Cloud Directory(Security service): is used for cloud-scale deployments
Amazon Inspector (Security service):
is an automated security assessment service that helps improve the security and compliance of apps deployed on AWS
AWS Organizations (Security service):
allows you to create groups of AWS accounts for multiple accounts centralized management
AWS Certificate Manager (Security service):
is a service that lets you provision, manage, and deploy (SSL/TLS) certificates for use with AWS services
AWS CloudHSM(Security service):
You can securely generate, store, and manage the cryptographic keys used for data encryption such that they are accessible only by you
AWS CodeCommit is a fully managed source control service that makes it easy for companies to host private Git repositories 
AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages that are ready to deploy
 AWS CodeDeploy is a service that automates code deployments to any instance, including EC2 instances and instances running on premises CodeCommit CodeBuild CodeDeploy AWS Miscellaneous Developer Tools Services 
AWS CodePipeline is a continuous integration and continuous delivery service for fast and reliable application and infrastructure updates; CodePipeline builds, tests, and deploys your code every time there is a code change 
AWS X-Ray helps developers analyze and debug distributed applications in production or under Development; with X-Ray, you can understand how your app is performing so you can identify and tshoot the root cause of performance issues and errors
AWS messaging service:
Amazon Simple Queue Service (SQS) is a fast, reliable, scalable, fully managed message queuing service; using SQS, you can send, store, and receive messages between software components 
Amazon Simple Notification Service (SNS) is a fast, flexible, fully managed push notification service that lets you send individual messages or to large numbers of recipients
Amazon Simple Email Service (Amazon SES) is a costeffective email service; with Amazon SES,you can send transactional email, marketing messages, or any other type of high-quality content to your customers You can also use Amazon SES to receive messages, call your custom code via an AWS Lambda function or publish notifications to Amazon SNS

AWS Analytics service:
Amazon Athena is an interactive query service that makes it easy to analyze data in Amazon S3 using standard SQL; you point to your data in S3, define the schema and start querying using standard SQL 
Amazon Elastic Map Reduce (EMR) provides a managed Hadoop framework (Big Data framework) that makes it easy, fast, and cost-effective to process vast amounts of data across dynamically scalable EC2 instances
Amazon CloudSearch is a managed service in the AWS Cloud that makes it simple and cost-effective to set up, manage, and scale a search solution for your website or application 
Amazon Elasticsearch Service makes it easy to deploy, operate, and scale Elasticsearch for log analytics, full text search, app monitoring and more
Amazon Kinesis is a platform for streaming data on AWS, offering powerful services to make it easy to load and analyze streaming data; with Kinesis, you simply collect, process and store data continuously
 Amazon Kinesis Firehose is the easiest way to load streaming data into AWS; you can capture, transform and load streaming data into Kinesis Analytics, S3, Redshift and Elasticsearch Service, enabling near real-time analytics with existing business
Amazon Kinesis Analytics is the easiest way to process streaming data in real time with standard SQL without having to learn new programming languages or processing frameworks
 Amazon Kinesis Streams can continuously capture and store terabytes of data per hour from hundreds of thousands of sources
Amazon Redshift is a fast, fully managed, petabyte-scale data warehouse that makes it simple and cost effective to analyze all your data using your existing business intelligence tools (data warehousing service) 
Amazon QuickSight is a fast, cloud-powered business analytics service that makes it easy to Build visualizations, perform ad-hoc analysis and quickly get business insights from your data (create stunning visualizations and rich dashboards)
AWS Data Pipeline is a web service that helps you reliably process and move data between different AWS compute and storage services, as well as on-premises data sources, at specified intervals 
AWS Glue is a fully managed ETL service that makes it easy to move data between your data stores
AWS Artificial Intelligence Services:
Amazon Lex is a service for building conversational interfaces into any application using voice and text; Lex brings automatic speech recognition (ASR) for converting speech to text and natural language understanding (NLU) to recognize the intent of the text
 Amazon Polly is a service that turns text into lifelike speech; Polly is an Amazon artificial intelligence (AI) service that uses advanced deep learning technologies to synthesize speech that sounds like a human voice
Amazon Rekognition is a service that makes it easy to add image analysis to your applications; With Rekognition, you can detect objects, scenes and faces in images 
Amazon Machine Learning (ML) is a service that makes it easy for developers of all skill levels to use machine learning technology; Amazon ML provides visualization tools and wizards that guide you through the process of creating ML models without having to learn complex ML algorithms and technology
AWS Mobile Services:
AWS Mobile Hub provides an integrated console experience that you can use to quickly create and configure powerful mobile app backend features and integrate them into your mobile app 
Amazon Cognito lets you easily add user sign-up and sign-in to your mobile and web apps; with Cognito, you also have the option to authenticate users through social identity providers such as Facebook, Twitter or Amazon
Amazon Pinpoint makes it easy to run targeted campaigns to drive user engagement in mobile Apps; Pinpoint helps you understand user behavior, define which users to target, determine which messages to send, schedule the time to deliver the messages and then track the campaign results 
AWS Device Farm is an app testing service that lets you test and interact with your Android, iOS and web apps on many devices at once or reproduce issues on a device in real time
AWS Application Services:
Building applications from individual components that each perform a discrete function lets you scale and change applications quickly; Step Functions provides a graphical console to arrange and visualize the components of your application as a series of steps 
Amazon API Gateway handles all the tasks involved in accepting and processing concurrent API calls, including traffic management, authorization and access control, monitoring and API version management
Amazon Elastic Transcoder is media transcoding in the cloud; you can to convert (or transcode) media files from their source format into versions that will play back on devices like smartphones, tablets, and PCs
Amazon Simple Workflow Service (SWF) makes it easy to build applications that use Amazon’s cloud to coordinate work across distributed components; SWF tracks the state and coordinates tasks of background jobs of your apps[like google docs]
AWS Business Productivity Services Overview:
With Amazon WorkDocs, users can comment on files, send them to others for feedback and upload new versions; Users can take advantage of these capabilities using the device of their choice, including PCs, Macs, tablets, and phones[like gmail]
Amazon WorkMail is a secure, managed business email and calendar service with support for Existing desktop and mobile email client apps
Amazon Chime is a communications service for online meetings; you can use Amazon Chime for online meetings, video conferencing, calls, chat and to share content inside and outside your organization C
AWS Desktop & App Streaming Services Overview:
Amazon WorkSpaces is a fully managed, secure desktop computing service that runs on the AWS Cloud; provide your users access to the documents, applications, and resources they need from any supported device – AWS VDI service
Amazon AppStream 2.0 is a fully managed, streaming service that allows you to stream desktop applications from AWS to any device running a web browser; other examples: Citrix, Microsoft App-V, Google App Streaming, etc.
AWS Internet of Things (IoT) Services Overview:
AWS IoT is a managed cloud platform that lets connected devices easily and securely interact with cloud applications and other devices
AWS Greengrass is software that lets you run local compute, messaging, and data caching for connected devices in a secure way; with AWS Greengrass, connected devices can run Lambda functions, Keep device data in sync, and communicate with other devices securely
The AWS IoT Button is a programmable button
Example: to count or track items, call someone, start or stop something, order services and more …
AWS Game Development Services:
Amazon GameLift is a managed service for deploying, operating, and scaling dedicated game servers for session-based multiplayer games 
Amazon GameLift makes it easy to manage server infrastructure, scale capacity to lower latency and cost, match players into available game sessions and defend from (DDoS) attacks







