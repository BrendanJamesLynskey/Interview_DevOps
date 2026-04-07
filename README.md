![DevOps](https://img.shields.io/badge/topic-devops-blue)

# Interview Preparation: DevOps

A comprehensive interview preparation repository covering the full DevOps landscape, from foundational principles and CI/CD pipelines to Kubernetes orchestration, infrastructure as code, observability, cloud architecture, and security. Each section includes detailed Q&A, worked problems, and quizzes.

---

## Table of Contents

### 01 - Foundations
Core DevOps concepts, culture, and principles.
- [What is DevOps?](01_foundations/what_is_devops.md) -- DevOps definition, DORA metrics, CALMS framework, Three Ways model
- [DevOps Culture and Principles](01_foundations/devops_culture_and_principles.md) -- Blameless post-mortems, psychological safety, Conway's Law, team structures
- [SDLC and DevOps](01_foundations/sdlc_and_devops.md) -- Version control, trunk-based development, feature flags, environment management
- **Worked Problems:**
  - [Problem 01: DevOps Transformation Plan](01_foundations/worked_problems/problem_01_devops_transformation_plan.md)
  - [Problem 02: Team Structure Design](01_foundations/worked_problems/problem_02_team_structure_design.md)
  - [Problem 03: Value Stream Mapping](01_foundations/worked_problems/problem_03_value_stream_mapping.md)

### 02 - CI/CD
Continuous integration, delivery, deployment, and pipeline design.
- [Continuous Integration](02_ci_cd/continuous_integration.md) -- CI principles, monorepo strategies, security scanning, build optimisation
- [Continuous Delivery and Deployment](02_ci_cd/continuous_delivery_and_deployment.md) -- Deployment strategies, rollback, progressive delivery, ArgoCD
- [Pipeline Design Patterns](02_ci_cd/pipeline_design_patterns.md) -- Fan-out/fan-in, diamond pattern, matrix builds, pipeline reuse
- **Worked Problems:**
  - [Problem 01: Pipeline Architecture](02_ci_cd/worked_problems/problem_01_pipeline_architecture.md)
  - [Problem 02: Monorepo CI Strategy](02_ci_cd/worked_problems/problem_02_monorepo_ci_strategy.md)
  - [Problem 03: Rollback Strategy](02_ci_cd/worked_problems/problem_03_rollback_strategy.md)

### 03 - Containers and Orchestration
Docker, Kubernetes, and container security.
- [Docker Fundamentals](03_containers_and_orchestration/docker_fundamentals.md) -- Images, layers, multi-stage builds, networking, registries
- [Kubernetes Architecture](03_containers_and_orchestration/kubernetes_architecture.md) -- Control plane, pods, services, ingress, HPA, RBAC, Helm
- [Container Security](03_containers_and_orchestration/container_security.md) -- Image scanning, network policies, pod security, service mesh, supply chain
- **Worked Problems:**
  - [Problem 01: Dockerizing a Microservice](03_containers_and_orchestration/worked_problems/problem_01_dockerizing_a_microservice.md)
  - [Problem 02: Kubernetes Deployment Design](03_containers_and_orchestration/worked_problems/problem_02_kubernetes_deployment_design.md)
  - [Problem 03: Service Mesh Design](03_containers_and_orchestration/worked_problems/problem_03_service_mesh_design.md)

### 04 - Infrastructure as Code
Terraform, configuration management, and GitOps.
- [Terraform and Provisioning](04_infrastructure_as_code/terraform_and_provisioning.md) -- State, modules, environments, drift detection, CI/CD for IaC
- [Configuration Management](04_infrastructure_as_code/configuration_management.md) -- Ansible, idempotency, immutable infrastructure, testing
- [GitOps Patterns](04_infrastructure_as_code/gitops_patterns.md) -- ArgoCD, Flux, repository structure, secrets, promotion workflows
- **Worked Problems:**
  - [Problem 01: Terraform Module Design](04_infrastructure_as_code/worked_problems/problem_01_terraform_module_design.md)
  - [Problem 02: Drift Detection Strategy](04_infrastructure_as_code/worked_problems/problem_02_drift_detection_strategy.md)
  - [Problem 03: GitOps Workflow](04_infrastructure_as_code/worked_problems/problem_03_gitops_workflow.md)

### 05 - Monitoring and Observability
Metrics, logs, traces, alerting, and SRE practices.
- [Metrics, Logs, and Traces](05_monitoring_and_observability/metrics_logs_traces.md) -- Prometheus, structured logging, OpenTelemetry, distributed tracing
- [Alerting and Incident Response](05_monitoring_and_observability/alerting_and_incident_response.md) -- Alerting strategy, incident management, on-call, post-mortems
- [SRE Practices](05_monitoring_and_observability/sre_practices.md) -- SLOs/SLIs/SLAs, error budgets, toil reduction, capacity planning
- **Worked Problems:**
  - [Problem 01: Observability Stack Design](05_monitoring_and_observability/worked_problems/problem_01_observability_stack_design.md)
  - [Problem 02: SLO/SLI Design](05_monitoring_and_observability/worked_problems/problem_02_slo_sli_design.md)
  - [Problem 03: Incident Response Runbook](05_monitoring_and_observability/worked_problems/problem_03_incident_response_runbook.md)

### 06 - Cloud and Networking
Cloud architecture, networking, and security.
- [Cloud Architecture Patterns](06_cloud_and_networking/cloud_architecture_patterns.md) -- High availability, disaster recovery, serverless, cost optimisation
- [Networking for DevOps](06_cloud_and_networking/networking_for_devops.md) -- VPCs, DNS, load balancing, CDN, service mesh networking
- [Security and Compliance](06_cloud_and_networking/security_and_compliance.md) -- DevSecOps, SAST/DAST, secrets management, supply chain security
- **Worked Problems:**
  - [Problem 01: Multi-Region Architecture](06_cloud_and_networking/worked_problems/problem_01_multi_region_architecture.md)
  - [Problem 02: Zero Trust Network](06_cloud_and_networking/worked_problems/problem_02_zero_trust_network.md)
  - [Problem 03: Cost Optimization Strategy](06_cloud_and_networking/worked_problems/problem_03_cost_optimization_strategy.md)

### 07 - Quizzes
Multiple-choice quizzes to test your knowledge.
- [Quiz: Foundations](07_quizzes/quiz_foundations.md) -- 16 questions on DevOps culture, principles, and practices
- [Quiz: CI/CD](07_quizzes/quiz_ci_cd.md) -- 16 questions on pipelines, deployment strategies, and GitOps
- [Quiz: Containers](07_quizzes/quiz_containers.md) -- 16 questions on Docker, Kubernetes, and orchestration
- [Quiz: Production Operations](07_quizzes/quiz_production.md) -- 16 questions on monitoring, SRE, cloud, and security

---

## How to Use

1. **Learn**: Read through each concept file, focusing on the Q&A format that mirrors real interview questions.
2. **Practice**: Work through the worked problems to build problem-solving skills for system design questions.
3. **Test**: Take the quizzes to identify knowledge gaps and reinforce key concepts.
4. **Review**: Focus on areas where you scored lowest in the quizzes.

Each Q&A includes detailed answers (100-500 words) that provide the depth expected in senior DevOps interviews. Code examples use real tools and configurations that you can reference in your answers.

---

## Contributing

Contributions are welcome. Please follow the existing format:
- Questions formatted as `### Q1. Question text?` followed by `**Answer:**`
- Worked problems include a Problem Statement and Worked Solution with numbered steps
- Quizzes use multiple choice with an answer key at the bottom
- No emoji in headings or content
- Code blocks use triple backticks with language specifier

---

## Related Repositories

- [Interview DevOps](https://github.com/BrendanJamesLynskey/Interview_DevOps) -- This repository

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

Last updated: 2026-04-07
