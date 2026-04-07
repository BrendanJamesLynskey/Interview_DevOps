# What is DevOps?

## Overview

DevOps is a set of practices, cultural philosophies, and tools that unify software development (Dev) and IT operations (Ops) to shorten the systems development lifecycle while delivering features, fixes, and updates frequently and reliably. This file covers fundamental DevOps concepts commonly asked in interviews.

---

### Q1. What is DevOps and why does it matter?

**Answer:**

DevOps is a cultural and technical movement that aims to break down the traditional silos between software development teams and IT operations teams. Rather than being a single tool or job title, DevOps represents a philosophy of collaboration, automation, and continuous improvement that spans the entire software delivery lifecycle.

The significance of DevOps lies in its ability to address the fundamental tension between development teams, who want to ship changes quickly, and operations teams, who prioritise system stability. Traditional waterfall or siloed approaches created handoff points where code was "thrown over the wall" from developers to operators, leading to slow release cycles, finger-pointing during outages, and poor feedback loops.

DevOps matters because modern businesses depend on software delivery velocity. Organisations that adopt DevOps practices consistently outperform their peers on key metrics: deployment frequency, lead time for changes, mean time to recovery, and change failure rate. These are the four key metrics identified by the DORA (DevOps Research and Assessment) team. Companies like Netflix, Amazon, and Google deploy thousands of times per day because they have deeply embedded DevOps practices. For interviews, you should be able to articulate that DevOps is not merely a set of tools but a cultural shift that requires changes in people, processes, and technology.

---

### Q2. What are the core principles of the CALMS framework?

**Answer:**

The CALMS framework, popularised by Jez Humble, provides a useful lens for assessing DevOps maturity. It stands for Culture, Automation, Lean, Measurement, and Sharing.

**Culture** refers to the fundamental shift in how teams collaborate. DevOps culture emphasises shared responsibility, blameless post-mortems, and cross-functional teams. Rather than developers and operators working in isolation, they share ownership of the entire delivery pipeline and production environment.

**Automation** is the technical backbone of DevOps. This encompasses CI/CD pipelines, infrastructure as code, automated testing, configuration management, and automated monitoring. The goal is to eliminate manual, error-prone steps and create repeatable, reliable processes.

**Lean** principles borrowed from manufacturing focus on eliminating waste, reducing batch sizes, and optimising flow. In a DevOps context, this means small frequent releases rather than large infrequent ones, work-in-progress limits, and value stream mapping to identify bottlenecks.

**Measurement** is critical for continuous improvement. Teams must measure deployment frequency, lead time, change failure rate, and mean time to recovery. Without data, it is impossible to know whether changes are improving the system or degrading it.

**Sharing** refers to the open exchange of knowledge, tools, and practices across teams and organisations. This includes internal tech talks, shared runbooks, open-source contributions, and transparent incident reports. Sharing breaks down knowledge silos and accelerates learning across the organisation.

---

### Q3. What is the difference between DevOps and SRE?

**Answer:**

Site Reliability Engineering (SRE), pioneered by Google, is often described as "a specific implementation of DevOps." While DevOps is a broad cultural and philosophical movement, SRE provides a concrete, opinionated framework for how to operate reliable systems at scale.

The key distinction is that SRE defines specific practices and metrics. SRE introduces concepts like error budgets, which quantify the acceptable level of unreliability. If a service has a 99.9% availability SLO, the error budget is 0.1% of downtime. When the error budget is not exhausted, the team can ship features; when it is consumed, the team must focus on reliability work.

SRE also formalises the concept of toil, which is manual, repetitive, automatable work that scales linearly with service size. SRE teams aim to spend no more than 50% of their time on toil, dedicating the remainder to engineering work that reduces future toil.

In practice, many organisations blend DevOps and SRE concepts. A DevOps engineer might focus on CI/CD pipelines and infrastructure automation, while an SRE focuses on production reliability, incident response, and capacity planning. Both roles share the goal of improving software delivery and system reliability, but SRE provides more prescriptive guidance on how to achieve that goal. In an interview, demonstrating understanding of both approaches and when each is appropriate shows depth of knowledge.

---

### Q4. Explain the concept of "shifting left" in DevOps.

**Answer:**

Shifting left refers to the practice of moving activities that traditionally occurred late in the software delivery lifecycle to earlier stages. The term comes from visualising the delivery pipeline as a left-to-right flow: planning, coding, building, testing, deploying, and operating. By shifting activities to the left, you catch issues earlier when they are cheaper and easier to fix.

The most common application is shift-left testing. Instead of relying solely on a dedicated QA phase after development, teams integrate automated unit tests, integration tests, static analysis, and security scanning directly into the development workflow. A developer receives feedback within minutes of committing code, rather than days or weeks later.

