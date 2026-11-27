# Managing Resources and Writing Puppet Manifests

This guide covers how to write declarative Puppet manifests, manage system resources using the Command Line Interface (CLI), interact with the Resource Abstraction Layer (RAL), and enforce resource dependency ordering.

---

## 1. Overview of Puppet Resources and Manifests

In Puppet:
- A **Resource** is the fundamental atomic modeling unit representing a system state (file, package, service, user).
- A **Manifest** is a plain text file ending in `.pp` containing Puppet code.
- The **Resource Abstraction Layer (RAL)** translates high-level declarations into OS-specific execution commands (`apt-get`, `useradd`, `systemctl`).

```
+-------------------------------------------------------------+
|               Resource Abstraction Layer (RAL)              |
+-------------------------------------------------------------+
                             |
             +---------------+---------------+
             |                               |
      [ Debian/Ubuntu ]               [ RedHat/CentOS ]
    package -> apt-get              package -> dnf/yum
    service -> systemd              service -> systemd
```

---

## 2. Inspecting and Managing Resources via Command Line

Puppet includes powerful command-line utilities to inspect live system state and run ad-hoc configurations.

### 1. `puppet describe`
Examines resource types, attributes, and documentation directly in the terminal:
```bash
# Get details on the package resource type
puppet describe package

# View short parameter summary
puppet describe package --short

# Check documentation for the service type
puppet describe service
```

### 2. `puppet resource`
Inspects existing system state or applies immediate changes without writing a manifest file:
```bash
# Query the live state of the SSH service
puppet resource service ssh

# Query a local user account
puppet resource user root

# Query all installed packages (Warning: lengthy output)
puppet resource package
```

### 3. Immediate Resource Modification via CLI
You can pass attribute values directly to `puppet resource` to enforce configuration immediately:
```bash
# Install curl package immediately
sudo puppet resource package curl ensure=installed

# Ensure nginx service is running and enabled
sudo puppet resource service nginx ensure=running enable=true
```

---

## 3. Core Resource Types and Syntax

### Resource Declaration Syntax:
```puppet
type { 'title':
  attribute => value,
  attribute => value,
}
```

### 1. The `package` Resource
Installs, upgrades, or removes software packages:
```puppet
package { 'nginx':
  ensure => installed, # Options: installed, absent, purged, '1.18.0-0ubuntu1'
}
```

### 2. The `file` Resource
Manages files, directories, symlinks, permissions, and contents:
```puppet
# Managing a file
file { '/var/www/html/index.html':
  ensure  => file,
  owner   => 'www-data',
  group   => 'www-data',
  mode    => '0644',
  content => "<h1>Managed by Puppet</h1>\n",
}

# Managing a directory
file { '/var/log/custom_app':
  ensure => directory,
  owner  => 'root',
  group  => 'root',
  mode   => '0755',
}

# Managing a symlink
file { '/usr/local/bin/myapp':
  ensure => link,
  target => '/opt/myapp/bin/myapp',
}
```

### 3. The `service` Resource
Controls system daemons and startup behaviors:
```puppet
service { 'nginx':
  ensure     => running, # Options: running, stopped
  enable     => true,    # Start at system boot
  hasrestart => true,
  hasstatus  => true,
}
```

### 4. The `user` and `group` Resources
```puppet
group { 'developers':
  ensure => present,
  gid    => 2001,
}

user { 'alice':
  ensure     => present,
  uid        => 2001,
  gid        => 'developers',
  shell      => '/bin/bash',
  home       => '/home/alice',
  managehome => true,
  require    => Group['developers'],
}
```

### 5. The `exec` Resource
Executes raw shell commands when no native Puppet resource fits (use with caution to maintain idempotency):
```puppet
exec { 'retrieve_sample_archive':
  command => '/usr/bin/wget -q https://example.com/data.tar.gz -O /tmp/data.tar.gz',
  creates => '/tmp/data.tar.gz', # Only runs if file does NOT exist (idempotent)
}
```

---

## 4. Resource Relationships and Metaparameters

Puppet manifests do not execute sequentially from top to bottom by default. Instead, Puppet compiles resources into a dependency graph. You control execution order using relationship metaparameters and ordering arrows.

### Metaparameters:
1. `before`: Resource A must be applied **before** Resource B.
2. `require`: Resource B **requires** Resource A to be applied first.
3. `notify`: Resource A applies first; if Resource A changed, it sends a refresh signal to Resource B.
4. `subscribe`: Resource B refreshes itself whenever Resource A changes.

### The Standard "Package-File-Service" Pattern:

```puppet
# 1. Install package
package { 'apache2':
  ensure => installed,
}

# 2. Configure file (triggers restart if changed)
file { '/etc/apache2/apache2.conf':
  ensure  => file,
  source  => 'puppet:///modules/apache/apache2.conf',
  owner   => 'root',
  group   => 'root',
  mode    => '0644',
  require => Package['apache2'], # Package must install first
  notify  => Service['apache2'], # If config changes, restart service
}

# 3. Manage service
service { 'apache2':
  ensure    => running,
  enable    => true,
  subscribe => File['etc/apache2/apache2.conf'],
}
```

### Chaining Arrows Syntax:
Alternatively, you can chain dependencies using `->` (ordering) and `~>` (ordering with notification):
```puppet
Package['apache2'] -> File['/etc/apache2/apache2.conf'] ~> Service['apache2']
```

---

## 5. Hands-on Lab: Writing and Applying a Complete Manifest

Create a complete web server manifest in `/tmp/lamp_stack.pp`:

```puppet
# Update repository cache
exec { 'apt-update':
  command => '/usr/bin/apt-get update',
  onlyif  => '/bin/bash -c "test $(find /var/lib/apt/periodic/update-success-stamp -mtime +1 2>/dev/null || echo 1)"',
}

# Install Nginx
package { 'nginx':
  ensure  => installed,
  require => Exec['apt-update'],
}

# Deploy custom index page
file { '/var/www/html/index.html':
  ensure  => file,
  content => "<html><body><h1>INT333 DevOps - Puppet Node: ${facts['networking']['fqdn']}</h1></body></html>\n",
  owner   => 'www-data',
  group   => 'www-data',
  mode    => '0644',
  require => Package['nginx'],
}

# Start and enable service
service { 'nginx':
  ensure    => running,
  enable    => true,
  subscribe => File['/var/www/html/index.html'],
}
```

### Validate and Apply:
```bash
# Step 1: Validate syntax
puppet parser validate /tmp/lamp_stack.pp

# Step 2: Test run with noop
sudo puppet apply --noop /tmp/lamp_stack.pp

# Step 3: Apply changes
sudo puppet apply /tmp/lamp_stack.pp

# Step 4: Verify web service
curl http://localhost
```

---

## 6. Summary Check

- [x] Query system state with `puppet resource <type> <name>`.
- [x] Read documentation via `puppet describe <type>`.
- [x] Declare `package`, `file`, and `service` resources properly.
- [x] Enforce dependencies using `require`, `notify`, `->`, and `~>`.
- [x] Compile and test manifests locally with `puppet apply`.
