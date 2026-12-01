# KUBERNETES (K8s) – INTERVIEW NOTES

## 1. KUBERNETES FUNDAMENTALS

### What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to deploy, manage, scale and monitor containerized applications.

**Why companies use Kubernetes:**
- Automates application deployment.
- Supports scaling and load balancing.
- Provides self-healing.
- Supports rolling updates and rollbacks.
- Manages container workloads across multiple nodes.
- Helps achieve high availability.

### What is container orchestration?

Container orchestration automates the deployment, scheduling, scaling, networking and management of containers across multiple machines.

### Kubernetes Architecture

Kubernetes has two major components:

1. Control Plane
2. Worker Nodes

### Control Plane Components

| Component | Purpose |
|---|---|
| API Server | Entry point for Kubernetes API requests |
| etcd | Stores cluster state and configuration |
| Scheduler | Assigns pods to suitable worker nodes |
| Controller Manager | Runs controllers to maintain desired state |

### Worker Node Components

| Component | Purpose |
|---|---|
| kubelet | Ensures pods and containers run on the node |
| kube-proxy | Implements Service networking rules, where used |
| Container Runtime | Runs containers, e.g. containerd or CRI-O |

### Important concepts

- **API Server:** All `kubectl` requests communicate with the API server.
- **etcd:** Distributed key-value store that stores Kubernetes cluster data.
- **Scheduler:** Selects a suitable node for unscheduled pods.
- **Controller Manager:** Continuously compares actual state with desired state.
- **kubelet:** Communicates with the API server and manages pods on its node.
- **Container Runtime:** Pulls images and runs containers through the CRI interface.
- **kube-proxy:** Implements Service networking, commonly using iptables or IPVS.

### Desired state and reconciliation

Kubernetes continuously works to make the actual state match the desired state.

Example: Desired replicas = 3, but only 2 pods are running. The Deployment/ReplicaSet controllers create another pod.

### Interviewer:

> What happens when you execute `kubectl apply -f deployment.yaml`?

### Answer

1. kubectl sends the request to the API server.
2. API server validates the manifest.
3. The desired configuration is stored in etcd.
4. Deployment controller creates or updates a ReplicaSet.
5. ReplicaSet ensures the required number of pods.
6. Scheduler assigns pods to suitable worker nodes.
7. kubelet instructs the container runtime to start containers.
8. Kubernetes continuously monitors and reconciles the desired state.

---

## 2. KUBERNETES CORE OBJECTS

### Pod

A Pod is the smallest deployable unit in Kubernetes. It contains one or more containers sharing network and storage resources.

### ReplicaSet

Maintains the desired number of identical pod replicas.

### Deployment

Manages ReplicaSets and provides rolling updates, rollbacks and scaling.

### StatefulSet

Used for stateful applications requiring stable identities and persistent storage.

Example: MySQL, MongoDB.

### DaemonSet

Ensures a pod runs on each selected node.

Example: Logging agents, monitoring agents.

### Job

Runs a task until it completes successfully.

### CronJob

Runs Jobs on a scheduled basis.

Example: Daily database backup.

### Namespace

Logically separates cluster resources.

Examples: `dev`, `qa`, `production`.

### Labels and Selectors

- Labels identify and organize Kubernetes objects.
- Selectors identify objects based on labels.
- Annotations store additional metadata that is not normally used for selection.

### Important kubectl commands

```bash
kubectl get pods
kubectl get pods -A
kubectl get deployments
kubectl get services
kubectl get nodes
kubectl get all -n default
kubectl describe pod pod-name
kubectl delete pod pod-name
kubectl get namespaces
kubectl create namespace dev
kubectl config set-context --current --namespace=dev
```

---

## 3. HOW TO WRITE KUBERNETES YAML FILES

### Basic YAML structure

Most Kubernetes resource manifests use these four fields:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: myapp
spec:
  # Desired configuration
