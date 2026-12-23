# Terraform AWS Project

Infrastructure as Code project using Terraform to deploy a highly available web application on AWS.

## Architecture

- VPC with CIDR block `10.0.0.0/16`
- 2 Public Subnets in different Availability Zones (us-east-1a, us-east-1b)
- Internet Gateway and Route Table for internet access
- Security Group allowing HTTP (80) and SSH (22)
- 2 EC2 Instances (Ubuntu) with Apache web server
- Application Load Balancer (ALB) with Target Group and Listener
- S3 Bucket for storing project assets

User data scripts (`userdata.sh`, `userdata1.sh`) automatically install Apache and deploy a custom web page showing the Instance ID.

## Tech Stack

- Terraform
- AWS EC2, VPC, ALB, S3
- Ubuntu, Apache2, Bash

## Project Structure

```
.
├── main.tf          # VPC, Subnets, EC2, ALB, S3 resources
├── provider.tf      # AWS provider configuration
├── variables.tf     # Input variables
├── userdata.sh      # Bootstrap script for Web Server 1
└── userdata1.sh     # Bootstrap script for Web Server 2
```

## Prerequisites

- Terraform installed
- AWS account
- AWS CLI configured with `aws configure`

## How to Deploy

```bash
terraform init
terraform plan
terraform apply
```

After apply, copy the Load Balancer DNS name from the output / AWS Console and open it in browser:

```
http://<alb-dns-name>
```

Refresh the page to see traffic distributed between both EC2 instances.

## How to Destroy

```bash
terraform destroy
```

## Note

Terraform state files (`*.tfstate`) and `.terraform/` folder are not committed to GitHub. They are ignored using `.gitignore`.
