# 05. Microsoft Azure Cloud – Interview Preparation Notes

**Target roles:** DevOps Engineer | Azure Cloud Engineer | Cloud Operations Engineer | SRE | Platform Engineer  
**Experience level:** 1–3 Years  
**Objective:** Understand Azure services, explain architecture, troubleshoot production issues, and perform common operations using Azure Portal, CLI, and YAML pipelines.

---

# 1. Azure Fundamentals

## 1.1 What is Microsoft Azure?

Microsoft Azure is Microsoft's cloud computing platform. It provides infrastructure, platforms, databases, networking, storage, security, monitoring, and DevOps services.

### Main cloud service models

| Model | Meaning | Example |
|---|---|---|
| IaaS | Manage OS, applications and infrastructure configuration | Azure Virtual Machines |
| PaaS | Deploy applications without managing the underlying OS | Azure App Service |
| SaaS | Use a ready-to-use software application | Microsoft 365 |

### Cloud deployment models

- **Public cloud:** Infrastructure provided over the internet by a cloud provider.
- **Private cloud:** Infrastructure dedicated to one organization.
- **Hybrid cloud:** Combination of on-premises infrastructure and public cloud.
- **Multi-cloud:** Using multiple cloud providers.

## 1.2 Azure global infrastructure

- **Region:** Geographic area containing Azure datacenters.
- **Availability Zone:** Physically separate datacenter location within a supported region, with independent power, cooling and networking.
- **Region pair:** Two regions associated for certain platform-level disaster recovery considerations.
- **Availability Set:** Distributes VMs across fault and update domains within a datacenter.
- **Edge locations / points of presence:** Support services such as Azure Front Door and content delivery.

**Interview point:** Availability Zones protect against datacenter-level failures. Region-level disaster recovery requires a separate regional design.

## 1.3 Azure resource hierarchy

Understand this hierarchy:

```text
Microsoft Entra Tenant
    |
    +-- Management Groups
            |
            +-- Subscriptions
                    |
                    +-- Resource Groups
                            |
                            +-- Resources
                                - Virtual Machines
                                - VNets
                                - Storage Accounts
                                - Databases
```

| Component | Purpose |
|---|---|
| Tenant | Identity boundary associated with Microsoft Entra ID |
| Management Group | Organizes multiple subscriptions |
| Subscription | Billing and resource-management boundary |
| Resource Group | Logical container for related resources |
| Resource | Individual Azure service, such as VM or VNet |

**Important:** A resource group is not a physical boundary. Resources in a resource group can be deployed in different regions.

## 1.4 Azure Resource Manager (ARM)

ARM is Azure's deployment and management layer.

It supports:
- Creating, updating and deleting resources.
- Role-based access control.
- Resource tagging and policy enforcement.
- Infrastructure as Code through ARM templates and Bicep.
- Resource deployment and dependency management.

### ARM template vs Bicep vs Terraform

| Tool | Purpose |
|---|---|
| ARM template | Azure-native declarative JSON deployment |
| Bicep | Simpler declarative language that compiles to ARM templates |
| Terraform | Multi-cloud Infrastructure as Code tool |

## 1.5 Azure management tools

- **Azure Portal:** Web-based graphical interface.
- **Azure CLI:** Command-line management using `az`.
- **Azure PowerShell:** Management through PowerShell cmdlets.
- **Cloud Shell:** Browser-accessible shell with Azure CLI and PowerShell.

### Essential commands

```bash
# Login
az login

# Show current subscription
az account show

# List subscriptions
az account list -o table

# Select subscription
az account set --subscription "<subscription-id>"

# List resource groups
az group list -o table

# List resources
az resource list -o table

# Show current account
az account show --query "{name:name, id:id, tenantId:tenantId}"
```

---

# 2. Identity and Access Management

## 2.1 Microsoft Entra ID

Microsoft Entra ID (formerly Azure Active Directory) is Microsoft's cloud-based identity and access management service.

It handles:
- User authentication.
- Application identities.
- Single sign-on (SSO).
- Multi-factor authentication (MFA).
- Conditional Access.
- Identity protection.

**Authentication:** Verifies who you are.

**Authorization:** Determines what you are allowed to access.

## 2.2 Users, groups and service principals

| Identity | Purpose |
|---|---|
| User | Represents a person |
| Group | Organizes users and simplifies access management |
| Service principal | Application identity used to access resources |
| Managed identity | Azure-managed identity for an Azure resource |

### Service principal

A service principal represents an application in a Microsoft Entra tenant.

Example: An Azure DevOps pipeline uses a service connection backed by a service principal or another supported identity mechanism to deploy infrastructure.

### Managed identity

Managed identities allow Azure resources to authenticate to other Azure services without storing passwords or client secrets in application code.

Types:

- **System-assigned:** Created for one Azure resource and deleted when that resource is deleted.
- **User-assigned:** Created independently and can be attached to multiple supported resources.

Example: An Azure VM needs to read secrets from Azure Key Vault.

Instead of storing credentials inside the VM:

1. Enable a managed identity.
2. Grant the identity appropriate Key Vault permissions.
3. Application obtains an access token.
4. Application accesses Key Vault.

## 2.3 Azure RBAC

Azure Role-Based Access Control controls who can perform which actions on Azure resources.

Three important components:

- **Security principal:** User, group, service principal or managed identity.
- **Role definition:** Permissions allowed or denied.
- **Scope:** Where the permissions apply.

Common built-in roles:

| Role | Permission |
|---|---|
| Owner | Manage resources and assign access |
| Contributor | Manage resources but cannot grant Azure RBAC access |
| Reader | View resources |
| User Access Administrator | Manage access assignments |
| Virtual Machine Contributor | Manage virtual machines |

### RBAC scope hierarchy

```text
Management Group
      |
Subscription
      |
Resource Group
      |
Individual Resource
```

Permissions assigned at a higher scope can be inherited by lower scopes.

**Principle of least privilege:** Give only the permissions required for the task.

### Custom roles

Create custom roles when built-in roles provide more permissions than required or do not match the access requirement.

A custom role defines permitted actions, not-actions, assignable scopes and other role properties.

## 2.4 Conditional Access

Conditional Access evaluates signals such as:

- User identity.
- Device compliance.
- Location.
- Application.
- Sign-in risk.

It can enforce MFA, block access or require compliant devices.

## 2.5 Service connections in Azure DevOps

A service connection allows an Azure DevOps pipeline to authenticate with external services such as Azure subscriptions.

Common authentication approaches include:
- Workload identity federation.
- Service principal with a secret or certificate.
- Managed identity in supported agent environments.

**Best practice:** Prefer workload identity federation where supported to avoid long-lived client secrets.

---

# 3. Azure Compute Services

## 3.1 Azure Virtual Machines

Azure Virtual Machines provide IaaS compute resources.

You manage:
- Operating system.
- Installed packages.
- Application runtime.
- VM configuration.
- Security configuration.
- Patching responsibilities, depending on the management setup.

Azure manages the underlying physical infrastructure.

### VM components

- VM size: CPU and memory capacity.
- OS disk: Operating system storage.
- Data disk: Additional storage.
- NIC: Network interface.
- NSG: Network security rules.
- Public/private IP: Network connectivity.

