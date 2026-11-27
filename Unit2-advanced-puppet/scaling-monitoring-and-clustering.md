# Scaling Puppet, Monitoring Web Servers, and Clustering

This guide covers architectural strategies for **Scaling Puppet Environments**, deploying **Compile Masters** behind **Load Balancers**, **Monitoring Web Servers** managed by Puppet, and extending Puppet using **Custom Facts**.

---

## 1. Challenges with Scaling Single Puppet Master

A single Puppet Server handling catalog compilation for hundreds or thousands of agents encounters:
- **JVM Memory and CPU Exhaustion**: Catalog compilation is CPU- and memory-intensive (graph resolution, templates, AST parsing).
- **Network Bottlenecks**: Hundreds of agents checking in concurrently every 30 minutes cause concurrency spikes.
- **Single Point of Failure (SPOF)**: If the Puppet Master goes down, configuration drift enforcement stops.

---

## 2. Multi-Master Scaled Architecture

To scale beyond 500+ nodes, separate the **Certificate Authority (CA)** from the **Compile Masters**:

```
                              [ Incoming Agents ]
                                       |
                   +-------------------+-------------------+
                   |   Load Balancer (HAProxy / Nginx)     |
                   |       (TCP Passthrough Port 8140)     |
                   +-------------------+-------------------+
                                       |
                    +------------------+------------------+
                    |                                     |
         +--------------------+                +--------------------+
         |  Compile Master 1  |                |  Compile Master 2  |
         | (Catalog Compiler) |                | (Catalog Compiler) |
         +--------------------+                +--------------------+
                    |                                     |
                    +------------------+------------------+
                                       |
                        +------------------------------+
                        | Dedicated Primary Puppet CA  |
                        |      (Certificates Only)     |
                        +------------------------------+
```

### Architecture Components:
1. **Primary Master (CA)**: Handles all SSL Certificate Signing Requests (`puppetserver ca sign`).
2. **Compile Masters**: Stateless nodes running Puppet Server that only compile catalogs and evaluate manifests. They proxy all CA traffic back to the Primary CA.
3. **Load Balancer (HAProxy / Nginx)**: Distributes agent HTTPS requests (Port 8140) across Compile Masters using Least Connections or Round Robin.

---

## 3. Configuring Compile Master to Proxy CA Traffic

On each **Compile Master**, edit `/etc/puppetlabs/puppet/puppet.conf`:

```ini
[main]
server = puppet-lb.example.com
ca_server = puppet-ca.example.com

[master]
# Disable CA service on compile master
ca = false
```

And in `/etc/puppetlabs/puppetserver/bootstrap.cfg`:
```bash
# Comment out the CA service
# puppetlabs.services.ca.certificate-authority-service/certificate-authority-service
puppetlabs.services.ca.certificate-authority-disabled-service/certificate-authority-disabled-service
```

---

## 4. Configuring HAProxy Load Balancer for Puppet

Install and configure HAProxy to balance TCP traffic across Compile Masters:

```bash
sudo apt install -y haproxy
```

Add configuration to `/etc/haproxy/haproxy.cfg`:

```haproxy
frontend puppet_front
    bind *:8140
    mode tcp
    option tcplog
    default_backend puppet_back

backend puppet_back
    mode tcp
    balance roundrobin
    option ssl-hello-chk
    server compile-master1 192.168.1.110:8140 check inter 2000 rise 2 fall 3
    server compile-master2 192.168.1.111:8140 check inter 2000 rise 2 fall 3
```

Restart HAProxy:
```bash
sudo systemctl restart haproxy
```

---

## 5. Monitoring Web Servers with Puppet

Puppet can automate the installation and configuration of monitoring hooks on web servers (e.g., configuring Nginx status stubs or Apache `mod_status` to report health metrics).

### Example: Deploying Nginx with Health Endpoint Manifest:
```puppet
# /etc/puppetlabs/code/environments/production/manifests/monitored_web.pp

package { 'nginx':
  ensure => installed,
}

# Deploy status monitoring endpoint for Nagios/Prometheus scraping
file { '/etc/nginx/conf.d/status.conf':
  ensure  => file,
  content => @(EOF),
    server {
        listen 127.0.0.1:8088;
        location /nginx_status {
            stub_status on;
            access_log off;
            allow 127.0.0.1;
            deny all;
        }
    }
    EOF
  notify  => Service['nginx'],
  require => Package['nginx'],
}

service { 'nginx':
  ensure => running,
  enable => true,
}
```

Test monitoring endpoint:
```bash
curl http://127.0.0.1:8088/nginx_status
```
*Output*:
```text
Active connections: 1 
server accepts handled requests
 1 1 1 
Reading: 0 Writing: 1 Waiting: 0 
```

---

## 6. Extending Puppet: Custom Facts

Custom facts allow administrators to collect site-specific attributes from managed servers.

### Method 1: External Facts (Executable / Plain Text)
Drop an executable script or structured file into `/etc/puppetlabs/facter/facts.d/`:

```bash
sudo mkdir -p /etc/puppetlabs/facter/facts.d
```

Create a script `/etc/puppetlabs/facter/facts.d/datacenter.sh`:
```bash
cat << 'EOF' | sudo tee /etc/puppetlabs/facter/facts.d/datacenter.sh
#!/bin/bash
echo "datacenter=dc_north_virginia"
echo "rack_id=rack_12"
EOF

sudo chmod +x /etc/puppetlabs/facter/facts.d/datacenter.sh
```

Query the new custom fact:
```bash
facter datacenter
facter rack_id
```

### Method 2: Custom Ruby Facts in Modules
Inside a module's `lib/facter/` directory, create `web_server_type.rb`:

```ruby
# lib/facter/web_server_type.rb
Facter.add(:web_server_installed) do
  setcode do
    if Facter::Core::Execution.which('nginx')
      'nginx'
    elsif Facter::Core::Execution.which('apache2') || Facter::Core::Execution.which('httpd')
      'apache'
    else
      'none'
    end
  end
end
```

---

## 7. Summary Check

- [x] Understand scaling bottlenecks of single Master setups.
- [x] Configure Compile Masters with disabled CA to proxy to Primary CA.
- [x] Set up HAProxy load balancing for TCP Port 8140.
- [x] Deploy health and status monitoring endpoints using Puppet manifests.
- [x] Implement external and Ruby-based custom facts.
