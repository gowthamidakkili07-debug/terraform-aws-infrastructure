# AWS Infrastructure Automation Using Terraform

## Project Overview

This project demonstrates how to automate AWS infrastructure provisioning using Terraform.

Terraform is used to create and manage an AWS EC2 instance and a custom Security Group. The EC2 instance runs Ubuntu 24.04 LTS, and Docker is installed and tested on the instance.

## Technologies Used

| Technology | Purpose |
|---|---|
| AWS | Cloud infrastructure |
| Terraform | Infrastructure as Code (IaC) |
| Ubuntu 24.04 LTS | EC2 operating system |
| Git | Version control |
| GitHub | Source code hosting |
| AWS CLI | AWS command-line access |
| Docker | Container runtime |

## AWS Resources Created

1. **EC2 Instance**
   - Instance type: t3.micro
   - Operating system: Ubuntu 24.04 LTS
   - Region: Asia Pacific (Mumbai) – ap-south-1
   - Name: Terraform-EC2

2. **Security Group**
   - SSH (Port 22): Restricted to authorized access, including EC2 Instance Connect.
   - HTTP (Port 80): Allowed from the internet.
   - Outbound traffic: Allowed.

## Project Implementation

1. Installed and configured Terraform, AWS CLI, Git, and Ubuntu on WSL.
2. Created an IAM user and configured AWS CLI credentials.
3. Created the Terraform project and configured the AWS provider.
4. Retrieved the Ubuntu AMI ID.
5. Created an EC2 instance using Terraform.
6. Created and attached a custom Security Group.
7. Configured SSH access through EC2 Instance Connect.
8. Connected to the EC2 instance and verified the Ubuntu environment.
9. Updated Ubuntu packages.
10. Installed and configured Docker.
11. Tested Docker using the `hello-world` image.
12. Verified Terraform-managed resources using `terraform state list`.
13. Uploaded the Terraform configuration to GitHub.

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Format configuration:

```bash
terraform fmt
```

Validate configuration:

```bash
terraform validate
```

Preview infrastructure changes:

```bash
terraform plan
```

Create infrastructure:

```bash
terraform apply
```

View managed resources:

```bash
terraform state list
```

## Project Structure

```text
terraform-aws-project/
│
├── main.tf
├── .gitignore
├── .terraform.lock.hcl
└── README.md
```

## Security Considerations

- AWS credentials are stored locally and are not committed to GitHub.
- Terraform state files and execution plans are excluded using `.gitignore`.
- SSH access is restricted rather than exposed to all IP addresses.
- IAM permissions should follow the principle of least privilege.

## Cleanup

When the infrastructure is no longer required, remove Terraform-managed AWS resources using:

```bash
terraform destroy
```

Review the destruction plan and confirm before proceeding. AWS charges may apply while resources are running.

## GitHub Repository

[View AWS Infrastructure Automation Using Terraform](https://github.com/gowthamidakkili07-debug/terraform-aws-infrastructure)
## Project Documentation

[View Project Documentation – AWS Infrastructure Automation Using Terraform (PDF)](https://github.com/gowthamidakkili07-debug/terraform-aws-infrastructure/blob/main/Project%20Documentation%20%E2%80%93%20AWS%20Infrastructure%20Automation%20Using%20Terraform.pdf)