### VM lifecycle

```text
Create VM
   |
Configure Networking
   |
Attach Disks
   |
Install Packages
   |
Deploy Application
   |
Configure Monitoring
   |
Maintain and Patch
```

### Essential CLI commands

```bash
# List VMs
az vm list -o table

# Show VM details
az vm show -g <resource-group> -n <vm-name>

# Start VM
az vm start -g <resource-group> -n <vm-name>

# Stop VM
az vm stop -g <resource-group> -n <vm-name>

# Deallocate VM
az vm deallocate -g <resource-group> -n <vm-name>

# Restart VM
az vm restart -g <resource-group> -n <vm-name>

# List VM sizes
az vm list-sizes -l <region> -o table
```

**Stop vs Deallocate:** Stopping an Azure VM from inside the guest OS does not necessarily stop compute billing. Deallocation releases compute capacity and normally stops VM compute charges, although disks and other resources can still incur charges.

## 3.2 Availability Sets

Availability Sets improve VM availability within a datacenter.

- **Fault domain:** Separates VMs across infrastructure groups with independent power and network components.
- **Update domain:** Separates VMs into groups that are rebooted during planned maintenance.

Availability Sets do not provide the same physical datacenter isolation as Availability Zones.

## 3.3 Virtual Machine Scale Sets (VMSS)

VM Scale Sets allow you to deploy and manage groups of load-balanced VMs.

Features:
- Autoscaling.
- Multiple VM instances.
- Integration with load balancing.
- Instance health management.
- Rolling upgrades, depending on configuration.

Example:

```text
Users
  |
Load Balancer
  |
VM Scale Set
  |
+----------+----------+
| VM 1     | VM 2     |
+----------+----------+
```

## 3.4 Azure App Service

Azure App Service is a PaaS platform for hosting web applications and APIs.

Advantages:
- Managed application hosting.
- Built-in TLS support.
- Deployment slots.
- Autoscaling options.
- Monitoring integration.
- Reduced OS management.

Deployment slots allow deployment to a staging environment before swapping into production.

## 3.5 Azure Functions

Azure Functions provides serverless, event-driven compute.

Triggers include:
- HTTP.
- Timer.
- Queue.
- Blob.
- Event Grid.

Example: A function processes a message whenever a new message arrives in a queue.

Important concepts:
- Trigger.
- Binding.
- Execution timeout.
- Hosting plan.
- Scaling.
- Managed identity.
- Application settings.

## 3.6 Azure Container Instances (ACI)

ACI runs containers without requiring you to manage VMs or a Kubernetes cluster.

Useful for:
- Short-lived workloads.
- Simple container execution.
- Development and testing.
- Lightweight jobs.

## 3.7 Azure Container Apps

Azure Container Apps provides managed container application hosting with features such as scaling, revisions, ingress and integration with event-driven workloads.

Useful when you need containerized applications without managing Kubernetes directly.

## 3.8 Azure Kubernetes Service (AKS)

AKS is Azure's managed Kubernetes service.

Architecture:

```text
Developer
   |
Azure Container Registry (ACR)
   |
AKS Cluster
   |
Control Plane (Azure managed)
   |
Worker Nodes
   |
Pods
   |
Containers
```

Important concepts:
- Cluster.
- Node pool.
- Node.
- Pod.
- Deployment.
- Service.
- Ingress.
- ConfigMap.
- Secret.
- Persistent Volume.
- Autoscaling.
- Azure Container Registry.

**Control plane:** Azure manages the Kubernetes control plane for AKS.

**Worker nodes:** Run application pods. They can be managed through supported AKS node pool configurations.

**ACR:** Azure Container Registry stores container images.

### Useful AKS commands

```bash
# List clusters
az aks list -o table

# Get cluster credentials
az aks get-credentials \
  --resource-group <resource-group> \
  --name <aks-cluster>

# View nodes
kubectl get nodes

# View pods
kubectl get pods -A

# Describe pod
kubectl describe pod <pod-name> -n <namespace>

# View logs
kubectl logs <pod-name> -n <namespace>

# Previous container logs
kubectl logs <pod-name> -n <namespace> --previous

# View services
kubectl get svc -A

# View events
kubectl get events -A --sort-by=.lastTimestamp
```

---

# 4. Azure Networking

**This is one of the most important sections for Cloud, DevOps and SRE interviews.**

## 4.1 Azure Virtual Network (VNet)

A Virtual Network is a logically isolated private network in Azure.

It allows Azure resources to communicate with:
- Other resources in the same VNet.
- Resources in connected VNets.
- On-premises networks.
- The internet, when routing and security configuration permit.

Example:

```text
                 Internet
                    |
              Public IP
                    |
               Application
                    |
        +-----------------------+
        |       Azure VNet      |
        |                       |
        |  Web Subnet           |
        |  10.0.1.0/24          |
        |       |               |
        |  App Subnet           |
        |  10.0.2.0/24          |
        |       |               |
        |  Database Subnet      |
        |  10.0.3.0/24          |
        +-----------------------+
```

### VNet components

- Address space: CIDR range assigned to the VNet.
- Subnet: Smaller network range inside the VNet.
- NIC: Network interface attached to a VM.
- Private IP: Internal network address.
- Public IP: Internet-facing address.
- NSG: Network traffic filtering rules.
- Route table: Controls network traffic paths.

Example:

```text
VNet: 10.0.0.0/16

Web subnet:  10.0.1.0/24
App subnet:  10.0.2.0/24
DB subnet:   10.0.3.0/24
```

Avoid overlapping CIDR ranges when connecting networks.

## 4.2 Network Security Groups (NSGs)

NSGs filter inbound and outbound traffic using security rules.

Rules include:
- Source.
- Destination.
- Protocol.
- Source port.
- Destination port.
- Action: Allow or Deny.
- Priority.

Lower numerical priority values are evaluated first.

Example:

| Priority | Port | Action |
|---|---:|---|
| 100 | 22 | Allow from admin IP |
| 110 | 80 | Allow |
| 120 | 443 | Allow |
| 200 | 3389 | Deny |
| Default | Other | Default rules |

NSGs can be associated with supported network interfaces or subnets.

**Important:** If NSGs are applied at multiple points, traffic must satisfy the applicable security rules at each point.

## 4.3 Azure Firewall

Azure Firewall is a managed, centralized network security service.

It supports:
- Network rules.
- Application rules.
- NAT rules.
- Centralized traffic inspection.
- Threat intelligence-based filtering, depending on configuration and tier.

**NSG vs Azure Firewall:**

| NSG | Azure Firewall |
|---|---|
| Network traffic filtering at subnet/NIC | Centralized managed firewall |
| Basic stateful filtering | Advanced centralized filtering |
| Distributed rules | Centralized policy management |
| No full application-layer proxy capability | Supports application rules for supported protocols |

## 4.4 Public IP and Private IP

**Private IP:** Used for internal communication within connected private networks.

**Public IP:** Used for internet-facing communication when the resource and network configuration support it.

A VM with a public IP is not automatically reachable. NSGs, routes, guest OS firewall, service binding and other controls must also allow the traffic.

