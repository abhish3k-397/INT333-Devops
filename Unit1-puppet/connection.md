# Connecting Puppet Server and Puppet Agent

This guide covers how to establish a secure SSL-encrypted connection between **Puppet Server** and **Puppet Agent**, sign SSL certificates, test connectivity, and push/apply configuration manifests.

---

## Connection Architecture Overview

Puppet relies on **Mutual TLS (mTLS)** for secure authentication and authorization between the Master and Agents:

```
[ Puppet Agent ]                                  [ Puppet Server ]
       |                                                 |
       | ------ (1) Initial Request (CSR) -------------> |
       |                                                 | (Pending Approval)
       |                                                 | [puppetserver ca sign]
       | <----- (2) Signed Certificate Issued ---------- |
       |                                                 |
       | ------ (3) Request Catalog (puppet agent -t) -> |
       | <----- (4) Send Compiled Catalog -------------- |
       |                                                 |
       | (5) Enforce Configuration Changes Local         |
```

---

## Step 1: Pre-Connection Verification

Before initiating the SSL handshake, check the following prerequisites on **both** Master and Agent nodes:

1. **Host Resolution Test** (From Agent to Master):
   ```bash
   ping -c 2 puppetmaster.example.com
   ```

2. **Port 8140 Accessibility Test** (From Agent to Master):
   ```bash
   nc -zv puppetmaster.example.com 8140
   # OR
   telnet puppetmaster.example.com 8140
   ```

3. **System Time Sync**:
   SSL certificates require synchronized clocks. Verify time sync on both machines:
   ```bash
   timedatectl status
   ```
   If NTP is not active, synchronize time:
   ```bash
   sudo systemctl restart systemd-timesyncd
   ```

---

## Step 2: Generate Certificate Request from Agent

On the **Puppet Agent** node, execute the agent run command to generate a Certificate Signing Request (CSR) and send it to the Puppet Server:

```bash
sudo /opt/puppetlabs/bin/puppet agent -t
```

**Expected Output (Initial Run)**:
```text
Info: Creating a new SSL key for puppetagent1.example.com
Info: Target certificate authority: https://puppetmaster.example.com:8140/puppet-ca/v1
Info: Certificate Request fingerprint (SHA256): XX:XX:XX:...
Notice: Did not receive certificate
Notice: Set to run 'puppet agent' with --waitforcert; waiting for certificate to be signed...
```

---

## Step 3: Sign Certificate on Puppet Server

On the **Puppet Server** node:

1. **List Pending Certificates**:
   ```bash
   sudo /opt/puppetlabs/bin/puppetserver ca list
   ```
   *Output Example*:
   ```text
   Requested Certificates:
       puppetagent1.example.com   (SHA256)  XX:XX:XX:...
   ```

2. **Sign the Agent Certificate**:
   - To sign a specific agent certificate:
     ```bash
     sudo /opt/puppetlabs/bin/puppetserver ca sign --certname puppetagent1.example.com
     ```
   - Alternatively, to sign all pending certificates:
     ```bash
     sudo /opt/puppetlabs/bin/puppetserver ca sign --all
     ```

   *Output Example*:
   ```text
   Successfully signed certificate request for puppetagent1.example.com
   ```

---

## Step 4: Verify Connection from Agent

Switch back to the **Puppet Agent** node and re-run the Puppet agent test:

```bash
sudo /opt/puppetlabs/bin/puppet agent -t
```

**Expected Output**:
```text
Info: Using environment 'production'
Info: Retrieving pluginfacts
Info: Retrieving plugin
Info: Caching catalog for puppetagent1.example.com
Info: Applying configuration version '1690000000'
Notice: Applied catalog in 0.05 seconds
```

If you see `Notice: Applied catalog in ... seconds`, your Puppet Server and Agent connection is **fully established and functional**.

---

## Step 5: Test Manifest Deployment (Master to Agent)

To test end-to-end configuration management:

1. **Create a Test Manifest on Puppet Server**:
   Open the main site manifest file `/etc/puppetlabs/code/environments/production/manifests/site.pp`:

   ```bash
   sudo nano /etc/puppetlabs/code/environments/production/manifests/site.pp
   ```

2. **Add a Manifest Block**:
   ```puppet
   node 'puppetagent1.example.com' {
     file { '/tmp/puppet_test.txt':
       ensure  => present,
       content => "Puppet connection successfully established!\nCreated at: ${facts['fqdn']}\n",
       mode    => '0644',
     }
   }
   ```

3. **Trigger Configuration Pull on Puppet Agent**:
   On the **Puppet Agent** node:
   ```bash
   sudo /opt/puppetlabs/bin/puppet agent -t
   ```

   *Output Example*:
   ```text
   Info: Using environment 'production'
   Info: Retrieving pluginfacts
   Info: Retrieving plugin
   Info: Caching catalog for puppetagent1.example.com
   Info: Applying configuration version '1690000000'
   Notice: /Stage[main]/Main/Node[puppetagent1.example.com]/File[/tmp/puppet_test.txt]/ensure: defined content as '{sha256}...'
   Notice: Applied catalog in 0.12 seconds
   ```

4. **Verify File Creation on Agent**:
   ```bash
   cat /tmp/puppet_test.txt
   ```

---

## Troubleshooting Common Connection Issues

### 1. Certificate Mismatch / SSL Errors
If hostname or certificates change, clean existing certificates and re-authenticate:

- **On Puppet Server**:
  ```bash
  sudo /opt/puppetlabs/bin/puppetserver ca clean --certname puppetagent1.example.com
  ```
- **On Puppet Agent**:
  ```bash
  sudo rm -rf /etc/puppetlabs/puppet/ssl
  sudo /opt/puppetlabs/bin/puppet agent -t
  ```
  Then re-sign the certificate on the Puppet Server (`puppetserver ca sign --certname puppetagent1.example.com`).

### 2. Connection Timeout / Refused
- Verify Puppet Server service status: `sudo systemctl status puppetserver`
- Check firewall on Master: `sudo ufw status` (Ensure TCP 8140 is allowed)
- Verify DNS / `/etc/hosts` on Agent matches Master's IP.

### 3. Certificate Revocation List (CRL) or Time Skew Errors
Ensure system clocks match: `sudo timedatectl set-ntp true` and restart services.
