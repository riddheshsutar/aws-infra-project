# AWS Infrastructure with Terraform (End-to-End Project)

This project provisions a complete AWS infrastructure using **Terraform**, including:
- VPC, Subnets, and Security Groups
- Application Load Balancer (ALB)
- Auto Scaling EC2 Instances (with Flask app + Nginx)
- RDS MySQL Database
- Auto Scaling Policies + CloudWatch Alarms

---

## 📂 Project Structure
aws-infra-project/
│── vpc.tf
│── alb.tf
│── ec2.tf
│── rds.tf
│── variables.tf
│── terraform.tfvars
│── outputs.tf
│── user_data.sh.tftpl

---

## 🚀 Steps Implemented

1. Provisioned VPC and Subnets (Public + Private)
2. Created Security Groups for ALB, EC2, and RDS
3. Configured Application Load Balancer
4. Created Launch Template + Auto Scaling Group
5. Provisioned RDS MySQL Database
6. Connected EC2 App → RDS Database
7. Configured Auto Scaling Policies + CloudWatch Alarms
8. Validated Security & Connectivity

---

## 📸 Project Outputs

| Step | Description | Screenshot |
|------|-------------|-------------|
| 1 | Application running via **ALB DNS** (`terraform output alb_dns_name`) | ![ALB App](./screenshots/01_alb_app.png) |
| 2 | **EC2 Auto Scaling Group** instances (tagged `app-server`) | ![EC2 Instances](./screenshots/02_ec2_asg.png) |
| 3 | **RDS MySQL Database** status = Available, endpoint visible | ![RDS DB](./screenshots/03_rds.png) |
| 4 | **Terraform Outputs** showing ALB DNS, RDS endpoint, SG, Subnets | ![Terraform Outputs](./screenshots/04_terraform_outputs.png) |
| 5 | **Auto Scaling** | ![ASG](./screenshots/05_asg_policies.png) |


---

## ⚙️ Tech Stack
- **Terraform v1.13.3**
- **AWS Provider v6.14.1**
- **AWS Services:** VPC, ALB, EC2, Auto Scaling, RDS, CloudWatch
- **Languages/Tools:** Bash, Python Flask, Nginx

---

## 📖 How to Reproduce

1. Clone the repo:
   ```bash
   git clone <your-repo-url>
   cd aws-infra-project
Initialize Terraform:

bash
terraform init
Validate plan:

bash
terraform plan
Apply changes:

bash
terraform apply -auto-approve
Get ALB DNS & test app:

bash
terraform output alb_dns_name
📌 Future Improvements
Add CI/CD pipeline (GitHub Actions → Terraform Cloud / AWS CodePipeline)

Use Parameter Store / Secrets Manager for DB credentials

Add monitoring dashboards with CloudWatch or Grafana

👨‍💻 Author
Riddhesh – AWS & DevOps Fresher