## 4.5 VNet Peering

VNet Peering connects two Azure VNets through Microsoft's backbone network.

Advantages:
- Private connectivity.
- Low latency.
- No public internet requirement.
- Communication between peered networks.

Important:
- Address spaces must not overlap.
- Peering is not automatically transitive.
- Configure gateway transit or routing appropriately when required.

## 4.6 VPN Gateway

VPN Gateway provides encrypted connectivity between Azure and other networks using VPN technology.

Common scenarios:
- Site-to-site VPN: On-premises network to Azure.
- Point-to-site VPN: Individual client to Azure.
- VNet-to-VNet VPN: Connect VNets through VPN gateways.

## 4.7 ExpressRoute

ExpressRoute provides private connectivity between an organization's network and Microsoft cloud services through a connectivity provider.

**VPN vs ExpressRoute:**

| VPN Gateway | ExpressRoute |
|---|---|
| Uses encrypted VPN tunnels over connectivity such as the public internet | Uses private connectivity through a provider |
| Often quicker and less expensive to establish | Usually requires more planning and provider involvement |
| Internet path characteristics apply | Does not traverse the public internet for the private connection |
| Suitable for many hybrid scenarios | Suitable for predictable, high-capacity enterprise connectivity |

## 4.8 Azure Load Balancer

Azure Load Balancer operates at Layer 4.

It distributes TCP and UDP traffic across backend instances.

Types:
- Public Load Balancer.
- Internal Load Balancer.

Uses:
- VM-based application load balancing.
- High availability.
- TCP/UDP traffic distribution.

## 4.9 Application Gateway

Application Gateway is a Layer 7 web traffic load balancer.

Features:
- HTTP/HTTPS routing.
- Host-based routing.
- Path-based routing.
- TLS termination.
- Web Application Firewall (WAF) integration.

**Load Balancer vs Application Gateway:**

| Azure Load Balancer | Application Gateway |
|---|---|
| Layer 4 | Layer 7 |
| TCP/UDP | HTTP/HTTPS |
| IP/port-based distribution | Host/path-based routing |
| No built-in WAF | WAF option available |

## 4.10 Azure DNS

Azure DNS hosts DNS domains and records.

Common records:
- A: IPv4 address.
- AAAA: IPv6 address.
- CNAME: Alias to another DNS name.
- MX: Mail exchange.
- TXT: Text information.
- NS: Name servers.

Azure Private DNS supports name resolution within private networks.

## 4.11 Private Endpoint and Private Link

**Private Endpoint:** A network interface with a private IP in your VNet that provides private connectivity to a supported Azure service.

**Private Link:** The underlying technology that enables private connectivity to supported services.

Example:

```text
Application VM
      |
Private VNet
      |
Private Endpoint
      |
Azure Storage Account
```

Benefits:
- Avoid public internet exposure for supported service access.
- Private IP connectivity.
- Improved network isolation.

### Private DNS

Private endpoint connectivity often requires the correct private DNS zone and VNet DNS integration.

A private endpoint can exist and still fail if the application resolves the service name to the public endpoint instead of the intended private IP.

## 4.12 Network troubleshooting commands

```bash
# Check local IP
ip addr

# Check routes
ip route

# Test DNS
nslookup <hostname>

# Test DNS using dig
dig <hostname>

# Test connectivity
ping <ip>

# Test TCP port
nc -vz <hostname> 443

# Test HTTP/HTTPS
curl -Iv https://<hostname>

# Check listening ports
ss -tulnp

# Trace network path
traceroute <hostname>
```

Azure CLI:

```bash
# List VNets
az network vnet list -o table

# List subnets
az network vnet subnet list \
  -g <resource-group> \
  --vnet-name <vnet-name> \
  -o table

# List NSGs
az network nsg list -o table

# Show NSG rules
az network nsg rule list \
  -g <resource-group> \
  --nsg-name <nsg-name> \
  -o table

# List public IPs
az network public-ip list -o table

# List network interfaces
az network nic list -o table

# List route tables
az network route-table list -o table
```

---

# 5. Azure Storage and Databases

## 5.1 Azure Storage Account

An Azure Storage Account provides a namespace for Azure Storage services.

It supports:
- Blob Storage.
- File Shares.
- Queue Storage.
- Table Storage.

Important concepts:
- Storage account.
- Container.
- Blob.
- Access keys.
- Shared Access Signature (SAS).
- Microsoft Entra authorization.
- Redundancy.
- Lifecycle management.

## 5.2 Blob Storage

Blob Storage is object storage for unstructured data.

Examples:
- Images.
- Videos.
- Backups.
- Logs.
- Documents.
- Application files.

Blob access tiers:

| Tier | Use |
|---|---|
| Hot | Frequently accessed data |
| Cool | Infrequently accessed data |
| Cold | Rarely accessed data |
| Archive | Long-term offline storage |

Access tier availability and behavior depend on the storage account configuration and blob type.

### Blob access methods

- Storage account access keys.
- SAS tokens.
- Microsoft Entra ID and Azure RBAC.
- Managed identity.

Prefer identity-based access over embedding storage account keys in applications.

## 5.3 Azure Files

Azure Files provides managed file shares accessible through supported protocols such as SMB and NFS, depending on configuration.

Use cases:
- Shared application files.
- Legacy applications.
- Shared configuration.
- Lift-and-shift workloads.

## 5.4 Managed Disks

Managed Disks provide block storage for Azure VMs.

Types include:
- Standard HDD.
- Standard SSD.
- Premium SSD.
- Premium SSD v2.
- Ultra Disk.

Use cases:
- OS disks.
- Database disks.
- Application data disks.

## 5.5 Storage redundancy

| Type | Description |
|---|---|
| LRS | Copies data within a single physical datacenter |
| ZRS | Copies data synchronously across availability zones in a supported region |
| GRS | Replicates data to a secondary region |
| GZRS | Combines zone redundancy in the primary region with geo-replication |

Choose redundancy based on availability and disaster recovery requirements.

## 5.6 Storage lifecycle management

Lifecycle policies automatically transition or delete eligible objects based on rules.

Example:
- Move old data from Hot to Cool.
- Move older data to Archive.
- Delete data after a defined retention period.

## 5.7 Azure SQL Database

Azure SQL Database is a managed relational database service based on Microsoft SQL Server technology.

Features:
- Automated backups.
- High availability.
- Scaling options.
- Monitoring.
- Security controls.

## 5.8 Azure Database for PostgreSQL

Managed PostgreSQL database service.

Features:
- Managed database infrastructure.
- Automated backups.
- High availability options.
- Monitoring and scaling.

## 5.9 Azure Cosmos DB

Cosmos DB is a globally distributed NoSQL database service.

Features:
- Low-latency access.
- Global distribution.
- Automatic scaling options.
- Multiple APIs and data models.
- Configurable consistency levels.

## 5.10 Backup and recovery

Azure Backup provides backup and recovery capabilities for supported workloads.

Azure Site Recovery supports disaster recovery and replication for supported workloads.

**Backup vs Disaster Recovery:**

- Backup protects data and enables restoration.
- Disaster Recovery focuses on restoring service after a major outage.

