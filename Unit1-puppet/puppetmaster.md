# Setting Up Puppet Server (Puppet Master) on Debian/Ubuntu

This guide provides step-by-step instructions for installing, configuring, and running **Puppet Server** (formerly Puppet Master) on Debian-based Linux distributions (Ubuntu / Debian).

---

## Prerequisites

1. **System Requirements**:
   - Minimum 2 GB RAM (4 GB recommended).
   - At least 2 CPU cores.
   - Debian 11/12 or Ubuntu 20.04/22.04/24.04 LTS.
   - Root or `sudo` privileges.

2. **Network & Hostname Configuration**:
   Puppet requires proper DNS or static `/etc/hosts` mapping between the Master and Agent nodes.

   - Set the system hostname:
     ```bash
     sudo hostnamectl set-hostname puppetmaster.example.com
     ```
   - Update `/etc/hosts` file on the Puppet Server:
     ```bash
     sudo nano /etc/hosts
     ```
     Add your server IP and hostname mapping:
     ```text
     192.168.1.100  puppetmaster.example.com puppetmaster puppet
     ```

---

## Step 1: Update System Packages

Ensure your system package index is up to date:

```bash
sudo apt update && sudo apt upgrade -y
```

Install prerequisite utilities:

```bash
sudo apt install -y wget curl gnupg apt-transport-https ca-certificates
```

---

## Step 2: Add Puppet Official Repository

Puppet Server is packaged in official Puppet Labs repositories.

1. Download the Puppet release repository package for Debian/Ubuntu (Puppet 7/8):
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

2. Update apt package index to include Puppet repositories:
   ```bash
   sudo apt update
   ```

---

## Step 3: Install Puppet Server

Install the `puppetserver` package:

```bash
sudo apt install -y puppetserver
```

---

## Step 4: Configure Memory Allocation (Optional / Recommended)

By default, Puppet Server requests **2 GB** of Java Heap memory (`-Xms2g -Xmx2g`). On systems with limited memory, adjust the allocation to 1 GB:

1. Open the Puppet Server configuration file:
   ```bash
   sudo nano /etc/default/puppetserver
   ```
2. Find line:
   ```bash
   JAVA_ARGS="-Xms2g -Xmx2g -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
   ```
3. Change `-Xms2g -Xmx2g` to `-Xms1g -Xmx1g` (or desired memory):
   ```bash
   JAVA_ARGS="-Xms1g -Xmx1g -Djruby.logger.class=com.puppetlabs.jruby_utils.jruby.Slf4jLogger"
   ```
4. Save and close the file (`Ctrl+O`, `Enter`, `Ctrl+X`).

---

## Step 5: Configure Environment & PATH

Puppet binaries are installed in `/opt/puppetlabs/bin/`. Add this directory to your system `PATH`:

```bash
export PATH=$PATH:/opt/puppetlabs/bin
echo 'export PATH=$PATH:/opt/puppetlabs/bin' >> ~/.bashrc
source ~/.bashrc
```

Verify Puppet command availability:

```bash
puppet --version
```

---

## Step 6: Start and Enable Puppet Server Service

1. Start the `puppetserver` service:
   ```bash
   sudo systemctl start puppetserver
   ```

2. Enable `puppetserver` to start automatically on system boot:
   ```bash
   sudo systemctl enable puppetserver
   ```

3. Check service status:
   ```bash
   sudo systemctl status puppetserver
   ```

---

## Step 7: Configure Firewall Rules

Puppet Server communicates over TCP port **8140**. Allow traffic on this port if Uncomplicated Firewall (UFW) is active:

```bash
sudo ufw allow 8140/tcp
sudo ufw reload
```

---

## Summary Check

To confirm setup:
- Puppet Server service is **active (running)**.
- Port **8140** is open and listening (`sudo netstat -tlpn | grep 8140` or `sudo ss -tulpn | grep 8140`).
- PATH is updated for `/opt/puppetlabs/bin`.
