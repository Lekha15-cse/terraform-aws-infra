# Terraform AWS Infrastructure 🏗️

Provisions a complete AWS environment using Terraform — VPC, EC2, S3, and networking — all from code.

## 🛠 Tech Stack

- Terraform
- AWS EC2, VPC, S3, Internet Gateway, Security Groups

## 🏛 Architecture

Internet ──► IGW ──► Public Subnet (10.0.1.0/24) ──► EC2 t3.micro (Apache) ──► S3 Bucket (artifacts)

## 📦 Resources Created

| Resource | Name | Details |
|---|---|---|
| VPC | lekha-vpc | CIDR: 10.0.0.0/16 |
| Public Subnet | lekha-public-subnet | CIDR: 10.0.1.0/24, AZ: ap-south-1a |
| Internet Gateway | lekha-igw | Attached to VPC |
| Route Table | lekha-public-rt | Routes 0.0.0.0/0 to IGW |
| Security Group | lekha-web-sg | Allows HTTP (80) and SSH (22) |
| EC2 Instance | lekha-web-server | t3.micro, Ubuntu, Apache |
| S3 Bucket | lekha-devops-artifacts-xxxx | Unique name via random ID |

## 📁 Project Structure

- main.tf — All AWS resources defined here
- outputs.tf — EC2 IP, S3 bucket name, VPC ID
- variables.tf — Region and instance type variables
- README.md — Project documentation

## 🚀 How to Run

### Prerequisites

- Terraform installed
- AWS CLI installed and configured with aws configure
- IAM user with EC2, VPC, S3 permissions

### Steps

1. Clone the repo

git clone https://github.com/Lekha15-cse/terraform-aws-infra.git
cd terraform-aws-infra

2. Initialize Terraform

terraform init

3. Preview what will be created

terraform plan

4. Apply and create the infrastructure

terraform apply

Type yes when prompted. Takes around 2 minutes.

5. Access the webpage

Copy the ec2_public_ip from outputs and open in browser — http://YOUR_EC2_IP

## 📤 Outputs

After terraform apply you will see:

- ec2_public_ip — public IP of the web server
- s3_bucket_name — name of the S3 bucket created
- vpc_id — ID of the VPC created

## 🧹 Cleanup

Always destroy after testing to avoid AWS charges:

terraform destroy

## 💡 Key Concepts Demonstrated

- Infrastructure as Code — entire AWS setup in .tf files, version controlled
- Idempotency — run terraform apply multiple times, same result
- State management — Terraform tracks what exists via terraform.tfstate
- Outputs — expose useful values after provisioning
- User Data — bootstrap EC2 with Apache automatically on launch
- Random provider — generates unique S3 bucket names

## 👤 Author

Lekha — DevOps Engineer (in progress)
GitHub — https://github.com/Lekha15-cse
