# Docker Fundamentals

## Overview

Docker is the industry standard for containerisation, enabling applications to be packaged with their dependencies and run consistently across environments. This file covers Docker concepts essential for DevOps interviews.

---

### Q1. What is a container and how does it differ from a virtual machine?

**Answer:**

A container is a lightweight, isolated execution environment that packages an application with its dependencies, libraries, and configuration. Containers share the host operating system's kernel, which makes them significantly more efficient than virtual machines.

Virtual machines (VMs) include a complete operating system with its own kernel, running on a hypervisor that provides hardware virtualisation. Each VM consumes resources for its full OS, including memory for the kernel, disk space for system files, and CPU for OS processes. A typical VM image is gigabytes in size and takes minutes to start.

Containers share the host OS kernel and use Linux kernel features (namespaces for isolation, cgroups for resource limits, and union filesystems for layered images) to provide process-level isolation. A container image is typically megabytes in size, and containers start in seconds or less.

| Aspect | Container | Virtual Machine |
|---|---|---|
| Isolation level | Process | Hardware |
| Startup time | Seconds | Minutes |
| Image size | MBs | GBs |
| Resource overhead | Minimal | Significant |
| Kernel | Shared with host | Own kernel |
| Density | Hundreds per host | Tens per host |
| Security isolation | Moderate | Strong |

The security isolation trade-off is important for interviews. Because containers share the host kernel, a kernel vulnerability could potentially allow container escape. VMs provide stronger isolation because each VM has its own kernel. This is why some workloads (multi-tenant environments, untrusted code execution) use VMs or combine VMs with containers.

In practice, containers are the preferred packaging and deployment mechanism for microservices because they provide sufficient isolation with minimal overhead. Container orchestrators like Kubernetes manage the lifecycle of containers at scale.

---

### Q2. Explain Docker image layers and how they affect build performance.

**Answer:**

A Docker image is composed of a stack of read-only layers, where each layer represents a filesystem change introduced by a Dockerfile instruction. When a container runs, a thin writable layer is added on top of the read-only layers. This layered architecture provides efficient storage, fast builds, and image sharing.

Each instruction in a Dockerfile (FROM, RUN, COPY, ADD) creates a new layer. Layers are cached and reused when their inputs have not changed. Docker determines whether a layer can be reused by checking the instruction text and the checksum of any files being copied.

```dockerfile
FROM python:3.12-slim          # Layer 1: base image
WORKDIR /app                   # Layer 2: set working directory
COPY requirements.txt .        # Layer 3: copy requirements file
RUN pip install -r requirements.txt  # Layer 4: install dependencies
COPY . .                       # Layer 5: copy application code
CMD ["python", "main.py"]      # Layer 6: set default command
```

The order of instructions matters significantly for build performance. In the example above, application code changes frequently (Layer 5), but dependencies change infrequently (Layer 3-4). Because Docker invalidates all layers after a changed layer, placing the frequently changing COPY instruction last means that dependency installation is cached across most builds. If the COPY instruction for application code were placed before the dependency installation, every code change would invalidate the dependency cache and trigger a full reinstall.

**Best practices for layer optimisation:**
- Order instructions from least to most frequently changed
- Combine related RUN commands with `&&` to reduce layer count
- Use `.dockerignore` to exclude unnecessary files from the build context
- Use multi-stage builds to separate build dependencies from runtime dependencies
- Leverage BuildKit cache mounts for package manager caches

Layer sharing means that multiple images based on the same base image share those base layers on disk and in registries. This reduces storage costs and speeds up image pulls.

---

### Q3. What is a multi-stage Docker build and when should you use it?

**Answer:**

A multi-stage build is a Dockerfile technique that uses multiple FROM instructions, each starting a new build stage. Artefacts can be copied between stages, allowing build tools and dependencies to be used during the build without being included in the final image. This produces smaller, more secure production images.

```dockerfile
# Stage 1: Build
FROM golang:1.22 AS builder
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o /server ./cmd/server

# Stage 2: Runtime
FROM gcr.io/distroless/static-debian12
COPY --from=builder /server /server
EXPOSE 8080
ENTRYPOINT ["/server"]
```

In this example, the build stage includes the Go compiler, source code, and all build dependencies (hundreds of megabytes). The final image contains only the compiled binary and a minimal base image, resulting in an image of approximately 10-20 MB. Without multi-stage builds, the production image would include the entire Go toolchain.

