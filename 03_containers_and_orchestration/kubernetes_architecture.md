# Kubernetes Architecture

## Overview

Kubernetes (K8s) is the industry-standard container orchestration platform. Understanding its architecture, resources, and operational patterns is essential for DevOps interviews. This file covers Kubernetes architecture and key concepts.

---

### Q1. Explain the Kubernetes control plane and its components.

**Answer:**

The Kubernetes control plane is responsible for managing the cluster state, making scheduling decisions, and responding to cluster events. It consists of several components that work together.

**kube-apiserver** is the front door to the cluster. All interactions with Kubernetes (from kubectl, controllers, and other components) go through the API server. It validates and processes RESTful requests, persists state to etcd, and serves as the hub for inter-component communication. The API server is the only component that communicates directly with etcd.

**etcd** is a distributed key-value store that serves as the cluster's backing store for all cluster data. It stores the desired state of all Kubernetes resources (deployments, services, configmaps, secrets). etcd uses the Raft consensus algorithm for high availability and consistency. Because etcd holds all cluster state, its backup and recovery is critical for disaster recovery.

**kube-scheduler** watches for newly created pods with no assigned node and selects a node for them to run on. Scheduling decisions consider resource requirements (CPU, memory), affinity and anti-affinity rules, taints and tolerations, topology constraints, and available capacity. The scheduler ranks candidate nodes and assigns the pod to the best match.

**kube-controller-manager** runs a set of controllers that watch the cluster state and make changes to move the current state toward the desired state. Key controllers include the Deployment controller (manages ReplicaSets), the ReplicaSet controller (maintains the desired number of pods), the Node controller (monitors node health), and the Service controller (manages cloud load balancers).

**cloud-controller-manager** integrates with cloud provider APIs to manage cloud-specific resources like load balancers, storage volumes, and node instances. It separates cloud-specific logic from the core Kubernetes codebase.

On worker nodes, **kubelet** is the agent that ensures containers are running as expected. It receives pod specs from the API server and manages the container lifecycle through the container runtime. **kube-proxy** maintains network rules on nodes, enabling service-based networking through iptables or IPVS rules.

---

### Q2. What are pods, deployments, and ReplicaSets?

**Answer:**

These three resources form a hierarchy that manages containerised applications in Kubernetes.

A **Pod** is the smallest deployable unit in Kubernetes. A pod encapsulates one or more containers that share network namespace (they share an IP address and can communicate via localhost), storage volumes, and lifecycle. While a pod can contain multiple containers, the most common pattern is one application container per pod, with sidecar containers for cross-cutting concerns like logging, monitoring, or service mesh proxies.

A **ReplicaSet** ensures that a specified number of pod replicas are running at any given time. If a pod fails, the ReplicaSet creates a replacement. If there are too many pods (perhaps after a node recovers), the ReplicaSet terminates the extras. ReplicaSets are rarely created directly; instead, Deployments manage ReplicaSets.

A **Deployment** provides declarative updates for pods and ReplicaSets. When you update a Deployment (for example, changing the container image), it creates a new ReplicaSet with the updated pod template and gradually scales up the new ReplicaSet while scaling down the old one. This is a rolling update. Deployments also support rollback (reverting to a previous ReplicaSet) and scaling.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-server
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-server
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api-server
    spec:
      containers:
        - name: api
          image: myregistry/api-server:v1.2.3
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 20
```

The Deployment in this example maintains 3 replicas with a rolling update strategy that creates one new pod before removing an old one (`maxSurge: 1, maxUnavailable: 0`), ensuring zero downtime during updates.

---

### Q3. How do Kubernetes Services work?

**Answer:**

A Kubernetes Service provides a stable network endpoint for a set of pods. Because pods are ephemeral (they are created and destroyed frequently during deployments and scaling), their IP addresses change constantly. Services provide a stable virtual IP (ClusterIP) and DNS name that routes traffic to healthy pods matching a label selector.

**ClusterIP** is the default service type. It exposes the service on an internal IP address reachable only within the cluster. This is appropriate for internal service-to-service communication.

**NodePort** exposes the service on a static port on each node's IP address. External traffic can reach the service by connecting to any node's IP on the NodePort. This is primarily used for development or when an external load balancer is not available.

**LoadBalancer** provisions a cloud provider's load balancer that routes external traffic to the service. This is the standard way to expose services to the internet on cloud platforms.

**ExternalName** maps a service to a DNS name rather than a set of pods. This is useful for integrating with external services.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: api-server
spec:
  type: ClusterIP
  selector:
    app: api-server
  ports:
    - port: 80
      targetPort: 8080
      protocol: TCP
```

