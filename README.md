# Employee Directory Application on AWS  
### Built as part of the **AWS Cloud Technical Essentials (edX – AWS-AWS-OTP-AWSD16)** course

This project demonstrates a fully functional, scalable, and highly available **Employee Directory Application** deployed on AWS.  
It was built through seven hands-on labs in the AWS Cloud Technical Essentials course, covering IAM, EC2, VPC networking, databases, storage, monitoring, and load balancing.

---

## 📌 Architecture Overview

This application follows a **multi-tier, multi-AZ architecture** using core AWS services:

- **Elastic Load Balancer (ELB)** distributes incoming traffic across EC2 instances in two Availability Zones.
- **EC2 Auto Scaling** ensures application servers scale based on demand.
- **Amazon RDS (MySQL) Multi-AZ** provides reliable relational data storage.
- **Amazon DynamoDB** is used for fast, serverless NoSQL lookups.
- **Amazon S3** stores media and static content.
- **Amazon CloudWatch** monitors application health and performance.
- **IAM** secures access with roles, policies, and least-privilege controls.
- All resources run inside a secure **Amazon VPC** with custom subnets, routing tables, and security groups.

---
## 🧪 Hands-on Labs 
### **Lab 1 — AWS Account Setup**
- Configured root user and IAM best practices  
- Enabled MFA and created IAM admin user  

### **Lab 2 — Identity and Access Management (IAM)**
- Created IAM roles, users, and groups  
- Implemented least-privilege access policies  

### **Lab 3 — Amazon EC2**
- Launched EC2 instances  
- Configured security groups and SSH access  
- Deployed application server  

### **Lab 4 — VPC Networking**
- Created a custom VPC  
- Added public and private subnets  
- Configured route tables, IGW, and NAT  
- Set up application tier networking  

### **Lab 5 — Storage Services**
- Configured Amazon S3 buckets  
- Managed object storage and bucket policies  
- Connected application to S3  

### **Lab 6 — Databases**
- Launched Amazon RDS (MySQL) Multi-AZ instance  
- Practiced DynamoDB table creation and CRUD operations  

### **Lab 7 — Elastic Load Balancing & Auto Scaling**
- Implemented ELB for high availability  
- Set up Auto Scaling group with health checks  
- Tested scaling events across Availability Zones  

---

## 🛠️ AWS Services Used

| Category | Services |
|---------|----------|
| **Compute** | EC2, Auto Scaling |
| **Networking** | VPC, Subnets, Route Tables, Internet Gateway |
| **Security** | IAM, Security Groups |
| **Storage** | S3 |
| **Database** | RDS (MySQL), DynamoDB |
| **Monitoring** | CloudWatch |
| **Load Balancing** | Elastic Load Balancer (ELB) |

---

## 📘 What I Learned

- Designing **highly available multi-AZ architectures**
- Launching and securing EC2 instances using security groups
- Configuring **VPC networking**: subnets, IGW, route tables, NACLs
- Working with **RDS (MySQL)** and **DynamoDB**
- Implementing **load balancing and auto scaling**
- Using IAM roles and policies for secure access
- Monitoring applications with **CloudWatch metrics and logs**
- Understanding AWS cloud-native architecture patterns

---

