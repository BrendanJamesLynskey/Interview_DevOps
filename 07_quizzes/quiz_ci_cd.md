# Quiz: CI/CD

Test your understanding of continuous integration, continuous delivery, and deployment pipelines.

---

### Q1. What is the primary purpose of continuous integration?

A) To deploy code to production automatically  
B) To detect integration issues early by frequently merging code and running automated tests  
C) To replace manual QA testing  
D) To generate deployment artefacts  

---

### Q2. In trunk-based development, how long should feature branches typically live?

A) Until the feature is complete, regardless of time  
B) One sprint (2 weeks)  
C) 1-2 days maximum  
D) Feature branches are not used; all work is on the trunk  

---

### Q3. What is a canary deployment?

A) Deploying to a staging environment that mimics production  
B) Routing a small percentage of production traffic to the new version and gradually increasing it  
C) Deploying to all servers simultaneously  
D) A deployment that is monitored by a dedicated "canary" team  

---

### Q4. What is the key principle of artefact promotion?

A) Build a new artefact for each environment  
B) Build once, promote the same immutable artefact through environments  
C) Use different registries for each environment  
D) Rebuild with environment-specific configuration baked in  

---

### Q5. Which CI anti-pattern involves tests that pass or fail intermittently without code changes?

A) Slow builds  
B) Flaky tests  
C) Long-lived branches  
D) Manual deployments  

---

### Q6. In a blue-green deployment, what does "blue" typically represent?

A) The new version waiting to receive traffic  
B) The current production version serving traffic  
C) The staging environment  
D) A failed deployment  

---

### Q7. What is the fan-out/fan-in pipeline pattern?

A) Running pipeline stages sequentially  
B) Running independent tasks in parallel, then waiting for all to complete before proceeding  
C) Splitting a single pipeline into multiple smaller pipelines  
D) Running the same pipeline across multiple branches  

---

### Q8. What is GitOps?

A) Using Git for source code management  
B) An operational framework where Git is the single source of truth for infrastructure and application state  
C) A Git branching strategy for operations teams  
D) Using GitHub Actions for CI/CD  

---

### Q9. What does ArgoCD continuously compare?

A) Development and production branches  
B) The desired state in Git with the actual state in the Kubernetes cluster  
C) Build artefacts across different pipeline runs  
D) Performance metrics between canary and stable versions  

---

### Q10. What is the primary advantage of OIDC-based authentication for CI/CD pipelines?

A) Faster pipeline execution  
B) Eliminates the need for long-lived credentials stored in pipeline configuration  
C) Better logging of pipeline runs  
D) Compatibility with more cloud providers  

---

### Q11. In the environment promotion pattern, what should NOT change between environments?

A) Configuration values  
B) The build artefact (container image)  
C) Resource limits  
D) The number of replicas  

---

### Q12. What is the recommended target for CI feedback time on pull requests?

A) Under 1 minute  
B) Under 10 minutes  
C) Under 30 minutes  
D) Under 1 hour  

---

### Q13. What is a deployment pipeline as code?

A) Writing deployment scripts in Python  
B) Defining the entire CI/CD pipeline in version-controlled configuration files  
C) Using code to deploy infrastructure  
D) Automated code generation for deployment  

---

### Q14. Which tool provides automated canary analysis for Kubernetes deployments?

A) Jenkins  
B) Argo Rollouts  
C) Terraform  
D) Ansible  

---

### Q15. What is progressive delivery?

A) Deploying features in a specific order  
B) An approach that adds fine-grained control over which users receive new features and when  
C) A linear deployment process from dev to staging to production  
D) Deploying to one data centre at a time  

---

### Q16. What is the expand-and-contract pattern used for?

A) Scaling microservices  
B) Backward-compatible database migrations that support zero-downtime deployments  
C) Increasing and decreasing CI runner capacity  
D) Growing and shrinking Kubernetes clusters  

---

## Answer Key

| Question | Answer | Explanation |
|---|---|---|
| Q1 | B | CI's primary purpose is early detection of integration issues through frequent integration and testing |
| Q2 | C | Trunk-based development requires short-lived branches (1-2 days) to maintain continuous integration |
| Q3 | B | Canary deployments gradually shift traffic to the new version while monitoring for issues |
| Q4 | B | Build once, deploy everywhere ensures that what was tested is what runs in production |
| Q5 | B | Flaky tests pass or fail intermittently, eroding trust in the CI system |
| Q6 | B | Blue is the current version; green is the new version in blue-green deployments |
| Q7 | B | Fan-out runs tasks in parallel; fan-in waits for all parallel tasks to complete |
| Q8 | B | GitOps uses Git as the source of truth and reconciliation target for system state |
| Q9 | B | ArgoCD continuously compares Git (desired state) with the cluster (actual state) |
| Q10 | B | OIDC provides short-lived credentials, eliminating stored secrets in pipeline config |
| Q11 | B | The same immutable artefact is promoted through all environments |
| Q12 | B | Under 10 minutes for fast feedback that supports frequent integration |
| Q13 | B | Pipeline as code stores pipeline definitions in version-controlled files alongside application code |
| Q14 | B | Argo Rollouts provides canary deployments with automated metric analysis for Kubernetes |
| Q15 | B | Progressive delivery provides fine-grained control over feature rollout to users |
| Q16 | B | Expand-and-contract enables database schema changes without downtime by maintaining backward compatibility |