**Service discovery** works through DNS. Kubernetes runs a DNS server (CoreDNS) that creates DNS records for each service. A pod can reach the api-server service at `api-server.default.svc.cluster.local` or simply `api-server` if they are in the same namespace.

**kube-proxy** implements the service abstraction by maintaining iptables or IPVS rules on each node that intercept traffic destined for the service ClusterIP and redirect it to a healthy pod endpoint. The load balancing is round-robin by default.

---

### Q4. What is a Kubernetes Ingress and how does it differ from a Service?

**Answer:**

An Ingress is a Kubernetes resource that manages external HTTP/HTTPS access to services within a cluster. While a LoadBalancer Service exposes a single service on a single IP address, an Ingress provides layer 7 (HTTP) routing, allowing multiple services to share a single external IP address based on hostname or URL path.

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - api.example.com
      secretName: api-tls
  rules:
    - host: api.example.com
      http:
        paths:
          - path: /v1/users
            pathType: Prefix
            backend:
              service:
                name: user-service
                port:
                  number: 80
          - path: /v1/orders
            pathType: Prefix
            backend:
              service:
                name: order-service
                port:
                  number: 80
```

An **Ingress Controller** is the component that implements the Ingress specification. The Ingress resource itself is just a configuration declaration. The controller (NGINX Ingress Controller, Traefik, HAProxy, AWS ALB Ingress Controller) watches Ingress resources and configures its underlying proxy accordingly.

Key capabilities provided by Ingress that Services do not include: host-based routing (different hostnames route to different services), path-based routing (different URL paths route to different services), TLS termination (the Ingress controller handles HTTPS certificates), and annotations for advanced features like rate limiting, authentication, and URL rewriting.

The newer **Gateway API** is an evolution of the Ingress API that provides a more expressive and role-oriented model for configuring traffic routing. It separates infrastructure concerns (GatewayClass, Gateway) from application routing concerns (HTTPRoute), enabling platform teams and application teams to manage their respective configurations independently.

---

### Q5. Explain Horizontal Pod Autoscaler (HPA) and how to configure it.

**Answer:**

The Horizontal Pod Autoscaler (HPA) automatically scales the number of pod replicas based on observed metrics. When demand increases, HPA creates additional pods; when demand decreases, it removes them. This ensures that the application has sufficient capacity to handle load while avoiding over-provisioning during quiet periods.

HPA operates on a control loop that runs every 15 seconds by default. It queries the metrics API (Metrics Server for resource metrics, or custom metrics adapters for application-specific metrics), calculates the desired replica count based on the configured target, and updates the Deployment's replica count.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-server-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-server
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 80
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "1000"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 60
      policies:
        - type: Percent
          value: 50
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 25
          periodSeconds: 120
```

The `behavior` section controls scaling speed. Scale-up is relatively aggressive (increase by up to 50% per minute) to respond to traffic spikes. Scale-down is conservative (decrease by up to 25% every 2 minutes, with a 5-minute stabilisation window) to avoid oscillation and premature scale-down.

**Custom metrics** enable scaling based on application-specific signals. Using the Prometheus Adapter or KEDA (Kubernetes Event-Driven Autoscaling), HPA can scale based on queue depth, request latency, or any metric available in your monitoring system. KEDA extends HPA with the ability to scale to zero, which is useful for batch processing workloads.

**Best practices** include always setting resource requests on pods (HPA calculates utilisation as actual usage divided by requests), setting appropriate minReplicas to handle baseline traffic, and using conservative scale-down policies to avoid thrashing.

---

### Q6. What is RBAC in Kubernetes and how do you configure it?

**Answer:**

Role-Based Access Control (RBAC) in Kubernetes controls who can perform what actions on which resources. RBAC is essential for multi-tenant clusters, compliance requirements, and the principle of least privilege.