```

| Field | Purpose |
|---|---|
| apiVersion | Kubernetes API version |
| kind | Resource type |
| metadata | Name, labels, namespace |
| spec | Desired configuration |

### Example 1: Pod YAML

File: `pod.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
    - name: nginx
      image: nginx:1.27
      ports:
        - containerPort: 80
```

Apply and verify:

```bash
kubectl apply -f pod.yaml
kubectl get pods
kubectl describe pod nginx-pod
kubectl delete -f pod.yaml
```

### Example 2: Deployment YAML

File: `deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:1.27
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "256Mi"
```

```bash
kubectl apply -f deployment.yaml
kubectl get deployments
kubectl get pods -o wide
kubectl scale deployment nginx-deployment --replicas=5
```

### Example 3: Service YAML

File: `service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f service.yaml
kubectl get svc
```

### Example 4: ConfigMap YAML

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  APP_ENV: production
  APP_PORT: "8080"
```

Use it inside a Pod:

```yaml
envFrom:
  - configMapRef:
      name: app-config
```

### Example 5: Secret YAML

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
stringData:
  DB_USER: appuser
  DB_PASSWORD: change-me
```

Use it inside a Pod:

```yaml
envFrom:
  - secretRef:
      name: db-secret
```

**Important:** Kubernetes Secret values are not automatically encrypted in etcd. Enable encryption at rest and restrict RBAC access. Do not commit real secret values to Git.

### Example 6: PersistentVolumeClaim YAML

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi
```

Use it inside a Pod:

```yaml
volumes:
  - name: app-storage
    persistentVolumeClaim:
      claimName: app-pvc

containers:
  - name: app
    image: nginx:1.27
    volumeMounts:
      - name: app-storage
        mountPath: /data
```

### Example 7: Ingress YAML

Requires an installed and configured Ingress controller.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
spec:
  ingressClassName: nginx
  rules:
    - host: app.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nginx-service
                port:
                  number: 80
