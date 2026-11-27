# Introduction to Terraform and Setup

This guide covers the fundamentals of **Infrastructure as Code (IaC)**, the architecture and workflow of **HashiCorp Terraform**, step-by-step installation on Linux, and configuring cloud provider authentication.

---

## 1. What is Infrastructure as Code (IaC)?

Infrastructure as Code is the practice of defining, provisioning, and managing IT infrastructure (servers, networks, databases, firewalls, load balancers) using declarative, machine-readable configuration files rather than manual physical hardware configuration or interactive web consoles.

```
       [ Manual Ops (Antipattern) ]             [ Infrastructure as Code ]
           - Web console clicking                    - Text files in Git
           - Human error & drift                     - Automated peer reviews (PRs)
           - No history or rollbacks                 - Reproducible across envs
           - Slow recovery                           - Spin up in minutes
```

### Core IaC Paradigms:
1. **Declarative vs. Imperative**:
   - *Imperative* (e.g., Bash, Python scripts): You specify the exact steps to take (`aws ec2 run-instances ...`).
   - *Declarative* (e.g., Terraform, Puppet): You specify the final desired state (`count = 2`, `instance_type = "t3.micro"`), and the engine calculates the difference.
2. **Immutable vs. Mutable Infrastructure**:
   - *Mutable*: Servers are modified in place (packages updated, configs overwritten).
   - *Immutable*: Servers are never changed once deployed. New updates result in new instances replacing the old ones (e.g., autoscaling groups with updated AMIs).

---

## 2. What is Terraform?

**Terraform** is an open-source Infrastructure as Code tool created by HashiCorp. It enables developers and DevOps engineers to provision and manage infrastructure across hundreds of cloud platforms and on-premises virtualization technologies using a unified syntax: **HashiCorp Configuration Language (HCL)**.

### Benefits & Use Cases:
- **Multi-Cloud Management**: Manage AWS, Microsoft Azure, Google Cloud Platform (GCP), Kubernetes, and Cloudflare within the same configuration.
- **Dependency Graph Resolution**: Terraform automatically calculates dependencies and provisions non-dependent resources in parallel.
- **Execution Plan (`terraform plan`)**: Previews exact additions, modifications, and deletions before making real infrastructure changes.
- **Disaster Recovery**: Entire environments can be created, replicated, or torn down with single CLI commands.

---

## 3. Terraform Architecture and Core Workflow

Terraform architecture consists of two primary layers:
1. **Terraform Core**: Reads HCL code, resolves the resource dependency graph, compares state with real infrastructure, and generates execution plans.
2. **Terraform Providers**: Plugins that translate Terraform resource requests into vendor-specific API calls (AWS, Azure, GCP, GitHub, Docker).

```
                      +-----------------------------+
                      |     Terraform Config        |
                      |       (*.tf files)          |
                      +--------------+--------------+
                                     |
                                     v
+-------------------------------------------------------------------------+
|                             TERRAFORM CORE                              |
|                                                                         |
|  - Reads HCL Configuration                                              |
|  - Reads State File (terraform.tfstate)                                 |
|  - Builds Directed Acyclic Dependency Graph (DAG)                       |
|  - Formulates Plan (+ add, ~ change, - destroy)                         |
+------------------------------------+------------------------------------+
                                     |
                                     v (RPC Plugin Interface)
+-------------------------------------------------------------------------+
|                           TERRAFORM PROVIDERS                           |
|                                                                         |
|  [ AWS Provider ]       [ Azure Provider ]       [ GCP Provider ]       |
+---------+------------------------+------------------------+-------------+
          |                        |                        |
          v                        v                        v
     AWS Cloud APIs           Azure ARM APIs           GCP Cloud APIs
```

### The Core 4-Step Workflow:

```
[ terraform init ]  -->  [ terraform plan ]  -->  [ terraform apply ]  -->  [ terraform destroy ]
  Downloads plugins        Calculates diffs         Executes API changes      Tears down resources
  & initializes backend    without touching cloud   & records state           when no longer needed
```

---

## 4. Installing Terraform on Debian/Ubuntu and RHEL

### Method 1: Official HashiCorp APT Repository (Ubuntu / Debian)

```bash
# 1. Install prerequisites
sudo apt-get update && sudo apt-get install -y gnupg software-properties-common curl

# 2. Add HashiCorp GPG key
wget -O- https://apt.releases.hashicorp.com/gpg | \
  gpg --dearmor | \
  sudo tee /usr/share/keyrings/hashicorp-archive-keyring.gpg > /dev/null

# 3. Add HashiCorp repository
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] \
  https://apt.releases.hashicorp.com $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/hashicorp.list

# 4. Install Terraform
sudo apt-get update && sudo apt-get install -y terraform
```

### Method 2: Official HashiCorp RPM Repository (RHEL / CentOS / Fedora)

```bash
sudo yum install -y yum-utils
sudo yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
sudo yum -y install terraform
```

### Verify Installation:
```bash
terraform -version
```
*Output*:
```text
Terraform v1.8.x
on linux_amd64
```

### Enable Shell Autocomplete:
```bash
terraform -install-autocomplete
source ~/.bashrc
```

---

## 5. Setting Up Cloud Provider Authentication (AWS Example)

Terraform reads credentials from standard environment variables or local credential files.

### Option 1: Using AWS CLI Profiles
```bash
sudo apt install -y awscli
aws configure
# Enter AWS Access Key ID, Secret Access Key, and Default Region (e.g. us-east-1)
```

### Option 2: Using Shell Environment Variables
```bash
export AWS_ACCESS_KEY_ID="AKIAXXXXXXXXXXXXXXXX"
export AWS_SECRET_ACCESS_KEY="XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
export AWS_DEFAULT_REGION="us-east-1"
```

### Option 3: Local Testing without Cloud Costs (LocalStack / Docker)
If you do not have an active AWS account, you can use LocalStack to emulate AWS APIs locally:
```bash
docker run --rm -it -p 4566:4566 -p 4510-4559:4510-4559 localstack/localstack
```

---

## 6. Summary Check

- [x] Explain differences between Declarative IaC (Terraform) and Imperative scripts.
- [x] Describe the separation between Terraform Core and Provider plugins.
- [x] Master the 4-step workflow: `init` -> `plan` -> `apply` -> `destroy`.
- [x] Install the `terraform` CLI and configure shell autocompletion.
- [x] Set up environment credentials for provider authentication.