Shift-left security, sometimes called DevSecOps, applies the same principle to security practices. Rather than performing security audits only before production releases, teams run SAST (Static Application Security Testing), DAST (Dynamic Application Security Testing), dependency vulnerability scanning, and container image scanning as part of the CI pipeline. Tools like Snyk, Trivy, and SonarQube integrate directly into build pipelines.

Shift-left also applies to infrastructure concerns. With infrastructure as code, developers can validate their infrastructure changes through linting, plan review, and automated policy checks before any resources are provisioned. Tools like `terraform validate`, Open Policy Agent, and Checkov enable this early feedback.

The business value of shifting left is significant. IBM's Systems Sciences Institute found that defects discovered during the requirements phase cost 100 times less to fix than defects found in production. By catching issues early, organisations reduce rework, speed up delivery, and improve overall quality.

---

### Q5. What are the DORA metrics and why are they important?

**Answer:**

The DORA (DevOps Research and Assessment) metrics are four key measures identified by Dr. Nicole Forsgren, Jez Humble, and Gene Kim through years of research into software delivery performance. These metrics are published annually in the State of DevOps Report and have become the industry standard for measuring DevOps effectiveness.

**Deployment Frequency** measures how often an organisation successfully deploys code to production. Elite performers deploy on demand, potentially multiple times per day, while low performers deploy between once per month and once every six months.

**Lead Time for Changes** measures the time from code commit to that code running successfully in production. Elite performers achieve lead times of less than one hour, while low performers take between one month and six months.

**Mean Time to Recovery (MTTR)** measures how long it takes to restore service after a production incident. Elite performers recover in less than one hour, while low performers take between one week and one month.

**Change Failure Rate** measures the percentage of deployments that cause a failure in production requiring a rollback, hotfix, or patch. Elite performers have a change failure rate of 0-15%, while low performers experience rates of 46-60%.

These metrics are important because the research demonstrates that they are predictive of both organisational performance and employee well-being. Organisations that perform well on these metrics are twice as likely to exceed their business goals. Furthermore, the research shows that speed and stability are not trade-offs; elite performers excel at both. This finding challenges the traditional assumption that moving fast inevitably introduces more failures. In interviews, referencing DORA metrics demonstrates that you understand how to measure and improve DevOps practices with data rather than opinions.

---

### Q6. What is a value stream in DevOps?

**Answer:**

A value stream is the end-to-end sequence of activities required to deliver value to a customer. In a software context, the value stream encompasses everything from a feature request or business idea through to that feature running in production and generating value for users. Value stream mapping, borrowed from lean manufacturing, is a technique used to visualise, analyse, and optimise this flow.

A typical software value stream includes stages such as ideation, requirements gathering, design, development, code review, build, test, staging deployment, production deployment, and monitoring. For each stage, a value stream map captures the processing time (active work), the wait time (time spent in queues), and the percentage of work that is completed correctly on the first attempt.

The key insight from value stream mapping is that most of the elapsed time in a delivery pipeline is wait time rather than active work time. A feature might take three weeks from concept to production, but the actual development work is only two days. The remaining time is spent waiting for approvals, queuing for code reviews, waiting for test environments, and navigating change management processes.

By identifying these bottlenecks, organisations can make targeted improvements. Common optimisations include automating manual approval gates, implementing self-service test environments, reducing batch sizes, and parallelising testing. Value stream mapping is a powerful interview topic because it shows you can think systematically about the entire delivery process rather than focusing solely on individual tools or practices.

---

### Q7. How does DevOps relate to Agile methodology?

**Answer:**

Agile and DevOps are complementary approaches that address different aspects of software delivery. Agile, which emerged from the Agile Manifesto in 2001, focuses on iterative development, customer collaboration, and responding to change. DevOps extends Agile principles beyond development to encompass the entire delivery pipeline, including deployment, operations, and monitoring.

Agile addresses the gap between business requirements and development by introducing practices like sprints, user stories, daily standups, and retrospectives. However, traditional Agile often stopped at the boundary of the development team. Code might be developed in two-week sprints, but deployment to production still followed a separate, slower process managed by a different team.

DevOps closes this gap by ensuring that code developed in Agile sprints can flow smoothly through to production. CI/CD pipelines automate the build, test, and deployment process. Infrastructure as code ensures that environments are consistent and reproducible. Monitoring and observability provide feedback from production back to development teams.

The synergy between Agile and DevOps is significant. Agile without DevOps can lead to a pile-up of completed features waiting for deployment. DevOps without Agile can mean efficient delivery of poorly planned features. Together, they create a complete feedback loop from business idea to production value and back. Many organisations now use frameworks like SAFe (Scaled Agile Framework) or the Spotify model that explicitly integrate Agile and DevOps practices. Understanding this relationship is important for interviews because it shows you appreciate the broader context of software delivery beyond just tooling.

