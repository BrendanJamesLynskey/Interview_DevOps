# Configuration Management

## Overview

Configuration management tools automate the provisioning and maintenance of software on infrastructure. While Terraform provisions infrastructure (creating VMs, networks, databases), configuration management tools configure what runs on that infrastructure. This file covers Ansible and related tools for DevOps interviews.

---

### Q1. What is the difference between provisioning and configuration management?

**Answer:**

Provisioning and configuration management address different phases of infrastructure lifecycle management. Understanding the distinction is important for selecting the right tools and designing effective automation.

**Provisioning** creates and manages infrastructure resources: virtual machines, networks, load balancers, databases, DNS records, and cloud services. Provisioning tools interact with cloud provider APIs to create, modify, and destroy resources. Terraform, AWS CloudFormation, and Pulumi are provisioning tools. The output of provisioning is infrastructure that exists but may not yet have any software installed or configured.

**Configuration management** installs, configures, and maintains software on existing infrastructure. It handles package installation, file management, service configuration, user management, and application deployment. Ansible, Chef, Puppet, and SaltStack are configuration management tools. Configuration management assumes infrastructure already exists and focuses on what runs on it.

In practice, many organisations use both: Terraform provisions an EC2 instance, and Ansible configures it with the required packages, application code, and security settings. However, the rise of immutable infrastructure (where servers are replaced rather than modified) and containerisation has reduced the need for traditional configuration management. In a container-based architecture, configuration is baked into the container image during the CI build, and Kubernetes handles deployment. Configuration management tools remain important for managing the underlying infrastructure (Kubernetes nodes, bastion hosts, build servers) and for organisations with VM-based workloads.

---

### Q2. How does Ansible work and what are its key concepts?

**Answer:**

Ansible is an agentless configuration management tool that uses SSH to connect to target machines and execute tasks. Unlike Chef and Puppet, which require agents installed on managed nodes, Ansible requires only SSH access and Python on the target.

**Inventory** defines the hosts that Ansible manages. It can be a static file or a dynamic inventory script that queries a cloud provider API.

```ini
# inventory.ini
[webservers]
web1.example.com
web2.example.com

[databases]
db1.example.com

[production:children]
webservers
databases
```

**Playbooks** define the desired state of managed hosts as a series of tasks. Playbooks are written in YAML and are the primary unit of Ansible automation.

```yaml
# playbook.yml
- hosts: webservers
  become: true
  vars:
    app_version: "2.1.0"
  tasks:
    - name: Install required packages
      apt:
        name:
          - nginx
          - python3
        state: present
        update_cache: true

    - name: Deploy application
      copy:
        src: "app-{{ app_version }}.tar.gz"
        dest: /opt/app/
      notify: Restart application

    - name: Configure nginx
      template:
        src: nginx.conf.j2
        dest: /etc/nginx/sites-available/default
      notify: Reload nginx

  handlers:
    - name: Restart application
      systemd:
        name: myapp
        state: restarted

    - name: Reload nginx
      systemd:
        name: nginx
        state: reloaded
```

**Modules** are the units of work in Ansible. Each task calls a module (apt, copy, template, file, service, etc.) that performs a specific action. Ansible includes hundreds of built-in modules and supports custom modules.

**Roles** package related tasks, variables, files, templates, and handlers into reusable components. Ansible Galaxy is a community hub for sharing roles.

**Idempotency** is a core principle: running a playbook multiple times produces the same result. Modules check the current state before making changes and skip tasks when the desired state already exists.

---

### Q3. What is Ansible Tower/AWX and why would you use it?

**Answer:**

Ansible Tower (commercial, now called Ansible Automation Platform) and AWX (the upstream open-source project) provide a web-based interface, REST API, and enterprise features on top of Ansible. They address the operational challenges of using Ansible at scale.

**Role-based access control** restricts who can run which playbooks against which inventory. This is essential in organisations where different teams manage different infrastructure, and not everyone should have SSH access to all servers.

**Job scheduling** enables automated, periodic playbook execution. Configuration drift detection (running a playbook in check mode), security patching, and compliance checks can be scheduled to run daily or weekly.

