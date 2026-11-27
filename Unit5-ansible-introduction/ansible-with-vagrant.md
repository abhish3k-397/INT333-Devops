# Using Ansible with Vagrant

This guide covers setting up **Vagrant** and **VirtualBox** to create a multi-VM virtualized testing laboratory on your workstation, and automating VM provisioning using Ansible.

---

## 1. What is Vagrant?

**Vagrant** is an open-source tool by HashiCorp for building and maintaining portable virtual software development environments. It acts as an orchestrator for virtualization hypervisors like **Oracle VirtualBox**, **KVM/libvirt**, or **VMware**.

### Why Use Vagrant with Ansible?
1. **Isolated Sandbox**: Test dangerous system changes (reboots, network configs, package purges) safely without affecting your host OS.
2. **Multi-Node Simulation**: Spin up a realistic cluster (e.g., 1 Control Node, 2 Web Servers, 1 Database Server) on a single laptop.
3. **Automated Provisioning**: Vagrant can automatically invoke Ansible as soon as the virtual machines finish booting.

---

## 2. Prerequisites and Installation

### 1. Install VirtualBox and Vagrant on Ubuntu/Debian:
```bash
sudo apt update
sudo apt install -y virtualbox vagrant
```

Verify installations:
```bash
vagrant --version
# Expected: Vagrant 2.2.x or 2.3.x
```

---

## 3. Designing a Multi-VM Vagrant Environment

Let's build a multi-node cluster consisting of:
- `ansible-controller` (`192.168.56.10`): Installs Ansible.
- `web1` (`192.168.56.11`): Managed Ubuntu node.
- `web2` (`192.168.56.12`): Managed Ubuntu node.

Create a project directory:
```bash
mkdir -p ~/vagrant-ansible-lab
cd ~/vagrant-ansible-lab
```

---

## 4. Writing the `Vagrantfile`

Create `Vagrantfile`:

```ruby
# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Base Box Image: Ubuntu 22.04 LTS (Jammy)
  config.vm.box = "generic/ubuntu2204"

  # VM 1: Web Server 1
  config.vm.define "web1" do |web1|
    web1.vm.hostname = "web1.lab"
    web1.vm.network "private_network", ip: "192.168.56.11"
    web1.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  # VM 2: Web Server 2
  config.vm.define "web2" do |web2|
    web2.vm.hostname = "web2.lab"
    web2.vm.network "private_network", ip: "192.168.56.12"
    web2.vm.provider "virtualbox" do |vb|
      vb.memory = "1024"
      vb.cpus = 1
    end
  end

  # VM 3: Ansible Controller
  config.vm.define "controller" do |ctrl|
    ctrl.vm.hostname = "controller.lab"
    ctrl.vm.network "private_network", ip: "192.168.56.10"
    ctrl.vm.provider "virtualbox" do |vb|
      vb.memory = "2048"
      vb.cpus = 2
    end

    # Provision Ansible Controller with software and configuration
    ctrl.vm.provision "shell", inline: <<-SHELL
      apt-get update
      apt-get install -y software-properties-common
      add-apt-repository --yes --update ppa:ansible/ansible
      apt-get install -y ansible sshpass
      
      # Setup SSH keypair for vagrant user
      if [ ! -f /home/vagrant/.ssh/id_rsa ]; then
        ssh-keygen -t rsa -N "" -f /home/vagrant/.ssh/id_rsa
        cp /home/vagrant/.ssh/id_rsa.pub /vagrant/shared_key.pub
        chown -R vagrant:vagrant /home/vagrant/.ssh
      fi
    SHELL
  end
end
```

---

## 5. Vagrant Lifecycle Commands

Manage your virtual machines with standard Vagrant CLI commands:

```bash
# 1. Boot up and configure all virtual machines
vagrant up

# 2. Check the status of all virtual machines
vagrant status

# 3. SSH directly into a specific machine
vagrant ssh controller

# 4. Halt / Power off VMs safely
vagrant halt

# 5. Destroy and completely delete all VMs and disks
vagrant destroy -f
```

---

## 6. Automating Provisioning with Vagrant's Native Ansible Provisioner

Instead of running Ansible manually inside a VM, Vagrant can run an Ansible playbook from your host machine as soon as target VMs boot up!

Add the `ansible` provisioner block to your `Vagrantfile`:

```ruby
  # Auto-provision web1 with Ansible from host
  web1.vm.provision "ansible" do |ansible|
    ansible.playbook = "playbook.yml"
    ansible.inventory_path = "hosts.ini"
    ansible.limit = "all"
    ansible.verbose = "v"
  end
```

### Sample `hosts.ini`:
```ini
[webservers]
web1 ansible_host=192.168.56.11 ansible_user=vagrant ansible_ssh_private_key_file=.vagrant/machines/web1/virtualbox/private_key
web2 ansible_host=192.168.56.12 ansible_user=vagrant ansible_ssh_private_key_file=.vagrant/machines/web2/virtualbox/private_key
```

### Sample `playbook.yml`:
```yaml
---
- name: Configure Web Nodes
  hosts: webservers
  become: true
  tasks:
    - name: Install Nginx
      apt:
        name: nginx
        state: present
        update_cache: yes

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes
```

Trigger re-provisioning without rebooting:
```bash
vagrant provision
```

---

## 7. Summary Check

- [x] Install Vagrant and VirtualBox hypervisor.
- [x] Write a multi-machine `Vagrantfile` defining hostnames, IPs, and hardware sizing.
- [x] Master core Vagrant commands (`vagrant up`, `vagrant ssh`, `vagrant destroy`).
- [x] Integrate the Vagrant Ansible provisioner for automated testing.
