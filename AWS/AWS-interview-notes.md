# 04. AWS Cloud – Complete Interview Preparation Notes

**Target roles:** AWS Cloud Engineer | DevOps Engineer | Cloud Operations Engineer | SRE | Platform Engineer  
**Experience level:** 1–3 Years  
**Priority:** P1 – Essential

---

# 1. AWS Fundamentals

## 1.1 What is Cloud Computing?

Cloud computing provides computing resources such as servers, storage, databases, networking and software over the internet on demand.

Benefits:
- Pay-as-you-go pricing.
- Scalability.
- High availability.
- Reduced infrastructure maintenance.
- Faster provisioning.
- Global infrastructure.

## 1.2 Cloud Service Models

| Model | Meaning | Example |
|---|---|---|
| IaaS | Infrastructure as a Service | EC2, EBS, VPC |
| PaaS | Platform as a Service | Elastic Beanstalk, RDS |
| SaaS | Software as a Service | Gmail, Salesforce |

**Interview question: What is the difference between IaaS, PaaS and SaaS?**

IaaS provides infrastructure, PaaS provides a managed application platform, and SaaS provides ready-to-use software. With IaaS, the customer manages more of the operating environment; with SaaS, the provider manages most of it.

## 1.3 Cloud Deployment Models

- Public cloud: Services delivered over shared cloud infrastructure, such as AWS.
- Private cloud: Cloud infrastructure dedicated to one organization.
- Hybrid cloud: Combination of on-premises/private infrastructure and public cloud.

## 1.4 AWS Global Infrastructure

| Component | Meaning |
|---|---|
| Region | Separate geographic area where AWS operates infrastructure. |
| Availability Zone (AZ) | Isolated location within a Region containing one or more data centres. |
| Edge Location | Location used by services such as CloudFront to deliver content closer to users. |
| Local Zone | Infrastructure that places selected AWS services closer to a particular metropolitan area. |

Example: `ap-south-1` is the Mumbai Region.

**Why use multiple AZs?**

To improve availability and tolerate failure of an individual AZ. Applications can continue serving traffic from healthy AZs if designed and configured correctly.

## 1.5 AWS Shared Responsibility Model

AWS and the customer share security responsibilities.

| AWS responsibility – Security OF the cloud | Customer responsibility – Security IN the cloud |
|---|---|
| Physical data centres | IAM permissions |
| Physical servers | Application security |
| Hardware infrastructure | Data encryption configuration |
| Underlying networking | OS patching on customer-managed EC2 |
| Managed service infrastructure | Network access rules and workload configuration |

The exact division depends on the AWS service and its operating model.

Example:
- AWS manages the physical infrastructure of EC2.
- The customer manages the EC2 guest OS, application and security group configuration.
- For a managed service such as RDS, AWS manages more of the underlying infrastructure, while the customer remains responsible for database access, data and configuration.

## 1.6 AWS Well-Architected Framework

Six pillars:

| Pillar | Focus |
|---|---|
| Operational Excellence | Monitoring, automation and continuous improvement |
| Security | Identity, protection and detection |
| Reliability | Recovery and availability |
| Performance Efficiency | Efficient resource usage |
| Cost Optimization | Avoid unnecessary spending |
| Sustainability | Reduce environmental impact |

**Interview question: How would you design a reliable AWS application?**

I would deploy application instances across multiple AZs, place an ALB in front of them, use an Auto Scaling Group, configure health checks, use a highly available database design, enable monitoring and backups, and implement least-privilege IAM policies.

## 1.7 High Availability, Scalability and Fault Tolerance

- High availability: System remains operational with minimal downtime.
- Scalability: System can handle changing workloads.
- Vertical scaling: Increase CPU or RAM of an existing instance.
- Horizontal scaling: Add more instances.
- Fault tolerance: System continues operating despite component failures.

### Example: Highly Available 3-Tier AWS Architecture

<pre>
             Internet Users
                   |
             Route 53 / DNS
                   |
              CloudFront
                   |
             Application Load
               Balancer
                   |
          ---------------------
          |                   |
        AZ-1                AZ-2
          |                   |
      EC2 / ECS            EC2 / ECS
      App Tier             App Tier
          |                   |
          ---------------------
                   |
              RDS Multi-AZ
                   |
              Database
</pre>

Typical design:
- Public subnets: ALB.
- Private application subnets: EC2 or ECS.
- Private database subnets: RDS.
- NAT Gateway or VPC endpoints for required outbound/private service connectivity.
- CloudWatch for monitoring.
- IAM roles for service access.
- Multi-AZ deployment for availability.

---

# 2. AWS IAM – Identity and Access Management

## 2.1 What is IAM?

IAM controls who can access AWS resources and what actions they can perform.

Main components:

| Component | Purpose |
|---|---|
| User | Identity for a person or workload that needs user credentials. |
| Group | Collection of IAM users. |
| Role | Identity with permissions that can be assumed. |
| Policy | JSON document defining permissions. |
| STS | Provides temporary security credentials. |

## 2.2 IAM Policy Structure