RBAC uses four resource types. A **Role** defines a set of permissions within a specific namespace. A **ClusterRole** defines permissions across the entire cluster. A **RoleBinding** grants a Role's permissions to a user, group, or service account within a namespace. A **ClusterRoleBinding** grants a ClusterRole's permissions cluster-wide.

```yaml
# Role: allow reading pods and logs in the production namespace
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: production
  name: pod-reader
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]

---
# RoleBinding: grant the pod-reader role to the dev-team group
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  namespace: production
  name: dev-team-pod-reader
subjects:
  - kind: Group
    name: dev-team
    apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

**Service accounts** are used by pods and CI/CD pipelines to authenticate with the Kubernetes API. Each namespace has a default service account. Best practice is to create dedicated service accounts for each application with only the permissions it needs.

**Common RBAC patterns** include:
- Developers have read access to production, full access to development
- CI/CD service accounts can deploy to specific namespaces
- Monitoring tools have read-only access to all namespaces
- Cluster administrators have full access (used sparingly)

**RBAC best practices** include using groups rather than individual users for bindings (simplifies management), granting the minimum necessary permissions, auditing RBAC configurations regularly, and using tools like `kubectl auth can-i` to test permissions.

```bash
# Test whether a user has a specific permission
kubectl auth can-i create deployments --namespace production --as developer@example.com
```

---

### Q7. What is Helm and how does it manage Kubernetes applications?

**Answer:**

Helm is a package manager for Kubernetes that simplifies the deployment and management of complex applications. Helm packages are called charts, which are collections of templated Kubernetes manifest files that can be configured through values.

A Helm chart contains: a `Chart.yaml` file (metadata), a `values.yaml` file (default configuration), and template files in the `templates/` directory. Templates use Go template syntax to generate Kubernetes manifests with configurable values.

```yaml
# values.yaml
replicaCount: 3
image:
  repository: myregistry/api-server
  tag: v1.2.3
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    cpu: 500m
    memory: 512Mi
ingress:
  enabled: true
  hostname: api.example.com
```

```yaml
# templates/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
        - name: api
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```

**Helm operations** include:
```bash
# Install a chart
helm install my-release ./my-chart -f production-values.yaml

# Upgrade a release
helm upgrade my-release ./my-chart -f production-values.yaml

# Rollback to a previous revision
helm rollback my-release 3

# View release history
helm history my-release
```

**Helm in CI/CD** enables parameterised deployments. The same chart is deployed to different environments with different values files. CI pipelines use `helm upgrade --install` to idempotently deploy or update releases. Helm also supports hooks (pre-install, post-install, pre-upgrade) for running database migrations or other lifecycle tasks.

**Helm alternatives** include Kustomize (template-free manifest patching using overlays), which is built into kubectl, and cdk8s (generating Kubernetes manifests using programming languages). Many organisations use Helm for third-party applications (nginx-ingress, prometheus, cert-manager) and Kustomize for internal applications.

---

### Q8. How do you handle configuration and secrets in Kubernetes?

**Answer:**

Kubernetes provides ConfigMaps and Secrets as native resources for managing application configuration and sensitive data.

**ConfigMaps** store non-sensitive configuration as key-value pairs or files. They can be consumed by pods as environment variables, command-line arguments, or mounted files.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  MAX_CONNECTIONS: "100"
  config.yaml: |
    database:
      pool_size: 20
      timeout: 30s
```

**Secrets** store sensitive data like passwords, tokens, and certificates. Secrets are base64-encoded (not encrypted) by default and should be combined with additional encryption measures.

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: db-credentials
type: Opaque
data:
  username: YWRtaW4=        # base64 encoded
  password: cGFzc3dvcmQ=    # base64 encoded
```

**Encryption at rest** should be enabled for Secrets in etcd. Kubernetes supports encryption providers including AES-CBC, AES-GCM, and KMS (Key Management Service) integration with cloud providers.

**External secrets management** addresses the limitation that Kubernetes Secrets are not truly encrypted. The **External Secrets Operator** synchronises secrets from external managers (Vault, AWS Secrets Manager, Azure Key Vault) into Kubernetes Secrets. **Sealed Secrets** encrypts secrets so they can be safely stored in Git.

```yaml
# External Secrets Operator example
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: db-credentials
spec:
  refreshInterval: 1h
  secretStoreRef:
    name: aws-secrets-manager
    kind: ClusterSecretStore
  target:
    name: db-credentials
  data:
    - secretKey: password
      remoteRef:
        key: production/database
        property: password
