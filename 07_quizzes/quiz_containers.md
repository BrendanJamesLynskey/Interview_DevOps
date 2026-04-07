# Quiz: Containers and Orchestration

Test your understanding of Docker, Kubernetes, and container orchestration.

---

### Q1. What Linux kernel feature provides process isolation for containers?

A) cgroups  
B) Namespaces  
C) SELinux  
D) iptables  

---

### Q2. What is the purpose of a multi-stage Docker build?

A) To build multiple applications in one Dockerfile  
B) To separate build dependencies from runtime dependencies, producing smaller images  
C) To deploy to multiple environments  
D) To run multiple processes in a single container  

---

### Q3. Why should you order Dockerfile instructions from least to most frequently changed?

A) For readability  
B) To optimise Docker layer caching and avoid unnecessary rebuilds  
C) It is a Docker syntax requirement  
D) To reduce the number of layers  

---

### Q4. What is the role of the Kubernetes scheduler?

A) Running containers on nodes  
B) Assigning newly created pods to appropriate nodes based on resource requirements and constraints  
C) Managing the container runtime  
D) Load balancing traffic between pods  

---

### Q5. What is the difference between a Kubernetes Deployment and a StatefulSet?

A) Deployments are newer than StatefulSets  
B) StatefulSets provide stable network identities and persistent storage for each pod  
C) Deployments support rolling updates; StatefulSets do not  
D) StatefulSets are deprecated in favour of Deployments  

---

### Q6. In Kubernetes, what does a Service of type ClusterIP provide?

A) An external IP address accessible from the internet  
B) A stable internal IP address for service discovery within the cluster  
C) A port mapping on every node  
D) A DNS record in an external DNS provider  

---

### Q7. What does `maxUnavailable: 0` mean in a Kubernetes rolling update strategy?

A) The deployment cannot be updated  
B) No pods are removed until new pods are ready, ensuring zero downtime  
C) All pods are replaced simultaneously  
D) The deployment will never scale down  

---

### Q8. What is a Kubernetes Network Policy?

A) A policy that controls network bandwidth per pod  
B) A firewall rule that controls traffic flow between pods based on labels and namespaces  
C) A DNS routing policy  
D) A policy that encrypts network traffic  

---

### Q9. What is the purpose of a Pod Disruption Budget (PDB)?

A) To set a maximum cost for pods  
B) To limit the number of pods that can be voluntarily disrupted simultaneously  
C) To allocate network bandwidth to pods  
D) To set CPU and memory limits  

---

### Q10. What is Helm?

A) A container runtime  
B) A package manager for Kubernetes that manages templated manifest deployments  
C) A service mesh  
D) A monitoring tool for Kubernetes  

---

### Q11. What happens when a container exceeds its memory limit in Kubernetes?

A) The container is throttled  
B) The container is killed with an OOMKilled status  
C) The node evicts all containers  
D) Kubernetes increases the limit automatically  

---

### Q12. What is the distroless base image approach?

A) Using a full Ubuntu image without a distribution manager  
B) Using minimal images that contain only the application runtime with no shell or package manager  
C) Building images from scratch without any base image  
D) Using images without version tags  

---

### Q13. What does a Kubernetes readiness probe determine?

A) Whether a container has started successfully  
B) Whether a container is ready to receive traffic  
C) Whether a container has enough resources  
D) Whether a container's image is valid  

---

### Q14. What is a sidecar container pattern?

A) Running a second container in a pod that provides supporting functionality to the main container  
B) Running a backup container on a different node  
C) A container that monitors another container from outside  
D) A container pattern for batch processing  

---

### Q15. What is the benefit of using `scratch` as a Docker base image?

A) It includes common debugging tools  
B) It produces the smallest possible image (0 bytes base) for statically compiled binaries  
C) It provides better security scanning results  
D) It supports all programming languages  

---

### Q16. In Kubernetes RBAC, what is the difference between a Role and a ClusterRole?

A) Roles are for users; ClusterRoles are for service accounts  
B) A Role is namespace-scoped; a ClusterRole is cluster-wide  
C) Roles have more permissions than ClusterRoles  
D) There is no difference  

---

## Answer Key

| Question | Answer | Explanation |
|---|---|---|
| Q1 | B | Linux namespaces provide isolation for PID, network, mount, and other resources |
| Q2 | B | Multi-stage builds use build tools in early stages and copy only outputs to a minimal final image |
| Q3 | B | Docker layer caching reuses unchanged layers; frequently changed instructions last avoids cache invalidation |
| Q4 | B | The scheduler selects optimal nodes for unscheduled pods based on requirements and constraints |
| Q5 | B | StatefulSets provide ordered deployment, stable hostnames, and persistent volume claims per pod |
| Q6 | B | ClusterIP provides a stable internal virtual IP for intra-cluster service discovery |
| Q7 | B | maxUnavailable: 0 ensures no existing pods are removed until replacement pods pass readiness |
| Q8 | B | Network Policies act as pod-level firewalls controlling ingress and egress by labels |
| Q9 | B | PDBs prevent too many pods from being disrupted during voluntary operations like node drains |
| Q10 | B | Helm packages Kubernetes manifests as charts with templating and versioned releases |
| Q11 | B | Containers exceeding memory limits are terminated with OOMKilled and restarted |
| Q12 | B | Distroless images contain only the runtime, reducing attack surface and image size |
| Q13 | B | Readiness probes tell Kubernetes when a pod is ready to receive traffic from Services |
| Q14 | A | Sidecars provide cross-cutting concerns (logging, proxying, monitoring) alongside the main container |
| Q15 | B | scratch is an empty base image, ideal for statically compiled binaries with no OS dependencies |
| Q16 | B | Roles are namespace-scoped; ClusterRoles apply across the entire cluster |