**Benefits of multi-stage builds:**

**Smaller images** reduce storage costs, speed up image pulls, and reduce the attack surface. Fewer packages in the image means fewer potential vulnerabilities.

**Security** is improved because build tools (compilers, package managers, test frameworks) are not present in the runtime image. These tools could be exploited by an attacker who gains access to a running container.

**Separation of concerns** allows the build environment and runtime environment to be optimised independently. The build stage can include debugging tools, linters, and test frameworks. The runtime stage can use a minimal base image like Alpine, distroless, or scratch.

**Build caching** still works across stages. If the source code has not changed, the build stage is cached entirely.

Multi-stage builds should be used whenever the build process requires tools that are not needed at runtime. This includes compiled languages (Go, Rust, Java, C++), frontend applications (Node.js for building, Nginx for serving), and any application where build dependencies differ from runtime dependencies.

---

### Q4. How do you secure a Docker image?

**Answer:**

Securing Docker images is a critical DevOps practice because container images are the deployment unit for modern applications. Vulnerabilities in images can be exploited in production.

**Use minimal base images** to reduce the attack surface. Distroless images (from Google) contain only the application runtime and its dependencies, with no shell, package manager, or unnecessary utilities. Alpine Linux images are small (5 MB) but include a shell and package manager. The `scratch` base image contains nothing at all, suitable for statically compiled binaries.

**Run as non-root**. By default, containers run as root, which means a container escape gives the attacker root access to the host. Always create and use a non-root user:

```dockerfile
FROM node:20-slim
RUN groupadd -r appuser && useradd -r -g appuser appuser
WORKDIR /app
COPY --chown=appuser:appuser . .
USER appuser
CMD ["node", "server.js"]
```

**Scan images for vulnerabilities** using tools like Trivy, Grype, or Snyk. Integrate scanning into the CI pipeline and the container registry. Block images with critical vulnerabilities from being deployed.

```bash
# Scan with Trivy
trivy image --severity HIGH,CRITICAL myapp:latest
```

**Pin base image versions** to avoid unexpected changes. Use specific tags (`python:3.12.3-slim`) rather than mutable tags (`python:latest` or `python:3.12`). Even better, pin by digest (`python@sha256:abc123...`) for complete reproducibility.

**Use read-only filesystems** in production. Set the container's root filesystem to read-only and mount writable volumes only where needed. This prevents an attacker from modifying the application or installing tools.

**Do not include secrets in images**. Secrets embedded in image layers (even if deleted in a later layer) can be extracted by inspecting the image. Use Docker BuildKit secrets for build-time secrets and runtime secrets injection (environment variables, mounted volumes, or secrets managers) for runtime secrets.

**Keep images updated** by regularly rebuilding images to incorporate security patches in base images and dependencies. Automate this with scheduled pipeline runs or tools like Dependabot and Renovate.

---

### Q5. What is Docker Compose and how is it used in development?

**Answer:**

Docker Compose is a tool for defining and running multi-container applications. A Compose file (typically `docker-compose.yml`) declares the services, networks, and volumes that make up an application, and a single command (`docker compose up`) creates and starts everything.

```yaml
# docker-compose.yml for a typical web application
services:
  api:
    build: .
    ports:
      - "8080:8080"
    environment:
      DATABASE_URL: postgres://postgres:password@db:5432/myapp
      REDIS_URL: redis://cache:6379
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    volumes:
      - .:/app  # Mount source code for hot reload

  db:
    image: postgres:16
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: password
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-LINE", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  cache:
    image: redis:7-alpine

volumes:
  pgdata:
```

**Development use cases** for Docker Compose include:

**Local development environments** that mirror production dependencies. Developers run `docker compose up` to start the application with its database, cache, message queue, and any other dependencies. This eliminates the need to install and manage these services on each developer's machine.

**Integration testing** in CI pipelines. Docker Compose creates isolated environments for integration tests, with real database and cache instances rather than mocks. The environment is created and destroyed for each test run, ensuring clean state.

**Demo and review environments** for feature branches. Docker Compose can spin up a complete application stack for a reviewer to test a feature locally.

