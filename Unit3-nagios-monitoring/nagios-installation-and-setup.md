# Installing and Configuring Nagios Core

This guide provides step-by-step instructions for installing and configuring **Nagios Core** and **Nagios Plugins** on Debian/Ubuntu and RHEL/CentOS systems, using both package managers and compiling from source code.

---

## Prerequisites

- Debian 11/12, Ubuntu 20.04/22.04/24.04 LTS, or CentOS/RHEL 8/9.
- Minimum 1 GB RAM, 10 GB disk space.
- Root or `sudo` privileges.
- Network access to download source archives and system packages.

---

## Method A: Compiling and Installing Nagios Core from Source (Recommended)

Compiling from source provides the latest release, full modular control, and standard directory paths (`/usr/local/nagios`).

### Step 1: Install Build Dependencies & Web Server
```bash
sudo apt update
sudo apt install -y autoconf gcc libc6 make pkg-config libgd-dev libmcrypt-dev \
  libssl-dev apache2 apache2-utils php libapache2-mod-php unzip wget bc gawk dc
```

### Step 2: Download Nagios Core Source Archive
```bash
cd /tmp
wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.14.tar.gz
tar xzf nagioscore.tar.gz
cd nagioscore-nagios-4.4.14/
```

### Step 3: Compile and Build Nagios
```bash
./configure --with-httpd-conf=/etc/apache2/sites-enabled
make all
```

### Step 4: Create Users, Groups, and Install Binaries
```bash
# 1. Create nagios user and group
sudo make install-groups-users
sudo usermod -a -G nagios www-data

# 2. Install main binaries and CGIs
sudo make install

# 3. Install systemd init script service
sudo make install-daemoninit

# 4. Install external command mode directory permissions
sudo make install-commandmode

# 5. Install sample configuration files
sudo make install-config
```

### Step 5: Configure Apache Web Server for Nagios
```bash
# Install Apache web configuration file
sudo make install-webconf

# Enable Apache CGI and rewrite modules
sudo a2enmod cgi rewrite
```

### Step 6: Create Web Admin User (`nagiosadmin`)
Create the credentials used to log in to the web dashboard:
```bash
sudo htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```
*(Enter a secure password when prompted, e.g., `admin123`)*

Restart Apache to load the new virtual host configuration:
```bash
sudo systemctl restart apache2
```

---

## Method B: Installing Nagios Plugins

Nagios Core requires official plugins to perform checks.

### Step 1: Install Plugin Build Prerequisites
```bash
sudo apt install -y libnet-snmp-perl libssl-dev libpq-dev smbclient snmp \
  dnsutils fping build-essential
```

### Step 2: Download and Compile Nagios Plugins
```bash
cd /tmp
wget https://nagios-plugins.org/download/nagios-plugins-2.4.6.tar.gz
tar xzf nagios-plugins-2.4.6.tar.gz
cd nagios-plugins-2.4.6/

./configure --with-nagios-user=nagios --with-nagios-group=nagios
make
sudo make install
```

All standard plugins will now be installed in `/usr/local/nagios/libexec/`.

Verify plugin availability:
```bash
ls -la /usr/local/nagios/libexec/
/usr/local/nagios/libexec/check_disk --version
```

---

## Method C: Package Manager Installation (Fast Alternative)

If you prefer installing pre-packaged distributions using APT or YUM:

### On Debian/Ubuntu:
```bash
sudo apt update
sudo apt install -y nagios4 nagios-plugins-contrib nagios-nrpe-plugin
sudo htdigest /etc/nagios4/htdigest.users "Nagios Core" nagiosadmin
sudo systemctl restart apache2
sudo systemctl restart nagios4
```

### On RHEL/CentOS (with EPEL):
```bash
sudo dnf install -y epel-release
sudo dnf install -y nagios nagios-plugins-all httpd php
sudo htpasswd -c /etc/nagios/passwd nagiosadmin
sudo systemctl enable --now httpd nagios
```

---

## Step 7: Verify Configuration Syntax and Start Service

Always run the Nagios verification check (`-v`) before starting or restarting the service:

```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
```

**Expected Output**:
```text
Nagios Core 4.4.14
Copyright (c) 1999-present Nagios Core Development Team and Community Contributors
Website: https://www.nagios.org
...
Total Warnings: 0
Total Errors:   0

Things look okay - No serious problems were detected during the pre-flight check
```

Start and enable the systemd service:
```bash
sudo systemctl enable nagios
sudo systemctl start nagios
sudo systemctl status nagios
```

---

## Step 8: Accessing the Nagios Web Interface

1. Open a browser and navigate to:
   ```text
   http://<YOUR_SERVER_IP>/nagios
   ```
2. Log in with:
   - **Username**: `nagiosadmin`
   - **Password**: *(Password set in Step 6)*
3. You will see the **Nagios Tactical Monitoring Overview** with host and service status summaries.

---

## Summary Check

- [x] Dependencies and Apache modules (`cgi`, `rewrite`) installed.
- [x] Nagios Core compiled and installed to `/usr/local/nagios`.
- [x] `nagiosadmin` user configured in `htpasswd.users`.
- [x] Nagios Plugins built and installed in `/usr/local/nagios/libexec/`.
- [x] Pre-flight verification passed (`nagios -v`).
- [x] Web dashboard accessible at `http://<ip>/nagios`.
