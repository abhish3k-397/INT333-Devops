# Puppet Development in Isolation

This guide explains how to develop, test, debug, and validate Puppet manifests locally in **isolation** using `puppet apply`, syntax validators, and linters without requiring a running Puppet Master or network infrastructure.

---

## Why Develop in Isolation?

Developing Puppet code directly against a production Puppet Master risks deploying errors across multiple servers. Developing in isolation provides:
1. **Rapid Feedback Loop**: Test configuration changes instantly on a local workstation or container.
2. **Offline Development**: Write and verify manifests without network access to a central Puppet Server.
3. **Safety & Verification**: Lint and validate syntax before committing code to Git repositories.
4. **Targeted Testing**: Test individual modules, custom facts, and resource relationships in a contained environment.

---

## Prerequisites

- Debian/Ubuntu or CentOS/RHEL workstation or VM.
- `puppet-agent` package installed (contains the `puppet` executable and `facter`).
- Standard development tools: `git`, `ruby` (optional for gem-based linters).

Verify local Puppet CLI availability:
```bash
puppet --version
facter --version
```

---

## Step 1: Understanding `puppet apply` vs `puppet agent`

| Feature | `puppet agent` | `puppet apply` |
| :--- | :--- | :--- |
| **Server Requirement** | Connects to central Puppet Server (Port 8140) | Standalone; runs locally without any server |
| **Catalog Compilation** | Compiled remotely on Puppet Master | Compiled locally by the standalone executable |
| **Use Case** | Continuous production fleet management | Local testing, bootstrap scripts, debugging |
| **Source Manifest** | Pulled from master's `production` environment | Provided directly via command line argument |

---

## Step 2: Create a Local Isolated Workspace

Set up a dedicated workspace directory for isolated development:

```bash
mkdir -p ~/puppet-sandbox/{manifests,modules,files}
cd ~/puppet-sandbox
```

Create a sample manifest `test_file.pp`:

```bash
cat << 'EOF' > manifests/test_file.pp
# Local manifest test: Managing users and files

group { 'devops':
  ensure => present,
  gid    => 1500,
}

user { 'devuser':
  ensure     => present,
  uid        => 1500,
  gid        => 'devops',
  home       => '/home/devuser',
  shell      => '/bin/bash',
  managehome => true,
  require    => Group['devops'],
}

file { '/home/devuser/welcome.txt':
  ensure  => file,
  content => "Puppet Isolated Environment Test\nConfigured on: ${facts['networking']['fqdn']}\n",
  owner   => 'devuser',
  group   => 'devops',
  mode    => '0640',
  require => User['devuser'],
}
EOF
```

---

## Step 3: Validate Syntax Before Applying

Always check your Puppet manifest syntax before execution to catch syntax errors, missing braces, or typos:

```bash
puppet parser validate manifests/test_file.pp
```

- If the code contains no syntax errors, the command returns **0 with no output**.
- If syntax errors exist, detailed line and column numbers will be displayed.

### Example of Syntax Error Detection:
Intentionally introducing an unclosed quote:
```bash
echo "file { '/tmp/bad': ensure => present " > manifests/bad.pp
puppet parser validate manifests/bad.pp
```
*Output*:
```text
Error: Could not parse for environment production: Syntax error at end of file at manifests/bad.pp:1:38
```

---

## Step 4: Run Manifest in Simulation Mode (Dry Run / `--noop`)

Before applying real changes to the system, use the `--noop` (No Operation) flag to preview actions:

```bash
sudo puppet apply --noop manifests/test_file.pp
```

*Expected Output*:
```text
Notice: Compiled catalog for ubuntu22 in environment production in 0.08 seconds
Notice: /Stage[main]/Main/Group[devops]/ensure: current_value 'absent', should be 'present' (noop)
Notice: /Stage[main]/Main/User[devuser]/ensure: current_value 'absent', should be 'present' (noop)
Notice: /Stage[main]/Main/File[/home/devuser/welcome.txt]/ensure: current_value 'absent', should be 'file' (noop)
Notice: Class[Main]: Would have triggered 'refresh' from 3 events
Notice: Applied catalog in 0.03 seconds
```

Notice the `(noop)` designation: no user, group, or file was actually created.

---

## Step 5: Enforce Configuration with `puppet apply`

Now execute the manifest to apply changes:

```bash
sudo puppet apply manifests/test_file.pp
```

*Expected Output*:
```text
Notice: Compiled catalog for ubuntu22 in environment production in 0.08 seconds
Notice: /Stage[main]/Main/Group[devops]/ensure: created
Notice: /Stage[main]/Main/User[devuser]/ensure: created
Notice: /Stage[main]/Main/File[/home/devuser/welcome.txt]/ensure: defined content as '{sha256}...'
Notice: Applied catalog in 0.15 seconds
```

### Verify Local System Changes:
```bash
id devuser
ls -la /home/devuser/welcome.txt
cat /home/devuser/welcome.txt
```

### Test Idempotency:
Run the exact same command a second time:
```bash
sudo puppet apply manifests/test_file.pp
```
*Expected Output*:
```text
Notice: Compiled catalog for ubuntu22 in environment production in 0.07 seconds
Notice: Applied catalog in 0.02 seconds
```
Notice that no changes were made because the system was already in the desired state.

---

## Step 6: Debugging and Verbosity Flags

When manifests fail or behave unexpectedly, use debugging flags:

### 1. Verbose Output (`-v` or `--verbose`)
Displays informative messages during catalog compilation and resource processing:
```bash
sudo puppet apply --verbose manifests/test_file.pp
```

### 2. Debug Output (`-d` or `--debug`)
Outputs extensive logs showing internal provider commands, fact evaluation, and dependency graphs:
```bash
sudo puppet apply --debug manifests/test_file.pp
```

### 3. Print Execution Summary (`--detailed-exitcodes`)
Useful in CI/CD pipelines to inspect exit codes:
- `0`: The run succeeded with no changes.
- `2`: The run succeeded and some resources were changed.
- `4`: The run failed and some resources were in error.
- `6`: Changes were made but some failures occurred.

```bash
sudo puppet apply --detailed-exitcodes manifests/test_file.pp
echo "Exit code: $?"
```

---

## Step 7: Linting Code with `puppet-lint`

`puppet-lint` analyzes Puppet code against the official Puppet style guide (indentation, variable syntax, arrow alignment).

### Installation:
```bash
sudo apt install -y puppet-lint
# OR via Ruby Gem:
sudo gem install puppet-lint
```

### Linting a Manifest:
```bash
puppet-lint manifests/test_file.pp
```

### Auto-fixing Formatting Errors:
```bash
puppet-lint --fix manifests/test_file.pp
```

---

## Summary Check

To confirm your ability to develop Puppet code in isolation:
- [x] Validate syntax using `puppet parser validate <filename>.pp`.
- [x] Preview prospective changes safely using `puppet apply --noop <filename>.pp`.
- [x] Enforce and verify changes locally with `puppet apply <filename>.pp`.
- [x] Test idempotency by ensuring a clean second run.
- [x] Check style conformance using `puppet-lint`.