**Credential management** centralises the storage of SSH keys, cloud provider credentials, and vault passwords. Credentials are encrypted and never exposed to users who run playbooks.

**Audit logging** records every playbook execution, including who ran it, when, against which hosts, and what the outcome was. This is essential for compliance and troubleshooting.

**Workflow templates** chain multiple playbooks together with conditional logic. For example: provision infrastructure with Terraform, wait for the instances to be ready, then configure them with Ansible, and finally run validation tests.

**Inventory synchronisation** automatically discovers hosts from cloud providers, VMware, or other infrastructure sources, keeping the Ansible inventory current without manual updates.

AWX/Tower is valuable when Ansible is used across multiple teams, when audit requirements mandate logging of all configuration changes, when non-technical users need to trigger automation through a UI, or when playbooks need to be run on a schedule without manual intervention.

---

### Q4. How do you test Ansible playbooks?

**Answer:**

Testing Ansible playbooks is important for the same reasons that testing application code is important: catching errors before they reach production, enabling confident refactoring, and documenting expected behaviour.

**Syntax checking** validates YAML syntax and Ansible-specific constructs:

```bash
ansible-playbook --syntax-check playbook.yml
ansible-lint playbook.yml
```

**Molecule** is the standard testing framework for Ansible roles. It creates ephemeral test instances (using Docker, Vagrant, or cloud providers), applies the role, and runs verification tests.

```yaml
# molecule/default/molecule.yml
driver:
  name: docker
platforms:
  - name: ubuntu
    image: ubuntu:24.04
    pre_build_image: true
  - name: rocky
    image: rockylinux:9
    pre_build_image: true
provisioner:
  name: ansible
verifier:
  name: ansible
```

```yaml
# molecule/default/verify.yml
- hosts: all
  tasks:
    - name: Verify nginx is installed
      command: nginx -v
      register: result
      changed_when: false
      failed_when: result.rc != 0

    - name: Verify nginx is running
      service:
        name: nginx
        state: started
      check_mode: true
      register: result
      failed_when: result.changed
```

**Check mode** (`--check`) runs playbooks without making changes, showing what would change. This is useful for drift detection and pre-deployment validation.

**Idempotency testing** runs the playbook twice and verifies that the second run reports no changes. This validates that all tasks are properly idempotent.

**Integration testing** applies the role to a realistic environment and validates the end result by making HTTP requests to configured services, checking that files have the expected content, and verifying that services are listening on expected ports.

---

### Q5. What is the difference between Ansible and Terraform?

**Answer:**

Ansible and Terraform are complementary tools that serve different purposes, though they have overlapping capabilities. Understanding when to use each is important for DevOps interviews.

| Aspect | Terraform | Ansible |
|---|---|---|
| Primary purpose | Infrastructure provisioning | Configuration management |
| Approach | Declarative (desired state) | Procedural tasks, declarative modules |
| State management | State file tracks resources | Stateless (checks current state each run) |
| Agent | Agentless (API calls) | Agentless (SSH) |
| Language | HCL | YAML (playbooks) |
| Idempotency | Built-in (declarative) | Module-dependent |
| Cloud resources | Excellent (native providers) | Possible but limited |
| OS configuration | Not designed for this | Excellent |
| Execution | Plan then apply | Task-by-task execution |

**Use Terraform for**: creating cloud resources (VPCs, instances, databases, load balancers), managing DNS records, configuring cloud services (IAM, S3, KMS), and any resource that has a lifecycle managed through an API.

**Use Ansible for**: installing and configuring software on servers, managing OS-level settings (users, packages, firewalls), deploying applications to VMs, running ad-hoc commands across a fleet of servers, and bootstrapping servers that Terraform provisioned.

**Combined workflow**: Terraform creates an EC2 instance and outputs its IP address. Ansible uses that IP to connect via SSH and install the required software stack. Terraform provides the Ansible inventory through dynamic inventory scripts or output variables.

