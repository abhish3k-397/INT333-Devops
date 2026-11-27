# Terraform State Management and Workspaces

This guide covers the critical role of **Terraform State** (`terraform.tfstate`), configuring **Remote State Storage** with **S3 and DynamoDB Locking**, CLI state inspection commands, and isolating environments using **Workspaces**.

---

## 1. What is Terraform State?

Terraform state is the single source of truth that maps declared configuration resources in your code to real-world cloud infrastructure objects.

```
 [ Your Code (*.tf) ]                 [ Terraform State ]                 [ Real Cloud Infrastructure ]
 resource "aws_instance" "web"  <--->  i-09876abc1234def56  <----------->  EC2 Instance in us-east-1
```

### Key Purposes of State:
1. **Metadata Mapping**: Maps resource names (e.g., `aws_vpc.main`) to provider-generated cloud IDs (`vpc-0123456789abcdef0`).
2. **Performance Caching**: Caches attribute values so Terraform does not have to query cloud APIs for thousands of resources on every plan.
3. **Dependency Tracking**: Tracks resource creation order and metadata necessary to safely delete resources when removed from code.

---

## 2. Local State vs. Remote State

| Feature | Local State (`terraform.tfstate`) | Remote State (e.g. AWS S3 + DynamoDB) |
| :--- | :--- | :--- |
| **Storage Location** | Local developer workstation disk | Central secure cloud object store |
| **Team Collaboration**| Impossible; causes state divergence | Team members share single consistent state |
| **Concurrency Locking**| None (concurrent runs corrupt state) | Automatic lock acquired before execution |
| **Security Risk** | High; plain text secrets stored on laptop | Encrypted at rest (KMS / AES-256) and IAM restricted |

---

## 3. Configuring S3 Remote Backend with DynamoDB State Locking

To prevent race conditions where two engineers run `terraform apply` simultaneously, configure an S3 remote backend with DynamoDB locking.

```
                                  [ Engineer A (Laptop) ]
                                            |
                                            v (1. Acquires Lock)
+-----------------------------------+       |
|    DynamoDB Lock Table            | <-----+
|    (LockID: S3-Path/terraform)    |       | (2. If Lock Active)
+-----------------------------------+       +---> [ Engineer B Blocked: Error! ]
                  |
                  v (3. Lock Released After Apply)
+-----------------------------------+
|      AWS S3 Bucket                |
|      (Encrypted tfstate File)     |
+-----------------------------------+
```

### Step 1: Pre-create S3 Bucket and DynamoDB Table (AWS CLI)
```bash
# Create S3 bucket for state storage
aws s3api create-bucket \
  --bucket int333-devops-tfstate-bucket \
  --region us-east-1

# Enable bucket versioning (allows state rollback if corrupted)
aws s3api put-bucket-versioning \
  --bucket int333-devops-tfstate-bucket \
  --versioning-configuration Status=Enabled

# Enable default server-side encryption
aws s3api put-bucket-encryption \
  --bucket int333-devops-tfstate-bucket \
  --server-side-encryption-configuration '{
    "Rules": [{"ApplyServerSideEncryptionByDefault": {"SSEAlgorithm": "AES256"}}]
  }'

# Create DynamoDB table for state locking (MUST have LockID as primary key)
aws dynamodb create-table \
  --table-name terraform-locks \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --billing-mode PAY_PER_REQUEST \
  --region us-east-1
```

### Step 2: Configure Backend in `versions.tf`
```hcl
terraform {
  required_version = ">= 1.5.0"

  backend "s3" {
    bucket         = "int333-devops-tfstate-bucket"
    key            = "global/s3/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### Step 3: Migrate State to Remote Backend
Run initialization to migrate existing local state to S3:
```bash
terraform init -migrate-state
```

---

## 4. State Management CLI Commands

Never edit the `.tfstate` file manually in a text editor! Always use Terraform CLI commands:

### 1. `terraform state list`
Lists all tracked resources in the state file:
```bash
terraform state list
# Output:
# aws_instance.web_server
# aws_security_group.web_sg
# aws_subnet.public_subnet
# aws_vpc.devops_vpc
```

### 2. `terraform state show`
Inspects all live attributes of a specific resource:
```bash
terraform state show aws_instance.web_server
```

### 3. `terraform state mv`
Renames or moves a resource in state without destroying and recreating the cloud asset:
```bash
# Rename resource in state
terraform state mv aws_instance.web_server aws_instance.frontend_server
```

### 4. `terraform state rm`
Removes a resource from state so Terraform stops managing it (the cloud resource continues running!):
```bash
terraform state rm aws_instance.web_server
```

### 5. `terraform import`
Brings an existing cloud resource created outside Terraform under Terraform management:
```bash
terraform import aws_instance.web_server i-0123456789abcdef0
```

---

## 5. Terraform Workspaces

Workspaces allow you to manage multiple distinct environments (e.g., `dev`, `staging`, `prod`) using the exact same Terraform codebase without duplicating configuration files.

### Workspace CLI Commands:
```bash
# List all workspaces (* indicates current active workspace)
terraform workspace list

# Create a new workspace
terraform workspace new dev
terraform workspace new prod

# Switch between workspaces
terraform workspace select dev
terraform workspace select prod

# View current workspace
terraform workspace show
```

### Using Dynamic Workspace Interpolation in Code:
Inside your `.tf` files, reference `${terraform.workspace}` to vary sizing, names, or counts:

```hcl
locals {
  instance_type = {
    default = "t3.micro"
    dev     = "t3.micro"
    staging = "t3.small"
    prod    = "t3.medium"
  }
}

resource "aws_instance" "app" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = local.instance_type[terraform.workspace]

  tags = {
    Name        = "app-server-${terraform.workspace}"
    Environment = terraform.workspace
  }
}
```

---

## 6. Summary Check

- [x] Understand why Terraform requires state (`terraform.tfstate`).
- [x] Compare local vs. remote backend storage.
- [x] Configure AWS S3 remote backend with DynamoDB locking.
- [x] Safely inspect and manipulate state with `terraform state list/show/mv/rm`.
- [x] Create and isolate environments using `terraform workspace`.