Know these terms:
- RPO: Recovery Point Objective; acceptable data loss measured in time.
- RTO: Recovery Time Objective; target time to restore service.
- Retention: How long backup data is preserved.
- Restore testing: Validates that backups can actually be recovered.

---

# 6. Azure Monitoring and Security

## 6.1 Azure Monitor

Azure Monitor collects and analyzes monitoring data from Azure resources and applications.

Main components:
- Metrics.
- Logs.
- Alerts.
- Dashboards.
- Workbooks.
- Diagnostic settings.

## 6.2 Log Analytics Workspace

A Log Analytics Workspace stores and queries log data using Kusto Query Language (KQL).

Example KQL:

```kql
AzureActivity
| take 10
```

Find failed activity operations:

```kql
AzureActivity
| where ActivityStatusValue == "Failure"
| project TimeGenerated, OperationNameValue,
          ResourceGroup, Caller, ActivityStatusValue
| order by TimeGenerated desc
```

Search for VM heartbeat data:

```kql
Heartbeat
| summarize LastHeartbeat=max(TimeGenerated)
  by Computer
```

Find application exceptions:

```kql
AppExceptions
| order by TimeGenerated desc
| take 20
```

Actual table names and available columns depend on the data sources and diagnostic configuration.

## 6.3 Application Insights

Application Insights monitors application performance and behavior.

It helps investigate:
- Request failures.
- Exceptions.
- Response times.
- Dependencies.
- Application availability.
- Distributed tracing.

Example: If an API is slow, inspect request duration, dependencies, exceptions and related traces.

## 6.4 Alerts and Action Groups

Azure Monitor Alerts detect conditions and trigger actions.

Alert types:
- Metric alerts.
- Log search alerts.
- Activity Log alerts.
- Service health alerts.

Action Groups define notifications or actions such as:
- Email.
- SMS.
- Webhook.
- Automation-related actions.
- Supported IT service integrations.

Example:

```text
CPU > 80%
    |
Azure Monitor Alert
    |
Action Group
    |
Email / Webhook / Incident
```

## 6.5 Activity Logs

Azure Activity Logs record subscription-level control-plane events.

Examples:
- VM created.
- NSG modified.
- Resource deleted.
- Role assignment changed.
- Deployment failed.

Activity Logs are useful for answering: **Who changed the resource, what changed, and when?**

They are not a replacement for guest OS or application logs.

## 6.6 Microsoft Defender for Cloud

Defender for Cloud provides cloud security posture management and workload protection capabilities.

It helps with:
- Security recommendations.
- Vulnerability-related findings.
- Secure score.
- Threat protection.
- Regulatory compliance assessments.

## 6.7 Azure Key Vault

Key Vault securely stores:
- Secrets.
- Keys.
- Certificates.

Use cases:
- Database credentials.
- API tokens.
- TLS certificates.
- Encryption keys.

Best practice:
1. Enable managed identity for the application.
2. Grant only required Key Vault access.
3. Retrieve secrets at runtime.
4. Avoid storing credentials in source code or pipeline YAML.
5. Enable appropriate logging and secret rotation.

## 6.8 Azure Policy

Azure Policy enforces organizational standards and evaluates compliance.

Examples:
- Restrict permitted regions.
- Require resource tags.
- Audit public IP usage.
- Require specific configurations.
- Deny non-compliant resource deployments.

**Azure Policy vs RBAC:**

- RBAC controls who can perform actions.
- Azure Policy controls what resource configurations are allowed or compliant.

---

# 7. Azure DevOps

## 7.1 What is Azure DevOps?

Azure DevOps is a platform supporting software development and delivery workflows.

Main services:

| Service | Purpose |
|---|---|
| Azure Repos | Git repositories |
| Azure Pipelines | CI/CD automation |
| Azure Artifacts | Package management |
| Azure Boards | Work tracking |
| Azure Test Plans | Testing management |

## 7.2 Azure Repos

Azure Repos provides Git repositories for source control.

Common operations:

```bash
git clone <repository-url>
git status
git checkout -b feature-branch
git add .
git commit -m "Add feature"
git push origin feature-branch
git pull
git merge
```

Important concepts:
- Branches.
- Pull requests.
- Branch policies.
- Reviewers.
- Merge strategies.
- Repository permissions.

## 7.3 Azure Pipelines

Azure Pipelines automates:
- Build.
- Test.
- Code quality checks.
- Container image creation.
- Artifact publishing.
- Deployment.

Typical workflow:

```text
Developer Push
      |
Azure Repos
      |
Azure Pipeline Trigger
      |
Build
      |
Unit Tests
      |
SonarQube / Security Scan
      |
Docker Build
      |
Push Image to ACR
      |
Deploy to AKS / App Service
      |
Verify Deployment
```

## 7.4 YAML pipelines

Example:

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

steps:
  - script: |
      echo "Building application"
      ./build.sh
    displayName: Build application

  - script: |
      echo "Running tests"
      ./test.sh
    displayName: Run tests
```

A multi-stage pipeline:

```yaml
trigger:
  - main

pool:
  vmImage: ubuntu-latest

stages:
  - stage: Build
    jobs:
      - job: BuildJob
        steps:
          - script: echo "Build application"

  - stage: Deploy_Dev
    dependsOn: Build
    jobs:
      - job: DeployJob
        steps:
          - script: echo "Deploy to Dev"

  - stage: Deploy_Prod
    dependsOn: Deploy_Dev
    jobs:
      - job: Production
        steps:
          - script: echo "Deploy to Production"
```

This is a learning example. Production pipelines should use real build, test, deployment, environment and approval tasks.

## 7.5 Build and release pipelines

**Build pipeline:**
- Restore dependencies.
- Compile code.
- Run tests.
- Scan code.
- Package artifacts.

**Release/deployment pipeline:**
- Download artifacts.
- Deploy to an environment.
- Run verification.
- Support approvals and rollback.

Modern Azure Pipelines commonly implement both using YAML multi-stage pipelines.

## 7.6 Artifacts

Azure Artifacts hosts packages such as:
- NuGet.
- npm.
- Maven.
- Python packages.
- Universal Packages.

Use it to share and version dependencies across teams and pipelines.

## 7.7 Service connections

Service connections allow pipelines to authenticate with Azure or other services.

Best practices:
- Prefer workload identity federation where supported.
- Use least-privilege permissions.
- Restrict which pipelines can use sensitive connections.
- Rotate credentials if using secrets.
- Avoid printing credentials in pipeline logs.

## 7.8 Variable groups and secure files

**Variable groups:** Store reusable pipeline variables and optionally integrate with Key Vault.

**Secure files:** Store protected files such as certificates or configuration files required during pipeline execution.

Never commit secrets to Git.

## 7.9 Environments and approvals

Azure DevOps Environments represent deployment targets and provide deployment history, checks and approvals.

Production deployments can require:
- Manual approval.
- Branch control.
- Business hours checks.
- Exclusive locks.
- Other configured checks.

## 7.10 Deployment strategies

| Strategy | Meaning |
|---|---|
| Rolling | Gradually replaces old instances |
| Blue-green | Maintains two environments and switches traffic |
| Canary | Releases to a small portion of users first |
| Recreate | Stops old version and deploys the new version |
| Slot swap | Swaps App Service staging and production slots |

Choose based on availability requirements, rollback capability and application architecture.

---

# 8. Essential Azure CLI Commands

## Account and resource management

```bash
az login
az account show
az account list -o table
az account set --subscription <subscription-id>