**Limitations** of Docker Compose include that it is designed for single-host environments and does not provide the scheduling, scaling, and self-healing capabilities of Kubernetes. Compose is appropriate for development and testing but not for production deployments of large-scale applications. However, for small-scale production deployments (internal tools, simple services), Compose with Docker Swarm mode can be sufficient.

---

### Q6. How do you optimise Docker image size?

**Answer:**

Image size directly impacts deployment speed, storage costs, and security posture. Smaller images pull faster, consume less registry storage, and have fewer potential vulnerabilities.

**Use minimal base images**. Compare common base image sizes:

| Base Image | Size |
|---|---|
| ubuntu:24.04 | 78 MB |
| python:3.12 | 1.0 GB |
| python:3.12-slim | 150 MB |
| python:3.12-alpine | 55 MB |
| gcr.io/distroless/python3 | 52 MB |
| scratch (empty) | 0 MB |

**Multi-stage builds** separate build dependencies from runtime dependencies, as covered in Q3.

**Minimise layer count and size**. Combine RUN commands and clean up in the same layer:

```dockerfile
# Bad: creates a large layer with cache files
RUN apt-get update
RUN apt-get install -y curl
RUN rm -rf /var/lib/apt/lists/*

# Good: single layer, cache cleaned in same step
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*
```

**Use .dockerignore** to exclude files from the build context. Without `.dockerignore`, the entire directory (including `.git`, `node_modules`, test files, and documentation) is sent to the Docker daemon.

```
# .dockerignore
.git
node_modules
*.md
tests/
.env
```

**Install only production dependencies**. For Node.js: `npm ci --only=production`. For Python: use separate requirements files for production and development dependencies.

**Use static binaries** when possible. Go and Rust can produce statically linked binaries that run on `scratch` or distroless images without any OS libraries.

**Compress artefacts** in the image. Remove documentation, man pages, and locale data that are not needed at runtime. For Python, remove `.pyc` files and `__pycache__` directories.

---

### Q7. What are Docker networking modes and when do you use each?

**Answer:**

Docker provides several networking modes that control how containers communicate with each other and with the external network.

**Bridge network** is the default mode. Docker creates a virtual bridge network on the host, and each container gets its own IP address on this network. Containers on the same bridge network can communicate using container names as DNS hostnames. Port mapping (`-p 8080:80`) exposes container ports on the host.

**Host network** removes network isolation between the container and the host. The container uses the host's network stack directly, which provides better network performance (no NAT overhead) but sacrifices isolation. This is useful for network-sensitive applications like monitoring agents or load balancers.

**None network** disables networking entirely. The container has only a loopback interface. This is used for batch processing or security-sensitive workloads that should not have network access.

**Overlay network** spans multiple Docker hosts, enabling containers on different machines to communicate. This is used in Docker Swarm mode and is the networking model for multi-host container orchestration.

**Macvlan network** assigns a MAC address to the container, making it appear as a physical device on the network. This is useful when containers need to be directly reachable on the physical network without NAT, such as when integrating with legacy systems that require direct L2 connectivity.

```bash
# Create a custom bridge network
docker network create --driver bridge app-network

# Run containers on the same network
docker run -d --name db --network app-network postgres:16
docker run -d --name api --network app-network -p 8080:8080 myapi

# Inside the api container, the database is reachable at hostname "db"
```

In Kubernetes environments, Docker networking is largely abstracted by the CNI (Container Network Interface) plugin. Each pod gets its own IP address, and services provide stable endpoints for inter-pod communication. Understanding Docker networking fundamentals is still important for debugging container networking issues.

---

### Q8. How do you manage Docker volumes and persistent data?

**Answer:**

Docker volumes provide persistent storage that outlives individual containers. By default, data written inside a container is lost when the container is removed. Volumes solve this by storing data outside the container's filesystem.

**Named volumes** are managed by Docker and stored in a Docker-managed directory on the host. They are the recommended approach for persistent data.

```bash
# Create and use a named volume
docker volume create pgdata
docker run -d -v pgdata:/var/lib/postgresql/data postgres:16
```

**Bind mounts** map a specific host directory into the container. They are useful for development (mounting source code for live reload) but less portable than named volumes because they depend on a specific host path.

```bash
# Bind mount for development
docker run -d -v $(pwd)/src:/app/src myapi
```

**tmpfs mounts** store data in memory only. They are useful for sensitive data that should not be persisted to disk (such as secrets) and for performance-sensitive temporary data.