```

**Best practices** include never hardcoding secrets in manifests or images, using external secrets managers for production, enabling encryption at rest for etcd, rotating secrets regularly, and using RBAC to restrict who can read secrets.

---

### Q9. What are resource requests and limits in Kubernetes?

**Answer:**

Resource requests and limits control how much CPU and memory a container can use, and they influence scheduling and quality-of-service decisions.

**Requests** specify the minimum resources a container needs. The scheduler uses requests to find a node with sufficient available capacity. If a node has 4 CPU cores and existing pods have requested 3.5 cores, only pods requesting 0.5 cores or less can be scheduled on that node.

**Limits** specify the maximum resources a container can use. If a container tries to use more CPU than its limit, it is throttled. If a container tries to use more memory than its limit, it is killed (OOMKilled) and restarted.

```yaml
resources:
  requests:
    cpu: 250m      # 0.25 CPU cores
    memory: 256Mi  # 256 mebibytes
  limits:
    cpu: 500m      # 0.5 CPU cores
    memory: 512Mi  # 512 mebibytes
```

**Quality of Service (QoS) classes** are determined by how requests and limits are configured:

| QoS Class | Configuration | Eviction Priority |
|---|---|---|
| Guaranteed | requests == limits for all containers | Lowest (last to be evicted) |
| Burstable | requests < limits for at least one container | Medium |
| BestEffort | No requests or limits set | Highest (first to be evicted) |

When a node runs low on resources, Kubernetes evicts pods starting with BestEffort, then Burstable, then Guaranteed.

**Best practices** include always setting requests (otherwise the scheduler cannot make informed decisions), setting memory limits (to prevent a single container from consuming all node memory), being cautious with CPU limits (throttling can cause latency spikes), and right-sizing based on actual usage data from monitoring.

**Right-sizing tools** like Kubernetes VPA (Vertical Pod Autoscaler) analyse historical resource usage and recommend appropriate request and limit values. The Goldilocks project provides a dashboard for viewing VPA recommendations across all workloads.

---

### Q10. How do you implement zero-downtime deployments in Kubernetes?

**Answer:**

Zero-downtime deployments ensure that users experience no service interruption during application updates. Achieving true zero downtime requires attention to several concerns beyond just the Kubernetes Deployment rolling update strategy.

**Rolling update configuration** controls how pods are replaced. `maxSurge` specifies how many extra pods can be created during the update. `maxUnavailable` specifies how many pods can be unavailable. For zero downtime, set `maxUnavailable: 0` so that old pods are not removed until new pods are ready.

**Readiness probes** tell Kubernetes when a pod is ready to receive traffic. The Service only routes traffic to pods that pass their readiness probe. Without a readiness probe, traffic may be routed to a pod before the application has finished initialising.

**Graceful shutdown** ensures that in-flight requests are completed before a pod terminates. When Kubernetes sends a SIGTERM signal to a pod, the application should stop accepting new requests, complete existing requests, and then exit. The `terminationGracePeriodSeconds` setting controls how long Kubernetes waits before forcefully killing the pod.

```yaml
spec:
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      lifecycle:
        preStop:
          exec:
            command: ["/bin/sh", "-c", "sleep 5"]
      # The preStop hook gives time for the Service to
      # remove the pod from its endpoints before the
      # application starts shutting down
```

**PreStop hooks** address a race condition between endpoint removal and pod termination. When a pod begins terminating, Kubernetes simultaneously sends SIGTERM to the pod and begins removing it from Service endpoints. The endpoint removal may take a few seconds to propagate. A preStop hook with a short sleep ensures the pod does not shut down before endpoint removal is complete.

**Pod Disruption Budgets (PDBs)** prevent Kubernetes from removing too many pods simultaneously during voluntary disruptions (node drains, cluster upgrades).

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-server-pdb
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api-server
```

**Connection draining** in Ingress controllers and load balancers ensures that existing connections are gracefully drained before routing to new pods. Most Ingress controllers support configurable drain timeout.

Combining all these techniques ensures that the application remains fully available during deployments, scaling events, and cluster maintenance.