```

### Example 8: Horizontal Pod Autoscaler

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: nginx-deployment
  minReplicas: 2
  maxReplicas: 5
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

**Note:** HPA requires a working metrics API, commonly provided by Metrics Server. CPU requests must be configured for CPU utilization-based scaling.

### Useful YAML commands

```bash
kubectl apply -f file.yaml
kubectl apply -f directory/
kubectl delete -f file.yaml
kubectl get -f file.yaml
kubectl explain deployment
kubectl explain pod.spec.containers
kubectl diff -f deployment.yaml
kubectl apply --dry-run=client -f deployment.yaml
kubectl get deployment nginx-deployment -o yaml
```

**YAML writing tips:**
- Use correct indentation (usually 2 spaces).
- Never use tabs for YAML indentation.
- Match Service selectors with Pod labels.
- Check `apiVersion` and `kind`.
- Use `kubectl explain` to understand fields.
- Validate manifests before applying them.

---

## 4. KUBERNETES SERVICES AND NETWORKING

### What is a Service?

A Service provides a stable network endpoint to access a group of pods.

Pods can be replaced, so their IP addresses may change. Services provide stable discovery and access.

### Service types

| Type | Purpose |
|---|---|
| ClusterIP | Internal cluster communication |
| NodePort | Exposes a service through a port on each node |
| LoadBalancer | Exposes a service through an external load balancer |
| ExternalName | Maps a service to an external DNS name |

### Ingress

Ingress manages HTTP/HTTPS routing to Kubernetes Services using an Ingress controller.

Example: `app.example.com → frontend-service`

### Gateway API

A newer, more expressive Kubernetes API for managing traffic routing, listeners, gateways and routes. It is designed to support more advanced traffic management than basic Ingress.

### CoreDNS

Provides DNS resolution inside the Kubernetes cluster.

Example:

```bash
curl http://nginx-service
```

### CNI

Container Network Interface plugins provide pod networking.

Examples: Calico, Cilium, Flannel, AWS VPC CNI.

### Network Policy

Controls pod-to-pod and pod-to-external traffic based on rules. Requires a CNI plugin that supports NetworkPolicy enforcement.

### Pod networking

- Every pod gets its own IP address.
- Containers inside the same pod share the network namespace.
- Pods communicate across nodes through the cluster network.
- Services provide stable access to changing pod IPs.

### Interviewer:

> Your application pod cannot connect to another service. How do you troubleshoot?

### Answer

1. Check pod status.
2. Verify Service exists.
3. Check Service selectors.
4. Verify Service endpoints.
5. Check DNS resolution.
6. Check target port and application listening port.
7. Review NetworkPolicy and CNI configuration.

```bash
kubectl get pods -o wide
kubectl get svc
kubectl describe svc service-name
kubectl get endpoints service-name
kubectl get endpointslices
kubectl exec -it pod-name -- nslookup service-name
```

---

## 5. CONFIGURATION AND STORAGE

### ConfigMap

Stores non-sensitive application configuration.

Example: Application mode, port, feature flags.

### Secret

Stores sensitive configuration such as passwords and tokens. Requires proper access control and encryption at rest.

### Environment variables

Inject configuration into containers using ConfigMaps and Secrets.

### PersistentVolume (PV)

Represents storage provisioned for Kubernetes workloads.

### PersistentVolumeClaim (PVC)

A request for storage made by an application.

### StorageClass

Defines storage provisioning classes and parameters.

### CSI

Container Storage Interface allows storage providers to integrate storage systems with Kubernetes.

### Dynamic provisioning

When a PVC requests storage using a StorageClass, Kubernetes can automatically provision a suitable PV through the storage driver.

### Stateful application storage

StatefulSets can provide stable pod identities and persistent volume claims for applications such as databases.

### Interviewer:

> Your database pod is deleted. Will the database data also be deleted?

### Answer

Not necessarily. If the database uses a persistent volume, its data can survive pod deletion and recreation. I would verify the PVC, PV, StorageClass and reclaim policy.

Commands:

```bash
kubectl get pv
kubectl get pvc
kubectl describe pvc app-pvc
kubectl get storageclass
```

---

## 6. SCHEDULING AND RESOURCE MANAGEMENT

### Resource Requests and Limits

| Resource | Meaning |
|---|---|
| Requests | Minimum resources requested for scheduling |
| Limits | Maximum resource usage allowed |

Example:

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "500m"
    memory: "256Mi"
```

- CPU: 1000m = 1 CPU core.
- Memory: Measured in bytes, commonly Mi or Gi.
- CPU limits can cause throttling.
- Exceeding a memory limit can result in OOMKilled.

### QoS Classes

| Class | Condition |
|---|---|
| Guaranteed | CPU and memory requests equal limits for every container |
| Burstable | Requests and limits are configured but do not meet Guaranteed conditions |
| BestEffort | No CPU or memory requests/limits |

### Node Selector

Schedules pods on nodes with matching labels.

```yaml
nodeSelector:
  disktype: ssd
```

### Node Affinity

More expressive node-selection rules, including preferred and required scheduling.

### Pod Affinity / Anti-affinity

- Affinity: Place pods near selected pods.
- Anti-affinity: Avoid placing pods near selected pods.

### Taints and Tolerations

- Taint prevents pods from scheduling on a node unless they tolerate it.
- Toleration allows a pod to be scheduled on a tainted node, but does not guarantee placement there.

### Topology Spread Constraints

Distributes pods across zones or nodes to improve availability.

### Priority Class

Controls scheduling priority when resources are limited.

### Pod Disruption Budget (PDB)

Controls how many replicas can be voluntarily disrupted during maintenance.

### Interviewer:

> A pod is in Pending state. What will you check?

### Answer

1. Check pod events.
2. Check available CPU and memory.
3. Verify resource requests.
4. Check node selectors and affinity.
5. Check taints and tolerations.
6. Check PVC binding and scheduling constraints.

