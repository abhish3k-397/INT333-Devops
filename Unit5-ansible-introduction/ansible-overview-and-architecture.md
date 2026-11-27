# Ansible Overview, Architecture, and Concepts

This guide covers the core principles of **Ansible**, its **Agentless Architecture**, the transition **From Shell Scripts to Ansible**, how Ansible compares to other CM tools, and its integration within enterprise environments (Red Hat).

---

## 1. What is Ansible?

**Ansible** is an open-source IT automation engine created by Michael DeHaan in 2012 and acquired by **Red Hat** in 2015. It automates:
- **Configuration Management**: Deploying configurations consistently across thousands of servers.
- **Application Deployment**: Seamless multi-tier application rollouts.
- **Intra-service Orchestration**: Managing rolling updates, zero-downtime upgrades, and load balancers.
- **Cloud Provisioning**: Automating cloud infrastructure, networking gear, and bare-metal servers.

---

## 2. Evolution: From Shell Scripts to Modern Ansible

Before configuration management tools, systems administrators managed fleets of servers using custom Bash/Perl/Python shell scripts.

```
       [ Custom Shell Scripts ]                VS                [ Modern Ansible ]
       - Imperative (Step-by-step commands)                     - Declarative (Desired end-state)
       - Non-Idempotent (Rerunning appends duplicate lines)    - Strictly Idempotent
       - Complex OS branching (`if [ -f /etc/debian_version ]`) - Abstracted cross-platform modules
       - Fragile error handling and exit code parsing           - Robust transaction tracking
       - Sequential & slow SSH loops                            - Parallel forks (default: 5 concurrent)
```

### Why Shell Scripts Fail at Scale:
1. **Idempotency Deficit**: A script executing `echo "nameserver 8.8.8.8" >> /etc/resolv.conf` appends a duplicate line every time it is executed. Ansible's `lineinfile` ensures the entry exists once and only once.
2. **Maintenance Nightmare**: Scripts accumulate technical debt, custom flags, and lack readable documentation.
3. **Absence of Dry-Run**: Testing a shell script requires running it against live machines. Ansible provides `--check` mode to preview changes safely.

---

## 3. How Ansible Works: The Agentless Architecture

Unlike Puppet, Chef, or SaltStack, **Ansible is completely agentless**.

```
+-----------------------------------------------------------------------------------+
|                               ANSIBLE ARCHITECTURE                                |
|                                                                                   |
|  [ ANSIBLE CONTROL NODE ]                                                         |
|  - Ansible Engine & CLI                                                           |
|  - Inventory File (hosts.ini)                                                     |
|  - Playbooks (YAML files)                                                         |
|  - Modules (apt, service, copy...)                                                |
|                                                                                   |
|           |                                       |                               |
|           | OpenSSH (Port 22)                     | OpenSSH (Port 22)             |
|           | SFTP / SCP payload                    | SFTP / SCP payload            |
|           v                                       v                               |
|  [ MANAGED NODE 1 (Ubuntu) ]             [ MANAGED NODE 2 (RHEL) ]                |
|  - Standard OpenSSH                      - Standard OpenSSH                       |
|  - Python 3 Interpreter                  - Python 3 Interpreter                   |
|  (NO AGENT DAEMON RUNNING)               (NO AGENT DAEMON RUNNING)                |
+-----------------------------------------------------------------------------------+
```

### The Ansible Execution Mechanism:
1. The **Control Node** parses the playbook or ad-hoc command.
2. Ansible generates temporary Python scripts embedding the module logic and arguments.
3. Ansible opens standard **SSH connections** (or WinRM for Windows) to the target nodes.
4. It copies the temporary Python script to `/tmp/` on the remote host.
5. It executes the script using the remote host's Python interpreter.
6. The script returns a structured JSON payload (`{"changed": true, "rc": 0}`) and removes itself from `/tmp/`.
7. Ansible displays the aggregated color-coded summary on the control terminal.

---

## 4. Key Architectural Components

### 1. Control Node
The host where Ansible is installed. It must be a Unix-like operating system (Linux, macOS, WSL). *Windows cannot act as a control node.*

### 2. Managed Nodes (Target Hosts)
The target servers, network switches, or cloud instances managed by Ansible. They only require:
- An SSH server running.
- Python 3 (standard on almost all modern Linux distributions).
- Sudo/root privileges for administrative tasks.

### 3. Inventory
A list of target IP addresses, hostnames, and groupings managed by Ansible.

### 4. Modules
Standalone units of code executed on remote nodes. Ansible includes thousands of batteries-included modules (`apt`, `yum`, `systemd`, `git`, `docker_container`, `user`).

### 5. Playbooks
Human-readable YAML files defining the configuration policies, tasks, and orchestration steps.

---

## 5. Ansible and Red Hat Ecosystem

After acquiring Ansible in 2015, Red Hat built the enterprise automation platform around it:
- **Ansible Core**: The upstream open-source CLI and engine.
- **Ansible Automation Platform (AAP)**: Formerly *Ansible Tower*, providing a web GUI, Role-Based Access Control (RBAC), centralized auditing, credential vaults, and automated execution clustering.
- **Ansible Galaxy**: A community hub to share reusable collections and roles.

---

## 6. Summary Check

- [x] Understand how Ansible's agentless model operates over OpenSSH.
- [x] Contrast declarative, idempotent Ansible tasks against imperative shell scripts.
- [x] Trace the module execution lifecycle (generate Python -> SSH copy -> execute -> return JSON -> cleanup).
- [x] Identify prerequisites for Control Node vs. Managed Nodes.
