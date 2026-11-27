# Installing and Configuring Ansible

This guide covers installing **Ansible** on Linux systems, setting up passwordless **SSH Key Authentication**, configuring `ansible.cfg`, and tuning connection performance.

---

## Prerequisites

- **Control Node**: Ubuntu 20.04/22.04/24.04 LTS, Debian 11/12, or RHEL/CentOS 8/9.
- **Managed Nodes**: Any Linux machine with OpenSSH server and Python 3 installed.
- Root or `sudo` access on all machines.

---

## Step 1: Installing Ansible on Control Node

### Method A: On Debian/Ubuntu Systems

```bash
# Update package lists
sudo apt update

# Install software-properties-common
sudo apt install -y software-properties-common

# Add official Ansible PPA for latest releases
sudo add-apt-repository --yes --update ppa:ansible/ansible

# Install Ansible
sudo apt install -y ansible
```

### Method B: On RHEL / CentOS / Rocky Linux Systems

```bash
# Enable EPEL repository
sudo dnf install -y epel-release

# Install Ansible
sudo dnf install -y ansible
```

### Method C: Via Python Pip (Distribution Agnostic)

```bash
sudo apt install -y python3-pip python3-venv
python3 -m pip install --user ansible
```

### Verify Ansible Installation:
```bash
ansible --version
```
*Expected Output*:
```text
ansible [core 2.16.x]
  config file = /etc/ansible/ansible.cfg
  configured module search path = ['~/.ansible/plugins/modules']
  ansible python module location = /usr/lib/python3/dist-packages/ansible
  executable location = /usr/bin/ansible
  python version = 3.10.x (default, ...)
```

---

## Step 2: Setting Up SSH Key-Based Authentication

Because Ansible connects via SSH without typing passwords manually during automated runs, set up SSH public key authentication:

### 1. Generate SSH Keypair on Control Node (if not present)
```bash
ssh-keygen -t ed25519 -C "ansible-control-node" -f ~/.ssh/id_ed25519 -N ""
```

### 2. Copy Public Key to Managed Nodes
Distribute the public key to each target host:
```bash
# Syntax: ssh-copy-id <user>@<target-ip>
ssh-copy-id ubuntu@192.168.1.101
ssh-copy-id ubuntu@192.168.1.102
```

### 3. Verify Passwordless SSH Connection
```bash
ssh ubuntu@192.168.1.101 "hostname"
```
If this logs in without prompting for a password, SSH authentication is properly configured!

---

## Step 3: Configuring `ansible.cfg`

Ansible searches for configuration files in the following order of precedence:
1. `$ANSIBLE_CONFIG` (environment variable)
2. `./ansible.cfg` (in current working directory - **Best Practice**)
3. `~/.ansible.cfg` (in user home directory)
4. `/etc/ansible/ansible.cfg` (system default)

### Creating a Project-Specific `ansible.cfg`
Create a dedicated project directory with a custom `ansible.cfg`:

```bash
mkdir -p ~/ansible-workspace
cd ~/ansible-workspace
```

Create `./ansible.cfg`:

```ini
[defaults]
# Default inventory path
inventory = ./inventory.ini

# Default remote user to connect as
remote_user = ubuntu

# Private key file location
private_key_file = ~/.ssh/id_ed25519

# Disable SSH Host Key Checking (prevents interactive yes/no prompts for new hosts)
host_key_checking = False

# Number of parallel processes to spawn when communicating with remote hosts
forks = 10

# Disable creation of retry files on playbook failure
retry_files_enabled = False

# Enable human-readable, colorized output with execution timers
stdout_callback = yaml
callbacks_enabled = timer, profile_tasks

[privilege_escalation]
# Automatically elevate privileges to sudo
become = True
become_method = sudo
become_user = root
become_ask_pass = False
```

---

## Step 4: Configuring Sudo Without Password on Managed Nodes

Ansible tasks requiring root permissions (`become: true`) require sudo access on the managed node:

On each managed node:
```bash
sudo visudo
```
Add the following line at the end:
```text
ubuntu ALL=(ALL) NOPASSWD:ALL
```

---

## Step 5: Testing Local Connectivity

Verify Ansible can execute locally using the `ping` module:

```bash
ansible localhost -m ping
```

*Expected Output*:
```json
localhost | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
```

---

## Summary Check

- [x] Ansible installed on Control Node (`ansible --version`).
- [x] Generated SSH key (`~/.ssh/id_ed25519`) and copied to target nodes with `ssh-copy-id`.
- [x] Created custom project-level `ansible.cfg`.
- [x] Set `host_key_checking = False` and configured passwordless `become: true`.
- [x] Verified local ping connectivity (`ansible localhost -m ping`).