az group list -o table
az resource list -o table
az resource show --ids <resource-id>
```

## VM management

```bash
az vm list -o table
az vm show -g <rg> -n <vm>
az vm start -g <rg> -n <vm>
az vm restart -g <rg> -n <vm>
az vm deallocate -g <rg> -n <vm>
```

## Networking

```bash
az network vnet list -o table
az network nsg list -o table
az network nic list -o table
az network public-ip list -o table
az network route-table list -o table
```

## Storage

```bash
az storage account list -o table

az storage container list \
  --account-name <storage-account> \
  --auth-mode login
```

## AKS

```bash
az aks list -o table

az aks get-credentials \
  --resource-group <rg> \
  --name <cluster>

kubectl get nodes
kubectl get pods -A
kubectl get svc -A
```

## Monitoring

```bash
az monitor activity-log list \
  --resource-group <rg> \
  --offset 1d
```

Use `az find` and `az <command> --help` to discover commands and parameters.

---

# 9. Azure Interview Questions and Answers

## Fundamentals

**1. What is Microsoft Azure?**

Azure is Microsoft's cloud platform that provides compute, storage, networking, databases, security, monitoring and DevOps services.

**2. What is an Azure Region?**

A geographical area containing Azure datacenters. Resources are deployed into specific regions.

**3. What is an Availability Zone?**

A physically separate datacenter location within a supported region. It helps protect applications against datacenter-level failures.

**4. What is a subscription?**

A subscription is a boundary for Azure resource management, access control and billing.

**5. What is a resource group?**

A logical container for related Azure resources. It simplifies management, access control and lifecycle operations.

**6. What is ARM?**

Azure Resource Manager is the management and deployment layer used to create, update and manage Azure resources.

**7. What is the difference between a management group and a resource group?**

Management groups organize subscriptions. Resource groups organize resources inside a subscription.

## Identity and Access

**8. What is Microsoft Entra ID?**

It is Microsoft's cloud identity service for authentication, SSO, application identities and access management.

**9. What is a service principal?**

An application identity used by applications and automation to authenticate to Microsoft Entra ID and access authorized resources.

**10. What is a managed identity?**

An Azure-managed identity that allows supported resources to authenticate to other services without managing credentials manually.

**11. What is the difference between system-assigned and user-assigned managed identity?**

System-assigned identity belongs to one resource and follows its lifecycle. User-assigned identity is independently managed and can be attached to multiple resources.

**12. What is Azure RBAC?**

Azure Role-Based Access Control manages permissions by assigning roles to security principals at defined scopes.

**13. What is the difference between Owner, Contributor and Reader?**

Owner can manage resources and access assignments. Contributor can manage resources but cannot grant Azure RBAC access. Reader can view resources.

**14. What is least privilege?**

Giving users and applications only the permissions necessary to perform their tasks.

## Compute

**15. What is an Azure VM?**

An IaaS compute resource that provides virtualized CPU, memory, networking and storage.

**16. What is the difference between stopping and deallocating a VM?**

Stopping from the guest OS does not necessarily release compute capacity. Deallocation releases compute capacity and normally stops VM compute charges.

**17. What is a VM Scale Set?**

A service to deploy and manage a group of scalable, load-balanced VMs.

**18. What is an Availability Set?**

A mechanism that distributes VMs across fault and update domains to reduce the impact of certain hardware and maintenance events.

**19. What is Azure App Service?**

A managed PaaS service for hosting web applications and APIs.

**20. What is Azure Functions?**

A serverless compute service that executes code in response to events or triggers.

**21. What is the difference between AKS and Container Apps?**

AKS provides managed Kubernetes for teams requiring Kubernetes control and capabilities. Container Apps offers managed container application hosting without requiring the team to operate a Kubernetes cluster.

## Networking

**22. What is a VNet?**

A logically isolated private network in Azure that enables communication between connected resources.

**23. What is an NSG?**

A Network Security Group filters inbound and outbound network traffic using security rules.

**24. What is the difference between an NSG and Azure Firewall?**

An NSG provides distributed network filtering at subnet or NIC level. Azure Firewall provides centralized managed network security and advanced filtering.

**25. What is VNet Peering?**

Private connectivity between Azure VNets over Microsoft's backbone network.

**26. What is the difference between VPN Gateway and ExpressRoute?**

VPN Gateway uses encrypted VPN connectivity. ExpressRoute provides private connectivity through a connectivity provider.

**27. What is the difference between Azure Load Balancer and Application Gateway?**

Load Balancer operates at Layer 4 for TCP/UDP. Application Gateway operates at Layer 7 for HTTP/HTTPS and supports features such as path-based routing and WAF.

**28. What is a Private Endpoint?**

A network interface with a private IP in a VNet that connects privately to a supported Azure service.

**29. Why is private DNS important for Private Endpoints?**

It ensures service names resolve to the intended private endpoint IP rather than an incorrect public or other address.

## Storage and Databases

**30. What is Blob Storage?**

Azure object storage for unstructured data such as files, images, backups and logs.

**31. What is the difference between Blob Storage and Azure Files?**

Blob Storage is object storage. Azure Files provides managed file shares accessible through supported file-sharing protocols.

**32. What are SAS tokens?**

Shared Access Signature tokens provide delegated, time-limited access to supported Azure Storage resources with specified permissions.

**33. What is Azure SQL Database?**

A managed relational database service based on SQL Server technology.

**34. What is Cosmos DB?**

A globally distributed NoSQL database service supporting multiple APIs and consistency options.

**35. What is the difference between backup and disaster recovery?**

Backup restores data from recovery points. Disaster recovery restores application or service operation after a major outage.

## Monitoring and Security

**36. What is Azure Monitor?**

A monitoring platform that collects and analyzes metrics and logs from Azure resources and applications.

**37. What is Log Analytics?**

A service that stores and queries log data using KQL.

**38. What is KQL?**

Kusto Query Language is used to query and analyze data in Azure Monitor Logs and other supported services.

**39. What is Application Insights?**

An application performance monitoring service used to analyze requests, dependencies, exceptions and application behavior.

**40. What is an Activity Log?**

A subscription-level record of control-plane operations such as resource creation, deletion and configuration changes.

**41. What is Azure Key Vault?**

A service that securely stores secrets, keys and certificates.

**42. What is Azure Policy?**

A service that evaluates and enforces organizational rules for Azure resource configurations.

**43. What is Defender for Cloud?**

A cloud security service that provides security posture management and workload protection capabilities.

## Azure DevOps

**44. What is Azure Repos?**

A Git-based source control service in Azure DevOps.

**45. What is Azure Pipelines?**

A CI/CD service that automates application building, testing and deployment.

**46. What is a YAML pipeline?**

A pipeline defined as code in a YAML file, allowing pipeline configuration to be version-controlled.

**47. What is a service connection?**

A secure connection that allows a pipeline to authenticate to Azure or another external service.

**48. What is a variable group?**

A reusable collection of pipeline variables that can be shared across pipelines.

**49. What is an environment in Azure DevOps?**

A logical deployment target that provides deployment history and can enforce approvals and checks.

**50. What is the difference between CI and CD?**

Continuous Integration automatically builds and tests code changes. Continuous Delivery or Deployment automates preparing and releasing changes to environments.

---

# 10. Azure Production Troubleshooting Scenarios

Use this troubleshooting sequence in interviews:

```text
1. Understand the issue and business impact.
2. Identify affected resources and recent changes.
3. Check resource health, metrics and events.
4. Validate network connectivity and permissions.
5. Inspect application and platform logs.
6. Identify the root cause.
7. Apply the safest mitigation.
8. Verify service recovery.
9. Document RCA and preventive actions.
```

## Scenario 1: Azure VM is inaccessible

**Possible causes:**
- VM stopped or deallocated.
- Incorrect public/private IP.
- NSG blocks SSH/RDP.
- Route table issue.
- Guest OS firewall.
- SSH/RDP service stopped.
- Incorrect credentials or SSH key.
- Boot or disk issue.

**Troubleshooting:**

1. Check VM power state.
2. Verify NIC and IP configuration.
3. Check effective NSG rules and route configuration.
4. Validate the correct port: SSH 22 or RDP 3389.
5. Check guest OS firewall and service status.
6. Use Azure Serial Console or supported recovery methods when normal access fails.
7. Check boot diagnostics and platform health.

Commands:

```bash
az vm get-instance-view -g <rg> -n <vm>
az vm show -g <rg> -n <vm> -d
az network nic list -g <rg> -o table
```

**Interview answer:** I would first confirm VM state and scope, then inspect network rules, routes, IP configuration and guest OS services. I would avoid opening SSH or RDP to the entire internet as a quick fix.

## Scenario 2: NSG blocks application traffic

**Possible causes:**
- Missing inbound allow rule.
- Wrong source or destination.
- Incorrect destination port.
- Rule priority conflict.
- NSG associated with another subnet or NIC.
- Outbound rule blocks response or dependency traffic.

**Troubleshooting:**

1. Identify source, destination and port.
2. Confirm application is listening on the destination port.
3. Inspect NSG rules and priorities.
4. Check effective security rules.
5. Use Network Watcher IP flow verification and connection troubleshooting where supported.
6. Add a narrowly scoped rule if required.
7. Test connectivity again.

## Scenario 3: Managed identity permission failure

**Symptoms:**
- HTTP 401 or 403.
- Application cannot read Key Vault secret.
- Application cannot access Storage.

**Possible causes:**
- Managed identity disabled.
- Wrong identity selected.
- Role assignment missing.
- Incorrect scope.
- Wrong Key Vault authorization model.
- Token audience or authentication configuration incorrect.

**Resolution:**

1. Confirm which identity the application uses.
2. Verify identity is enabled and attached.
3. Check role assignments and scope.
4. Confirm whether the target service uses Azure RBAC or another supported permission model.
5. Verify token acquisition and audience.
6. Retry after allowing for permission propagation.

**Best practice:** Assign only the required role at the narrowest practical scope.

## Scenario 4: App Service deployment fails

**Possible causes:**
- Build artifact incorrect.
- Deployment credentials or service connection failure.
- Wrong runtime or startup command.
- Missing application settings.
- Dependency or package failure.
- Deployment slot configuration issue.

**Troubleshooting:**

1. Inspect pipeline logs.
2. Verify artifact contents.
3. Check App Service deployment logs.
4. Review application logs and startup errors.
5. Verify runtime stack and configuration.
6. Test staging slot before production swap.
7. Roll back if production health degrades.

## Scenario 5: AKS pod is not starting

**Possible causes:**
- ImagePullBackOff.
- CrashLoopBackOff.
- Insufficient CPU or memory.
- Incorrect ConfigMap or Secret.
- Failed readiness/liveness probe.
- Storage mount failure.
- Network or DNS problem.

**Commands:**

```bash
kubectl get pods -A
kubectl describe pod <pod> -n <namespace>
kubectl logs <pod> -n <namespace>
kubectl logs <pod> -n <namespace> --previous
kubectl get events -A --sort-by=.lastTimestamp
kubectl get nodes
kubectl top pods -A
```

**Resolution:** Check events first, then image access, container logs, resources, probes, configuration and storage. Fix the underlying issue and verify the pod becomes Ready.

## Scenario 6: Private Endpoint DNS resolution fails

**Possible causes:**
- Private DNS zone missing.
- Incorrect DNS zone link.
- Missing or incorrect DNS record.
- VNet DNS configuration issue.
- Custom DNS server not forwarding correctly.
- Application uses cached DNS.

**Troubleshooting:**

```bash
nslookup <service-name>
dig <service-name>
```

1. Confirm Private Endpoint provisioning state.
2. Check private DNS zone.
3. Check VNet link.
4. Confirm DNS record points to private IP.
5. Check custom DNS forwarding.
6. Test from a VM inside the intended network.

**Key point:** Private Endpoint creation alone does not guarantee correct DNS resolution.

## Scenario 7: Azure Pipeline fails

**Possible causes:**
- YAML syntax error.
- Agent unavailable.
- Dependency installation failure.
- Build/test failure.
- Service connection authorization issue.
- Missing variable or secret.
- Artifact publishing failure.

**Troubleshooting:**

1. Identify the failed stage and task.
2. Read the first meaningful error in logs.
3. Check agent and tool versions.
4. Verify service connection permissions.
5. Check variable groups and secret availability.
6. Reproduce the failing command locally where possible.
7. Rerun after fixing the root cause.

## Scenario 8: Key Vault access denied

**Possible causes:**
- Wrong managed identity.
- Missing Key Vault role.
- Incorrect scope.
- Access policy/RBAC model mismatch.
- Network firewall or private endpoint restriction.
- Secret disabled or expired.

**Troubleshooting:**

1. Confirm the caller identity.
2. Check Key Vault authorization model.
3. Inspect role assignments or access policies as applicable.
4. Check Key Vault networking configuration.
5. Verify secret state and expiry.
6. Review diagnostic logs.

## Scenario 9: Storage Account access failure

**Possible causes:**
- Incorrect credentials.
- Expired SAS.
- Missing Storage data-plane role.
- Public network access disabled.
- Private Endpoint or DNS issue.
- Firewall or trusted network restriction.
- Incorrect container permissions.

**Troubleshooting:**

1. Confirm authentication method.
2. Verify data-plane permissions.
3. Check SAS expiry and permissions if SAS is used.
4. Inspect storage networking and firewall settings.
5. Verify DNS and connectivity.
6. Check storage diagnostic logs.

## Scenario 10: Azure Monitor is missing logs

**Possible causes:**
- Diagnostic settings not enabled.
- Wrong Log Analytics Workspace.
- Incorrect data source configuration.
- Agent or extension not running.
- Data collection rule issue.
- Wrong table or KQL query.
- Ingestion delay or permissions issue.

**Troubleshooting:**

1. Confirm the resource generates the expected logs.
2. Check diagnostic settings and destination workspace.
3. Verify agent/data collection rule where applicable.
4. Check workspace and table names.
5. Run a simple KQL query.
6. Verify permissions and time range.

Example:

```kql
AzureActivity
| where TimeGenerated > ago(24h)
| take 20
```

---

# 11. Additional Production Scenarios to Practise

| Scenario | What to investigate |
|---|---|
| VM CPU is high | Azure Monitor metrics, processes, traffic and application behavior |
| VM disk is full | Disk metrics, `df -h`, `du -sh`, logs and cleanup |
| Application is slow | Application Insights, dependencies, database and network latency |
| Load balancer shows unhealthy backend | Health probe, backend service, NSG and application port |
| App cannot connect to database | DNS, routes, NSG, firewall, credentials and DB health |
| VNet peering is not working | Address overlap, peering status, routes, NSGs and gateway transit |
| AKS cannot pull image from ACR | Image name, tag, network access and AKS-to-ACR authorization |
| AKS service is not reachable | Service type, endpoints, ingress, probes and NSG |
| Pipeline cannot access Key Vault | Service connection identity, RBAC, networking and secret configuration |
| Unexpected Azure cost increase | Cost Management, resource inventory, usage, scaling and unattached resources |

---

# 12. Hands-on Azure Networking Exercises

**Priority:** Complete these exercises. Networking knowledge is especially important in Cloud, DevOps and SRE interviews.

Use a sandbox subscription where possible. Check costs before creating resources. Avoid leaving VMs, public IPs, NAT Gateways, Application Gateways, AKS clusters or other billable resources running.

## Exercise 1: Understand CIDR and subnetting

Practise:

- Identify network address.
- Identify usable host range.
- Identify broadcast address in IPv4.
- Calculate subnet size.
- Divide a VNet address range into smaller subnets.
- Identify overlapping CIDR ranges.

Example:

```text
VNet: 10.0.0.0/16

