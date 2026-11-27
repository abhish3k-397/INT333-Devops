# Dynamic Configuration, Templates, and Facter

This guide explains how to make Puppet configurations dynamic using **Facter system facts**, **EPP (Embedded Puppet)** and **ERB (Embedded Ruby)** templates, and **Hiera** data separation.

---

## 1. Why Dynamic Configuration?

Hardcoding IP addresses, hostnames, core counts, or memory settings in manifests prevents code reuse across different servers. Dynamic configuration:
1. Automatically adjusts system parameters based on node hardware and operating system.
2. Generates configuration files (e.g., Apache virtual hosts, MySQL buffer pools, Nginx worker processes) matching the target host's exact physical specs.
3. Separates code (manifests) from site-specific data (passwords, IP subnets) using Hiera.

---

## 2. Utilizing System Facts with Facter

Facter extracts machine state before catalog compilation and injects them into the global `$facts` hash.

### Querying Facts from the Terminal:
```bash
# Query specific fact values
facter os.family
facter processors.count
facter networking.interfaces.eth0.ip
facter memory.system.total_bytes
```

### Using `$facts` inside Puppet Manifests:
Always access facts through the structured `$facts` hash rather than top-level global variables:

```puppet
if $facts['os']['family'] == 'Debian' {
  $apache_pkg = 'apache2'
  $apache_svc = 'apache2'
} elsif $facts['os']['family'] == 'RedHat' {
  $apache_pkg = 'httpd'
  $apache_svc = 'httpd'
} else {
  fail("Unsupported OS: ${facts['os']['family']}")
}

package { $apache_pkg:
  ensure => installed,
}
```

---

## 3. Dynamic Templates: EPP vs. ERB

Puppet supports two template engines:

| Feature | EPP (Embedded Puppet) | ERB (Embedded Ruby) |
| :--- | :--- | :--- |
| **Engine** | Native Puppet Language parser | Ruby evaluation engine |
| **Extension** | `.epp` | `.erb` |
| **Variable Access** | `$variable` or `$facts['name']` | `<%= @variable %>` or `<%= @facts['name'] %>` |
| **Function** | `epp('module/template.epp', { ... })` | `template('module/template.erb')` |
| **Security** | Safe; restricted to Puppet expressions | Executes arbitrary Ruby code |

---

## 4. Writing and Evaluating an EPP Template

Create an EPP template for Nginx configuration in `/tmp/nginx_vhost.epp`:

```puppet
<%- | Integer $listen_port,
      String  $server_name,
      String  $document_root,
      Array[String] $upstream_backends
| -%>
# Generated dynamically by Puppet for <%= $facts['networking']['fqdn'] %>
# Architecture: <%= $facts['os']['architecture'] %> | CPU Cores: <%= $facts['processors']['count'] %>

upstream backend_cluster {
<% $upstream_backends.each |$backend| { -%>
    server <%= $backend %>:8080 max_fails=3 fail_timeout=10s;
<% } -%>
}

server {
    listen <%= $listen_port %>;
    server_name <%= $server_name %>;
    root <%= $document_root %>;

    location / {
        proxy_pass http://backend_cluster;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Rendering the EPP Template in a Manifest:
```puppet
# /tmp/test_template.pp
$backends = ['192.168.1.10', '192.168.1.11', '192.168.1.12']

file { '/tmp/dynamic_site.conf':
  ensure  => file,
  content => epp('/tmp/nginx_vhost.epp', {
    'listen_port'        => 80,
    'server_name'        => 'cluster.internal.net',
    'document_root'      => '/var/www/cluster',
    'upstream_backends'  => $backends,
  }),
}
```

Test render:
```bash
puppet apply /tmp/test_template.pp
cat /tmp/dynamic_site.conf
```

---

## 5. Writing and Evaluating an ERB Template

Create an ERB template `/tmp/motd.erb`:

```erb
System Information Notice:
Hostname      : <%= @facts['networking']['hostname'] %>
IP Address    : <%= @facts['networking']['ip'] %>
Operating Sys : <%= @facts['os']['distro']['description'] %>
Kernel        : <%= @facts['kernelrelease'] %>
CPU Count     : <%= @facts['processors']['count'] %>
Total Memory  : <%= @facts['memory']['system']['total'] %>

Warning: Unauthorized access to this system is strictly forbidden!
```

### Rendering ERB in Manifest:
```puppet
file { '/tmp/motd_rendered':
  ensure  => file,
  content => template('/tmp/motd.erb'),
}
```

---

## 6. Introduction to Hiera (Data Separation)

**Hiera** is Puppet's built-in key-value lookup tool that separates configuration code from data.

### Hierarchy Structure (`hiera.yaml`):
```yaml
---
version: 5
defaults:
  datadir: "data"
  data_hash: "yaml_data"
hierarchy:
  - name: "Per-node data"
    path: "nodes/%{trusted.certname}.yaml"
  - name: "OS family data"
    path: "os/%{facts.os.family}.yaml"
  - name: "Common data"
    path: "common.yaml"
```

### Sample Data File (`data/common.yaml`):
```yaml
---
my_webserver::port: 8080
my_webserver::doc_root: "/var/www/html"
my_webserver::ssl_enabled: true
```

### Automatic Parameter Lookup (APL):
When class parameters match Hiera keys (`<class_name>::<parameter_name>`), Puppet automatically populates the parameter values during compilation without requiring explicit `lookup()` statements!

---

## 7. Summary Check

- [x] Access system metadata using `$facts['category']['key']`.
- [x] Distinguish between EPP (`.epp`) and ERB (`.erb`) syntax.
- [x] Pass parameters and iterate collections inside templates (`.each`).
- [x] Understand Hiera lookup order and automatic parameter lookup (APL).
