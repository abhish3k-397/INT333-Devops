# Ansible with AWS for Application Deployment

This guide covers configuring the **Ansible AWS Collection** (`amazon.aws`), authenticating with AWS APIs, provisioning **EC2 Instances** and **Security Groups**, utilizing **Dynamic Inventory Plugins**, and deploying an end-to-end web application.

---

## 1. Prerequisites and Setup

Ansible uses the official `amazon.aws` collection and Python's `boto3` library to communicate with AWS APIs.

### Step 1: Install Python AWS SDK (`boto3`)
On the Control Node:
```bash
sudo apt update
sudo apt install -y python3-pip
pip3 install boto3 botocore
```

### Step 2: Install Ansible AWS Collections
```bash
ansible-galaxy collection install amazon.aws
ansible-galaxy collection install community.aws
```

### Step 3: Configure AWS Credentials
Export environment variables or configure AWS CLI:
```bash
export AWS_ACCESS_KEY_ID="AKIAXXXXXXXXXXXXXXXX"
export AWS_SECRET_ACCESS_KEY="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
export AWS_DEFAULT_REGION="us-east-1"
```

---

## 2. Infrastructure Provisioning Playbook

Create a playbook `provision_aws.yml` that provisions an SSH Key Pair, Security Group, and EC2 Instance on AWS:

```yaml
---
- name: Provision AWS EC2 Infrastructure
  hosts: localhost
  connection: local
  gather_facts: false

  vars:
    aws_region: us-east-1
    instance_type: t3.micro
    key_name: ansible_deploy_key
    sec_group_name: web_app_secgroup

  tasks:
    - name: Create or Import SSH Key Pair
      amazon.aws.ec2_key:
        name: "{{ key_name }}"
        key_material: "{{ lookup('file', '~/.ssh/id_rsa.pub') }}"
        region: "{{ aws_region }}"
      register: key_output

    - name: Create Security Group allowing HTTP and SSH
      amazon.aws.ec2_security_group:
        name: "{{ sec_group_name }}"
        description: "Permit HTTP port 80 and SSH port 22"
        region: "{{ aws_region }}"
        rules:
          - proto: tcp
            ports: [22]
            cidr_ip: 0.0.0.0/0
            rule_desc: "SSH Access"
          - proto: tcp
            ports: [80]
            cidr_ip: 0.0.0.0/0
            rule_desc: "HTTP Web Access"
        rules_egress:
          - proto: all
            cidr_ip: 0.0.0.0/0
      register: sg_output

    - name: Gather latest Ubuntu 22.04 LTS AMI info
      amazon.aws.ec2_ami_info:
        region: "{{ aws_region }}"
        owners: ["099720109477"] # Canonical
        filters:
          name: "ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"
      register: ubuntu_ami

    - name: Sort and pick latest AMI ID
      set_fact:
        latest_ami_id: "{{ (ubuntu_ami.images | sort(attribute='creation_date') | last).image_id }}"

    - name: Provision EC2 Instance
      amazon.aws.ec2_instance:
        name: "int333-devops-webserver"
        key_name: "{{ key_name }}"
        instance_type: "{{ instance_type }}"
        image_id: "{{ latest_ami_id }}"
        security_group: "{{ sec_group_name }}"
        region: "{{ aws_region }}"
        wait: true
        tags:
          Environment: Production
          Role: Webserver
          Project: INT333_DevOps
      register: ec2_info

    - name: Wait for SSH to become available
      wait_for:
        host: "{{ ec2_info.instances[0].public_ip_address }}"
        port: 22
        delay: 15
        timeout: 300
        state: started

    - name: Display Instance Public IP
      debug:
        msg: "EC2 instance successfully deployed at IP: {{ ec2_info.instances[0].public_ip_address }}"
```

---

## 3. Dynamic AWS Inventory with `aws_ec2` Plugin

Instead of hardcoding AWS instance IPs into static text files, Ansible includes an automatic **Dynamic Inventory Plugin** that queries the AWS API in real time.

### Step 1: Enable Inventory Plugin in `ansible.cfg`
```ini
[inventory]
enable_plugins = amazon.aws.aws_ec2, host_list, script, auto, yaml, ini
```

### Step 2: Create Dynamic Inventory Config (`aws_ec2.yaml`)
```yaml
---
plugin: amazon.aws.aws_ec2
regions:
  - us-east-1

filters:
  tag:Project: INT333_DevOps
  instance-state-name: running

keyed_groups:
  # Group hosts by tag 'Role' (e.g. tag_Role_Webserver)
  - prefix: tag
    key: tags

compose:
  # Set the SSH destination IP to the public IP
  ansible_host: public_ip_address

# Configure connection parameters
hostnames:
  - ip-address
  - dns-name
  - tag:Name
```

### Step 3: Test Dynamic Inventory Query:
```bash
ansible-inventory -i aws_ec2.yaml --graph
```

---

## 4. Deploying the Application to the Provisioned Cloud Node

Create `deploy_application.yml`:

```yaml
---
- name: Configure and Deploy Node.js Web Application
  hosts: tag_Role_Webserver
  become: true
  remote_user: ubuntu

  vars:
    app_port: 80
    app_dir: /opt/my_web_app

  tasks:
    - name: Install Node.js, NPM, and Git
      apt:
        name:
          - nodejs
          - npm
          - git
        state: present
        update_cache: yes

    - name: Create application directory
      file:
        path: "{{ app_dir }}"
        state: directory
        owner: ubuntu
        group: ubuntu
        mode: '0755'

    - name: Deploy application server.js
      copy:
        dest: "{{ app_dir }}/server.js"
        content: |
          const http = require('http');
          const port = 80;
          const server = http.createServer((req, res) => {
            res.statusCode = 200;
            res.setHeader('Content-Type', 'text/html');
            res.end('<h1>Deployed via Ansible on AWS EC2!</h1><p>INT333 DevOps Final Project</p>');
          });
          server.listen(port, () => {
            console.log(`Server running on port ${port}`);
          });
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Create Systemd service for Node.js app
      copy:
        dest: /etc/systemd/system/node_app.service
        content: |
          [Unit]
          Description=Node.js Application
          After=network.target

          [Service]
          User=root
          WorkingDirectory=/opt/my_web_app
          ExecStart=/usr/bin/node /opt/my_web_app/server.js
          Restart=always

          [Install]
          WantedBy=multi-user.target
        mode: '0644'

    - name: Start and enable Node.js service
      systemd:
        name: node_app
        state: started
        enabled: yes
        daemon_reload: yes
```

### Complete Execution:
```bash
# 1. Provision cloud infrastructure
ansible-playbook provision_aws.yml

# 2. Deploy application using dynamic inventory
ansible-playbook -i aws_ec2.yaml deploy_application.yml
```

---

## 5. Summary Check

- [x] Configure Python `boto3` and `amazon.aws` collection.
- [x] Automate EC2 instance, security group, and SSH key pair provisioning.
- [x] Use dynamic inventory (`aws_ec2.yaml`) to auto-discover cloud instances by tag.
- [x] Deploy and daemonize production web applications on cloud VMs via Ansible.