Example:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::my-bucket/*"
    }
  ]
}
```

Important fields:
- `Effect`: Allow or Deny.
- `Action`: API operations.
- `Resource`: AWS resources.
- `Condition`: Optional restrictions.
- `Principal`: Identity that is allowed or denied in resource-based policies and trust policies.

## 2.3 Managed vs Inline Policies

| Managed Policy | Inline Policy |
|---|---|
| Reusable policy. | Attached directly to one identity. |
| Can be AWS-managed or customer-managed. | Has a one-to-one relationship with the identity. |
| Easier to manage centrally. | Useful for tightly coupled permissions. |

## 2.4 Identity-Based vs Resource-Based Policies

- Identity-based policy: Attached to a user, group or role. Defines what that identity can do.
- Resource-based policy: Attached to a resource, such as an S3 bucket. Defines which principals can access it.

Example: An EC2 role has an identity-based policy allowing S3 access. The S3 bucket policy can separately restrict access to a particular role.

## 2.5 IAM Roles and AssumeRole

An IAM role provides temporary permissions to an AWS service, user or another AWS account.

Example: An EC2 instance needs to access an S3 bucket.

Correct approach:
1. Create an IAM role.
2. Attach the required S3 permissions.
3. Configure EC2 to use the role through an instance profile.
4. The application obtains temporary credentials automatically.

Avoid storing permanent AWS access keys on EC2 instances.

## 2.6 Trust Policy

A trust policy specifies who can assume a role.

Example for EC2:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

The role's permissions policy separately defines what the assumed role can do.

## 2.7 AWS STS

Security Token Service provides temporary credentials.

Common use cases:
- Cross-account access.
- IAM role assumption.
- Federated access.
- Temporary credentials for applications.

Command:

```bash
aws sts get-caller-identity
```

## 2.8 Cross-Account Access

Example: Account A needs to access resources in Account B.

1. Create a role in Account B.
2. Configure its trust policy to trust the required principal in Account A.
3. Attach the necessary permissions to the role.
4. Allow the Account A identity to call `sts:AssumeRole`.
5. Assume the role and use temporary credentials.

## 2.9 IAM Security Best Practices

- Follow least privilege.
- Enable MFA for human users.
- Prefer IAM roles and temporary credentials.
- Avoid hardcoded access keys.
- Rotate credentials when required.
- Review unused permissions.
- Use IAM Access Analyzer.
- Use SCPs to set organization-wide permission boundaries.

## 2.10 IAM Policy Evaluation

Important rules:
1. By default, access is denied.
2. An applicable explicit Deny overrides an Allow.
3. An Allow is effective only if no applicable explicit Deny or other governing restriction blocks it.
4. Identity policies, resource policies, permissions boundaries, session policies and SCPs can affect access.

**Interview question: What is explicit deny?**

An explicit Deny is a policy statement that specifically denies an action. It overrides an Allow for the same request when the deny applies.

---

# 3. Amazon EC2

## 3.1 What is EC2?

Amazon Elastic Compute Cloud provides virtual servers in AWS.

Use cases:
- Hosting web applications.
- Running backend services.
- Hosting CI/CD agents.
- Running databases where self-management is required.
- Running container workloads.

## 3.2 EC2 Instance Types

| Family | Purpose |
|---|---|
| General purpose | Balanced CPU, memory and networking |
| Compute optimized | CPU-intensive applications |
| Memory optimized | Memory-intensive workloads |
| Storage optimized | High local storage performance |
| Accelerated computing | GPU and specialized hardware workloads |

Examples:
- `t3`: General-purpose burstable.
- `m7i`: General purpose.
- `c7i`: Compute optimized.
- `r7i`: Memory optimized.

Choose based on workload, resource usage, cost and architecture requirements.

## 3.3 AMI

An Amazon Machine Image is a template used to launch EC2 instances.

It can contain:
- Operating system.
- Installed software.
- Configuration.
- Application components.

Example: Launch an Ubuntu EC2 instance using an Ubuntu AMI.

## 3.4 Key Pairs

Key pairs are used to authenticate to supported EC2 operating systems.

For Linux, SSH commonly uses the private key:

```bash
chmod 400 my-key.pem

ssh -i my-key.pem ubuntu@<public-ip>
```

The username depends on the AMI. Never share or commit private keys.

## 3.5 Security Groups

Security Groups act as virtual firewalls for supported resources.

Characteristics:
- Stateful.
- Allow rules only.
- Applied to network interfaces.
- Return traffic is automatically allowed for permitted connections.

Example:
- Allow inbound TCP 22 from a trusted administration IP.
- Allow inbound TCP 80 and 443 from the internet for a public web server.

Avoid exposing SSH to `0.0.0.0/0` unless there is a specific, controlled requirement.

## 3.6 EBS vs Instance Store

| EBS | Instance Store |
|---|---|
| Network-attached block storage. | Physical storage attached to the host. |
| Persistent independently of instance stop/termination, subject to configuration. | Ephemeral; data may be lost when the instance stops, terminates or the underlying host fails. |
| Supports snapshots. | Does not provide EBS-style snapshots. |
| Suitable for persistent application data. | Suitable for temporary cache or scratch data. |

## 3.7 User Data and Cloud-init

EC2 user data can run scripts during instance initialization.

Example:

```bash
#!/bin/bash
apt-get update -y
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx
```

On many Linux AMIs, cloud-init processes user data. By default, common user-data scripts execute on the first boot, although configuration can change that behaviour.

Useful log:

```bash
sudo cat /var/log/cloud-init-output.log
```

## 3.8 Elastic IP

An Elastic IP is a static public IPv4 address allocated to your AWS account.

Use cases:
- Stable public IP requirements.
- Network allowlisting.
- Certain legacy integrations.

Prefer load balancers or DNS-based designs where suitable rather than assigning static public IPs to every application instance.

## 3.9 EC2 Lifecycle

Common states:

```text
Pending -> Running -> Stopping -> Stopped
                    -> Rebooting
                    -> Shutting-down -> Terminated
```

Important:
- Stop: Instance is shut down but can usually be started again.
- Reboot: Restarts the operating system.
- Terminate: Permanently terminates the instance.
- Recovery: May be possible for supported instance and system-status failure scenarios.

## 3.10 Auto Scaling Groups (ASG)

An Auto Scaling Group automatically maintains the required number of EC2 instances.

Important settings:
- Minimum capacity.
- Desired capacity.
- Maximum capacity.
- Launch template.
- Health checks.
- Scaling policies.
- Subnets and AZ distribution.

Example:

```text
Minimum = 2
Desired = 2
Maximum = 5
```

ASG maintains the desired capacity and can scale within the configured limits.

### Scaling policy types

- Target tracking: Maintains a target metric, such as average CPU utilization.
- Step scaling: Adds or removes capacity based on alarm thresholds and step adjustments.
- Simple scaling: Adjusts capacity based on an alarm and cooldown behaviour.
- Scheduled scaling: Changes capacity at specified times.

## 3.11 Launch Templates

Launch templates define how instances should be launched.

They can contain:
- AMI ID.
- Instance type.
- Key pair.
- Security groups.
- IAM instance profile.
- Storage configuration.
- User data.

Launch templates support versioning and are commonly used by Auto Scaling Groups.

## 3.12 Placement Groups

| Type | Purpose |
|---|---|
| Cluster | Low-latency, high-throughput communication between instances. |
| Spread | Place instances on distinct underlying hardware to reduce correlated failure. |
| Partition | Spread groups of instances across partitions for distributed workloads. |

## 3.13 EC2 Troubleshooting

If EC2 is unreachable:

1. Check instance state.
2. Check system and instance status checks.
3. Verify public/private IP.
4. Check route table.
5. Check Internet Gateway or NAT path as applicable.
6. Check Security Group rules.
7. Check Network ACLs.
8. Check SSH key and OS username.
9. Check OS firewall and SSH service.
10. Review system and application logs.

Useful commands:

```bash
systemctl status ssh
sudo systemctl status sshd
sudo ss -tulnp
df -h
free -m
top
journalctl -xe
```

---

# 4. AWS VPC and Networking

## 4.1 What is VPC?

Amazon Virtual Private Cloud is a logically isolated network in AWS where you deploy resources.

A VPC provides:
- CIDR range.
- Subnets.
- Route tables.
- Network connectivity.
- Security controls.

## 4.2 CIDR

CIDR defines an IP address range.

Example:

```text
10.0.0.0/16
```

A `/16` IPv4 range contains 65,536 addresses.

Example subnet:

```text
10.0.1.0/24
```

A `/24` contains 256 addresses in total.

AWS reserves five IPv4 addresses in each subnet, so a `/24` normally has 251 usable IPv4 addresses for resources.

## 4.3 Public vs Private Subnets

| Public subnet | Private subnet |
|---|---|
| Has a route to an Internet Gateway for internet connectivity. | Does not have a direct route to an Internet Gateway for direct internet access. |
| Commonly hosts internet-facing ALBs. | Commonly hosts application servers and databases. |
| Resources may have public IPs. | Resources generally use private IPs. |

A subnet is considered public because of its routing configuration, not simply because a resource has a public IP.

## 4.4 Internet Gateway (IGW)

An Internet Gateway enables communication between a VPC and the internet.

For IPv4 internet access, a public subnet typically has a route:

```text
0.0.0.0/0 -> Internet Gateway
```

A resource also needs an appropriate public IPv4 address and network permissions to communicate directly over IPv4 internet.

## 4.5 NAT Gateway

NAT Gateway allows resources in private subnets to initiate outbound IPv4 internet connections without accepting unsolicited inbound internet connections.

Example:

```text
Private EC2
    |
Private Route Table
    |
NAT Gateway (public subnet)
    |
Internet Gateway
    |
Internet
```

A NAT Gateway is commonly deployed per AZ for resilient architectures. NAT Gateway incurs hourly and data processing charges.

## 4.6 Route Tables

A route table determines where network traffic is sent.

Example:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | igw-xxxx |

For a private subnet using a NAT Gateway:

| Destination | Target |
|---|---|
| 10.0.0.0/16 | local |
| 0.0.0.0/0 | nat-xxxx |

## 4.7 Security Groups vs Network ACLs

| Security Group | Network ACL |
|---|---|
| Stateful. | Stateless. |
| Allow rules only. | Allow and Deny rules. |
| Applies to network interfaces. | Applies at subnet level. |
| Return traffic is automatically allowed. | Return traffic must be explicitly permitted by rules. |
| Rules are evaluated together. | Rules are evaluated in rule-number order. |

## 4.8 VPC Endpoints

VPC endpoints allow private connectivity to supported AWS services without requiring internet gateways or NAT for that service path.

Types:
- Gateway endpoints: Supported for S3 and DynamoDB.
- Interface endpoints: Powered by AWS PrivateLink and use endpoint network interfaces.

Example: A private EC2 instance accesses S3 through a gateway endpoint instead of sending that traffic through a NAT Gateway.

## 4.9 VPC Peering

VPC Peering connects two VPCs privately.

Important:
- No transitive routing through a peering connection.
- CIDR ranges must not overlap.
- Routes must be configured on both sides.
- Security rules must permit traffic.

## 4.10 Transit Gateway

Transit Gateway connects multiple VPCs and on-premises networks through a central network hub.

Useful for large organizations with many VPCs.

## 4.11 VPN vs Direct Connect

| VPN | Direct Connect |
|---|---|
| Encrypted connection over the internet. | Dedicated network connection to AWS through a Direct Connect location. |
| Can be deployed relatively quickly. | Requires provider/location planning and setup. |
| Internet path may vary. | Offers more consistent network characteristics. |
| Supports IPsec VPN tunnels. | Private connectivity; encryption may require additional design. |

## 4.12 VPC Flow Logs

VPC Flow Logs capture information about IP traffic to and from network interfaces, subnets or VPCs.

Useful for:
- Investigating rejected traffic.
- Identifying communication patterns.
- Network troubleshooting.
- Security investigations.

Flow Logs are not a packet capture and do not record the full contents of network packets.

---

# 5. AWS Load Balancing and Scaling

## 5.1 What is Elastic Load Balancing?

Elastic Load Balancing distributes incoming traffic across registered targets.

Benefits:
- High availability.
- Traffic distribution.
- Health checking.
- Improved scalability.
- Reduced impact of unhealthy targets.

## 5.2 Types of Load Balancers

| Load Balancer | Layer | Main use |
|---|---|---|
| ALB | Layer 7 | HTTP/HTTPS applications |
| NLB | Layer 4 | TCP, UDP and TLS workloads requiring high performance or static IP support |
| GWLB | Layer 3 | Deploying and scaling network virtual appliances |

## 5.3 Application Load Balancer

ALB supports:
- Host-based routing.
- Path-based routing.
- HTTP/HTTPS listeners.
- Target groups.
- Health checks.
- Integration with EC2, ECS, IP targets and Lambda.

Example:

```text
example.com/api/*  -> API target group
example.com/web/*  -> Web target group
admin.example.com -> Admin target group
```

## 5.4 Target Groups

A target group defines the backend targets that receive traffic.

Targets can include:
- EC2 instances.
- IP addresses.
- Lambda functions.

Important settings:
- Protocol and port.
- Health check path.
- Health check interval.
- Healthy and unhealthy thresholds.
- Success codes.

## 5.5 Health Checks

Health checks determine whether a target is healthy enough to receive traffic.

Example:
- Protocol: HTTP.
- Port: 80.
- Path: `/health`.
- Expected response: 200.

If a target fails health checks, the load balancer stops routing new requests to it while it remains unhealthy.

## 5.6 Auto Scaling Integration

Typical architecture:

```text
Users
  |
ALB
  |
Target Group
  |
Auto Scaling Group
  |
EC2 instances across AZs
```

ASG maintains capacity, while ALB distributes traffic to healthy registered targets.

## 5.7 Cross-Zone Load Balancing

Cross-zone load balancing distributes traffic across targets in enabled Availability Zones rather than limiting distribution to targets in the same zone as the load balancer node. Behaviour and defaults vary by load balancer type and configuration.

## 5.8 502 vs 503 vs 504

| Error | Meaning | Common causes |
|---|---|---|
| 502 | Bad Gateway | Invalid or failed response from backend, connection reset |
| 503 | Service Unavailable | No healthy targets, overloaded service, unavailable backend |
| 504 | Gateway Timeout | Backend did not respond within timeout |

Troubleshooting:
1. Check ALB target health.
2. Check target application logs.
3. Check security groups.
4. Verify target port and health-check path.
5. Check backend response time.
6. Review ALB access logs and CloudWatch metrics.

---

# 6. AWS Storage Services

## 6.1 Amazon S3

Amazon Simple Storage Service is an object storage service.

Important concepts:
- Bucket: Container for objects.
- Object: Stored data.
- Key: Object identifier within a bucket.
- Versioning: Maintains multiple object versions.
- Lifecycle: Moves or expires objects based on rules.
- Replication: Copies objects to another bucket.
- Encryption: Protects stored data.

## 6.2 S3 Storage Classes

| Storage class | Use case |
|---|---|
| S3 Standard | Frequently accessed data |
| S3 Intelligent-Tiering | Data with changing or unknown access patterns |
| S3 Standard-IA | Infrequently accessed data |
| S3 One Zone-IA | Infrequent access where single-AZ storage is acceptable |
| S3 Glacier Instant Retrieval | Archive data requiring milliseconds retrieval |
| S3 Glacier Flexible Retrieval | Archive data with retrieval delay |
| S3 Glacier Deep Archive | Long-term archive with longer retrieval time |

Consider storage price, retrieval charges, minimum storage duration and retrieval time before choosing a class.

## 6.3 S3 Versioning

Versioning stores multiple versions of an object.

Benefits:
- Recover overwritten objects.
- Recover deleted objects using version history.
- Protect against accidental changes.

A delete marker is created for a normal delete operation in a versioned bucket; older versions may remain stored and incur charges.

## 6.4 S3 Lifecycle Policies

Lifecycle rules automatically transition or expire objects.

Example:
- Move older logs to an archive class.
- Expire temporary files after a defined period.
- Delete noncurrent versions after a retention period.

## 6.5 S3 Replication

- Same-Region Replication (SRR): Replicates objects within the same Region.
- Cross-Region Replication (CRR): Replicates objects to a different Region.

Replication requires appropriate versioning and IAM permissions and must be configured for the intended objects and replication scope.

## 6.6 S3 Encryption

Common options:
- SSE-S3: S3-managed encryption keys.
- SSE-KMS: AWS KMS keys.
- SSE-C: Customer-provided encryption keys.

Use encryption in transit through HTTPS and encryption at rest according to data classification and compliance requirements.

## 6.7 S3 Pre-signed URLs

A pre-signed URL provides temporary access to a specific S3 operation on an object.

Use cases:
- Temporary file downloads.
- Direct uploads.
- Sharing objects without making the bucket public.

## 6.8 S3 Troubleshooting

If S3 returns AccessDenied:

1. Check IAM identity policy.
2. Check bucket policy.
3. Check object ownership and ACL configuration if relevant.
4. Check explicit Deny statements.
5. Check KMS key permissions if using SSE-KMS.
6. Check VPC endpoint policies.
7. Check organization SCPs and permission boundaries.

Useful commands:

```bash
aws s3 ls
aws s3 cp file.txt s3://my-bucket/
aws s3 cp s3://my-bucket/file.txt .
aws s3api get-bucket-versioning --bucket my-bucket
```

## 6.9 EBS

Elastic Block Store provides persistent block storage for EC2.

Common volume types:
- General Purpose SSD: `gp3`, `gp2`.
- Provisioned IOPS SSD: `io1`, `io2`.
- Throughput Optimized HDD: `st1`.
- Cold HDD: `sc1`.

Important:
- EBS volumes are generally AZ-scoped.
- Snapshots are stored in AWS-managed snapshot infrastructure.
- Volumes can be resized, but the OS filesystem may also need expansion.
- Encryption can protect volumes and snapshots.

## 6.10 EFS

Elastic File System provides managed shared file storage for Linux workloads.

Use cases:
- Shared application files.
- Multiple EC2 instances accessing common files.
- Container persistent shared storage.

## 6.11 EBS vs EFS vs S3

| Service | Storage type | Typical use |
|---|---|---|
| EBS | Block | EC2 OS and application disks |
| EFS | Shared file | Shared Linux filesystem |
| S3 | Object | Backups, images, logs and static assets |

## 6.12 Other Storage Services

- FSx: Managed file systems for workloads requiring specific file-system technologies.
- Storage Gateway: Hybrid storage integration between on-premises environments and AWS.
- AWS Backup: Centralized backup management across supported AWS services.

---

# 7. AWS Database Services

## 7.1 Amazon RDS

Relational Database Service is a managed relational database service.

Supported engines include:
- MySQL.
- PostgreSQL.
- MariaDB.
- Oracle.
- SQL Server.

AWS manages many infrastructure operations, such as managed backups and maintenance capabilities, depending on configuration and engine.

## 7.2 RDS Multi-AZ

Multi-AZ improves database availability by maintaining a standby in another AZ for supported configurations.

Key point:
- Primarily used for high availability and failover.
- The standby is not normally used to serve read traffic.

## 7.3 RDS Read Replica

A read replica provides a copy of a database for read scaling.

Key points:
- Commonly used to offload read-heavy workloads.
- Replication is generally asynchronous.
- Replication lag can occur.
- It is not a direct replacement for a Multi-AZ availability design.

## 7.4 Multi-AZ vs Read Replica

| Multi-AZ | Read Replica |
|---|---|
| High availability and failover. | Read scaling. |
| Standby normally does not serve read traffic. | Can serve read queries. |
| Designed for availability. | Designed for additional read capacity. |
| Failover is managed for supported configurations. | Promotion is a separate operation or process. |

## 7.5 RDS Backups

- Automated backups: Support point-in-time recovery within the configured retention period.
- Manual snapshots: User-initiated backups retained until deleted.

## 7.6 Parameter and Option Groups

- Parameter group: Controls database engine configuration parameters.
- Option group: Enables supported additional database engine features.

## 7.7 Amazon Aurora

Aurora is a managed relational database compatible with MySQL or PostgreSQL.

Features:
- Distributed storage architecture.
- High availability design.
- Read replicas.
- Managed failover capabilities.
- Integration with AWS services.

## 7.8 DynamoDB

DynamoDB is a fully managed NoSQL key-value and document database.

Important concepts:
- Tables.
- Partition keys.
- Sort keys.
- Items and attributes.
- Provisioned capacity.
- On-demand capacity.
- Global secondary indexes (GSI).
- Local secondary indexes (LSI).
- DynamoDB Streams.
- TTL.

## 7.9 ElastiCache

Managed in-memory caching service supporting engines such as Redis OSS and Memcached.

Use cases:
- Session storage.
- Frequently accessed data.
- Reducing database load.
- Low-latency caching.

## 7.10 Database Connectivity Troubleshooting

If an application cannot connect to RDS:

1. Check RDS status.
2. Verify endpoint and port.
3. Check application credentials and secret retrieval.
4. Verify DB security group inbound rules.
5. Check application subnet routing.
6. Check NACLs and DNS resolution.
7. Check database connection limits.
8. Review database and application logs.

Example: Allow database port 5432 from the application security group rather than opening it to the entire internet.

---

# 8. Containers and Orchestration – ECR, ECS and EKS

## 8.1 Amazon ECR

Elastic Container Registry is a managed container image registry.

It stores:
- Docker images.
- OCI-compatible container images.
- Image tags.
- Image manifests.

Example:

```bash
aws ecr get-login-password --region ap-south-1 \
| docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-south-1.amazonaws.com
```

Tag and push:

```bash
docker tag myapp:latest <account-id>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest

docker push <account-id>.dkr.ecr.ap-south-1.amazonaws.com/myapp:latest
```

Best practices:
- Use immutable or unique image tags for release traceability.
- Scan images for vulnerabilities.
- Apply lifecycle policies.
- Avoid relying only on `latest`.

## 8.2 Amazon ECS

Elastic Container Service is AWS's managed container orchestration service.

Important components:

| Component | Purpose |
|---|---|
| Cluster | Logical grouping of ECS resources. |
| Task Definition | Blueprint for containers, resources, networking and configuration. |
| Task | Running instance of a task definition. |
| Service | Maintains desired task count and deployment behaviour. |
| Container Instance | EC2 host used with the EC2 launch type. |

## 8.3 ECS Launch Types

- EC2 launch type: Containers run on EC2 instances managed by the customer.
- Fargate launch type: AWS manages the underlying compute infrastructure.

## 8.4 ECS Task Definition

Defines:
- Container image.
- CPU and memory.
- Ports.
- Environment variables.
- Secrets references.
- Logging.
- IAM task role.
- Execution role.

Difference:
- Task execution role: Used by ECS/Fargate agent operations such as pulling images and sending logs.
- Task role: Permissions available to the application running inside the container.

## 8.5 ECS Service

An ECS service maintains the desired number of tasks and supports deployment strategies and load balancer integration.

Example:

```text
Desired tasks = 3
Running tasks = 3
```

If one task stops unexpectedly, the service can start a replacement to maintain desired capacity.

## 8.6 Amazon EKS

Elastic Kubernetes Service is AWS's managed Kubernetes service.

Architecture:

```text
            EKS Control Plane
       (Managed by AWS)
                 |
       ---------------------
       |                   |
    Worker Node         Worker Node
       |                   |
      Pods                Pods
       |                   |
       ---------------------
                 |
            AWS VPC
```

AWS manages the Kubernetes control plane. Customers manage worker capacity, workloads, networking integrations and other cluster configuration according to the chosen operating model.

## 8.7 EKS Node Groups

- Managed node groups: AWS manages node provisioning and lifecycle integration for EC2 worker nodes.
- Self-managed nodes: Customer manages worker-node lifecycle.
- Fargate profiles: Schedule eligible pods onto Fargate rather than customer-managed EC2 worker nodes.

## 8.8 IAM Roles for Service Accounts (IRSA)

IRSA allows Kubernetes service accounts to obtain AWS permissions through IAM role association using the cluster's OIDC provider.

Benefits:
- Fine-grained workload permissions.
- Avoids sharing node-level permissions with every pod.
- Supports least privilege.

## 8.9 EKS Pod Identity

EKS Pod Identity is another way to associate IAM roles with Kubernetes workloads.

It uses the EKS Pod Identity Agent and an association between a Kubernetes service account and an IAM role.

## 8.10 EKS Container Networking

EKS commonly uses the Amazon VPC CNI plugin to provide VPC networking for pods.

Troubleshooting considerations:
- Pod IP availability.
- Subnet IP exhaustion.
- Security groups.
- Route tables.
- CNI health.
- Network policies and cluster configuration.

## 8.11 Container Security

- Scan images.
- Use trusted base images.
- Avoid running as root where possible.
- Store secrets in Secrets Manager or Parameter Store.
- Use IAM roles for workloads.
- Apply least privilege.
- Patch base images.
- Avoid embedding credentials in images.

---

# 9. Serverless and Application Services

## 9.1 AWS Lambda

Lambda runs code without requiring you to manage servers.

Important concepts:
- Function.
- Runtime.
- Handler.
- Event source.
- Execution role.
- Timeout.
- Memory.
- Concurrency.
- Environment variables.
- Layers.

Use cases:
- Automation.
- Event-driven processing.
- API backends.
- Scheduled jobs.
- File processing.

## 9.2 Lambda Execution Role

The execution role defines the AWS permissions available to the Lambda function.

Example: A Lambda function that reads objects from S3 requires appropriate S3 read permissions.

## 9.3 Lambda Timeout

A Lambda function has a configurable execution timeout. If it exceeds that duration, the invocation fails with a timeout.

Troubleshoot:
- Slow external API calls.
- Database connections.
- Insufficient memory.
- VPC networking.
- Inefficient code.
- Long-running operations unsuitable for Lambda.

## 9.4 API Gateway

API Gateway creates and manages APIs.

Features:
- HTTP APIs.
- REST APIs.
- Authorization.
- Throttling.
- Routing.
- Integration with Lambda and backend services.

## 9.5 SQS

Simple Queue Service is a managed message queue.

Types:
- Standard: High throughput, at-least-once delivery and best-effort ordering.
- FIFO: Ordering guarantees and deduplication features within defined limits.

Use case: Decouple application components so that one service can process work asynchronously.

## 9.6 SNS

Simple Notification Service provides pub/sub messaging.

Use cases:
- Email notifications.
- SMS notifications.
- Fan-out to multiple SQS queues.
- Event notifications.

## 9.7 SQS vs SNS

| SQS | SNS |
|---|---|
| Message queue. | Pub/sub notification service. |
| Consumers poll messages or use supported integrations. | Pushes notifications to subscribers. |
| Messages remain available until consumed or expired. | Delivers messages to configured subscribers. |
| Useful for workload buffering. | Useful for fan-out notifications. |

## 9.8 EventBridge

EventBridge routes events between AWS services, applications and supported SaaS integrations.

Use cases:
- Scheduled tasks.
- Event-driven automation.
- Triggering Lambda.
- Application integration.

## 9.9 Step Functions

Step Functions coordinates multiple steps in a workflow.

Use cases:
- Multi-step automation.
- Retry and error handling.
- Serverless orchestration.
- Approval workflows.

## 9.10 Systems Manager

AWS Systems Manager helps manage and operate AWS resources.

Important features:
- Session Manager.
- Run Command.
- Patch Manager.
- Automation.
- Parameter Store.
- Inventory.

Session Manager allows secure instance access without requiring direct inbound SSH access, when configured with the necessary agent, IAM permissions and connectivity.

## 9.11 Secrets Manager vs Parameter Store

| Secrets Manager | Parameter Store |
|---|---|
| Dedicated secret management. | Configuration and parameter storage. |
| Supports managed rotation integrations for supported secrets. | Supports standard and advanced parameter tiers. |
| Commonly used for DB credentials and API secrets. | Commonly used for configuration and secure strings. |
| Additional service charges apply. | Pricing depends on tier and features. |

## 9.12 Route 53

Route 53 is AWS's managed DNS service.

Common records:
- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: Alias to another DNS name.
- MX: Mail server.
- TXT: Text records.
- NS: Name servers.

Routing policies:
- Simple.
- Weighted.
- Latency-based.
- Failover.
- Geolocation.
- Geoproximity.
- Multivalue answer.

## 9.13 CloudFront

CloudFront is a content delivery network (CDN).

Benefits:
- Caches content near users.
- Reduces latency.
- Reduces origin load.
- Supports HTTPS.
- Integrates with AWS security services.

## 9.14 WAF and Shield

- AWS WAF: Filters HTTP/HTTPS requests using web access control rules.
- AWS Shield: Provides DDoS protection. Shield Standard is automatically included for AWS customers; Shield Advanced provides additional protections and capabilities under its subscription model.

---

# 10. Monitoring and Auditing

## 10.1 Amazon CloudWatch

CloudWatch monitors AWS resources and applications.

Components:
- Metrics.
- Logs.
- Alarms.
- Dashboards.
- Events through integrations with EventBridge.

## 10.2 CloudWatch Metrics

Examples:
- EC2 CPU utilization.
- Network traffic.
- EBS volume metrics.
- ALB request count.
- Target response time.
- Lambda errors and duration.
- RDS database connections.

Note: EC2 memory and filesystem metrics generally require the CloudWatch Agent or another monitoring agent.

## 10.3 CloudWatch Logs

Used to collect and store logs.

Important concepts:
- Log groups.
- Log streams.
- Retention.
- Metric filters.
- Subscription filters.
- CloudWatch Logs Insights.

Example:

```bash
aws logs describe-log-groups
```

## 10.4 CloudWatch Alarms

Alarms monitor metrics and trigger actions based on configured thresholds.

Example:
- CPU exceeds 80% for a defined evaluation period.
- Trigger an SNS notification.
- Trigger an Auto Scaling action where configured.

## 10.5 CloudTrail

CloudTrail records AWS account activity and API events.

Useful for:
- Identifying who performed an API action.
- Investigating unauthorized activity.
- Auditing resource changes.
- Security investigations.

Example: If an EC2 instance was terminated, inspect CloudTrail events to identify the API caller and time.

## 10.6 AWS Config

AWS Config records resource configurations and evaluates compliance against rules.

Example:
- Identify S3 buckets without required encryption settings.
- Track security group changes.
- Check resource configuration compliance.

## 10.7 AWS Health Dashboard

Provides information about AWS service events and account-specific notifications that may affect resources.

## 10.8 Monitoring Best Practices

- Configure alarms for important metrics.
- Collect application and system logs.
- Use dashboards.
- Monitor resource capacity.
- Enable CloudTrail.
- Use VPC Flow Logs where useful.
- Set log retention policies.
- Configure actionable alerts.
- Create operational runbooks.

---

# 11. AWS Security

## 11.1 AWS KMS

Key Management Service creates and manages cryptographic keys.

Use cases:
- Encrypt EBS volumes.
- Encrypt S3 objects.
- Encrypt RDS databases.
- Encrypt application secrets.
- Control key usage through IAM and key policies.

Important concepts:
- Customer-managed keys.
- AWS-managed keys.
- Key policies.
- Grants.
- Rotation.

## 11.2 Encryption at Rest vs In Transit

| Encryption at rest | Encryption in transit |
|---|---|
| Protects stored data. | Protects data moving between systems. |
| EBS, S3 and RDS encryption. | HTTPS, TLS and secure connections. |
| Often uses KMS-backed keys. | Uses certificates and encryption protocols. |

## 11.3 GuardDuty

Threat detection service that analyzes supported AWS data sources and signals to identify suspicious activity.

## 11.4 Security Hub

Centralizes security findings from supported AWS security services and integrations.

## 11.5 Inspector

Assesses supported workloads for vulnerabilities and exposure, including eligible EC2 instances, container images and Lambda functions.

## 11.6 IAM Access Analyzer

Helps identify resources that are accessible externally or across accounts and supports policy validation.

## 11.7 AWS Organizations and SCPs

AWS Organizations centrally manages multiple AWS accounts.

Service Control Policies:
- Define maximum available permissions for member accounts.
- Do not grant permissions by themselves.
- Can restrict actions even when an IAM policy allows them.
- Do not apply to the management account in the same way they apply to member accounts.

## 11.8 Security Best Practices

1. Enable MFA.
2. Use IAM roles.
3. Follow least privilege.
4. Encrypt sensitive data.
5. Rotate exposed credentials.
6. Restrict public access.
7. Enable CloudTrail.
8. Use GuardDuty and Security Hub where appropriate.
9. Patch EC2 instances.
10. Secure backups.
11. Use private subnets for internal workloads.
12. Review IAM and network permissions regularly.

---

# 12. AWS DevOps and Automation

## 12.1 AWS CodeCommit

CodeCommit was AWS's managed Git source-control service. For new DevOps designs, use a currently supported source-control platform such as GitHub or GitLab and verify AWS service availability and migration requirements before planning around CodeCommit.

Important migration checks:
- Branches.
- Tags.
- Commit history.
- Large files.
- LFS objects.
- IAM and authentication.
- Webhooks and pipelines.
- Repository permissions.

## 12.2 AWS CodeBuild

Managed build service used to compile source code, run tests and create artifacts.

Typical workflow:
1. Source checkout.
2. Install dependencies.
3. Build application.
4. Run tests.
5. Generate artifacts.
6. Publish artifacts.

## 12.3 AWS CodeDeploy

Automates application deployments to supported compute environments, including EC2 and on-premises instances, Lambda and ECS.

Deployment strategies depend on the target platform.

## 12.4 AWS CodePipeline

Managed CI/CD orchestration service.

Typical stages:

```text
Source
  |
Build
  |
Test
  |
Approval
  |
Deploy
```

## 12.5 AWS CLI

Command-line interface for managing AWS services.

Check identity:

```bash
aws sts get-caller-identity
```

List EC2 instances:

```bash
aws ec2 describe-instances --region ap-south-1
```

List S3 buckets:

```bash
aws s3 ls
```

Check VPCs:

```bash
aws ec2 describe-vpcs
```

Check IAM roles:

```bash
aws iam list-roles
```

Specify a profile:

```bash
aws sts get-caller-identity --profile dev
```

## 12.6 Boto3

Boto3 is the AWS SDK for Python.

Example: List EC2 instances.

```python
import boto3

ec2 = boto3.client("ec2", region_name="ap-south-1")

response = ec2.describe_instances()

for reservation in response["Reservations"]:
    for instance in reservation["Instances"]:
        print(instance["InstanceId"], instance["State"]["Name"])
```

Use cases:
- Automating AWS resource management.
- Collecting inventory.
- Starting and stopping EC2 instances.
- Managing snapshots.
- Generating cost and resource reports.

## 12.7 CloudFormation

CloudFormation is AWS's Infrastructure as Code service.

It uses templates to create and manage AWS resources.

Important concepts:
- Templates.
- Stacks.
- Parameters.
- Resources.
- Outputs.
- Change sets.
- Stack updates and deletion.

## 12.8 Terraform on AWS

Terraform provisions AWS infrastructure using declarative configuration.

Typical workflow:

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
terraform destroy
```

Important concepts:
- Providers.
- Resources.
- Variables.
- Outputs.
- Modules.
- State.
- Remote backend.
- State locking.
- Data sources.

**Interview question: Why use Terraform instead of manually creating AWS resources?**

Terraform makes infrastructure repeatable, version-controlled and reviewable. It helps teams create consistent environments, automate provisioning and manage infrastructure changes through plans and state.

---

# 13. AWS Production Troubleshooting Scenarios

Use this structure for every production scenario:

1. Understand the symptom and impact.
2. Check service health and resource status.
3. Verify networking and security.
4. Inspect logs and metrics.
5. Identify the root cause.
6. Mitigate safely.
7. Validate recovery.
8. Document the incident and preventive actions.

## Scenario 1: EC2 instance is unreachable

**Possible causes:**
- Instance stopped or terminated.
- Security Group does not allow traffic.
- Incorrect route table.
- Missing public IP.
- SSH service stopped.
- Wrong key or username.
- NACL blocks traffic.

**Troubleshooting:**

```bash
aws ec2 describe-instances --instance-ids <instance-id>
aws ec2 describe-instance-status --instance-ids <instance-id>
```

Then verify:
- Instance status checks.
- Public/private IP.
- Security Group.
- Route table and IGW/NAT path.
- NACL.
- SSH service and OS firewall.

Use Systems Manager Session Manager if configured and available.

## Scenario 2: EC2 status checks are failing

There are two important checks:

- System status check: Underlying AWS infrastructure issue.
- Instance status check: Operating system or instance-level issue.

Actions:
1. Check AWS Health events.
2. Inspect system and instance status.
3. Review system logs and screenshots.
4. Check disk and memory pressure.
5. Use supported recovery or restart actions.
6. Validate application health after recovery.

## Scenario 3: ALB target is unhealthy

Possible causes:
- Application is not running.
- Incorrect health-check path.
- Wrong target port.
- Security Group blocks ALB traffic.
- Application returns an unexpected status code.
- Target startup takes too long.

Check:

```bash
aws elbv2 describe-target-health --target-group-arn <target-group-arn>
```

Resolution:
- Verify application process.
- Test health endpoint locally.
- Check target registration.
- Verify target port and Security Group.
- Check health-check configuration and logs.

## Scenario 4: Website returns 502

Possible causes:
- Backend connection reset.
- Application crash.
- Incorrect target protocol or port.
- Invalid backend response.
- Proxy configuration issue.

Actions:
1. Check ALB target health.
2. Inspect application logs.
3. Test backend locally.
4. Verify target port and protocol.
5. Review ALB access logs.
6. Restore healthy backend capacity.

## Scenario 5: Website returns 503

Possible causes:
- No healthy targets.
- Backend unavailable.
- Application overloaded.
- Deployment temporarily removed all healthy capacity.

Actions:
- Check target group health.
- Check ASG desired and healthy capacity.
- Inspect deployment events.
- Check application health and logs.
- Restore healthy capacity.

## Scenario 6: Website returns 504

Possible causes:
- Backend response is slow.
- Application is waiting for database.
- Network path is blocked.
- ALB idle timeout is reached.

Actions:
- Check application latency.
- Review database performance.
- Verify network connectivity.
- Review ALB and application timeout settings.
- Fix the slow dependency rather than simply increasing timeouts.

## Scenario 7: Auto Scaling Group is not launching instances

Check:
- Desired, minimum and maximum capacity.
- Launch template version.
- AMI availability.
- Instance type capacity.
- Subnet IP availability.
- EC2 service quotas.
- IAM instance profile.
- Launch failures and scaling activities.

Command:

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name <asg-name>
```

## Scenario 8: Private EC2 cannot access the internet

Check:
1. Private subnet route table.
2. NAT Gateway state.
3. NAT Gateway public subnet route to IGW.
4. NAT Gateway Elastic IP.
5. Security Group outbound rules.
6. NACL rules.
7. DNS resolution.
8. Network path and destination service.

Typical route:

```text
Private subnet:
0.0.0.0/0 -> NAT Gateway

Public subnet:
0.0.0.0/0 -> Internet Gateway
```

## Scenario 9: S3 returns AccessDenied

Check:
- IAM identity policy.
- Bucket policy.
- Explicit Deny.
- KMS key policy and permissions.
- VPC endpoint policy.
- Organization SCP.
- Object ownership and ACL settings where applicable.

Do not immediately grant `s3:*`. Identify the exact missing permission.

## Scenario 10: IAM role cannot be assumed

Check:
- Trust policy.
- Principal.
- `sts:AssumeRole` permission.
- External ID where required.
- Organization restrictions.
- Session policies and permissions boundaries.
- Cross-account role configuration.

Useful command:

```bash
aws sts get-caller-identity
```

## Scenario 11: RDS connections are exhausted

Possible causes:
- Connection leaks.
- Too many application workers.
- Missing connection pooling.
- Long-running idle connections.
- Traffic spike.

Actions:
1. Check database connections and CloudWatch metrics.
2. Inspect database sessions.
3. Check application connection pools.
4. Identify idle or leaked connections.
5. Scale or tune carefully.
6. Consider RDS Proxy where appropriate.

## Scenario 12: Lambda function times out

Check:
- CloudWatch logs.
- Function timeout.
- Memory and duration metrics.
- External API latency.
- Database connectivity.
- VPC networking.
- Retry and concurrency behaviour.

Improve:
- Code efficiency.
- Connection reuse.
- Memory allocation.
- Timeout configuration.
- Dependency performance.

## Scenario 13: EKS nodes are NotReady

Check:

```bash
kubectl get nodes
kubectl describe node <node-name>
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
```

Possible causes:
- Node resource pressure.
- CNI issues.
- kubelet problems.
- Network connectivity.
- Disk pressure.
- IAM or node-role configuration.
- Instance or underlying infrastructure issues.

## Scenario 14: EBS volume is full

Check:

```bash
df -h
lsblk
sudo du -sh /var/log/*
```

Resolution:
1. Identify large directories.
2. Check logs and temporary files.
3. Clean only safe, unnecessary files.
4. Expand EBS volume if required.
5. Extend the partition and filesystem where applicable.
6. Verify disk capacity and application health.

Do not delete unknown production files just to free disk space.

## Scenario 15: AWS costs suddenly increase

Check:
- AWS Cost Explorer.
- Cost and Usage Reports.
- NAT Gateway data processing.
- EC2 instance count and type.
- EBS volume and snapshot usage.
- S3 storage and requests.
- Data transfer.
- CloudWatch log ingestion and retention.
- Idle load balancers and resources.

Actions:
1. Identify service and account responsible.
2. Compare against previous usage.
3. Find the resource causing the increase.
4. Verify whether it is required.
5. Right-size or remove unnecessary resources safely.
6. Configure budgets and alerts.

## Scenario 16: Cross-account access fails

Check:
- Source account identity policy.
- Destination role trust policy.
- Correct role ARN.
- STS permission.
- External ID if required.
- SCPs and permission boundaries.
- Session policies.

## Scenario 17: Route 53 points to an incorrect endpoint

Check:

```bash
dig example.com
nslookup example.com
```

Then inspect:
- Hosted zone.
- Record type and value.
- Alias configuration.
- Routing policy.
- Health checks.
- TTL and resolver cache.

After correcting the record, verify DNS resolution again. Remember that caching can delay the visibility of changes.

## Scenario 18: CloudWatch is not receiving logs

Check:
- CloudWatch Agent status.
- IAM permissions.
- Log group and stream.
- Agent configuration.
- Network connectivity.
- Disk space.
- Timestamp and parsing settings.

Useful command:

```bash
sudo systemctl status amazon-cloudwatch-agent
```

Inspect agent logs and verify that the instance role has the required permissions.

---

# 14. AWS Interview Questions and Answers

## AWS Fundamentals

**1. What is AWS?**

AWS is a cloud platform providing compute, storage, networking, databases, security, monitoring and application services on demand.

**2. What is an AWS Region?**

A Region is a separate geographic area where AWS operates infrastructure.

**3. What is an Availability Zone?**

An AZ is an isolated location within a Region designed to improve fault isolation and availability.

**4. What is the Shared Responsibility Model?**

AWS manages security OF the cloud, while customers manage security IN the cloud. Responsibilities vary by service.

**5. What is the Well-Architected Framework?**

It provides architectural best practices across six pillars: operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.

**6. What is high availability?**

High availability means designing systems to remain operational with minimal downtime, commonly using redundancy and multi-AZ deployment.

## IAM

**7. What is IAM?**

IAM controls access to AWS services and resources.

**8. What is an IAM role?**

An IAM role is an identity with permissions that can be assumed to obtain temporary credentials.

**9. What is the difference between a user and a role?**

A user is an IAM identity that may have long-term credentials. A role is assumed by an authorized principal and provides temporary credentials.

**10. What is least privilege?**

Grant only the minimum permissions required to perform a task.

**11. What is STS?**

Security Token Service provides temporary credentials for authorized access.

**12. What is a trust policy?**

A trust policy defines which principals can assume a role.

**13. What is explicit Deny?**

An explicit Deny blocks a request even when another applicable policy allows it.

## EC2

**14. What is EC2?**

EC2 provides virtual compute instances in AWS.

**15. What is an AMI?**

An Amazon Machine Image is a template used to launch EC2 instances.

**16. What is the difference between EBS and instance store?**

EBS provides persistent block storage. Instance store is ephemeral local storage.

**17. What is user data?**

User data allows scripts or configuration to run during instance initialization.

**18. What is an Elastic IP?**

An Elastic IP is a static public IPv4 address allocated to an AWS account.

**19. What is an Auto Scaling Group?**

An ASG maintains the desired EC2 instance capacity and can scale within configured limits.

**20. What is a launch template?**

A launch template defines the configuration used to launch EC2 instances.

## VPC and Networking

**21. What is a VPC?**

A VPC is a logically isolated network in AWS.

**22. What is a public subnet?**

A subnet with a route to an Internet Gateway for direct internet connectivity.

**23. What is a private subnet?**

A subnet without a direct route to an Internet Gateway for direct internet access.

**24. What is an Internet Gateway?**

It provides internet connectivity between a VPC and the internet.

**25. What is a NAT Gateway?**

It allows private subnet resources to initiate outbound IPv4 internet connections.

**26. What is the difference between Security Groups and NACLs?**

Security Groups are stateful and operate at network-interface level. NACLs are stateless and operate at subnet level.

**27. What is VPC Peering?**

It privately connects two VPCs, but does not provide transitive routing.

**28. What is Transit Gateway?**

It provides centralized connectivity between multiple VPCs and on-premises networks.

**29. What is a VPC endpoint?**

It provides private connectivity to supported AWS services without requiring an internet gateway or NAT for that service path.

## Load Balancing and Scaling

**30. What is an ALB?**

An Application Load Balancer distributes HTTP/HTTPS traffic using Layer 7 routing features.

**31. What is an NLB?**

A Network Load Balancer distributes Layer 4 traffic such as TCP and UDP.

**32. What is a target group?**

A target group contains registered backend targets that receive load-balanced traffic.

**33. What is a health check?**

A health check determines whether a target is healthy enough to receive traffic.

**34. What is the difference between vertical and horizontal scaling?**

Vertical scaling increases the capacity of one instance. Horizontal scaling adds more instances.

## Storage

**35. What is S3?**

S3 is an object storage service.

**36. What is S3 versioning?**

It maintains multiple versions of an object.

**37. What is an S3 lifecycle policy?**

It automates object transitions and expiration based on configured rules.

**38. What is a pre-signed URL?**

A pre-signed URL grants temporary access to a specific S3 operation.

**39. What is the difference between EBS, EFS and S3?**

EBS is block storage, EFS is shared file storage, and S3 is object storage.

## Databases

**40. What is RDS?**

RDS is a managed relational database service.

**41. What is the difference between Multi-AZ and Read Replica?**

Multi-AZ supports availability and failover. Read replicas primarily support read scaling.

**42. What is Aurora?**

Aurora is a managed relational database compatible with MySQL and PostgreSQL.

**43. What is DynamoDB?**

DynamoDB is a managed NoSQL key-value and document database.

**44. What is ElastiCache?**

It provides managed in-memory caching to reduce latency and database load.

## Containers and Serverless

**45. What is ECR?**

ECR is a managed container image registry.

**46. What is ECS?**

ECS is AWS's managed container orchestration service.

**47. What is EKS?**

EKS is AWS's managed Kubernetes service.

**48. What is Fargate?**

Fargate provides serverless compute for eligible container workloads without managing underlying servers.

**49. What is IRSA?**

IAM Roles for Service Accounts allows EKS workloads to use IAM roles through Kubernetes service accounts and OIDC.

**50. What is Lambda?**

Lambda runs code in response to events without requiring customers to manage servers.

**51. What is SQS?**

SQS is a managed message queue.

**52. What is SNS?**

SNS is a managed pub/sub notification service.

**53. What is EventBridge?**

EventBridge routes events between AWS services, applications and supported SaaS systems.

## Monitoring and Security

**54. What is CloudWatch?**

CloudWatch monitors metrics, logs and alarms for AWS resources and applications.

**55. What is CloudTrail?**

CloudTrail records AWS account activity and API events for auditing and investigations.

**56. What is AWS Config?**

AWS Config records resource configurations and evaluates compliance.

**57. What is KMS?**

KMS manages cryptographic keys used for encryption and decryption operations.

**58. What is GuardDuty?**

GuardDuty detects suspicious activity and potential threats in AWS environments.

**59. What is AWS WAF?**

WAF filters HTTP/HTTPS requests using configurable rules.

**60. What is AWS Organizations?**

Organizations centrally manages multiple AWS accounts and supports policies such as SCPs.

---

# 15. Hands-on AWS Exercises

**Important:** AWS resources can incur charges. Use a dedicated test account, set a budget alert, use the smallest suitable resources and clean up immediately after practice. Do not create NAT Gateways, EKS clusters or continuously running infrastructure unless you have checked the cost first.

## Level 1 – AWS Fundamentals and IAM

### Exercise 1: AWS CLI Setup

Tasks:
1. Install AWS CLI.
2. Configure an approved profile.
3. Check caller identity.
4. List available Regions.
5. Explore basic EC2 and S3 commands.

Commands:

```bash
aws configure --profile dev
aws sts get-caller-identity --profile dev
aws ec2 describe-regions --profile dev
aws s3 ls --profile dev
```

Do not place access keys in GitHub or shell scripts.

### Exercise 2: IAM Role and Policy

Tasks:
1. Create a test IAM role.
2. Create a least-privilege policy.
3. Configure a trust relationship.
4. Attach the role to an approved test resource.
5. Verify access.
6. Test an operation that should be denied.

### Exercise 3: IAM Troubleshooting

Simulate:
- Missing permission.
- Explicit Deny.
- Incorrect trust relationship.
- Expired or invalid credentials.

Use `aws sts get-caller-identity`, IAM policy inspection and CloudTrail where appropriate.

## Level 2 – EC2

### Exercise 4: Launch an EC2 Instance

Tasks:
1. Select an appropriate AMI.
2. Create a Security Group.
3. Launch a small instance.
4. Connect using Session Manager or SSH.
5. Install Nginx.
6. Verify the web page.
7. Stop and terminate the instance after practice.

### Exercise 5: EC2 Troubleshooting

Simulate and investigate:
- SSH connection failure.
- Application not running.
- Port not listening.
- Disk space full.
- High CPU usage.
- Failed status checks.

Useful commands:

```bash
df -h
free -m
top
ss -tulnp
systemctl status nginx
journalctl -u nginx
```

## Level 3 – VPC and Networking

### Exercise 6: Create a VPC

Tasks:
1. Create a VPC.
2. Create public and private subnets.
3. Create and attach an Internet Gateway.
4. Configure route tables.
5. Associate subnets with route tables.
6. Verify connectivity.

### Exercise 7: Security Group and NACL

Tasks:
1. Create a Security Group.
2. Allow only required application traffic.
3. Test access from an allowed source.
4. Deny access from an unauthorized source.
5. Practise NACL rules and return traffic behaviour.

### Exercise 8: Private Subnet Connectivity

Understand and diagram:
- Private subnet routing.
- NAT Gateway.
- Public subnet routing.
- Internet Gateway.
- VPC endpoints.

If you create a NAT Gateway, delete it immediately after the lab because it has ongoing charges.

### Exercise 9: VPC Troubleshooting

Practise diagnosing:
- Missing route.
- Incorrect CIDR.
- Security Group block.
- NACL block.
- DNS failure.
- Private EC2 internet connectivity failure.

## Level 4 – Load Balancing and Scaling

### Exercise 10: ALB and Target Groups

Tasks:
1. Launch two test web instances across different AZs.
2. Install a web server on both.
3. Create a target group.
4. Create an ALB.
5. Register both targets.
6. Configure a health check.
7. Verify traffic distribution.
8. Remove all resources after testing.

### Exercise 11: Auto Scaling Group

Tasks:
1. Create a launch template.
2. Create an Auto Scaling Group.
3. Configure minimum, desired and maximum capacity.
4. Configure a scaling policy.
5. Observe scaling activities.
6. Test instance replacement.
7. Clean up.

## Level 5 – Storage and Database

### Exercise 12: S3

Tasks:
1. Create a private bucket.
2. Upload files.
3. Enable versioning.
4. Configure lifecycle rules.
5. Test a pre-signed URL.
6. Configure encryption.
7. Test access restrictions.
8. Delete test objects and bucket.

### Exercise 13: EBS

Tasks:
1. Attach an additional EBS volume to a test instance.
2. Format and mount it.
3. Create a test file.
4. Take a snapshot.
5. Expand the volume in a test scenario.
6. Extend the filesystem.
7. Clean up.

### Exercise 14: RDS

Tasks:
1. Study DB subnet groups.
2. Create a test database only if cost-approved.
3. Configure a private database Security Group.
4. Connect from an approved application instance.
5. Test credentials and connection failures.
6. Study automated backups and snapshots.
7. Delete the test database and retained resources when finished.

## Level 6 – Containers and Serverless

### Exercise 15: ECR

Tasks:
1. Create a repository.
2. Build a Docker image.
3. Authenticate to ECR.
4. Tag the image.
5. Push the image.
6. Pull and run the image.
7. Delete the repository after testing.

### Exercise 16: ECS

Tasks:
1. Create an ECS task definition.
2. Deploy a simple container.
3. Run it using an appropriate launch type.
4. Configure an ECS service.
5. Integrate with a test ALB if cost-approved.
6. Inspect task logs and events.
7. Clean up.

### Exercise 17: EKS Concepts

Use a local Kubernetes environment where possible to practise Kubernetes concepts without paying for an EKS control plane.

Tasks:
1. Understand EKS control-plane architecture.
2. Study managed node groups.
3. Understand IRSA and Pod Identity.
4. Study VPC CNI and pod networking.
5. Practise `kubectl` troubleshooting locally.

Only create a real EKS cluster when the cost and cleanup plan are understood.

### Exercise 18: Lambda and S3 Trigger

Tasks:
1. Create a small Lambda function.
2. Assign an execution role.
3. Trigger it using a test event.
4. Configure a test S3 event notification if required.
5. Check CloudWatch logs.
6. Test an intentional failure.
7. Delete the function and related resources.

## Level 7 – Monitoring, Security and Automation

### Exercise 19: CloudWatch

Tasks:
1. Inspect EC2 metrics.
2. Create a CloudWatch alarm.
3. Configure an SNS notification.
4. Generate a test alarm condition.
5. Inspect logs.
6. Practise CloudWatch Logs Insights queries.

### Exercise 20: CloudTrail

Tasks:
1. Inspect management events.
2. Find an EC2 API event.
3. Identify the caller.
4. Identify the timestamp and source.
5. Explain how you would investigate an unexpected resource change.

### Exercise 21: AWS Security

Tasks:
1. Create a least-privilege IAM policy.
2. Configure an encrypted S3 bucket.
3. Study KMS key policies.
4. Review Security Group exposure.
5. Inspect GuardDuty and Security Hub findings where enabled.
6. Study secret rotation and credential protection.

### Exercise 22: Boto3 Automation

Create scripts to:
- List EC2 instances.
- Find stopped instances.
- List S3 buckets.
- Report unattached EBS volumes.
- Collect resource information by Region.

Start with read-only inventory scripts. Add modification or deletion actions only after testing and adding safeguards.

---

# 16. AWS Architecture and Design Interview Questions

**1. How would you design a highly available three-tier application?**

I would create a VPC with public, private application and private database subnets across at least two AZs. An ALB would receive traffic from users and distribute it to application instances managed by an ASG or container service. The database would use an appropriate Multi-AZ design. I would add IAM roles, monitoring, backups and security controls.

**2. How would you secure an EC2 instance?**

Use private subnets where possible, restrict Security Groups, avoid public SSH, use Systems Manager Session Manager, attach an IAM role, patch the OS, encrypt EBS and monitor activity.

**3. How would you reduce AWS costs?**

Use Cost Explorer and billing reports to identify expensive services, right-size compute, remove unused resources, optimize storage lifecycle policies, monitor data transfer and use suitable purchasing options for predictable workloads.

**4. How would you design an application for traffic spikes?**

Use an ALB, horizontally scalable application instances or containers, Auto Scaling, caching and asynchronous queues where appropriate. Monitor latency, error rate and capacity.

**5. How would you secure communication between application and database tiers?**

Place the database in private subnets and allow its database port only from the application Security Group. Use TLS where supported, secure credentials in Secrets Manager or Parameter Store, and enable encryption at rest.

**6. How would you handle an AZ failure?**

Deploy application capacity across multiple AZs, use an appropriate Multi-AZ database configuration, configure load-balancer health checks and verify that sufficient capacity remains after one AZ is unavailable.

**7. How would you deploy an application without downtime?**

Use a deployment strategy such as rolling, blue/green or canary, depending on the platform. Configure health checks, keep sufficient healthy capacity, verify the new version and retain a rollback path.

**8. How would you investigate a sudden production outage?**

First identify impact and affected components. Check AWS Health, ALB health, EC2/ECS/EKS status, CloudWatch metrics, logs, recent deployments and network connectivity. Mitigate the issue, validate recovery and complete an RCA.

---

# 17. AWS Quick Revision Cheat Sheet

| Requirement | AWS service or concept |
|---|---|
| Virtual servers | EC2 |
| Object storage | S3 |
| Block storage | EBS |
| Shared file storage | EFS |
| Virtual network | VPC |
| Internet connectivity | Internet Gateway |
| Private outbound IPv4 connectivity | NAT Gateway |
| Access control | IAM |
| Temporary credentials | STS |
| HTTP/HTTPS load balancing | ALB |
| TCP/UDP load balancing | NLB |
| Automatic EC2 scaling | Auto Scaling |
| Managed relational database | RDS |
| MySQL/PostgreSQL-compatible database | Aurora |
| NoSQL database | DynamoDB |
| In-memory cache | ElastiCache |
| Container registry | ECR |
| Container orchestration | ECS |
| Managed Kubernetes | EKS |
| Serverless compute | Lambda |
| Message queue | SQS |
| Pub/sub notifications | SNS |
| Event routing | EventBridge |
| DNS | Route 53 |
| CDN | CloudFront |
| Monitoring and logs | CloudWatch |
| API auditing | CloudTrail |
| Resource compliance | AWS Config |
| Encryption keys | KMS |
| Secrets storage | Secrets Manager |
| Parameter storage | Systems Manager Parameter Store |
| Threat detection | GuardDuty |
| Security findings | Security Hub |
| Vulnerability management | Inspector |
| Web application firewall | WAF |
| DDoS protection | Shield |
| Infrastructure as Code | CloudFormation / Terraform |
| Python AWS automation | Boto3 |

---

# 18. Final AWS Interview Self-Assessment

## Fundamentals
- [ ] Explain Regions and Availability Zones.
- [ ] Explain the Shared Responsibility Model.
- [ ] Understand the Well-Architected Framework.
- [ ] Explain high availability and scalability.
- [ ] Draw a three-tier architecture.

## IAM
- [ ] Create users, roles and policies.
- [ ] Explain trust and permissions policies.
- [ ] Understand STS and AssumeRole.
- [ ] Troubleshoot AccessDenied.
- [ ] Explain least privilege and explicit Deny.

## Compute and Networking
- [ ] Launch and troubleshoot EC2.
- [ ] Understand AMIs, EBS and user data.
- [ ] Explain Auto Scaling Groups.
- [ ] Create a VPC with public and private subnets.
- [ ] Explain IGW, NAT and VPC endpoints.
- [ ] Troubleshoot route tables, Security Groups and NACLs.
- [ ] Explain VPC Peering and Transit Gateway.

## Load Balancing and Storage
- [ ] Explain ALB, NLB and target groups.
- [ ] Troubleshoot unhealthy targets.
- [ ] Understand S3 versioning and lifecycle.
- [ ] Explain EBS, EFS and S3.
- [ ] Understand snapshots and replication.

## Databases and Containers
- [ ] Explain RDS Multi-AZ and read replicas.
- [ ] Troubleshoot database connectivity.
- [ ] Understand DynamoDB and ElastiCache.
- [ ] Push and pull images using ECR.
- [ ] Explain ECS tasks and services.
- [ ] Explain EKS architecture, node groups and IAM integration.

## Serverless and Monitoring
- [ ] Explain Lambda and API Gateway.
- [ ] Understand SQS, SNS and EventBridge.
- [ ] Explain Route 53 and CloudFront.
- [ ] Create CloudWatch alarms.
- [ ] Explain CloudTrail and AWS Config.

## Security and Automation
- [ ] Explain KMS and encryption.
- [ ] Understand GuardDuty and Security Hub.
- [ ] Use AWS CLI.
- [ ] Write basic Boto3 scripts.
- [ ] Explain Terraform and CloudFormation.
- [ ] Understand AWS CI/CD services.

## Production Scenarios
- [ ] Troubleshoot EC2 connectivity.
- [ ] Troubleshoot 502/503/504.
- [ ] Troubleshoot ALB target health.
- [ ] Troubleshoot ASG scaling.
- [ ] Troubleshoot private subnet connectivity.
- [ ] Troubleshoot S3 AccessDenied.
- [ ] Troubleshoot IAM role assumption.
- [ ] Troubleshoot RDS connections.
- [ ] Troubleshoot Lambda timeouts.
- [ ] Troubleshoot EKS nodes.
- [ ] Investigate unexpected AWS costs.

---

# 19. How to Document AWS Labs in GitHub

Recommended folder structure:

```text
cloud-devops-sre-interview-preparation/
│
├── 04-aws-cloud/
│   ├── aws-cloud-notes.md
│   ├── aws-cli-cheatsheet.md
│   ├── iam/
│   │   ├── iam-notes.md
│   │   └── iam-troubleshooting.md
│   ├── ec2/
│   │   ├── ec2-labs.md
│   │   └── ec2-troubleshooting.md
│   ├── vpc-networking/
│   │   ├── vpc-architecture.md
│   │   └── networking-scenarios.md
│   ├── load-balancing-autoscaling/
│   ├── storage/
│   ├── databases/
│   ├── containers/
│   ├── serverless/
│   ├── monitoring/
│   ├── security/
│   ├── automation/
│   └── production-scenarios/
│
└── README.md
```

For every lab, document:

```markdown
# Lab: [Lab Name]

## Objective
What am I trying to achieve?

## Architecture
Explain the AWS resources and traffic flow.

## Prerequisites
List the required services and permissions.

## Implementation
Document the steps and commands.

## Expected Result
Explain what should happen.

## Failure Simulation
Intentionally introduce a safe test failure.

## Troubleshooting
Document the symptoms, investigation and root cause.

## Resolution
Explain the fix and verification.

## Cost and Cleanup
List resources created, possible charges and cleanup steps.

## Interview Explanation
Summarize how to explain this lab in an interview.
```

**Final preparation strategy:** Understand the concepts, draw the architecture, execute the relevant AWS CLI commands, practise the failure scenarios and document the recovery process. For interviews, be particularly strong in IAM, EC2, VPC, Security Groups, ALB, Auto Scaling, S3, RDS, CloudWatch and production troubleshooting.