Subnet 1: 10.0.1.0/24
Subnet 2: 10.0.2.0/24
Subnet 3: 10.0.3.0/24
```

Questions:
1. Can two subnets have overlapping address ranges?
2. Why should VNet address spaces not overlap when peering?
3. What does `/24` mean?
4. How many total IPv4 addresses exist in a `/24`?

## Exercise 2: Create a VNet and subnets

Create:

```text
VNet: 10.10.0.0/16

Web: 10.10.1.0/24
App: 10.10.2.0/24
DB:  10.10.3.0/24
```

Tasks:
- Create a resource group.
- Create a VNet.
- Create three subnets.
- Inspect subnet configuration.
- Explain why each tier is separated.

Commands:

```bash
az group create \
  --name rg-network-lab \
  --location centralindia

az network vnet create \
  -g rg-network-lab \
  -n vnet-lab \
  --address-prefix 10.10.0.0/16 \
  --subnet-name web-subnet \
  --subnet-prefix 10.10.1.0/24

az network vnet subnet create \
  -g rg-network-lab \
  --vnet-name vnet-lab \
  -n app-subnet \
  --address-prefix 10.10.2.0/24

az network vnet subnet create \
  -g rg-network-lab \
  --vnet-name vnet-lab \
  -n db-subnet \
  --address-prefix 10.10.3.0/24