**Volume drivers** enable remote storage backends. Docker plugins exist for NFS, AWS EBS, Azure Disk, and other storage systems. This allows containers to access persistent storage regardless of which host they run on.

**Backup and recovery** for volumes requires explicit procedures. Named volumes can be backed up by mounting them into a utility container that copies data to an archive. In production, database volumes should use the database's native backup tools rather than filesystem-level backups.

```bash
# Backup a named volume
docker run --rm -v pgdata:/data -v $(pwd):/backup alpine \
  tar czf /backup/pgdata-backup.tar.gz /data
```

**Best practices** include using named volumes for persistent data, bind mounts only for development, and never storing important data in the container's writable layer. In Kubernetes, PersistentVolumes and PersistentVolumeClaims abstract the storage backend and provide dynamic provisioning.

---

### Q9. What is a Docker registry and how do you manage one?

**Answer:**

A Docker registry is a service that stores and distributes Docker images. Registries are a critical part of the container supply chain, sitting between CI (which builds images) and deployment (which pulls images).

**Public registries** like Docker Hub host publicly available images. Docker Hub is the default registry and hosts official images for most open-source software. However, rate limiting on Docker Hub pulls can affect CI pipelines and production deployments.

**Managed private registries** are provided by cloud providers: Amazon ECR, Google Artifact Registry, Azure Container Registry, and GitHub Container Registry. These provide private image storage with built-in authentication, vulnerability scanning, and integration with cloud IAM.

**Self-hosted registries** like Harbor, GitLab Container Registry, and Docker Distribution provide full control over image storage. Harbor adds features like vulnerability scanning, content signing, replication, and RBAC.

**Registry security** includes several dimensions. Authentication controls who can push and pull images. Most registries integrate with OIDC providers for SSO. Image scanning (Trivy, Clair) identifies vulnerabilities in stored images. Content trust (Docker Content Trust, Sigstore/Cosign) cryptographically signs images to ensure they have not been tampered with. Network security ensures that registry traffic is encrypted (TLS) and that registries are not exposed to the public internet unless necessary.

**Image lifecycle management** prevents registries from growing unboundedly. Retention policies automatically delete old images based on age, tag count, or usage. Common policies include keeping the last 10 tags per repository, deleting untagged images after 7 days, and never deleting images currently deployed to any environment.

**Registry mirroring** improves reliability and performance. A pull-through cache or mirror reduces external registry dependencies and speeds up image pulls. This is particularly important for air-gapped environments that cannot access public registries.

---

### Q10. How do you debug a running Docker container?

**Answer:**

Debugging containerised applications requires different techniques than debugging traditional applications because containers are designed to be minimal and ephemeral.

**Examining logs** is the first step. Docker captures stdout and stderr from the container's main process.

```bash
# View logs
docker logs <container_id>
docker logs -f <container_id>          # Follow live logs
docker logs --since 5m <container_id>  # Last 5 minutes
```

**Executing commands** inside a running container provides interactive access:

```bash
# Open a shell in a running container
docker exec -it <container_id> /bin/bash

# Run a specific command
docker exec <container_id> cat /etc/hosts
docker exec <container_id> env
```

For minimal images without a shell (distroless, scratch), use `docker debug` (Docker Desktop) or deploy an ephemeral debug container that shares the target container's namespaces.

**Inspecting container state** provides configuration and runtime information:

```bash
# View container configuration
docker inspect <container_id>

# View resource usage
docker stats <container_id>

# View running processes
docker top <container_id>

# View filesystem changes
docker diff <container_id>
```

**Network debugging** uses tools like `curl`, `nslookup`, and `netstat` inside the container, or a network debug container attached to the same network:

```bash
# Debug networking from a utility container
docker run --rm --network container:<target_id> nicolaka/netshoot \
  curl -v http://localhost:8080/health
```

**Copying files** between the container and host aids debugging:

```bash
docker cp <container_id>:/app/logs/error.log ./error.log
docker cp ./debug-config.yaml <container_id>:/app/config.yaml
```

**In Kubernetes**, equivalent debugging tools include `kubectl logs`, `kubectl exec`, `kubectl debug` (ephemeral containers), and `kubectl port-forward`. The `kubectl debug` command is particularly useful for attaching debug containers to running pods without modifying the pod spec.