---

### Q8. What is the Three Ways model in DevOps?

**Answer:**

The Three Ways, introduced by Gene Kim in "The Phoenix Project" and further elaborated in "The DevOps Handbook," describe the fundamental principles from which all DevOps practices derive.

**The First Way: Flow** focuses on accelerating the flow of work from development through operations to the customer. Key practices include making work visible (Kanban boards), limiting work in progress, reducing batch sizes, reducing handoffs, and continuously identifying and eliminating bottlenecks. The goal is to optimise the entire system rather than individual silos. Automation of build, test, and deployment processes directly supports the First Way.

**The Second Way: Feedback** focuses on creating fast and constant feedback loops from right to left. This includes automated testing that provides immediate feedback to developers, production monitoring that alerts teams to issues, and telemetry that reveals how features are actually being used. The purpose is to detect and correct problems early, ideally before they reach customers. Practices like A/B testing, feature flags, and canary deployments support rapid feedback from production.

**The Third Way: Continual Learning and Experimentation** focuses on creating a culture that fosters continuous experimentation and learning from both success and failure. This includes conducting blameless post-mortems, allocating time for innovation and improvement (such as hack days or 20% time), and sharing knowledge across the organisation. The Third Way also emphasises the importance of taking calculated risks and learning from failure rather than punishing it.

These three principles are interconnected. Fast flow (First Way) generates more opportunities for feedback (Second Way), and the insights gained drive experimentation and improvement (Third Way). In interviews, referencing the Three Ways demonstrates a deep understanding of DevOps philosophy beyond just tools and automation.

---

### Q9. What is the difference between continuous integration, continuous delivery, and continuous deployment?

**Answer:**

These three practices represent a progression of automation maturity in the software delivery pipeline.

**Continuous Integration (CI)** is the practice of frequently merging code changes into a shared repository, typically multiple times per day. Each merge triggers an automated build and test process. The key discipline is that developers integrate their work often and that the build is verified by automated tests. If the build or tests fail, fixing them is the team's highest priority. CI catches integration issues early by ensuring that all developers' changes are compatible.

**Continuous Delivery (CD)** extends CI by ensuring that the codebase is always in a deployable state. After passing CI, code is automatically deployed to staging or pre-production environments and undergoes further automated testing, including integration tests, performance tests, and security scans. The key distinction is that deployment to production still requires a manual trigger, typically a business decision. The technical capability to deploy is always present, but the timing is a human choice.

**Continuous Deployment** goes one step further by automatically deploying every change that passes all pipeline stages directly to production without human intervention. This requires a high degree of confidence in the automated test suite and typically incorporates progressive delivery techniques like canary releases or blue-green deployments to mitigate risk.

The choice between continuous delivery and continuous deployment depends on organisational context. Regulated industries like healthcare or finance often prefer continuous delivery because they need manual approval gates for compliance. High-velocity consumer-facing companies like Netflix prefer continuous deployment because it minimises lead time. Both approaches are valid implementations of DevOps principles, and in interviews you should be able to discuss the trade-offs rather than advocating for one approach universally.

---

### Q10. What is infrastructure as code and why is it foundational to DevOps?

**Answer:**

Infrastructure as Code (IaC) is the practice of managing and provisioning computing infrastructure through machine-readable definition files rather than manual configuration through interactive tools. IaC treats infrastructure specifications the same way software developers treat application code: it is version-controlled, reviewed, tested, and deployed through automated pipelines.

IaC is foundational to DevOps for several reasons. First, it enables **reproducibility**. When infrastructure is defined in code, the same environment can be created reliably in any region, account, or cloud provider. This eliminates the "works on my machine" problem and ensures consistency between development, staging, and production environments.

Second, IaC enables **auditability**. Every change to infrastructure is captured in version control, providing a complete history of who changed what, when, and why. This is essential for compliance and security auditing, and it makes it straightforward to roll back to a previous known-good configuration.

Third, IaC supports **automation**. Infrastructure changes can be validated, planned, and applied through CI/CD pipelines, just like application code. This reduces the risk of human error during manual configuration and enables teams to move faster with confidence.

The IaC ecosystem includes declarative tools like Terraform and AWS CloudFormation, which describe the desired end state, and imperative tools like Ansible and scripts, which describe the steps to reach that state. Many organisations use a combination: Terraform for provisioning infrastructure (VPCs, compute instances, databases) and Ansible or configuration management for configuring the software on that infrastructure.

Modern IaC practices include modular design (reusable Terraform modules), policy-as-code (Open Policy Agent, Sentinel), automated drift detection, and GitOps workflows where Git is the single source of truth for infrastructure state. Understanding IaC deeply is critical for DevOps interviews because it underpins nearly every other DevOps practice.