```bash
kubectl describe pod pod-name
kubectl get nodes
kubectl describe node node-name
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 7. SCALING AND DEPLOYMENT

### Horizontal Pod Autoscaler (HPA)

Automatically increases or decreases pod replicas based on CPU, memory or custom metrics.

### Vertical Pod Autoscaler (VPA)

Recommends or adjusts CPU and memory requests for containers, depending on its configuration and update mode.

### Cluster Autoscaler

Adds or removes worker nodes based on cluster scheduling requirements and cloud provider support.

### Rolling Updates

Gradually replaces old pods with new pods without taking the entire application offline.

### Rollback

Returns a Deployment to an earlier revision.

```bash
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp
```

### Deployment strategy

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 1
    maxUnavailable: 0
```

### Probes

| Probe | Purpose |
|---|---|
| Liveness | Checks whether the container should be restarted |
| Readiness | Checks whether the pod can receive traffic |
| Startup | Gives slow-starting applications time to initialize |

Example:

```yaml
startupProbe:
  httpGet:
    path: /health
    port: 8080
  failureThreshold: 30
  periodSeconds: 10

livenessProbe:
  httpGet:
    path: /health
    port: 8080
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  periodSeconds: 5
```

### Blue-Green Deployment

Runs two environments:
- Blue = current production.
- Green = new version.

Traffic is switched to Green after validation.

### Canary Deployment

Releases a new version to a small percentage of users before increasing traffic.

### Graceful shutdown

Kubernetes sends SIGTERM when terminating a container and eventually sends SIGKILL after the grace period. Applications should stop accepting new requests and finish existing work where possible.

---

## 8. KUBERNETES SECURITY

### RBAC

Role-Based Access Control manages who can perform which actions on Kubernetes resources.

- Role: Permissions within a namespace.
- ClusterRole: Cluster-wide or reusable permissions.
- RoleBinding: Assigns a Role or ClusterRole within a namespace.
- ClusterRoleBinding: Assigns a ClusterRole across the cluster.

### Service Account

Provides an identity for applications running inside pods.

### Pod Security Standards

Three security levels:
- Privileged
- Baseline
- Restricted

### Security Context

Controls container and pod security settings.

Example:

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 1000
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

### Other security practices

1. Use least-privilege RBAC.
2. Run containers as non-root.
3. Restrict privileged containers.
4. Apply NetworkPolicies.
5. Encrypt Secrets at rest.
6. Use image scanning and trusted registries.
7. Use image pull secrets for private registries.
8. Enable API audit logging.
9. Keep cluster and node versions updated.
10. Use admission controls and policy enforcement.

### Admission Controllers

Validate or modify API requests before objects are persisted.

Examples: Pod Security Admission and other admission policies/webhooks.

### Supply-chain security

- Scan container images.
- Verify image signatures.
- Check software dependencies.
- Generate and verify build provenance.
- Use trusted CI/CD pipelines.

---

## 9. HELM – KUBERNETES PACKAGE MANAGEMENT

### What is Helm?

Helm is a package manager for Kubernetes. It uses charts to define and deploy Kubernetes resources.

### Important terms

| Term | Meaning |
|---|---|
| Chart | Collection of Kubernetes templates and configuration |
| Release | Installed instance of a chart |
| Values.yaml | Default configuration values |
| Templates | Kubernetes manifest templates |
| Repository | Stores and distributes charts |

### Helm chart structure

```text
mychart/
├── Chart.yaml
├── values.yaml
└── templates/
    ├── deployment.yaml
    └── service.yaml
```

### Important Helm commands

```bash
helm version
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo nginx
helm create mychart
helm install myapp ./mychart
helm list
helm upgrade myapp ./mychart
helm history myapp
helm rollback myapp 1
helm uninstall myapp
helm template myapp ./mychart
helm lint ./mychart
```

### Interviewer:

> Why do you use Helm instead of writing separate YAML files?

### Answer

Helm provides reusable templates and configurable values. It simplifies application deployment, upgrades, rollbacks and environment-specific configuration.