Modern container-based architectures reduce the need for Ansible because container images include all application dependencies and Kubernetes handles deployment. However, Ansible remains valuable for managing the underlying infrastructure, configuring Kubernetes nodes, and automating operational tasks.

---

### Q6. What are Ansible best practices for production use?

**Answer:**

Production Ansible usage requires practices that ensure reliability, maintainability, and security.

**Use roles for organisation**. Roles provide a standard directory structure for related tasks, variables, templates, and files. Every significant piece of automation should be a role.

```
roles/
  nginx/
    tasks/main.yml
    handlers/main.yml
    templates/nginx.conf.j2
    defaults/main.yml
    vars/main.yml
    meta/main.yml
```

**Pin versions** for everything: Ansible itself, roles from Galaxy, packages installed by playbooks, and collection versions. Unpinned versions lead to non-reproducible builds.

**Use Ansible Vault** for secrets. Never store passwords, keys, or tokens in plaintext in playbooks or variable files.

```bash
ansible-vault encrypt secrets.yml
ansible-playbook playbook.yml --ask-vault-pass
```

**Prefer modules over shell/command**. Modules are idempotent and provide better error handling. Use `shell` and `command` only when no suitable module exists, and add `changed_when` and `failed_when` conditions.

**Use tags** to enable selective execution. Tags allow running only specific parts of a playbook, which is useful for debugging and for applying only certain changes.

**Implement CI/CD for playbooks**. Run ansible-lint, molecule tests, and syntax checks on every pull request. Deploy playbook changes through a pipeline rather than running them manually from developer laptops.

**Limit blast radius**. Use `--limit` to restrict which hosts a playbook affects during testing. Use `serial` in playbooks to roll out changes to a subset of hosts at a time.

```yaml
- hosts: webservers
  serial: "25%"  # Apply to 25% of hosts at a time
  tasks:
    - name: Deploy application
      ...
```

---

### Q7. How does Ansible handle idempotency?

**Answer:**

Idempotency means that running an operation multiple times produces the same result as running it once. In Ansible, idempotency ensures that playbooks can be safely re-run without causing unintended side effects.

Most Ansible modules are idempotent by design. The `apt` module checks whether a package is already installed before installing it. The `file` module checks the current state of a file (permissions, ownership, content) before making changes. The `service` module checks whether a service is already in the desired state before starting or stopping it.

```yaml
# Idempotent: only installs if not already present
- apt:
    name: nginx
    state: present

# Idempotent: only changes if file content differs
- template:
    src: config.j2
    dest: /etc/myapp/config.yaml

# NOT idempotent: runs every time
- shell: echo "hello" >> /tmp/log.txt
```

The `shell` and `command` modules are not inherently idempotent because Ansible cannot know what they do. To make them idempotent, use `creates` (skip if file exists), `removes` (skip if file does not exist), or `changed_when`/`when` conditions:

```yaml
- name: Initialize database
  shell: /opt/app/init-db.sh
  args:
    creates: /opt/app/.db-initialized
```

**Testing idempotency** is done by running the playbook twice and verifying that the second run reports zero changes. Molecule includes an idempotency test step by default.

Idempotency is critical for configuration management because playbooks are run repeatedly (on schedule, after changes, during incident remediation). Non-idempotent tasks cause unpredictable behaviour and make it unsafe to re-run playbooks.

---

### Q8. What is immutable infrastructure and how does it change configuration management?

**Answer:**

Immutable infrastructure is the practice of replacing servers rather than modifying them. Instead of SSHing into a server to install a package or change a configuration file, you build a new server image with the desired changes and replace the old server entirely.

In a mutable infrastructure model (traditional configuration management), servers are long-lived and accumulate changes over time. Configuration management tools like Ansible, Chef, and Puppet are run repeatedly to bring servers to the desired state. The risk is configuration drift: over time, servers diverge from each other and from the intended state due to manual changes, failed automation runs, or dependency updates.

In an immutable infrastructure model, server images are built in a CI pipeline using tools like Packer (for VM images) or Docker (for container images). The image includes the operating system, application runtime, application code, and configuration. Once deployed, the server is never modified. If a change is needed, a new image is built and deployed.

