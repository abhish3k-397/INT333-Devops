# Configuration Management and Puppet Architecture

This guide covers the foundational principles of **Configuration Management (CM)**, the comparison between **Pull** and **Push** models, an introduction to **Puppet**, and a deep dive into the **Puppet Master-Agent Architecture**.

---

## 1. Configuration Management (CM) Overview

### What is Configuration Management?
Configuration Management is an automated systems engineering process for maintaining computer systems, servers, network devices, and software in a desired, consistent state over time.

### Problems Solved by Configuration Management:
- **Configuration Drift**: Over time, manual ad-hoc tweaks cause servers with identical roles to diverge in configuration.
- **Snowflake Servers**: Individual machines requiring manual, specialized maintenance that cannot easily be recreated or scaled.
- **Slow Disaster Recovery**: In the event of hardware or cloud instance failure, manual rebuilding takes hours or days.
- **Lack of Auditing & Compliance**: Difficulty tracking who changed what file or package on which machine.

### Key CM Principles:
1. **Infrastructure as Code (IaC)**: System states (packages, configs, users) are described in version-controlled text files.
2. **Idempotency**: Running the configuration script multiple times produces the exact same outcome without unnecessary side effects or restarts.
3. **Declarative Modeling**: You specify *what* the system state should be (e.g., "Apache must be running and installed"), rather than imperative scripts detailing *how* to do it step-by-step.

---

## 2. Push vs. Pull Configuration Models

Configuration management tools generally follow either a **Push** or a **Pull** architectural model.

```
+-------------------------------------------------------------------------------+
|                                  PUSH MODEL                                   |
|                                                                               |
|   +-------------------+      SSH / WinRM (Push)        +------------------+   |
|   | Control Machine   | -----------------------------> | Target Node 1    |   |
|   | (e.g., Ansible)   | -----------------------------> | Target Node 2    |   |
|   +-------------------+                                +------------------+   |
+-------------------------------------------------------------------------------+

+-------------------------------------------------------------------------------+
|                                  PULL MODEL                                   |
|                                                                               |
|   +-------------------+      HTTPS / mTLS (Pull)       +------------------+   |
|   | Central Server    | <----------------------------- | Agent Node 1     |   |
|   | (e.g., Puppet)    | <----------------------------- | Agent Node 2     |   |
|   +-------------------+   (Periodic Check: 30 mins)    +------------------+   |
+-------------------------------------------------------------------------------+
```

### Comparison Matrix

| Feature | Push Model (e.g., Ansible) | Pull Model (e.g., Puppet, Chef) |
| :--- | :--- | :--- |
| **Agent Requirement** | Agentless (relies on standard SSH/Python) | Requires dedicated Agent daemon installed on node |
| **Trigger Mechanism** | Initiated by central control node on demand | Initiated periodically by nodes requesting updates |
| **Control Node Load** | High during large parallel rollouts | Distributed; agents query asynchronously |
| **Configuration Drift**| Drift persists until next manual execution | Auto-corrected on the next agent pull interval (e.g. 30m) |
| **Scalability** | Needs connection pooling / bastion hosts | Highly scalable with compile masters and caching |
| **Offline Nodes** | Misses updates until explicitly rerun | Receives updates as soon as it boots and contacts server |

---

## 3. Introduction to Puppet

### What is Puppet?
Puppet is an open-source and enterprise configuration management and automation platform created by Luke Kanies in 2005 (Puppet Labs / Perforce). It provides a declarative Domain-Specific Language (DSL) based on Ruby to manage system configurations across Linux, Unix, and Windows platforms.

### Why Puppet?
1. **Strict Idempotency**: Puppet checks current resource state before applying any changes. If a file or package already matches the manifest, no action is performed.
2. **Cross-Platform Abstraction (Resource Abstraction Layer - RAL)**:
   - A single resource declaration manages packages uniformly across platforms:
     - On Debian/Ubuntu: uses `apt-get`
     - On RHEL/CentOS: uses `yum` / `dnf`
     - On Windows: uses `chocolatey` or MSI
3. **Continuous Enforcement**: Puppet runs every 30 minutes by default, actively detecting unauthorized manual modifications and reverting them to the desired state.
4. **Rich Ecosystem**: Puppet Forge provides thousands of pre-built, production-ready modules for MySQL, Nginx, Docker, Apache, and Kubernetes.

---

## 4. Components of Puppet

Puppet consists of several specialized subsystems:

