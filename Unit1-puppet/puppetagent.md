# Setting Up Puppet Agent on Debian/Ubuntu

This guide provides step-by-step instructions for installing, configuring, and enabling **Puppet Agent** on Debian-based Linux distributions (Ubuntu / Debian).

---

## Prerequisites

1. **System Requirements**:
   - Minimum 1 GB RAM.
   - Debian 11/12 or Ubuntu 20.04/22.04/24.04 LTS.
   - Root or `sudo` privileges.

2. **Network & Hostname Configuration**:
   The Agent node must be able to resolve the Puppet Server's hostname.

   - Set the agent system hostname:
     ```bash
     sudo hostnamectl set-hostname puppetagent1.example.com
     ```
   - Update `/etc/hosts` file on the Agent machine:
     ```bash
     sudo nano /etc/hosts
     ```
     Add Puppet Server IP and Puppet Agent IP entries:
     ```text
     192.168.1.100  puppetmaster.example.com puppetmaster puppet
     192.168.1.101  puppetagent1.example.com puppetagent1
     ```

3. **Verify Connectivity**:
   Test network connection to Puppet Server:
   ```bash
   ping -c 3 puppetmaster.example.com
   ```

---

## Step 1: Update System Packages

Ensure your system package index is up to date:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y wget curl gnupg ca-certificates
```

---

## Step 2: Add Puppet Official Repository

1. Download the Puppet release repository package matching your distribution version:
   - **For Ubuntu 22.04 LTS (Jammy)**:
     ```bash
     wget https://apt.puppet.com/puppet7-release-jammy.deb
     sudo dpkg -i puppet7-release-jammy.deb
     ```
   - **For Ubuntu 24.04 LTS (Noble)** / Puppet 8:
     ```bash
     wget https://apt.puppet.com/puppet8-release-noble.deb
     sudo dpkg -i puppet8-release-noble.deb
     ```
   - **For Debian 12 (Bookworm)**:
     ```bash
     wget https://apt.puppet.com/puppet7-release-bookworm.deb
     sudo dpkg -i puppet7-release-bookworm.deb
     ```

2. Update the package index:
   ```bash
   sudo apt update
   ```

---

## Step 3: Install Puppet Agent

Install the `puppet-agent` package:

```bash
sudo apt install -y puppet-agent
```

---

## Step 4: Configure PATH Environment Variable

Puppet executables are located in `/opt/puppetlabs/bin/`. Add this to your shell environment:

```bash
export PATH=$PATH:/opt/puppetlabs/bin
echo 'export PATH=$PATH:/opt/puppetlabs/bin' >> ~/.bashrc
source ~/.bashrc
```

Verify Puppet Agent installation:

```bash
puppet --version
```

---

## Step 5: Configure Puppet Agent Settings

Edit the Puppet configuration file to point to the Puppet Server:

1. Open `/etc/puppetlabs/puppet/puppet.conf`:
   ```bash
   sudo nano /etc/puppetlabs/puppet/puppet.conf
   ```

2. Add or modify the configuration under the `[main]` or `[agent]` section:
   ```ini
   [main]
   certname = puppetagent1.example.com
   server = puppetmaster.example.com
   runinterval = 30m
   ```

   *Explanation*:
   - `certname`: The unique identifier for this agent node.
   - `server`: Hostname of the Puppet Master server.
   - `runinterval`: Frequency at which the agent pulls configurations from the master (default is 30 minutes).

---

## Step 6: Start and Enable Puppet Agent Service

1. Start the Puppet Agent daemon:
   ```bash
   sudo systemctl start puppet
   ```

2. Enable the service to start automatically on system boot:
   ```bash
   sudo systemctl enable puppet
   ```

3. Check service status:
   ```bash
   sudo systemctl status puppet
   ```

---

## Summary Check

To confirm setup:
- Puppet Agent package installed and `/opt/puppetlabs/bin/puppet` is accessible.
- Configuration in `/etc/puppetlabs/puppet/puppet.conf` updated with correct `server` and `certname`.
- `puppet` service is **active (running)**.
