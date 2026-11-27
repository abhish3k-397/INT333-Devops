# Nagios Web Interface and Application Deployment

This guide covers operational usage of the **Nagios Built-in Web Interface** (managing hosts, scheduling downtimes, comments, acknowledging problems), and deploying a simple web application to be monitored end-to-end.

---

## 1. Exploring the Nagios Web Interface

When you log in to `http://<server-ip>/nagios`:

```
+-----------------------------------------------------------------------------------+
| NAGIOS CORE WEB CONSOLE                                                           |
|                                                                                   |
|  [ General ]         [ TACTICAL MONITORING OVERVIEW ]                             |
|  - Home              Network Outages: 0                                           |
|  - Tactical Overview                                                              |
|                      Hosts:                                                       |
|  [ Current Status ]  [ Up: 5 ]   [ Down: 0 ]   [ Unreachable: 0 ]                 |
|  - Hosts                                                                          |
|  - Services          Services:                                                    |
|  - Host Groups       [ OK: 22 ]  [ Warning: 1 ]  [ Critical: 0 ]  [ Unknown: 0 ]  |
|                                                                                   |
|  [ System ]          [ RECENT ALERTS ]                                            |
|  - Comments          - 14:02 webserver1 HTTP WARNING: 404 Not Found               |
|  - Downtime          - 13:45 webserver1 PING OK: 0.04ms                           |
|  - Process Info                                                                   |
+-----------------------------------------------------------------------------------+
```

### Key Navigation Views:
1. **Tactical Overview**: High-level executive snapshot of overall infrastructure health.
2. **Hosts**: Lists all registered host machines and their current state (UP / DOWN / UNREACHABLE).
3. **Services**: Detailed status of all individual service probes (OK, WARNING, CRITICAL, UNKNOWN).
4. **Map (Status Map)**: Graphical network topology map illustrating parent-child dependencies.
5. **Notifications**: Audit log of all sent email and SMS alerts.

---

## 2. Managing Operational Incidents via Web Interface

When a service or host triggers an alert, administrators perform four primary management actions:

### 1. Acknowledging a Problem
Acknowledging an alert stops repeat notifications while an engineer investigates:
1. Click on the affected **Service** or **Host**.
2. Under "Service Commands" on the right panel, click **Acknowledge this service problem**.
3. Enter a comment (e.g., *"Investigating database disk usage - Kalki"*).
4. Click **Commit**. The status changes to include an acknowledgment icon `[ACK]`.

### 2. Scheduling Scheduled Downtime
During planned server upgrades, reboots, or maintenance windows, schedule downtime to suppress alert notifications:
1. Navigate to the host or service details page.
2. Click **Schedule downtime for this host/service**.
3. Select start time and end time (e.g., today from 22:00 to 23:00).
4. Check **Flexible** (if downtime duration is fixed but start varies) or leave **Fixed**.
5. Click **Commit**.

### 3. Adding Comments
Attach persistent documentation to a host or service:
1. Click **Add a new host comment**.
2. Enter text (e.g., *"Migration to AWS scheduled for next quarter"*).
3. Comments are visible under the **Comments** side menu.

### 4. Forcing an Immediate Check
To verify a bug fix without waiting for the next check interval:
1. Open the service page.
2. Click **Re-schedule the next check of this service**.
3. Select the checkbox **Force Execution (Active)**.
4. Click **Commit**. Nagios runs the plugin immediately.

---

## 3. Deploying a Simple Web Application to Monitor

We will deploy a sample Python Flask Web Application with a dedicated `/health` endpoint to monitor with Nagios.

### Step 1: Install Python and Flask on Target Server
```bash
sudo apt update
sudo apt install -y python3 python3-pip python3-flask
```

### Step 2: Create Web Application Code
Create `/opt/devops_app/app.py`:

```bash
sudo mkdir -p /opt/devops_app
sudo tee /opt/devops_app/app.py << 'EOF'
from flask import Flask, jsonify
import psutil

app = Flask(__name__)

@app.route('/')
def home():
    return "<h1>INT333 DevOps Sample App</h1><p>Status: Healthy</p>", 200

@app.route('/health')
def health():
    cpu_percent = psutil.cpu_percent()
    ram_percent = psutil.virtual_memory().percent
    
    if ram_percent > 90.0:
        return jsonify({"status": "CRITICAL", "reason": "RAM over 90%"}), 500
    
    return jsonify({
        "status": "UP",
        "cpu_usage": cpu_percent,
        "ram_usage": ram_percent
    }), 200

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
EOF
```

Install psutil:
```bash
sudo pip3 install psutil || sudo apt install -y python3-psutil
```

### Step 3: Create Systemd Service for the Application
Create `/etc/systemd/system/devops_app.service`:

```bash
sudo tee /etc/systemd/system/devops_app.service << 'EOF'
[Unit]
Description=INT333 DevOps Sample Web Application
After=network.target

[Service]
User=www-data
WorkingDirectory=/opt/devops_app
ExecStart=/usr/bin/python3 /opt/devops_app/app.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF
```

Start and enable the service:
```bash
sudo chown -R www-data:www-data /opt/devops_app
sudo systemctl daemon-reload
sudo systemctl enable --now devops_app
```

Verify application response:
```bash
curl -i http://localhost:5000/
curl -i http://localhost:5000/health
```

---

## 4. Configuring Nagios to Monitor the Deployed Application

On your **Nagios Server**, configure checks for this new application:

```text
# /usr/local/nagios/etc/objects/devops_app.cfg

# Check Web App Port 5000
define service {
    use                     generic-service
    host_name               localhost
    service_description     DevOps App HTTP Port
    check_command           check_http!-p 5000
}

# Check Application Health Endpoint
define service {
    use                     generic-service
    host_name               localhost
    service_description     DevOps App Health API
    check_command           check_http!-p 5000 -u /health -e 200 -s '"status": "UP"'
}
```

Validate and reload Nagios:
```bash
sudo /usr/local/nagios/bin/nagios -v /usr/local/nagios/etc/nagios.cfg
sudo systemctl restart nagios
```

Open the web interface at `http://<ip>/nagios`, navigate to **Services**, and verify that **DevOps App Health API** is reporting **OK** with response time metrics.

---

## 5. Summary Check

- [x] Navigate Nagios Web UI (Tactical Overview, Services, Hosts).
- [x] Acknowledge alerts and schedule planned maintenance downtimes.
- [x] Deploy a production-like Python web service with a `/health` endpoint.
- [x] Configure Nagios to monitor HTTP response code (`200 OK`) and body strings (`"status": "UP"`).
