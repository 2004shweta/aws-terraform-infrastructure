
# AWS Infrastructure Provisioning Using Terraform

## Project Overview

This project demonstrates how to provision AWS networking infrastructure using Terraform and reusable modules.

## Architecture

The project provisions the following resources:

- AWS VPC
- Internet Gateway
- Public Subnets
- Private Subnets
- Public Route Table
- Private Route Table
- Route Table Associations
- Web Security Group

## Technologies

- AWS
- Terraform
- HCL
- Git and GitHub
- GitHub Actions

## Project Structure

```text
aws-terraform-project/
├── main.tf
├── provider.tf
├── variables.tf
├── outputs.tf
├── locals.tf
├── versions.tf
├── modules/
│   └── vpc/
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── .github/
    └── workflows/
        └── terraform.yml
```

## Terraform Commands

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan
```

## Security Considerations

- AWS credentials are managed outside the Terraform configuration.
- Sensitive files and Terraform state should not be committed to Git.
- SSH access is not exposed by the example web security group.

## Deployment Status

Infrastructure configuration and Terraform planning are being tested.

**No AWS resources have been deployed as part of this learning exercise.**
