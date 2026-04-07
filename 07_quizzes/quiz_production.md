# Quiz: Production Operations

Test your understanding of monitoring, observability, SRE, cloud architecture, and security.

---

### Q1. What are the three pillars of observability?

A) CPU, memory, and disk  
B) Metrics, logs, and traces  
C) Availability, latency, and throughput  
D) Monitoring, alerting, and dashboards  

---

### Q2. What does an SLO define?

A) A contractual obligation with financial penalties  
B) A target value for a service level indicator over a specific time window  
C) The maximum acceptable downtime per year  
D) The minimum number of replicas for a service  

---

### Q3. What is an error budget?

A) The allocated budget for fixing production bugs  
B) The amount of allowed unreliability (inverse of the SLO target)  
C) The number of errors per deployment  
D) The cost of production incidents  

---

### Q4. In Prometheus, what type of metric is best for tracking request latency distributions?

A) Counter  
B) Gauge  
C) Histogram  
D) Summary  

---

### Q5. What is the RED method for monitoring?

A) Response, Error, Delay  
B) Rate, Errors, Duration  
C) Reliability, Efficiency, Durability  
D) Request, Endpoint, Database  

---

### Q6. What is the primary advantage of Grafana Loki over Elasticsearch for log management?

A) Better full-text search  
B) Lower cost because it indexes only labels, not full log content  
C) Faster query performance on large datasets  
D) Built-in alerting  

---

### Q7. What is toil in SRE terminology?

A) Difficult engineering work  
B) Manual, repetitive, automatable work that scales linearly with service growth  
C) On-call work  
D) Technical debt  

---

### Q8. What is the recommended maximum percentage of time an SRE team should spend on toil?

A) 25%  
B) 50%  
C) 75%  
D) 100%  

---

### Q9. What does a multi-burn-rate alert detect?

A) Multiple simultaneous incidents  
B) Error budget consumption at different rates to balance sensitivity and specificity  
C) CPU overheating on multiple nodes  
D) Network bandwidth saturation  

---

### Q10. What is chaos engineering?

A) Randomly changing code in production  
B) Intentionally introducing failures to build confidence in system resilience  
C) Testing with random input data  
D) Deploying untested code to discover bugs  

---

### Q11. In the shared responsibility model, who is responsible for patching the operating system on an EC2 instance?

A) AWS  
B) The customer  
C) Shared between AWS and the customer  
D) The EC2 service team  

---

### Q12. What is the primary benefit of VPC endpoints?

A) Faster internet access  
B) Accessing AWS services through private networking without traversing the internet  
C) Load balancing between VPCs  
D) Encrypting traffic between AZs  

---

### Q13. What is Infrastructure as Code drift?

A) Changes in cloud provider pricing  
B) Differences between the declared infrastructure state and the actual infrastructure state  
C) Gradual degradation of infrastructure performance  
D) Version differences between IaC tools  

---

### Q14. What is the principle of least privilege?

A) Using the least expensive cloud instance types  
B) Granting only the minimum permissions needed to perform a task  
C) Running the minimum number of services  
D) Using the least amount of storage  

---

### Q15. What does SBOM stand for in supply chain security?

A) Secure Build Operations Management  
B) Software Bill of Materials  
C) System Binary Object Model  
D) Security Baseline Operating Manual  

---

### Q16. What is the purpose of a WAF (Web Application Firewall)?

A) To encrypt web traffic  
B) To filter malicious HTTP traffic based on rules (SQL injection, XSS, bot detection)  
C) To balance load between web servers  
D) To cache web content at edge locations  

---

## Answer Key

| Question | Answer | Explanation |
|---|---|---|
| Q1 | B | Metrics (numerical measurements), logs (event records), and traces (request paths) |
| Q2 | B | An SLO sets a target for an SLI (e.g., 99.9% availability over 30 days) |
| Q3 | B | Error budget is the allowed unreliability: if SLO is 99.9%, error budget is 0.1% |
| Q4 | C | Histograms sample observations into configurable buckets, enabling percentile calculations |
| Q5 | B | RED: Rate (requests/sec), Errors (failed requests/sec), Duration (latency distribution) |
| Q6 | B | Loki indexes only labels, dramatically reducing storage and operational costs |
| Q7 | B | Toil is manual, repetitive work that should be automated to free time for engineering |
| Q8 | B | Google recommends SRE teams spend no more than 50% of time on toil |
| Q9 | B | Multi-burn-rate alerts fire based on how fast the error budget is being consumed |
| Q10 | B | Chaos engineering tests system resilience through controlled failure injection |
| Q11 | B | On IaaS (EC2), the customer is responsible for OS patching |
| Q12 | B | VPC endpoints provide private access to AWS services without internet routing |
| Q13 | B | Drift is when actual infrastructure state differs from the IaC-defined state |
| Q14 | B | Least privilege grants only the minimum permissions required for the task |
| Q15 | B | Software Bill of Materials: a machine-readable inventory of all components |
| Q16 | B | WAFs protect web applications by filtering malicious HTTP requests |
