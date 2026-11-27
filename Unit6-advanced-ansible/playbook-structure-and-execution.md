# Ansible Playbook Structure and Execution

This guide covers writing declarative **Ansible Playbooks**, understanding **YAML Syntax**, managing tasks and modules, executing playbooks with `ansible-playbook` CLI options, and examining real-world deployment playbooks.

---

## 1. What is an Ansible Playbook?

While ad-hoc commands execute single tasks, **Playbooks** are structured YAML documents that orchestrate complex, multi-machine configurations, software deployments, and system updates.

```
+-------------------------------------------------------------------------------+
|                               PLAYBOOK HIERARCHY                              |
|                                                                               |
|  Playbook: site.yml                                                           |
|  |                                                                            |
|  +---> Play 1: "Configure Database Servers" (hosts: dbservers)                |
|  |     |-- Task 1: Install PostgreSQL                                         |
|  |     |-- Task 2: Copy pg_hba.conf                                           |
|  |     +-- Task 3: Ensure postgresql service started                          |
|  |                                                                            |
|  +---> Play 2: "Configure Web Application Nodes" (hosts: webservers)          |
|        |-- Task 1: Install Nginx & Node.js                                    |
|        |-- Task 2: Git clone application repository                           |
|        +-- Task 3: Restart web service                                        |
+-------------------------------------------------------------------------------+
```

---

## 2. YAML Syntax Fundamentals

Playbooks are written in strict **YAML** (YAML Ain't Markup Language):
- Starts with three dashes `---` indicating start of a YAML document.
- Uses **two spaces** for indentation. *Never use Tabs!*
- Key-Value pairs: `key: value` (space after colon is mandatory).
- Lists: Items prefixed with a hyphen and space `- item`.
- Comments: Lines starting with `#`.

---

## 3. Anatomy of a Playbook

Let's examine the structure of a complete play:

```yaml
---
- name: Deploy and Configure Apache Web Server   # Descriptive name of the play
  hosts: webservers                             # Target host pattern from inventory
  become: true                                  # Elevate privileges to root (sudo)
  gather_facts: true                            # Discover hardware and OS facts

  vars:                                         # Play-level variables
    http_port: 80
    doc_root: /var/www/html
    admin_email: webmaster@example.com

  tasks:                                        # Ordered list of tasks to execute
    - name: Ensure Apache2 is installed
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Deploy custom index page
      copy:
        dest: "{{ doc_root }}/index.html"
        content: |
          <!DOCTYPE html>
          <html>
            <body>
              <h1>Deployed by Ansible Playbook</h1>
              <p>Host: {{ ansible_facts['fqdn'] }}</p>
              <p>IP: {{ ansible_facts['default_ipv4']['address'] }}</p>
            </body>
          </html>
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Ensure Apache2 service is running and enabled
      service:
        name: apache2
        state: started
        enabled: yes
```

---

## 4. Executing Playbooks with `ansible-playbook` CLI

### 1. Basic Execution:
```bash
ansible-playbook -i inventory.ini site.yml
```

### 2. Syntax Validation (`--syntax-check`):
Verifies YAML indentation, module names, and parameter formatting without running any tasks:
```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

### 3. Dry-Run / Check Mode (`-C` or `--check`):
Simulates execution against remote hosts, predicting what changes would be made without altering the live system:
```bash
ansible-playbook -i inventory.ini site.yml --check
```

### 4. Show Code Differences (`-D` or `--diff`):
Displays before-and-after line changes for configuration files (unified diff output):
```bash
ansible-playbook -i inventory.ini site.yml --check --diff
```

### 5. Limiting Execution to Specific Hosts (`-l` or `--limit`):
Target only one server or subset group from a large inventory:
```bash
ansible-playbook -i inventory.ini site.yml --limit node1
```

### 6. Interactive Step-by-Step Mode (`--step`):
Prompts for manual confirmation `[Y/n/c]` before executing each individual task:
```bash
ansible-playbook -i inventory.ini site.yml --step
```

### 7. Verbosity Flags (`-v` to `-vvvv`):
- `-v`: Displays task return values.
- `-vv`: Shows task input arguments.
- `-vvv`: Shows remote SSH connection commands and details.
- `-vvvv`: Complete low-level SSH debugging output.

---

## 5. Real-World Hands-on Example: LEMP Stack Playbook

Create `lemp_stack.yml`:

```yaml
---
- name: Deploy Production LEMP Stack (Linux, Nginx, MySQL, PHP)
  hosts: webservers
  become: true

  vars:
    db_name: devops_portal
    db_user: devuser
    php_version: "8.1"

  tasks:
    - name: Update apt package cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Nginx, PHP-FPM, and MariaDB Server
      apt:
        name:
          - nginx
          - "php{{ php_version }}-fpm"
          - "php{{ php_version }}-mysql"
          - mariadb-server
          - python3-pymysql
        state: present

    - name: Create application document root
      file:
        path: /var/www/lemp
        state: directory
        owner: www-data
        group: www-data
        mode: '0755'

    - name: Deploy PHP Info test file
      copy:
        dest: /var/www/lemp/info.php
        content: "<?php phpinfo(); ?>\n"
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Ensure all services are active and running
      service:
        name: "{{ item }}"
        state: started
        enabled: yes
      loop:
        - nginx
        - "php{{ php_version }}-fpm"
        - mariadb
```

Run and verify the deployment:
```bash
ansible-playbook -i inventory.ini lemp_stack.yml
curl http://<managed-node-ip>/info.php
```

---

## 6. Summary Check

- [x] Structure playbooks using valid YAML syntax and hierarchy.
- [x] Declare plays, targets (`hosts`), privileges (`become`), variables, and tasks.
- [x] Validate syntax using `--syntax-check`.
- [x] Perform non-destructive simulations using `--check --diff`.
- [x] Isolate and troubleshoot executions using `--limit` and `-vvv`.
