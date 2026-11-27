# Terraform Syntax and Cloud Provisioning

This guide explains **HashiCorp Configuration Language (HCL)** syntax, standard project file structures, managing resources and dependencies, and provisioning real-world infrastructure on AWS.

---

## 1. HCL File Structure and Conventions

A clean, production Terraform configuration divides code into standard files:

```text
my-infrastructure/
├── versions.tf          # Required Terraform and provider version constraints
├── providers.tf         # Cloud provider configuration and credentials
├── variables.tf         # Input variable definitions, types, and defaults
├── terraform.tfvars     # Concrete variable values (environment-specific)
├── main.tf              # Primary resource definitions (VPC, instances, security groups)
└── outputs.tf           # Output values displayed after successful apply
```

---

## 2. HCL Core Blocks and Syntax

### 1. The `terraform` Block (Version & Provider Constraints)
```hcl
# versions.tf
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}
```

### 2. The `provider` Block
Configures settings for the target platform:
```hcl
# providers.tf
provider "aws" {
  region = var.aws_region

  default_tags {
    tags = {
      Environment = var.environment
      ManagedBy   = "Terraform"
      Course      = "INT333-DevOps"
    }
  }
}
```

### 3. Input Variables (`variables.tf`)
Variables allow dynamic parameterization of configurations:
```hcl
variable "aws_region" {
  description = "Target AWS deployment region"
  type        = string
  default     = "us-east-1"
}

variable "environment" {
  description = "Environment name (dev/staging/prod)"
  type        = string
  default     = "dev"
}

variable "instance_type" {
  description = "EC2 instance sizing"
  type        = string
  default     = "t3.micro"
}

variable "allowed_ssh_ips" {
  description = "List of CIDR blocks permitted to SSH"
  type        = list(string)
  default     = ["0.0.0.0/0"]
}
```

### 4. Assigning Values (`terraform.tfvars`)
```hcl
aws_region    = "us-east-1"
environment   = "production"
instance_type = "t3.small"
```

---

## 3. Managing Resources and Dependencies

Terraform distinguishes between two types of dependencies:

### 1. Implicit Dependencies (Recommended)
Occurs when an attribute of Resource B references an output attribute of Resource A (`aws_subnet.public.id`). Terraform automatically infers that Resource A must be built before Resource B.

```hcl
# Resource A: VPC
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Resource B: Subnet (Implicitly depends on aws_vpc.main)
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id # Reference creates implicit dependency!
  cidr_block = "10.0.1.0/24"
}
```

### 2. Explicit Dependencies (`depends_on`)
Used when Terraform cannot automatically deduce the dependency through attribute interpolation (e.g., an EC2 instance requiring an S3 bucket or IAM role to exist before booting):

```hcl
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t3.micro"

  depends_on = [
    aws_iam_role_policy_attachment.web_attach,
    aws_s3_bucket.app_storage
  ]
}
```

---

## 4. End-to-End Hands-on: Provisioning an AWS Web Server

Let's write a complete `main.tf` provisioning a VPC, Internet Gateway, Subnet, Security Group, and EC2 Instance running Apache.

```hcl
# main.tf

# 1. Create Virtual Private Cloud (VPC)
resource "aws_vpc" "devops_vpc" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name = "${var.environment}-vpc"
  }
}

# 2. Create Internet Gateway
resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.devops_vpc.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

# 3. Create Public Subnet
resource "aws_subnet" "public_subnet" {
  vpc_id                  = aws_vpc.devops_vpc.id
  cidr_block              = "10.0.1.0/24"
  map_public_ip_on_launch = true
  availability_zone       = "${var.aws_region}a"

  tags = {
    Name = "${var.environment}-public-subnet"
  }
}

# 4. Route Table and Association
resource "aws_route_table" "public_rt" {
  vpc_id = aws_vpc.devops_vpc.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }
}

resource "aws_route_table_association" "public_assoc" {
  subnet_id      = aws_subnet.public_subnet.id
  route_table_id = aws_route_table.public_rt.id
}

# 5. Security Group for Web and SSH Traffic
resource "aws_security_group" "web_sg" {
  name        = "${var.environment}-web-sg"
  description = "Allow HTTP and SSH inbound traffic"
  vpc_id      = aws_vpc.devops_vpc.id

  ingress {
    description = "HTTP Inbound"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH Inbound"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = var.allowed_ssh_ips
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# 6. Data Source to find latest Ubuntu AMI dynamically
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"] # Canonical

  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-jammy-22.04-amd64-server-*"]
  }

  filter {
    name   = "virtualization-type"
    values = ["hvm"]
  }
}

# 7. Provision EC2 Instance with User Data Web Server Bootstrap
resource "aws_instance" "web_server" {
  ami                    = data.aws_ami.ubuntu.id
  instance_type          = var.instance_type
  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              apt-get update -y
              apt-get install -y apache2
              systemctl start apache2
              systemctl enable apache2
              echo "<h1>Provisioned by Terraform with Automated HCL</h1>" > /var/www/html/index.html
              EOF

  tags = {
    Name = "${var.environment}-web-instance"
  }
}
```

### Outputs (`outputs.tf`):
```hcl
output "instance_public_ip" {
  description = "Public IP address of the deployed web server"
  value       = aws_instance.web_server.public_ip
}

output "web_url" {
  description = "HTTP URL to access the deployed web page"
  value       = "http://${aws_instance.web_server.public_ip}"
}
```

---

## 5. Execution Steps

```bash
# Step 1: Initialize providers
terraform init

# Step 2: Validate code syntax
terraform validate

# Step 3: Format code
terraform fmt

# Step 4: Preview execution plan
terraform plan

# Step 5: Provision resources
terraform apply -auto-approve

# Step 6: Test provisioned URL
curl $(terraform output -raw web_url)

# Step 7: Cleanup when finished
terraform destroy -auto-approve
```

---

## 6. Summary Check

- [x] Organize files into standard structure (`versions`, `providers`, `variables`, `main`, `outputs`).
- [x] Configure providers and dynamic data sources (`data "aws_ami"`).
- [x] Understand implicit dependencies via attribute references vs explicit `depends_on`.
- [x] Bootstrap cloud VM instances with `user_data`.
- [x] Inspect generated endpoints using Terraform outputs.