az network vnet subnet list \
  -g rg-network-lab \
  --vnet-name vnet-lab \
  -o table
```

## Exercise 3: Configure NSG rules

Tasks:
- Create an NSG.
- Allow HTTP 80 from an approved source.
- Allow HTTPS 443.
- Restrict SSH 22 to your trusted IP.
- Deny unnecessary inbound traffic.
- Associate the NSG with a subnet or NIC.
- Test the rules.

Questions:
1. What happens if two NSG rules have different priorities?
2. What is the default inbound behavior?
3. What is the difference between subnet-level and NIC-level NSG association?
4. How do you investigate a blocked connection?

## Exercise 4: Build a three-tier network architecture

Design:

```text
Internet
   |
Public Entry Point
   |
Web Subnet
   |
App Subnet
   |
Database Subnet
```

Requirements:
- Web tier receives approved inbound traffic.
- App tier accepts traffic only from the web tier.
- Database tier accepts traffic only from the app tier.
- Database should not be publicly accessible.

Explain:
- VNet design.
- CIDR allocation.
- NSG rules.
- Routing.
- Private IP usage.
- How to troubleshoot connectivity.

## Exercise 5: Configure VNet peering

Create two VNets:

```text
VNet-A: 10.20.0.0/16
VNet-B: 10.30.0.0/16
```

Tasks:
- Create both VNets.
- Configure bidirectional peering.
- Check peering status.
- Test private connectivity using suitable test VMs.
- Explain why peering is not automatically transitive.

## Exercise 6: Understand routing

Tasks:
- Create or inspect a route table.
- Add a user-defined route in a controlled lab.
- Associate it with a subnet.
- Inspect effective routes on a VM NIC.
- Understand system routes and user-defined routes.

Questions:
1. What is a route table?
2. What is a next hop?
3. What is a user-defined route?
4. How can a wrong route cause application downtime?

## Exercise 7: Public and private VM connectivity

Tasks:
- Create a test VM with a private IP.
- Understand public IP assignment.
- Configure an approved administrative access path.
- Test SSH/RDP.
- Remove unnecessary public exposure.

Explain why a VM can have a public IP and still be inaccessible.

## Exercise 8: Private Endpoint and DNS

Use a supported Storage Account private endpoint in a controlled lab.

Tasks:
- Create a storage account.
- Create a private endpoint.
- Configure the required private DNS zone.
- Link the zone to the VNet.
- Resolve the storage hostname from a VM.
- Confirm the resolved private IP.
- Test storage access using an authorized identity.

Break the DNS link or record in a lab and investigate the failure.

## Exercise 9: Network troubleshooting

Practise these commands from a Linux VM:

```bash
ip addr
ip route
nslookup <hostname>
dig <hostname>
ping <ip>
nc -vz <hostname> 443
curl -Iv https://<hostname>
ss -tulnp
traceroute <hostname>
```

For each failure, identify whether the issue is:
- DNS.
- Routing.
- NSG.
- Firewall.
- Service not listening.
- TLS.
- Authentication.

## Exercise 10: Load Balancer health troubleshooting

Tasks:
- Understand frontend IP.
- Understand backend pool.
- Configure a health probe.
- Understand load-balancing rules.
- Investigate an unhealthy backend.
- Explain why a healthy VM can still have an unhealthy application backend.

## Exercise 11: Application Gateway and WAF

Learn:
- Listener.
- Backend pool.
- HTTP settings.
- Health probe.
- Routing rule.
- TLS certificate.
- WAF policy.

Practise explaining host-based and path-based routing.

## Exercise 12: VPN and hybrid connectivity design

Draw an architecture connecting:

```text
On-premises Network
        |
    VPN Gateway
        |
    Azure VNet
        |
    Private Subnets