Example: Use the same chart for dev, QA and production with different values files.

```bash
helm install myapp ./mychart -f values-dev.yaml
helm upgrade myapp ./mychart -f values-prod.yaml
```

---

## 10. KUBERNETES OBSERVABILITY

### Important kubectl commands

```bash
kubectl get pods
kubectl get pods -o wide
kubectl describe pod pod-name
kubectl logs pod-name
kubectl logs pod-name -c container-name
kubectl logs -f pod-name
kubectl logs pod-name --previous
kubectl exec -it pod-name -- sh
kubectl get events
kubectl top nodes
kubectl top pods
```

### Monitoring

| Tool | Purpose |
|---|---|
| Metrics Server | Provides resource metrics for HPA and kubectl top |
| Prometheus | Collects and stores metrics |
| Grafana | Visualizes metrics through dashboards |
| Fluent Bit | Collects and forwards logs |
| Loki / Elasticsearch | Log storage and querying |

### Important monitoring metrics

- CPU usage.
- Memory usage.
- Pod restarts.
- Node health.
- Pod availability.
- API server latency.
- Network traffic.
- Disk usage.
- Application response time.

### Interviewer:

> How do you monitor Kubernetes in production?

### Answer

I use Prometheus to collect cluster and application metrics, Grafana for dashboards and alerting, and a centralized logging solution to analyze application and container logs. I also monitor pod restarts, node health, resource utilization and application availability.

---

## 11. MANAGED KUBERNETES – EKS, AKS AND GKE

### What is Amazon EKS?

Amazon Elastic Kubernetes Service is AWS's managed Kubernetes service.

### What is Azure AKS?

Azure Kubernetes Service is Microsoft's managed Kubernetes service.

### What is Google GKE?

Google Kubernetes Engine is Google's managed Kubernetes service.

### Managed vs Self-managed Kubernetes

| Managed Kubernetes | Self-managed Kubernetes |
|---|---|
| Provider manages control plane infrastructure | You manage control plane infrastructure |
| Easier upgrades and operations | More operational responsibility |
| Cloud integrations available | Integrations configured manually |
| Less infrastructure management | Greater control |

### EKS architecture

- AWS manages the EKS control plane.
- Worker nodes run application pods.
- Managed Node Groups simplify worker node management.
- EKS integrates with IAM for cluster access and workload identity.
- AWS Load Balancer Controller can provision ALBs/NLBs for supported Kubernetes resources.
- AWS VPC CNI provides pod networking in common EKS configurations.

### Important EKS commands

```bash
aws eks list-clusters --region ap-south-1

aws eks update-kubeconfig \
  --region ap-south-1 \
  --name my-cluster

kubectl get nodes
kubectl get pods -A
```

### Important managed Kubernetes concepts

- Control plane upgrades.
- Worker node upgrades.
- Node group management.
- IAM integration.
- Load balancer integration.
- Cluster Autoscaler or Karpenter on AWS.
- Cluster monitoring and logging.

### Interviewer:

> Who manages the Kubernetes control plane in EKS?

### Answer

AWS manages the EKS control plane, including its availability and underlying infrastructure. We manage worker nodes or node groups, application workloads, access configuration and cluster operations according to the EKS setup.

---

## 12. KUBERNETES TROUBLESHOOTING – REAL-TIME SCENARIOS

### SCENARIO 1: CrashLoopBackOff

**Interviewer:**

> Your application pod is continuously restarting. How will you troubleshoot?

**Answer:**

1. Check pod status and restart count.
2. Check current and previous container logs.
3. Describe the pod.
4. Check application configuration and environment variables.
5. Check probes and resource limits.
6. Identify the root cause and fix it.

```bash
kubectl get pods
kubectl describe pod pod-name
kubectl logs pod-name
kubectl logs pod-name --previous
```

**Common causes:** Application crash, wrong command, missing configuration, failed liveness probe or OOMKilled.

