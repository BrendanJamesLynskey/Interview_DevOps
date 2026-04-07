# Problem 02: Kubernetes Deployment Design

## Problem Statement

Design a Kubernetes deployment architecture for an e-commerce platform with the following services: web frontend, API gateway, product service, order service, payment service, and notification service. The platform must handle 50,000 concurrent users, support zero-downtime deployments, autoscale based on demand, and meet PCI-DSS compliance requirements for the payment service.

---

## Worked Solution

### Step 1: Namespace Design

Separate namespaces by security boundary and team ownership:

```yaml
# Namespace for PCI-scoped services
apiVersion: v1
kind: Namespace
metadata:
  name: pci-scope
  labels:
    pod-security.kubernetes.io/enforce: restricted
    compliance: pci-dss
---
# Namespace for general services
apiVersion: v1
kind: Namespace
metadata:
  name: platform
  labels:
    pod-security.kubernetes.io/enforce: baseline
---
# Namespace for frontend
apiVersion: v1
kind: Namespace
metadata:
  name: frontend
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

### Step 2: Service Architecture

```
                    Internet
                       |
                  [Ingress Controller]
                       |
            +----------+-----------+
            |                      |
      [Web Frontend]         [API Gateway]
      (frontend ns)          (platform ns)
                                   |
                    +--------------+--------------+
                    |              |              |
             [Product Svc]  [Order Svc]    [Payment Svc]
             (platform ns)  (platform ns)  (pci-scope ns)
                                   |
                           [Notification Svc]
                           (platform ns)
```

### Step 3: Deployment Specifications

```yaml
# API Gateway - high traffic entry point
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
  namespace: platform
spec:
  replicas: 5
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 2
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone
          whenUnsatisfiable: DoNotSchedule
          labelSelector:
            matchLabels:
              app: api-gateway
      containers:
        - name: gateway
          image: registry.example.com/api-gateway:v2.1.0
          ports:
            - containerPort: 8080
          resources:
            requests:
              cpu: 500m
              memory: 512Mi
            limits:
              cpu: "1"
              memory: 1Gi
          readinessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /healthz
              port: 8080
            initialDelaySeconds: 15
            periodSeconds: 15
          lifecycle:
            preStop:
              exec:
                command: ["/bin/sh", "-c", "sleep 5"]
---
# Payment Service - PCI-DSS compliant
apiVersion: apps/v1
kind: Deployment
metadata:
  name: payment-service
  namespace: pci-scope
spec:
  replicas: 3
  template:
    spec:
      serviceAccountName: payment-service
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: payment
          image: registry.example.com/payment-service:v1.5.0
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 250m
              memory: 256Mi
            limits:
              cpu: 500m
              memory: 512Mi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 100Mi
```

### Step 4: Network Policies for PCI Isolation

```yaml
# Default deny in PCI namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: pci-scope
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
---
# Allow only order-service to reach payment-service
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-order-to-payment
  namespace: pci-scope
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
    - Ingress
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: platform
          podSelector:
            matchLabels:
              app: order-service
      ports:
        - port: 8080
          protocol: TCP
---
# Allow payment-service to reach external payment processor and DNS
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: payment-egress
  namespace: pci-scope
spec:
  podSelector:
    matchLabels:
      app: payment-service
  policyTypes:
    - Egress
  egress:
    - to:
        - ipBlock:
            cidr: 203.0.113.0/24  # Payment processor IP range
      ports:
        - port: 443
          protocol: TCP
    - to:  # DNS
        - namespaceSelector: {}
      ports:
        - port: 53
          protocol: UDP
```

### Step 5: Autoscaling Configuration

```yaml
# HPA for API Gateway
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api-gateway-hpa
  namespace: platform
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api-gateway
  minReplicas: 5
  maxReplicas: 30
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 60
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "2000"
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 30
      policies:
        - type: Percent
          value: 100
          periodSeconds: 60
    scaleDown:
      stabilizationWindowSeconds: 300
---
# Pod Disruption Budget
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api-gateway-pdb
  namespace: platform
spec:
  minAvailable: 3
  selector:
    matchLabels:
      app: api-gateway
```

### Step 6: Ingress Configuration

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: main-ingress
  namespace: frontend
  annotations:
    nginx.ingress.kubernetes.io/rate-limit: "100"
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - www.example.com
        - api.example.com
      secretName: example-tls
  rules:
    - host: www.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: web-frontend
                port:
                  number: 80
    - host: api.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: api-gateway
                port:
                  number: 80
```

### Step 7: Capacity Planning

For 50,000 concurrent users:
- API Gateway: 5-30 pods (autoscaled), each handling ~2,000 RPS
- Product Service: 3-15 pods (most-read service)
- Order Service: 3-10 pods (moderate traffic)
- Payment Service: 3-6 pods (lower traffic, higher resource per request)
- Notification Service: 2-5 pods (asynchronous, queue-based)
- Web Frontend: 3-10 pods (static assets served by CDN)

Node requirements: minimum 6 nodes across 3 availability zones, with cluster autoscaler configured to add nodes when pod scheduling fails.
