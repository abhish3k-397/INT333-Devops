# Terraform Best Practices and Security Considerations

This guide covers industry-standard **Best Practices**, **Security Hardening**, **Secret Management**, static analysis tools, and handling **Infrastructure Drift** in Terraform.

---

## 1. Terraform Best Practices

### 1. Consistent Code Formatting and Linting
Always run formatting and validation before committing to Git:
```bash
# Formats all HCL files in directory recursively
terraform fmt -recursive

# Validates syntax and internal references against provider schemas
terraform validate
```

### 2. Provider and Core Version Pinning
Never leave provider or core versions unconstrained. Use explicit pessimistic constraint operators (`~>`):
```hcl
terraform {
  required_version = ">= 1.5.0, < 2.0.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.20.0" # Allows 5.20.1, prevents breaking 6.0.0
    }
  }
}
```

### 3. File Separation Standards
Keep distinct files for separate concerns (`main.tf`, `variables.tf`, `outputs.tf`, `providers.tf`, `versions.tf`). Avoid writing monolithic 2000-line single files.

### 4. Tagging Strategy
Enforce standard tags across all cloud resources using provider-level `default_tags`:
```hcl
provider "aws" {
  region = "us-east-1"

  default_tags {
    tags = {
      Project     = "DevOps"
      ManagedBy   = "Terraform"
      Environment = terraform.workspace
      CostCenter  = "CC-1042"
    }
  }
}
```

---

## 2. Managing Secrets Securely

### Antipattern: Plaintext Secrets in `.tf` Files
```hcl
# NEVER DO THIS: Hardcoding secrets exposes credentials in Git
variable "db_password" {
  default = "SuperSecretP@ssw0rd!" # SECURITY VULNERABILITY!
}
```

### Best Practice Solutions:

#### Approach 1: Environment Variables (`TF_VAR_`)
Terraform automatically maps environment variables prefixed with `TF_VAR_` to declared input variables:
```bash
export TF_VAR_db_password="SafeVaultPassword_2026"
terraform apply
```

#### Approach 2: Mark Variables as `sensitive`
Setting `sensitive = true` prevents the secret value from being displayed in console logs, plan outputs, or CI/CD pipelines:
```hcl
variable "db_password" {
  type        = string
  description = "Database administrator password"
  sensitive   = true
}
```

#### Approach 3: Git Ignore Sensitive Files
Always ensure your `.gitignore` contains:
```gitignore
# Compiled state
*.tfstate
*.tfstate.*
*.tfstate.backup

# Sensitive variables
*.tfvars
*.tfvars.json
override.tf
override.tf.json
*_override.tf
*_override.tf.json

# Local directories
.terraform/
.terraform.lock.hcl
```

---

## 3. Securing Terraform State

Remember that **the Terraform state file contains all resource attributes in plain text**, including database passwords, private keys, and cloud tokens!

### Security Checklist for State:
1. **Remote Storage Only**: Never store state in local Git repositories.
2. **Encryption at Rest**: Enforce server-side AES-256 or AWS KMS encryption on the S3 bucket.
3. **Encryption in Transit**: Enforce HTTPS / TLS by adding a bucket policy denying non-SSL requests.
4. **Strict IAM Access Control**: Only CI/CD service roles should have read/write access to the state bucket.
5. **Enable Object Versioning**: Protects against accidental deletion or state corruption.

---

## 4. Static Code Security Scanning Tools

Scan Terraform code automatically in pre-commit hooks or CI/CD pipelines to catch misconfigurations (e.g., open security groups, unencrypted EBS volumes, public S3 buckets).

### 1. `tfsec`
A lightweight security scanner designed specifically for Terraform:
```bash
# Install tfsec
curl -s https://raw.githubusercontent.com/aquasecurity/tfsec/master/scripts/install_linux.sh | bash

# Run scan
tfsec .
```

### 2. `checkov`
A multi-framework static analysis tool for IaC:
```bash
pip install checkov
checkov -d .
```

---

## 5. Detecting and Remediating Infrastructure Drift

**Drift** occurs when an engineer manually changes a cloud resource via the AWS Web Console (e.g., adding an open port to a security group or changing instance sizing).

### Detecting Drift:
```bash
# Refresh and inspect drift without applying changes
terraform plan -refresh-only
```

### Remediating Drift:
When you run:
```bash
terraform apply
```
Terraform detects the out-of-band manual changes and automatically overwrites the cloud state back to match your declarative code!

---

## 6. Summary Check

- [x] Run `terraform fmt` and `terraform validate` routinely.
- [x] Pin provider and core versions using pessimistic constraints.
- [x] Mark passwords and tokens with `sensitive = true`.
- [x] Protect state files with encryption at rest, encryption in transit, and versioning.
- [x] Run static security scans with `tfsec` or `checkov`.
- [x] Detect and reconcile configuration drift with `terraform plan -refresh-only`.