```
+-------------------------------------------------------------------------------+
|                              PUPPET ECOSYSTEM                                 |
|                                                                               |
|  [ Puppet Server (Master) ] <====================> [ Puppet Agent ]          |
|    |-- Manifests (.pp)         HTTPS Port 8140       |-- Facter (System Facts)|
|    |-- Templates (EPP/ERB)     Mutual TLS (mTLS)     |-- Catalog Runner       |
|    |-- File Server                                   |-- Report Submitter     |
|    |-- CA (Certificate Authority)                                             |
|    |-- Hiera (Key-Value Data Lookup)                                          |
|    |-- PuppetDB (Catalog & Fact Storage)                                      |
+-------------------------------------------------------------------------------+
```

### 1. Puppet Server (Puppet Master)
The central daemon (running on the JVM) that:
- Stores the code repository and environment definitions.
- Receives system facts sent by the agent.
- Compiles the node-specific configuration graph called a **Catalog**.
- Serves static files and evaluates dynamic templates.

### 2. Puppet Agent
A background daemon installed on managed target nodes that:
- Collects system hardware, OS, and network state using **Facter**.
- Sends facts and requests a catalog from the Puppet Master.
- Enforces the compiled catalog locally.
- Sends back an execution run report.

### 3. Facter
The system discovery and profiling tool shipped with Puppet:
- Inspects the local operating system, memory, IP addresses, kernel version, and architecture.
- Surfaces key-value data structures available as variables inside Puppet code.

### 4. Catalog
A compiled directed acyclic graph (DAG) of resources representing the desired state for a specific node at a specific moment in time.

### 5. Puppet Certificate Authority (CA)
A built-in PKI service that generates, issues, signs, and revokes X.509 SSL certificates to guarantee mutual authentication and encrypted communication between Master and Agents.

---

## 5. Puppet Master Architecture Details

The Puppet Server manages several distinct components:

```
/etc/puppetlabs/code/environments/production/
├── manifests/
│   └── site.pp          # Node classifications & root declarations
├── modules/             # Reusable building blocks
│   └── nginx/
│       ├── manifests/   # Puppet code (.pp)
│       ├── templates/   # Dynamic templates (.epp / .erb)
│       ├── files/       # Static static configuration files
│       └── metadata.json
└── hieradata/           # Hierarchical parameter values (YAML)
```

### 1. Manifests (`.pp` files)
Puppet configuration files written in Puppet DSL.
- **Example resource in a manifest**:
  ```puppet
  file { '/etc/motd':
    ensure  => file,
    owner   => 'root',
    group   => 'root',
    mode    => '0644',
    content => "Welcome to production system managed by Puppet.\n",
  }
  ```

### 2. Templates
Text files with embedded Puppet variables used to generate dynamic configurations:
- **EPP (Embedded Puppet)**: Uses Puppet expression syntax (`<%= $facts['networking']['ip'] %>`).
- **ERB (Embedded Ruby)**: Legacy template engine using Ruby syntax (`<%= @ipaddress %>`).

### 3. File Server
A built-in Puppet Server endpoint enabling agents to download static assets:
```puppet
file { '/etc/ssl/certs/app.crt':
  ensure => file,
  source => 'puppet:///modules/app_security/app.crt',
}
```

### 4. Certificate Authority (CA)
- Issues self-signed root CA certificate on the Master.
- Validates Certificate Signing Requests (CSRs) from agents via port 8140.
- Maintains the Certificate Revocation List (CRL).

---

## 6. Puppet Clients: Agent and Facter

### How Facter Works
Before requesting a catalog, the agent runs `facter` locally to discover system details.

Test running facter manually on a client node:
```bash
# View all discovered facts
facter

# Query specific structured facts
facter os.name
facter os.release.full
facter networking.ip
facter memory.system.total
```

*Example Output*:
```text
os.name => Ubuntu
os.release.full => 22.04
networking.ip => 192.168.1.101
memory.system.total => 3.82 GiB
```

### The 7-Step Catalog Compilation Cycle

```
  [ Agent Node ]                                       [ Puppet Master ]
        |                                                     |
  1. Gather facts (facter)                                    |
        |                                                     |
  2. Send SSL request & facts ------------------------------> |
        |                                                     | 3. Read manifests & Hiera
        |                                                     | 4. Compile catalog (DAG)
        | <-------------------------------------------------- | 5. Transmit catalog
  6. Enforce catalog:                                         |
     - Check current state vs desired                         |
     - Remediate differences                                  |
  7. Submit execution report -------------------------------> |
        |                                                     | 8. Log run to PuppetDB
```

---

## 7. Summary Check

To verify your understanding of Puppet Architecture:
- [x] Can differentiate between Push (Ansible) and Pull (Puppet) execution patterns.
- [x] Understand how Facter extracts node metadata prior to catalog compilation.
- [x] Know the role of SSL / TLS certificates managed by the Puppet CA.
- [x] Understand the difference between static files, dynamic templates, and manifests.