### SCENARIO 2: ImagePullBackOff / ErrImagePull

**Interviewer:**

> Kubernetes cannot pull your Docker image. What will you check?

**Answer:**

1. Verify image name and tag.
2. Check image registry availability.
3. Check image pull secrets.
4. Verify registry credentials and IAM permissions.
5. Check network connectivity from the node.

```bash
kubectl describe pod pod-name
kubectl get secrets
kubectl get serviceaccount
```

### SCENARIO 3: Pod is Pending

**Interviewer:**

> Your pod is stuck in Pending state. What will you do?

**Answer:**

1. Describe the pod.
2. Check scheduling events.
3. Check node CPU and memory availability.
4. Check taints and tolerations.
5. Check node selectors and affinity.
6. Verify PVC binding if storage is required.

```bash
kubectl describe pod pod-name
kubectl get nodes
kubectl get pvc
kubectl get events
```

### SCENARIO 4: OOMKilled

**Interviewer:**

> Your application pod is getting OOMKilled. How will you fix it?

**Answer:**

1. Check pod restart count and last termination reason.
2. Check memory usage.
3. Review memory requests and limits.
4. Check application memory leaks.
5. Optimize the application or adjust memory limits based on node capacity.

```bash
kubectl describe pod pod-name
kubectl top pod pod-name
kubectl top nodes
```

### SCENARIO 5: Node NotReady

**Interviewer:**

> A Kubernetes worker node shows NotReady. What will you check?

**Answer:**

1. Describe the node.
2. Check kubelet status.
3. Check container runtime status.
4. Check node CPU, memory and disk pressure.
5. Check network connectivity with the control plane.
6. Review system logs.

```bash
kubectl get nodes
kubectl describe node node-name
sudo systemctl status kubelet
sudo systemctl status containerd
df -h
free -h
```

### SCENARIO 6: Service has no endpoints

**Interviewer:**

> Your Service exists, but traffic is not reaching the pods. What will you check?

**Answer:**

1. Check Service selector.
2. Verify pod labels.
3. Check pod readiness.
4. Verify Service targetPort.
5. Check EndpointSlices.

```bash
kubectl get svc
kubectl describe svc service-name
kubectl get pods --show-labels
kubectl get endpointslices
```

### SCENARIO 7: DNS resolution failure

**Interviewer:**

> Your pod cannot resolve another service name. What will you check?

**Answer:**

1. Check CoreDNS pods.
2. Check DNS Service.
3. Test DNS from the application pod.
4. Check pod DNS configuration.
5. Review network policies and CNI.

```bash
kubectl get pods -n kube-system
kubectl get svc -n kube-system
kubectl exec -it pod-name -- nslookup kubernetes.default
```

### SCENARIO 8: Ingress returns 502/503

**Interviewer:**

> Your application is deployed, but Ingress returns 502 or 503. How will you troubleshoot?

**Answer:**

1. Check Ingress resource and rules.
2. Check Ingress controller health.
3. Check backend Service.
4. Check Service endpoints.
5. Verify target port and application readiness.
6. Check controller logs and network policies.

```bash
kubectl get ingress
kubectl describe ingress ingress-name
kubectl get svc
kubectl get endpointslices
kubectl logs -n ingress-nginx deployment/ingress-nginx-controller
```

### SCENARIO 9: PVC stuck in Pending

**Interviewer:**

> Your PersistentVolumeClaim is stuck in Pending. What will you check?

**Answer:**

1. Describe the PVC.
2. Verify StorageClass exists.
3. Check storage provisioner or CSI driver.
4. Verify requested storage and access mode.
5. Check cloud storage permissions and provisioning events.

```bash
kubectl get pvc
kubectl describe pvc pvc-name
kubectl get pv
kubectl get storageclass
```

### SCENARIO 10: Deployment rollout stuck

**Interviewer:**

> Your new application deployment is not completing. What will you do?

**Answer:**

