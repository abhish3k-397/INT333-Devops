# Ansible Inventory and Ad-Hoc Commands

This guide explains how to construct static **Ansible Inventory Files** (INI and YAML formats), organize host groups and variables, and execute **Ad-Hoc Commands** to manage remote systems immediately from the CLI.

---

## 1. What is an Ansible Inventory?

The **Inventory** defines the managed servers that Ansible targets. Inventories can be written in either **INI** format (simple, standard) or **YAML** format.

---

## 2. Creating an Inventory File (INI Format)

Create `inventory.ini`:

```ini
# Individual hosts with connection variables
node1 ansible_host=192.168.1.101 ansible_user=ubuntu
node2 ansible_host=192.168.1.102 ansible_user=ubuntu
db1   ansible_host=192.168.1.103 ansible_user=ubuntu

# Group of Web Servers
[webservers]
node1
node2

# Group of Database Servers
[dbservers]
db1

# Group of Groups (Metagroup)
[production:children]
webservers
dbservers

# Group-level variables
[webservers:vars]
http_port=80
max_clients=200
```

---

## 3. Creating an Inventory File (YAML Format)

The same inventory represented in YAML (`inventory.yaml`):

```yaml
all:
  hosts:
    node1:
      ansible_host: 192.168.1.101
      ansible_user: ubuntu
    node2:
      ansible_host: 192.168.1.102
      ansible_user: ubuntu
    db1:
      ansible_host: 192.168.1.103
      ansible_user: ubuntu
  children:
    webservers:
      hosts:
        node1:
        node2:
      vars:
        http_port: 80
        max_clients: 200
    dbservers:
      hosts:
        db1:
    production:
      children:
        webservers:
        dbservers:
```

### Inspecting Inventory with CLI:
```bash
# List all hosts in inventory
ansible all --list-hosts -i inventory.ini

# List hosts in a specific group
ansible webservers --list-hosts -i inventory.ini

# Output inventory as graph
ansible-inventory -i inventory.ini --graph
```

*Graph Output*:
```text
@all:
  |--@production:
  |  |--@dbservers:
  |  |  |--db1
  |  |--@webservers:
  |  |  |--node1
  |  |  |--node2
  |--@ungrouped:
```

---

## 4. What are Ansible Ad-Hoc Commands?

An **Ad-Hoc Command** is a single, one-line Ansible invocation used to execute a task immediately without writing a full playbook.

### Ad-Hoc Command Syntax:
```bash
ansible <target-pattern> -m <module-name> -a "<module-arguments>" -i <inventory-file>
```

---

## 5. Essential Ad-Hoc Modules and Commands

### 1. `ping` Module (Connectivity Test)
Validates SSH connection and Python availability on nodes:
```bash
ansible all -m ping -i inventory.ini
```
*Output*:
```json
node1 | SUCCESS => {
    "ansible_facts": {
        "discovered_interpreter_python": "/usr/bin/python3"
    },
    "changed": false,
    "ping": "pong"
}
```

### 2. `command` vs. `shell` Modules
- `command`: Executes commands directly without passing through a shell (does not support pipes `|`, redirects `>`, or environment variables).
- `shell`: Executes commands through `/bin/sh`, enabling pipes, wildcards, and environment variables.

```bash
# Check uptime on all web servers using command module
ansible webservers -m command -a "uptime" -i inventory.ini

# Check disk space using pipes with shell module
ansible webservers -m shell -a "df -h | grep /dev/root" -i inventory.ini
```

### 3. `apt` / `yum` Modules (Package Management)
Installs or removes software packages with idempotency:
```bash
# Install curl package on all production nodes
ansible production -b -m apt -a "name=curl state=present update_cache=yes" -i inventory.ini

# Remove package
ansible webservers -b -m apt -a "name=apache2 state=absent" -i inventory.ini
```
*Note: `-b` or `--become` runs the task with elevated `sudo` privileges.*

### 4. `copy` Module (File Distribution)
Transfers files from Control Node to managed hosts:
```bash
ansible webservers -m copy -a "src=/etc/issue dest=/tmp/server_banner mode='0644'" -i inventory.ini
```

### 5. `service` / `systemd` Modules (Daemon Management)
Starts, stops, restarts, or enables services:
```bash
# Start and enable Nginx service
ansible webservers -b -m service -a "name=nginx state=started enabled=yes" -i inventory.ini

# Restart service
ansible webservers -b -m service -a "name=nginx state=restarted" -i inventory.ini
```

### 6. `user` and `group` Modules (User Management)
```bash
# Create a user with secondary groups and bash shell
ansible all -b -m user -a "name=devopsuser group=sudo shell=/bin/bash state=present" -i inventory.ini
```

### 7. `setup` Module (Gathers Facts)
Collects system hardware and environment facts:
```bash
# View IP addresses across all nodes
ansible all -m setup -a "filter=ansible_default_ipv4" -i inventory.ini
```

---

## 6. Summary Check

- [x] Build structured INI and YAML inventory files.
- [x] Define host variables, groups, and children metagroups.
- [x] Verify inventory structure using `ansible-inventory --graph`.
- [x] Execute ad-hoc commands using `ping`, `command`, `shell`, `apt`, `copy`, and `service`.
- [x] Use `-b` (`--become`) for privileged root task execution.