```

Explain:
- Site-to-site VPN.
- Point-to-site VPN.
- Address ranges.
- Routing.
- VPN tunnel status.
- DNS forwarding.
- Troubleshooting steps.

## Exercise 13: Network Watcher

Explore:
- IP flow verify.
- Connection troubleshoot.
- Effective security rules.
- Effective routes.
- Network topology.
- NSG flow logs where supported.

Understand how these tools help isolate network issues.

## Exercise 14: AKS networking

Learn:
- Pod networking.
- Service networking.
- Cluster DNS.
- Ingress.
- Network policies.
- Private cluster concepts.
- Node subnet and routing.
- ACR connectivity.

Practise:

```bash
kubectl get nodes -o wide
kubectl get pods -A -o wide
kubectl get svc -A
kubectl get endpoints -A
kubectl get ingress -A
kubectl describe pod <pod> -n <namespace>
```

## Exercise 15: Production network incident simulation

Simulate this incident:

**Problem:** Users cannot access the application, but the VM is running.

Investigate in this order:

1. Is DNS resolving correctly?
2. Is the destination IP correct?
3. Is the application listening on the expected port?
4. Is the guest OS firewall allowing traffic?
5. Are NSGs allowing traffic?
6. Are route tables correct?
7. Is the load balancer or Application Gateway healthy?
8. Is the backend responding?
9. Are logs showing connection errors?
10. Can the application be reached from inside the VNet?

Write an RCA with:
- Incident summary.
- Impact.
- Timeline.
- Root cause.
- Resolution.
- Preventive action.

---

# 13. Azure DevOps Hands-on Exercises

## Exercise 1: Create an Azure Repo

- Create a repository.
- Clone it locally.
- Create a feature branch.
- Commit application code.
- Push changes.
- Create a pull request.
- Configure a branch policy.

## Exercise 2: Create a YAML CI pipeline

Build a simple application.

Pipeline should:
1. Trigger on main branch.
2. Install dependencies.
3. Build the application.
4. Run tests.
5. Publish an artifact.

## Exercise 3: Add quality and security checks

Integrate suitable tools:
- SonarQube.
- Trivy.
- Dependency scanning.

Fail the pipeline when a defined quality or security gate fails.

## Exercise 4: Build and push a Docker image to ACR

Pipeline workflow:

```text
Git Push
   |
Build and Test
   |
Docker Build
   |
Security Scan
   |
Authenticate to ACR
   |
Push Image
```

Understand ACR authentication and least-privilege permissions.

## Exercise 5: Deploy to Azure App Service

- Create an App Service.
- Configure runtime settings.
- Deploy application from a pipeline.
- Inspect deployment logs.
- Configure a staging slot if supported by the chosen plan.
- Test slot swap and rollback.

## Exercise 6: Deploy to AKS

- Create or use a short-lived AKS lab cluster.
- Connect to the cluster.
- Deploy an application.
- Configure a Service and Ingress.
- Inspect pods and events.
- Deploy a new image.
- Perform rollout and rollback.

Clean up the cluster after practice.

---

# 14. Azure Interview Answer Framework

When answering a question about an Azure service, use this structure:

1. **Definition:** What is the service?
2. **Purpose:** Why do we use it?
3. **Architecture:** How does it work?
4. **Use case:** Where have you used it or where would you use it?
5. **Security:** How do you secure it?
6. **Monitoring:** How do you monitor it?
7. **Troubleshooting:** How do you investigate failures?

Example – Explain NSG:

"An NSG is a network security service in Azure that filters inbound and outbound traffic using rules based on source, destination, port and protocol. We associate it with a subnet or network interface. I use it to restrict access between application tiers and allow only required ports. If connectivity fails, I check rule priorities, source and destination ranges, effective security rules, routes and whether the application is listening on the expected port."

---

# 15. Final Preparation Checklist

## Azure fundamentals
- [ ] Regions and Availability Zones
- [ ] Subscription and resource hierarchy
- [ ] ARM, Bicep and Terraform
- [ ] Azure CLI and Portal

## Identity
- [ ] Entra ID
- [ ] Service principals
- [ ] Managed identities
- [ ] Azure RBAC
- [ ] Conditional Access

## Compute
- [ ] Virtual Machines
- [ ] VM Scale Sets
- [ ] Availability Sets
- [ ] App Service
- [ ] Functions
- [ ] ACI and Container Apps
- [ ] AKS

## Networking
- [ ] CIDR and subnetting
- [ ] VNet and subnets
- [ ] NSG and Azure Firewall
- [ ] Public and private IP
- [ ] VNet Peering
- [ ] VPN Gateway and ExpressRoute
- [ ] Load Balancer and Application Gateway
- [ ] DNS and Private DNS
- [ ] Private Endpoint and Private Link
- [ ] Network troubleshooting

## Storage and databases
- [ ] Storage Accounts
- [ ] Blob Storage and Azure Files
- [ ] Managed Disks
- [ ] Storage redundancy and lifecycle
- [ ] Azure SQL
- [ ] PostgreSQL
- [ ] Cosmos DB
- [ ] Backup and disaster recovery

## Monitoring and security
- [ ] Azure Monitor
- [ ] Log Analytics and KQL
- [ ] Application Insights
- [ ] Alerts and Action Groups
- [ ] Activity Logs
- [ ] Defender for Cloud
- [ ] Key Vault
- [ ] Azure Policy

## Azure DevOps
- [ ] Azure Repos
- [ ] YAML Pipelines
- [ ] Build and deployment stages
- [ ] Artifacts
- [ ] Service connections
- [ ] Variable groups and secure files
- [ ] Environments and approvals
- [ ] Rolling, blue-green and canary deployments

## Production readiness
- [ ] VM inaccessible troubleshooting
- [ ] NSG and routing issues
- [ ] Managed identity failures
- [ ] App Service deployment failures
- [ ] AKS pod failures
- [ ] Private DNS failures
- [ ] Pipeline failures
- [ ] Key Vault and Storage access failures
- [ ] Missing monitoring logs
- [ ] Incident response and RCA

---

# 16. How to Practise for Interviews

For each Azure topic:

1. Read the theory and understand the architecture.
2. Explain the concept aloud without looking at the notes.
3. Run the relevant Azure CLI commands.
4. Draw the architecture.
5. Practise at least one failure scenario.
6. Document the commands, symptoms, root cause and resolution.
7. Push your notes and lab documentation to GitHub.

**Suggested GitHub structure:**

```text
cloud-devops-sre-interview-prep/
|
+-- 01-linux/
+-- 02-computer-networking/
+-- 03-git-github/
+-- 04-aws-cloud/
+-- 05-microsoft-azure-cloud/
    |
    +-- README.md
    +-- azure-fundamentals.md
    +-- azure-identity-rbac.md
    +-- azure-compute.md
    +-- azure-networking.md
    +-- azure-storage-databases.md
    +-- azure-monitoring-security.md
    +-- azure-devops-pipelines.md
    +-- azure-interview-questions.md
    +-- azure-production-scenarios.md
    +-- azure-networking-labs.md
    +-- diagrams/
```

**Final advice:** For a 1–3 year DevOps or Cloud interview, focus especially on Azure networking, Entra ID and RBAC, VM troubleshooting, AKS, Key Vault, Azure Monitor and YAML pipelines. You should be able to explain not only what each service does, but also how you would diagnose a real production failure.