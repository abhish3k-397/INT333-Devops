# Nagios Configuration and Web Server Monitoring

This guide explains how to configure **Nagios Core**, structure configuration files, monitor local and remote **Web Servers (HTTP/HTTPS)**, track system resources (Disk, CPU, Processes), and use **NRPE** for remote agent monitoring.

---

## 1. Nagios Configuration Hierarchy

The main configuration file is `/usr/local/nagios/etc/nagios.cfg`. It references object definitions stored in `/usr/local/nagios/etc/objects/`:

```
/usr/local/nagios/etc/
├── nagios.cfg              # Main configuration file (paths, intervals, log settings)
├── resource.cfg            # Sensitive macro definitions (e.g. $USER1$=/usr/local/nagios/libexec)
├── htpasswd.users          # Web dashboard user credentials
└── objects/
    ├── commands.cfg        # CLI command templates using plugins
    ├── contacts.cfg        # Alert recipient details (emails, phone numbers)
    ├── timeperiods.cfg     # Valid monitoring windows (24x7, workhours)
    ├── templates.cfg       # Base reusable object templates (generic-host, generic-service)
    ├── localhost.cfg       # Monitoring definitions for the local Nagios server
    └── servers.cfg         # Custom definitions for remote target servers
```

---

## 2. Core Object Definitions

### 1. Defining a Host (`host`):
```text
define host {
    use                     linux-server        ; Inherit default values from template
    host_name               web-prod-01         ; Unique identifier
    alias                   Production Nginx    ; Human-readable description
    address                 192.168.1.150       ; IP Address or DNS name
    max_check_attempts      3                   ; Consecutive checks before HARD state
    check_period            24x7                ; Time period to monitor
    notification_interval   60                  ; Re-notify every 60 minutes if down
    notification_period     24x7                ; When to send notifications
}
```

### 2. Defining a Service (`service`):
```text
define service {
    use                     generic-service
    host_name               web-prod-01
    service_description     HTTP Service
    check_command           check_http!-p 80 -u /health -e 200
    check_interval          5                   ; Check every 5 minutes in normal OK state
    retry_interval          1                   ; Retry every 1 minute in SOFT state
    max_check_attempts      3
    notification_interval   30
    contact_groups          admins
}
```

### 3. Defining Commands in `commands.cfg`:
```text
define command {
    command_name    check_http
    command_line    $USER1$/check_http -H $HOSTADDRESS$ $ARG1$
}
```

---

## 3. Step-by-Step: Configuring Web Server Monitoring

Let's monitor an Apache or Nginx Web Server on a target node (`192.168.1.150`).

### Step 1: Create a Dedicated Servers File
Create `/usr/local/nagios/etc/objects/webservers.cfg`:

```bash
sudo nano /usr/local/nagios/etc/objects/webservers.cfg
```

Add the following complete configuration block:

```text
# Host Definition
define host {
    use                     linux-server
    host_name               webserver1
    alias                   Primary Web Server
    address                 192.168.1.150
    contact_groups          admins
}

# 1. Ping / Host Availability Check
define service {
    use                     generic-service
    host_name               webserver1
    service_description     PING
    check_command           check_ping!100.0,20%!500.0,60%
}

# 2. HTTP Port 80 Check
define service {
    use                     generic-service
    host_name               webserver1
    service_description     HTTP Web Port
    check_command           check_http!-p 80
}

# 3. HTTP URL Response & String Check
define service {
    use                     generic-service
    host_name               webserver1
    service_description     HTTP Health API
    check_command           check_http!-p 80 -u /index.html -s "Welcome"
}

# 4. HTTPS & SSL Certificate Expiry Check
define service {
    use                     generic-service
    host_name               webserver1
    service_description     HTTPS SSL Certificate
    check_command           check_http!-S --sni -p 443 -C 30,14
}

# 5. SSH Port 22 Check
define service {
    use                     generic-service
    host_name               webserver1
    service_description     SSH Port
    check_command           check_ssh
}
```

*Explanation of flags*:
- `-p 80`: Port number.
- `-u /index.html`: URL path to request.
- `-s "Welcome"`: Expects the string "Welcome" in response body.
- `-S --sni`: Connect via SSL/TLS.
- `-C 30,14`: Warn if SSL cert expires in 30 days; critical if 14 days.

### Step 2: Register File in `nagios.cfg`
Edit `/usr/local/nagios/etc/nagios.cfg`:
```bash
sudo nano /usr/local/nagios/etc/nagios.cfg
```
Add:
```text
cfg_file=/usr/local/nagios/etc/objects/webservers.cfg
```

### Step 3: Validate and Reload
```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

---

## 4. Monitoring Remote Host Metrics with NRPE

While `check_http` and `check_ping` run across the network, internal server metrics (RAM, root disk space, local processes) require **Nagios Remote Plugin Executor (NRPE)**.

```
[ Nagios Server ]                                 [ Remote Target Node ]
      |                                                     |
  check_nrpe ---------------- TCP Port 5666 ------------->  nrpe daemon
                                                            |-- executes check_disk
                                                            |-- executes check_load
                                                            |-- executes check_procs
  Receives Result <---------------------------------------- Sends Exit Code & Text
```

### 1. Install NRPE on the Target Machine (`192.168.1.150`):
```bash
sudo apt update
sudo apt install -y nagios-nrpe-server nagios-plugins
```

Configure `/etc/nagios/nrpe.cfg` to allow the Nagios Server IP:
```text
allowed_hosts=127.0.0.1,::1,192.168.1.100
```
Restart NRPE:
```bash
sudo systemctl restart nagios-nrpe-server
```

### 2. Query NRPE from the Nagios Server:
```bash
/usr/local/nagios/libexec/check_nrpe -H 192.168.1.150 -c check_disk
```
*Output*:
```text
DISK OK - free space: / 38240 MB (72% inode=89%);| /=14240MB;45000;50000;0;56240
```

---

## 5. Summary Check

- [x] Understand `nagios.cfg` and object hierarchy.
- [x] Configure `host` and `service` declarations.
- [x] Implement HTTP status, content, and SSL certificate expiration checks with `check_http`.
- [x] Set up NRPE for internal host metrics monitoring.
- [x] Verify configuration syntax using `nagios -v`.