1. Check rollout status.
2. Check ReplicaSets and pods.
3. Inspect pod events and logs.
4. Check image, readiness probes and resource constraints.
5. Roll back if the deployment is affecting production.

```bash
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl get rs
kubectl describe deployment myapp
kubectl rollout undo deployment/myapp
```

### SCENARIO 11: Readiness probe failure

**Interviewer:**

> Your pod is running but not receiving traffic. What will you check?

**Answer:**

1. Check readiness probe configuration.
2. Verify application health endpoint.
3. Verify the correct port and path.
4. Check startup delay and timeout.
5. Inspect pod events.

```bash
kubectl describe pod pod-name
kubectl logs pod-name
kubectl get endpointslices
```

### SCENARIO 12: HPA not scaling

**Interviewer:**

> HPA is configured, but the number of pods is not increasing. What will you check?

**Answer:**

1. Check HPA status and events.
2. Verify Metrics Server.
3. Check CPU/memory requests.
4. Check resource utilization.
5. Verify minReplicas and maxReplicas.
6. Check whether the target Deployment can scale.

```bash
kubectl get hpa
kubectl describe hpa app-hpa
kubectl top pods
kubectl get deployment
kubectl get apiservices
```

### SCENARIO 13: Application works inside pod but not externally

**Interviewer:**

> Your application works inside the pod but cannot be accessed externally. What will you check?

**Answer:**

1. Check Service type.
2. Verify port and targetPort.
3. Check Service selectors and endpoints.
4. Verify Ingress or LoadBalancer configuration.
5. Check DNS, firewall and cloud security groups.
6. Check NetworkPolicy and load balancer health.

```bash
kubectl get svc
kubectl get ingress
kubectl get endpointslices
kubectl describe svc service-name
```

### SCENARIO 14: API Server or etcd health issue

**Interviewer:**

> The Kubernetes API server is not responding. What will you investigate?

**Answer:**

1. Check API server availability and connectivity.
2. Check control plane health using the managed provider's tools, if applicable.
3. For self-managed clusters, inspect API server and etcd health.
4. Review control plane logs and resource usage.
5. Check etcd quorum, disk space and certificates.
6. Avoid making changes to etcd directly without a recovery plan.

```bash
kubectl cluster-info
kubectl get --raw='/readyz?verbose'
kubectl get nodes
```

**Note:** In managed EKS/AKS/GKE, control plane infrastructure and etcd are generally provider-managed. Use provider diagnostics rather than attempting direct etcd administration.

---

## 13. KUBERNETES PRACTICAL LABS

### Project 1: Deploy an application

- Create a Deployment YAML.
- Deploy Nginx.
- Expose it using a ClusterIP Service.
- Verify application access.

### Project 2: Configuration management

- Create ConfigMap.
- Create Secret.
- Inject both into the application.
- Verify environment variables.

### Project 3: Persistent storage

- Create PVC.
- Mount PVC into a pod.
- Write test data.
- Delete and recreate the pod.
- Verify data persistence.

### Project 4: Ingress

- Install an Ingress controller.
- Create Ingress YAML.
- Configure host-based routing.
- Test using curl.

### Project 5: Helm deployment

- Create a Helm chart.
- Configure Deployment and Service templates.
- Create dev and prod values files.
- Upgrade and roll back a release.

### Project 6: Autoscaling

- Install Metrics Server.
- Configure CPU requests.
- Create HPA.
- Generate test load.
- Observe pod scaling.

### Project 7: Troubleshooting lab

Intentionally create:
- Wrong image tag.
- Wrong Service selector.
- Incorrect container port.
- Failed readiness probe.
- Low memory limit.
- Invalid PVC StorageClass.

Troubleshoot using `kubectl describe`, `logs`, `events`, `top` and `get`.

---

## 14. IMPORTANT KUBECTL COMMANDS – QUICK REVISION

### Cluster and resources

```bash
kubectl cluster-info
kubectl get nodes
kubectl get pods -A
kubectl get deployments
kubectl get svc
kubectl get namespaces
```