```bash
# Packer template for building an AMI
packer build \
  -var "app_version=2.1.0" \
  -var "base_ami=ami-abc123" \
  template.pkr.hcl
```

**Impact on configuration management**: Immutable infrastructure reduces the need for runtime configuration management. Ansible and similar tools are still used during the image build process (Packer can use Ansible as a provisioner), but they are not used to maintain running servers. This simplifies operations because the running server always matches the built image.

**Containers** are the most common implementation of immutable infrastructure. A Docker image is built once and deployed identically to all environments. Kubernetes replaces containers rather than modifying them.

**Trade-offs**: Immutable infrastructure requires investment in build pipelines, image management, and deployment automation. It works best for stateless services. Stateful services (databases, message queues) require different approaches because their data must persist across server replacements.

---

### Q9. How do you manage configuration across different environments?

**Answer:**

Managing environment-specific configuration (database URLs, API keys, feature flags, resource limits) without duplicating code is a common challenge. Several patterns address this.

**Variable hierarchy** in Ansible uses group_vars and host_vars:

```
inventory/
  production/
    hosts
    group_vars/
      all.yml          # Variables for all production hosts
      webservers.yml   # Variables for production web servers
    host_vars/
      web1.yml         # Variables for a specific host
  staging/
    hosts
    group_vars/
      all.yml
```

Variables are merged with increasing specificity: defaults, group_vars/all, group_vars/group, host_vars/host. This allows shared defaults with environment-specific overrides.

**Environment-specific variable files** are a common pattern across tools:

```bash
# Ansible
ansible-playbook playbook.yml -e @environments/production.yml

# Terraform
terraform apply -var-file=environments/production.tfvars

# Helm
helm install app ./chart -f values-production.yaml
```

**Twelve-factor app configuration** injects configuration through environment variables. The application code reads configuration from the environment rather than from files, making it environment-agnostic. The deployment system (Kubernetes ConfigMaps, Docker environment variables) provides the appropriate values for each environment.

**Configuration services** like Consul, AWS AppConfig, and Spring Cloud Config provide dynamic configuration that can be changed without redeploying. This is useful for feature flags, rate limits, and operational parameters that need to change quickly.

**Best practices** include keeping environment-specific differences minimal, documenting what differs between environments and why, using the same configuration mechanisms across all environments, and validating configuration in CI (checking for missing variables, type errors, and constraint violations).

---

### Q10. What is the future of configuration management in a cloud-native world?

**Answer:**

The role of traditional configuration management is evolving as organisations adopt cloud-native practices. Several trends are reshaping the field.

**Containers and Kubernetes** have moved much of the configuration responsibility into the build phase. Application dependencies are baked into container images. Runtime configuration is injected through environment variables, ConfigMaps, and Secrets. Container orchestration handles deployment, scaling, and self-healing. This reduces the need for tools that manage running server configurations.

**Platform engineering** is replacing manual configuration with self-service platforms. Rather than writing Ansible playbooks to configure servers, platform teams build reusable Terraform modules, Helm charts, and CI/CD templates that product teams consume through self-service interfaces.

**GitOps** uses Git as the single source of truth for configuration. ArgoCD and Flux continuously reconcile the desired state in Git with the actual state in Kubernetes. This declarative, version-controlled approach provides auditability and rollback capability without the complexity of imperative configuration management.

**Policy as code** tools like OPA, Kyverno, and Sentinel enforce configuration standards automatically. Rather than relying on configuration management to set the correct configuration, policy engines prevent non-compliant configurations from being applied.

However, configuration management tools remain relevant for managing bare-metal servers, VM-based workloads, network equipment, and the underlying infrastructure that runs Kubernetes. Ansible in particular has evolved to include collections for cloud provisioning, Kubernetes management, and network automation, expanding its relevance beyond traditional server configuration.

The trend is toward declarative, immutable, and automated approaches to configuration, with traditional configuration management serving as one tool in a broader toolkit rather than the primary automation mechanism.
