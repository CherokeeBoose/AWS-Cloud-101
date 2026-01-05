## Week 1: Introduction to Cloud Computing and AWS
---
## Welcome
Welcome to **Week 1 of AWS Cloud 101**.
This week is designed to help you build a strong starting point for your cloud journey. You will be introduced to foundational cloud computing concepts and learn how Amazon Web Services (AWS) delivers technology at global scale.
Throughout this course, technical concepts are framed using a fictional aerospace organization called **Anyaero**. By connecting cloud services to real business decisions, you will begin to understand not only *how* cloud technology works, but *why* organizations choose it.
---
## Business Context: Anyaero
**Anyaero** is a growing aerospace company that designs, tests, and manufactures advanced flight systems. As the company expands globally, leadership must modernize its IT strategy to support scalability, security, and cost efficiency.
### Executive Perspectives
**CEO** – Focused on innovation, speed to market, and global reach 
**CFO** – Prioritizes cost efficiency, predictable spending, and scalability 
**CIO** – Responsible for IT strategy, system reliability, and operations 
**CISO** – Accountable for security, risk management, and compliance 
Anyaero is evaluating cloud computing to replace aging on-premises infrastructure and better support global operations.
---
## Introduction to Cloud Computing
### What Is Cloud Computing?
Cloud computing is the **on-demand delivery of IT resources**—such as compute power, storage, databases, and networking—over the internet with pay-as-you-go pricing.
Instead of buying, installing, and maintaining physical servers, organizations can access resources when needed and scale them up or down as demand changes.
### Key Characteristics of Cloud Computing
**On-demand self-service**
**Broad network access**
**Resource pooling**
**Rapid elasticity and scalability**
**Measured service (pay only for what you use)**
From a business perspective:
The **CFO** values predictable, usage-based costs.
The **CIO** benefits from faster provisioning and reduced infrastructure management.
---
## Cloud Service Models
Cloud services are commonly grouped into three models:
| Service Model | What AWS Manages | What You Manage | Common Use Cases |
|--------------|-----------------|-----------------|------------------|
| **IaaS** | Infrastructure | OS, applications, data | Full control environments |
| **PaaS** | Infrastructure + runtime | Applications, data | Faster application development |
| **SaaS** | Everything | User access | Productivity and collaboration tools |
### Security Consideration
Security is **shared across all service models**. As noted in the e-learning, AWS secures the underlying infrastructure, while customers are responsible for securing what they deploy in the cloud.
---
## Cloud Deployment Models
Organizations choose deployment models based on regulatory, security, and operational needs:
| Deployment Model | Description |
|------------------|-------------|
| **Cloud** | All resources run in the cloud |
| **Hybrid** | Combination of cloud and on-premises systems |
| **On-Premises** | Traditional data center environments |
Anyaero may adopt a **hybrid model** during migration to ensure business continuity and regulatory compliance.
---
## Understanding the AWS Cloud
### AWS Global Infrastructure
AWS operates a global infrastructure designed for **high availability, fault tolerance, and low latency**.
Key components include:
**Regions** – Separate geographic locations 
**Availability Zones (AZs)** – Physically isolated data centers within a Region 
**Local Zones** – Extensions of Regions closer to end users 
### Region Selection Criteria
Organizations typically consider:
Latency to customers 
Data residency requirements 
Service availability 
Cost differences 
From a security standpoint, the **CISO** evaluates how data location impacts compliance and risk exposure.
---
## Helping Anyaero Soar
Anyaero plans to deploy a customer-facing application used by airline partners worldwide.
By distributing resources across **multiple Availability Zones**:
The **CIO** improves system resilience and uptime
The **CEO** ensures consistent global access
The **CISO** reduces risk from single points of failure
---
## Accessing AWS Resources
### AWS Management Console
The **AWS Management Console** is a web-based interface used to manage AWS services.
Common activities include:
Creating and managing resources 
Monitoring usage and costs 
Configuring security settings 
Because the console provides powerful access, securing accounts with **least privilege permissions** and **multi-factor authentication (MFA)** is critical.
---
### Programmatic Access
AWS resources can also be accessed programmatically using:
**AWS Command Line Interface (CLI)**
**AWS Software Development Kits (SDKs)**
Programmatic access enables automation but introduces security responsibilities, such as protecting credentials and rotating access keys.
#### Example: AWS CLI Command
```bash
aws s3 ls
```

This command lists Amazon S3 buckets in an account. After executing CLI commands, always verify credentials are stored securely and permissions are scoped appropriately.


Security Considerations
Security in AWS follows a shared responsibility model:
	•	AWS responsibilities
	•	Physical data centers
	•	Hardware and infrastructure
	•	Foundational services
	•	Customer responsibilities
	•	Identity and access management
	•	Resource configuration
	•	Data protection and encryption
At Anyaero, the CISO collaborates closely with the CIO to ensure security is integrated into every cloud decision from day one.


AWS Documentation
AWS Global Infrastructure
https://aws.amazon.com/about-aws/global-infrastructure/
AWS Management Console Getting Started
https://docs.aws.amazon.com/awsconsolehelpdocs/latest/gsg/getting-started.html
AWS Shared Responsibility Model
https://aws.amazon.com/compliance/shared-responsibility-model/


Key Takeaways

	•	Cloud computing delivers IT resources on demand with flexible pricing
  
	•	AWS offers multiple service and deployment models to meet business needs
  
	•	Global infrastructure enables high availability and low latency
  
	•	Security is shared and must be addressed at every layer
  
	•	Access to AWS must be carefully controlled and monitored



Looking Ahead
Next week, you will explore AWS Artificial Intelligence and Machine Learning services. You will learn how organizations like Anyaero can apply AI to real-world business problems while balancing innovation, cost, and security.
