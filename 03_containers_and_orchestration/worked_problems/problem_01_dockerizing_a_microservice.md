# Problem 01: Dockerizing a Microservice

## Problem Statement

You have a Node.js API service that connects to PostgreSQL and Redis. The application is currently deployed on VMs. Design a production-ready Dockerfile and Docker Compose configuration for local development, following security and performance best practices.

---

## Worked Solution

### Step 1: Analyse Application Requirements

- Node.js 20 runtime
- npm dependencies (~200 packages)
- Environment variables for database and cache configuration
- Listens on port 3000
- Writes temporary files to /tmp
- No need for native compilation tools at runtime

### Step 2: Create a Production Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

# Stage 1: Install dependencies
FROM node:20-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --only=production && npm cache clean --force

# Stage 2: Build (if TypeScript or build step needed)
FROM node:20-slim AS builder
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 3: Production runtime
FROM node:20-slim AS runtime

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser -d /app appuser

# Install security updates
RUN apt-get update && \
    apt-get upgrade -y && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Copy production dependencies from deps stage
COPY --from=deps --chown=appuser:appuser /app/node_modules ./node_modules

# Copy built application from builder stage
COPY --from=builder --chown=appuser:appuser /app/dist ./dist
COPY --from=builder --chown=appuser:appuser /app/package.json ./

# Switch to non-root user
USER appuser

# Expose application port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => { process.exit(r.statusCode === 200 ? 0 : 1) })"

# Start application
CMD ["node", "dist/server.js"]
```

### Step 3: Create .dockerignore

```
node_modules
.git
.github
*.md
tests
coverage
.env
.env.*
docker-compose*.yml
Dockerfile
.dockerignore
```

### Step 4: Create Docker Compose for Development

```yaml
# docker-compose.yml
services:
  api:
    build:
      context: .
      target: builder  # Use the builder stage for development
    ports:
      - "3000:3000"
      - "9229:9229"  # Node.js debugger
    environment:
      NODE_ENV: development
      DATABASE_URL: postgres://postgres:devpassword@db:5432/myapp
      REDIS_URL: redis://cache:6379
      LOG_LEVEL: debug
    volumes:
      - ./src:/app/src  # Hot reload for source changes
    command: npm run dev
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: myapp
      POSTGRES_PASSWORD: devpassword
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql
    healthcheck:
      test: ["CMD-LINE", "pg_isready -U postgres"]
      interval: 5s
      retries: 5

  cache:
    image: redis:7-alpine
    ports:
      - "6379:6379"

  # Integration test runner
  test:
    build:
      context: .
      target: builder
    environment:
      DATABASE_URL: postgres://postgres:devpassword@db:5432/myapp_test
      REDIS_URL: redis://cache:6379
    command: npm test
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_started
    profiles:
      - test

volumes:
  pgdata:
```

### Step 5: Verify Security Best Practices

| Practice | Implementation |
|---|---|
| Non-root user | `USER appuser` in runtime stage |
| Minimal base image | `node:20-slim` (not full `node:20`) |
| Multi-stage build | 3 stages, only runtime deps in final image |
| No secrets in image | Environment variables injected at runtime |
| Health check | HTTP check on /health endpoint |
| Read-only capable | Application writes only to /tmp |
| Pinned base version | `node:20-slim` (pin to `node:20.12.0-slim` for production) |
| Security updates | `apt-get upgrade` in runtime stage |

### Step 6: Verify Build Performance

- Layer ordering optimised: package.json copied before source code
- npm ci used instead of npm install (deterministic, faster)
- npm cache cleaned to reduce image size
- .dockerignore excludes node_modules and unnecessary files
- Multi-stage build reduces final image from ~800 MB to ~200 MB

### Step 7: Production Kubernetes Deployment

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-service
spec:
  replicas: 3
  template:
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        fsGroup: 1000
      containers:
        - name: api
          image: registry.example.com/api-service:abc123
          ports:
            - containerPort: 3000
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
          emptyDir: {}
```
