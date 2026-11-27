# Terraform Modules and Ansible Integration

This guide covers building reusable **Terraform Modules**, consuming public modules from the Terraform Registry, and integrating **Terraform with Ansible** for end-to-end infrastructure provisioning and configuration automation.

---

## 1. What are Terraform Modules?

A **Module** is a container for multiple resources that are used together. Every Terraform configuration has at least one module, known as the **Root Module**. Reusable child modules allow teams to:
- Package infrastructure components (e.g., standard VPC or hardened DB).
- Enforce organizational security standards.
- Eliminate code duplication (Don't Repeat Yourself - DRY).

```
                      [ Root Configuration (root module) ]
                                       |
                   +-------------------+-------------------+
                   |                                       |
          module "networking"                      module "web_cluster"
     (./modules/aws-vpc-standard)               (./modules/aws-asg-web)
                   |                                       |
         [ Subnets, Route Tables ]                 [ EC2, ALB, Targets ]
```

---

## 2. Creating a Custom Reusable Module

Let's create a custom child module named `ec2-webserver` under `./modules/ec2-webserver`.

### Directory Layout:
```text
modules/ec2-webserver/
├── variables.tf
├── main.tf
└── outputs.tf
```

### Module Inputs (`modules/ec2-webserver/variables.tf`):
```hcl
variable "server_name" {
  type        = string
  description = "Tag name of the web server"
}

variable "instance_type" {
  type        = string
  default     = "t3.micro"
}

variable "subnet_id" {
  type        = string
  description = "Target subnet ID for the instance"
}
```

### Module Implementation (`modules/ec2-webserver/main.tf`):
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }
}

resource "aws_instance" "this" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = var.instance_type
  subnet_id     = var.subnet_id

  tags = {
    Name = var.server_name
  }
}
```

### Module Outputs (`modules/ec2-webserver/outputs.tf`):
```hcl
output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

---

## 3. Calling the Module in the Root Module

In your root `main.tf`, instantiate the module:

```hcl
module "frontend_web" {
  source        = "./modules/ec2-webserver"
  server_name   = "frontend-prod"
  instance_type = "t3.small"
  subnet_id     = aws_subnet.public.id
}

module "backend_api" {
  source        = "./modules/ec2-webserver"
  server_name   = "backend-prod"
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.public.id
}

output "frontend_ip" {
  value = module.frontend_web.public_ip
}
```

Whenever you add or modify a module source, initialize it:
```bash
terraform init
```

---

## 4. End-to-End Automation: Integrating Terraform with Ansible

The standard modern DevOps pattern combines:
- **Terraform**: Provisions raw compute, networks, storage, and firewalls.
- **Ansible**: Connects to the provisioned instances via SSH to install software, configure applications, and start daemons.

```
+-------------------------------------------------------------------------------+
|                            END-TO-END PIPELINE                                |
|                                                                               |
|   1. Terraform Provisions AWS EC2 Instances                                   |
|                          |                                                    |
|                          v                                                    |
|   2. Terraform local_file writes Dynamic Ansible Inventory (hosts.ini)        |
|                          |                                                    |
|                          v                                                    |
|   3. Terraform local-exec triggers `ansible-playbook -i hosts.ini deploy.yml` |
|                          |                                                    |
|                          v                                                    |
|   4. Ansible configures Nginx, Docker, & Application Code                     |
+-------------------------------------------------------------------------------+
```

### Step 1: Automatically Generate Ansible Inventory via Terraform

In your root `main.tf`, use the `local_file` provider:

```hcl
# Generate dynamic Ansible inventory file
resource "local_file" "ansible_inventory" {
  content = <<-EOT
    [webservers]
    ${aws_instance.web_server.public_ip} ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/id_rsa

    [webservers:vars]
    ansible_ssh_common_args='-o StrictHostKeyChecking=no'
    course_name=INT333_DevOps
  EOT

  filename = "${path.module}/ansible/hosts.ini"
}
```

### Step 2: Trigger Ansible Playbook with `local-exec`

Use a `null_resource` to wait for SSH availability and execute the playbook:

```hcl
resource "null_resource" "run_ansible" {
  depends_on = [
    aws_instance.web_server,
    local_file.ansible_inventory
  ]

  # Trigger rerun if instance IP changes
  triggers = {
    instance_ip = aws_instance.web_server.public_ip
  }

  provisioner "remote-exec" {
    # Wait until SSH daemon is responsive before invoking Ansible
    inline = ["echo 'Cloud instance is online and reachable via SSH'"]

    connection {
      type        = "ssh"
      user        = "ubuntu"
      private_key = file("~/.ssh/id_rsa")
      host        = aws_instance.web_server.public_ip
    }
  }

  provisioner "local-exec" {
    command = "ansible-playbook -i ansible/hosts.ini ansible/site.yml"
  }
}
```

### Step 3: Sample Ansible Playbook (`ansible/site.yml`)
```yaml
---
- name: Configure Web Application Server
  hosts: webservers
  become: true
  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes
        cache_valid_time: 3600

    - name: Install Nginx web server
      apt:
        name: nginx
        state: present

    - name: Deploy dynamic homepage
      copy:
        dest: /var/www/html/index.html
        content: "<h1>Configured by Ansible on Terraform-Provisioned EC2!</h1>"
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes
```

Now, running a single command:
```bash
terraform apply -auto-approve
```
will provision the cloud VM, write the inventory, run Ansible, and deliver a fully functional, configured web application!

---

## 5. Summary Check

- [x] Create modular, reusable Terraform child modules.
- [x] Expose configuration via inputs (`variables.tf`) and outputs (`outputs.tf`).
- [x] Auto-generate Ansible inventory files using `local_file`.
- [x] Orchestrate end-to-end automation combining Terraform provisioners and Ansible playbooks.
