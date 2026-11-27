# Puppet Classes and Functions

This guide covers the design and implementation of **Puppet Classes**, **Parameterized Classes**, **Defined Resource Types**, built-in functions, and **Custom Functions** written using the modern Puppet 4.x/8.x Ruby API.

---

## 1. Introduction to Puppet Classes

A **Class** in Puppet is a named collection of related resources configured and evaluated as a single unit. Unlike Object-Oriented Programming (OOP) classes, Puppet classes are **singletons**: once declared in a catalog for a given node, they cannot be declared a second time with different settings.

### Basic Class Syntax
```puppet
class webserver {
  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure  => running,
    enable  => true,
    require => Package['apache2'],
  }
}
```

### Declaring a Class:
There are two ways to declare a class:
1. **`include` statement** (Idempotent, recommended):
   ```puppet
   include webserver
   # Calling include webserver multiple times across different manifests is completely safe
   ```
2. **Resource-style declaration** (Allows parameter overrides; raises error if declared more than once):
   ```puppet
   class { 'webserver': }
   ```

---

## 2. Parameterized Classes

Parameterized classes allow classes to receive arguments, making them reusable across environments (development, staging, production) with default fallback values.

```puppet
class nginx_server (
  String $package_name        = 'nginx',
  String $service_name        = 'nginx',
  Stdlib::Port $http_port     = 80,
  Boolean $enable_ssl         = false,
  String $web_root            = '/var/www/html',
) {

  package { $package_name:
    ensure => installed,
  }

  file { "${web_root}/index.html":
    ensure  => file,
    content => "Served on port ${http_port}. SSL: ${enable_ssl}\n",
    owner   => 'www-data',
    group   => 'www-data',
    mode    => '0644',
    require => Package[$package_name],
  }

  service { $service_name:
    ensure  => running,
    enable  => true,
    require => Package[$package_name],
  }
}
```

### Invoking Parameterized Classes:
```puppet
# Customizing parameters for production
class { 'nginx_server':
  http_port  => 8080,
  enable_ssl => true,
}
```

---

## 3. Defined Resource Types (Defined Types)

When you need **multiple instances** of a collection of resources (e.g., creating 5 virtual hosts or 10 database users), use a `define` instead of a `class`.

### Defining a Type (`define`):
```puppet
define web_vhost (
  Integer $port,
  String  $doc_root,
  String  $admin_email = 'admin@example.com',
) {
  # $title or $name contains the instance identifier passed to the defined type
  file { "/etc/nginx/sites-available/${title}.conf":
    ensure  => file,
    content => "server {\n  listen ${port};\n  root ${doc_root};\n  server_name ${title};\n}\n",
    notify  => Service['nginx'],
  }

  file { $doc_root:
    ensure => directory,
    owner  => 'www-data',
    group  => 'www-data',
    mode   => '0755',
  }
}
```

### Declaring Defined Types:
```puppet
web_vhost { 'app1.example.com':
  port     => 8081,
  doc_root => '/var/www/app1',
}

web_vhost { 'app2.example.com':
  port     => 8082,
  doc_root => '/var/www/app2',
}
```

---

## 4. Built-in Puppet Functions

Puppet provides standard functions used for transformations, lookups, and flow control:

| Function | Purpose | Example |
| :--- | :--- | :--- |
| `lookup()` | Queries Hiera data hierarchy | `$port = lookup('http_port', Integer, 'first', 80)` |
| `template()` | Evaluates ERB template | `$content = template('nginx/nginx.conf.erb')` |
| `epp()` | Evaluates EPP template | `$content = epp('nginx/nginx.conf.epp', { 'port' => 80 })` |
| `notice()` / `info()` | Logs output during compilation | `notice("Node ${facts['networking']['fqdn']} compiling")` |
| `fail()` | Halts compilation with fatal error | `if $::osfamily != 'Debian' { fail("Unsupported OS") }` |
| `split()` | Splits string by regex | `$tokens = split($facts['networking']['ip'], '\.')` |
| `join()` | Joins array into string | `$str = join(['a', 'b', 'c'], ',')` |
| `dig()` | Traverses nested hashes safely | `$dns = dig($facts, 'networking', 'dns')` |

---

## 5. Creating Custom Functions in Puppet

Custom functions extend Puppet logic using Ruby code. Modern Puppet (Puppet 4 and above) uses the `Puppet::Functions.create_function` API.

### File Location:
Custom functions reside inside a module's `lib/puppet/functions/<module_name>/` directory:
```text
mymodule/
└── lib/
    └── puppet/
        └── functions/
            └── mymodule/
                └── calculate_memory_limit.rb
```

### Writing the Custom Ruby Function:
Create `calculate_memory_limit.rb`:

```ruby
# lib/puppet/functions/mymodule/calculate_memory_limit.rb
Puppet::Functions.create_function(:'mymodule::calculate_memory_limit') do
  # Dispatcher defines argument types and maps to Ruby implementation method
  dispatch :calc_limit do
    param 'Integer', :percentage
    return_type 'Integer'
  end

  def calc_limit(percentage)
    # Access system facts inside function
    scope = closure_scope
    facts = scope['facts']
    
    total_mem_mb = facts.dig('memory', 'system', 'total_bytes') / (1024 * 1024)
    allocated_mb = (total_mem_mb * (percentage.to_f / 100.0)).to_i

    # Return safe minimum
    [allocated_mb, 256].max
  end
end
```

### Calling the Custom Function inside a Manifest:
```puppet
class java_app {
  # Calculate 40% of host RAM dynamically
  $heap_size_mb = mymodule::calculate_memory_limit(40)

  notice("Dynamically allocated Java heap size: ${heap_size_mb} MB")

  file { '/etc/default/java_app':
    ensure  => file,
    content => "JAVA_OPTS=\"-Xms${heap_size_mb}m -Xmx${heap_size_mb}m\"\n",
  }
}
```

---

## 6. Testing Classes and Functions Locally

Create a sandbox file `/tmp/test_class.pp`:

```puppet
class system_banner (
  String $motd_message = "Authorized personnel only!",
) {
  file { '/tmp/custom_motd':
    ensure  => file,
    content => "===========================================\n${motd_message}\nHost: ${facts['networking']['hostname']}\n===========================================\n",
  }
}

# Declare class
class { 'system_banner':
  motd_message => "Production Environment - Monitored by Puppet",
}
```

Run with `puppet apply`:
```bash
sudo puppet apply /tmp/test_class.pp
cat /tmp/custom_motd
```

---

## 7. Summary Check

- [x] Master difference between singleton `class` and multi-instance `define`.
- [x] Use `include` for safe idempotent class declarations.
- [x] Pass parameters with typed data specifications (`String`, `Integer`, `Boolean`).
- [x] Utilize standard functions like `lookup()`, `epp()`, and `fail()`.
- [x] Structure custom Ruby functions in `lib/puppet/functions/`.