### Troubleshooting

```bash
kubectl describe pod pod-name
kubectl logs pod-name
kubectl logs pod-name --previous
kubectl get events
kubectl top nodes
kubectl top pods
kubectl exec -it pod-name -- sh
```

### Deployment management

```bash
kubectl apply -f deployment.yaml
kubectl delete -f deployment.yaml
kubectl scale deployment myapp --replicas=3
kubectl rollout status deployment/myapp
kubectl rollout history deployment/myapp
kubectl rollout undo deployment/myapp
```

### Debugging and inspection

```bash
kubectl get pods -o wide
kubectl get pods --show-labels
kubectl get svc
kubectl get endpointslices
kubectl get pvc
kubectl get pv
kubectl get hpa
kubectl get events --sort-by=.metadata.creationTimestamp
```

---

## 15. IMPORTANT INTERVIEW DIFFERENCES

| Topic | Difference |
|---|---|
| Pod vs Container | Kubernetes deployment unit vs running container |
| Pod vs Deployment | Pod runs containers vs Deployment manages replicas and updates |
| ReplicaSet vs Deployment | Maintains pod replicas vs manages ReplicaSets and rollout |
| Deployment vs StatefulSet | Stateless/general workloads vs stable stateful identities |
| Deployment vs DaemonSet | Desired replicas vs pods on selected nodes |
| ClusterIP vs NodePort | Internal access vs node-level port access |
| NodePort vs LoadBalancer | Node port exposure vs external load balancer |
| ConfigMap vs Secret | Non-sensitive configuration vs sensitive configuration |
| PV vs PVC | Storage resource vs storage request |
| Requests vs Limits | Scheduling resource request vs maximum resource usage |
| Liveness vs Readiness | Restart decision vs traffic eligibility |
| HPA vs VPA | Scales pod replicas vs adjusts resource requests |
| HPA vs Cluster Autoscaler | Scales pods vs scales worker nodes |
| Docker Compose vs Kubernetes | Simple multi-container management vs cluster orchestration |
| Helm vs kubectl | Package management and templating vs direct Kubernetes resource management |

---

## 16. KUBERNETES INTERVIEW CHECKLIST

- [ ] Explain Kubernetes architecture.
- [ ] Explain control plane and worker nodes.
- [ ] Understand Pods, ReplicaSets and Deployments.
- [ ] Write Pod and Deployment YAML.
- [ ] Write Service and Ingress YAML.
- [ ] Understand ClusterIP, NodePort and LoadBalancer.
- [ ] Understand ConfigMaps and Secrets.
- [ ] Create PV and PVC.
- [ ] Understand resource requests and limits.
- [ ] Configure probes.
- [ ] Understand HPA and cluster autoscaling.
- [ ] Understand RBAC and security contexts.
- [ ] Deploy applications using Helm.
- [ ] Understand Prometheus and Grafana.
- [ ] Understand EKS/AKS/GKE fundamentals.
- [ ] Troubleshoot production pod and networking issues.
- [ ] Practice deployment rollout and rollback.

### FINAL INTERVIEW TIP

For every Kubernetes production issue, follow this troubleshooting order:

1. **Check:** `kubectl get pods -o wide`
2. **Describe:** `kubectl describe pod pod-name`
3. **Logs:** `kubectl logs pod-name --previous`
4. **Events:** `kubectl get events`
5. **Resources:** `kubectl top pods` and `kubectl top nodes`
6. **Networking:** Check Services, EndpointSlices, DNS and NetworkPolicies.
7. **Fix:** Identify the root cause and apply the smallest safe change.
8. **Verify:** Confirm pod health, application access and deployment status.
9. **Prevent:** Add monitoring, alerts, probes and resource controls.

**Remember:** Kubernetes interviews focus heavily on architecture, YAML writing, deployments, networking, storage, scaling and troubleshooting. Practise writing manifests and debugging real failures instead of memorizing only definitions.