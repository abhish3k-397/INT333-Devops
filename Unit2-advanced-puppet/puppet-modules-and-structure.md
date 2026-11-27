# Puppet Modules and Structure

This guide provides step-by-step instructions for understanding, organizing, and developing **Puppet Modules**, managing modules from the **Puppet Forge**, and building custom reusable infrastructure modules.

---

## 1. What is a Puppet Module?

A **Puppet Module** is a self-contained, portable, and reusable bundle of manifests, templates, static files, custom facts, and tests. Modules are the standard packaging format for distributing Puppet automation code across systems.

### Module Search Path:
Puppet searches for modules in the directories defined by `basemodulepath` or environment `modulepath`:
```bash
puppet config print modulepath
# Typical output:
# /etc/puppetlabs/code/environments/production/modules:/etc/puppetlabs/code/modules:/opt/puppetlabs/puppet/modules
```

---

## 2. Standard Anatomy of a Puppet Module

Every standard Puppet module follows a strict folder structure:

```text
apache/                        # Module root directory (matches module name)
├── manifests/                 # All Puppet code (.pp) lives here
│   ├── init.pp                # Defines the main 'apache' class
│   ├── install.pp             # Package installation logic
│   ├── config.pp              # Configuration file management
│   ├── service.pp             # Service enforcement
│   └── vhost.pp               # Defined type: apache::vhost
├── files/                     # Static served files (puppet:///modules/apache/...)
│   └── test.html
├── templates/                 # Dynamic templates
│   ├── httpd.conf.erb         # ERB template
│   └── vhost.conf.epp         # EPP template
├── lib/                       # Custom Ruby plugins
│   ├── facter/                # Custom fact definitions
│   └── puppet/functions/      # Custom 4.x functions
├── data/                      # Module Hiera data
│   └── common.yaml
├── examples/                  # Usage tests & sample declarations
│   └── init.pp
└── metadata.json              # Module metadata, author, version, dependencies
```

### Class-to-File Naming Conventions:
Puppet maps class names directly to file paths under `manifests/`:
- `apache` -> `manifests/init.pp`
- `apache::install` -> `manifests/install.pp`
- `apache::service` -> `manifests/service.pp`
- `apache::ssl::cert` -> `manifests/ssl/cert.pp`

---

## 3. Working with Puppet Forge

Puppet Forge (forge.puppet.com) contains thousands of verified open-source modules.

### 1. Searching the Forge:
```bash
puppet module search apache
puppet module search mysql
```

### 2. Installing a Module:
```bash
# Install the official Puppetlabs Apache module
sudo puppet module install puppetlabs-apache

# Install a specific version
sudo puppet module install puppetlabs-apt --version 9.0.0
```

### 3. Listing Installed Modules:
```bash
sudo puppet module list
```

### 4. Upgrading and Uninstalling Modules:
```bash
# Upgrade
sudo puppet module upgrade puppetlabs-apache

# Uninstall
sudo puppet module uninstall puppetlabs-apache
```

---

## 4. Step-by-Step: Creating a Custom Web Server Module

We will create a custom module named `my_webserver` that installs, configures, and manages Nginx.

### Step 1: Create Module Directory Hierarchy
```bash
mkdir -p /tmp/my_webserver/{manifests,files,templates,examples}
cd /tmp/my_webserver
```

### Step 2: Create `metadata.json`
```json
{
  "name": "devops-my_webserver",
  "version": "1.0.0",
  "author": "INT333 DevOps Team",
  "summary": "Nginx web server automated deployment module",
  "license": "Apache-2.0",
  "source": "https://github.com/example/my_webserver",
  "dependencies": []
}
```

### Step 3: Create `manifests/install.pp`
```puppet
class my_webserver::install {
  package { 'nginx':
    ensure => installed,
  }
}
```

### Step 4: Create `manifests/config.pp`
```puppet
class my_webserver::config (
  Integer $port     = $my_webserver::port,
  String  $doc_root = $my_webserver::doc_root,
) {
  file { $doc_root:
    ensure => directory,
    owner  => 'www-data',
    group  => 'www-data',
    mode   => '0755',
  }

  file { "${doc_root}/index.html":
    ensure  => file,
    content => "<h1>Welcome to INT333 Web Cluster</h1><p>Served by host: ${facts['networking']['fqdn']}</p>\n",
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
  }
}
```

### Step 5: Create `manifests/service.pp`
```puppet
class my_webserver::service {
  service { 'nginx':
    ensure     => running,
    enable     => true,
    hasrestart => true,
    hasstatus  => true,
  }
}
```

### Step 6: Create Main Class `manifests/init.pp`
Follow the standard **composition pattern**:
```puppet
class my_webserver (
  Integer $port     = 80,
  String  $doc_root = '/var/www/myweb',
) {
  # Anchor ordering of component classes
  contain my_webserver::install
  contain my_webserver::config
  contain my_webserver::service

  Class['my_webserver::install']
  -> Class['my_webserver::config']
  ~> Class['my_webserver::service']
}
```

### Step 7: Create Test Harness `examples/init.pp`
```puppet
include my_webserver
```

---

## 5. Testing the Custom Module Locally

Test the module directly using `puppet apply` with `--modulepath`:

```bash
# Validate syntax of all manifests in the module
puppet parser validate /tmp/my_webserver/manifests/*.pp

# Dry run test
sudo puppet apply --modulepath=/tmp --noop /tmp/my_webserver/examples/init.pp

# Enforce and verify
sudo puppet apply --modulepath=/tmp /tmp/my_webserver/examples/init.pp

# Test website
curl http://localhost
```

---

## 6. Summary Check

- [x] Identify standard module directories (`manifests`, `files`, `templates`, `lib`).
- [x] Search, install, list, and upgrade modules from Puppet Forge.
- [x] Follow class-to-file path mapping convention (`module::subclass` -> `manifests/subclass.pp`).
- [x] Implement the `install -> config ~> service` modular pattern.
