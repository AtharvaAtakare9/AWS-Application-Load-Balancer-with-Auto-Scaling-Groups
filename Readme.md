

---

# 🚀 Project: AWS Application Load Balancer with Auto Scaling Groups

## 📌 Project Overview

This project demonstrates how to deploy a **highly available and scalable web application** on AWS using:

* **Application Load Balancer (ALB)** – Distributes traffic using **path-based routing**
* **Auto Scaling Groups (ASG)** – Automatically scales EC2 instances based on demand
* **Multiple Microservices** – Home, Mobile, and Laptop services

---

## 🎯 Architecture Benefits

* ✅ **High Availability** – Instances deployed across multiple Availability Zones
* ✅ **Scalability** – Automatic scaling based on CPU utilization
* ✅ **Fault Tolerance** – Unhealthy instances are automatically replaced
* ✅ **Path-Based Routing** – Requests routed to specific microservices

---

## 🏗 Architecture Diagram

![Architecture Diagram](Screenshots/architecture.png)

### Architecture Flow

1. Internet traffic reaches the **Application Load Balancer**
2. ALB routes traffic based on URL path
3. Each path forwards to a dedicated Target Group
4. Each Target Group is managed by its own Auto Scaling Group
5. EC2 instances serve individual microservices

---

## 🔧 Pre-Requisites

Before starting, ensure you have:

1. AWS account with required permissions
2. EC2 Key Pair
3. Default VPC with public subnets
4. Security groups configured for HTTP, HTTPS, and SSH
5. Basic knowledge of EC2, ALB, and ASG

---

# 🛡 STEP 1: Create Security Groups

## 1️⃣ ALB Security Group

* **Name:** `alb-sg`
* Allow:

  * HTTP (80) from Anywhere
  * HTTPS (443) from Anywhere

![ALB Security Group](Screenshots/alb-sg.png)

---

## 2️⃣ EC2 Security Group

* **Name:** `ec2-sg`
* Allow:

  * HTTP (80) from Anywhere
  * SSH (22) from *your IP only*

![EC2 Security Group](Screenshots/alb-inbound-rules.png)

---

# 🎯 STEP 2: Create Target Groups

Create one Target Group per microservice.

| Microservice | Target Group | Health Check Path |
| ------------ | ------------ | ----------------- |
| Home         | TG-Home      | `/`               |
| Mobile       | TG-Mobile    | `/mobile/`        |
| Laptop       | TG-Laptop    | `/laptop/`        |

⚠ **Important:** Do NOT manually register instances. Auto Scaling will handle this.

![Target Groups](Screenshots/Target-groups.png)

---

# 🚀 STEP 3: Create Launch Templates

Launch Templates define how EC2 instances are created, including user-data scripts.

### Recommended Configuration

* AMI: Amazon Linux 2
* Instance Type: `t2.micro`
* Security Group: `ec2-sg`
* Key Pair: Your existing key pair

---

## 🖥 User Data Scripts

### 🏠 Home Microservice

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
echo "<h1>This is Home page $(hostname -f)</h1>" > /var/www/html/index.html
```

---

### 📱 Mobile Microservice

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
mkdir -p /var/www/html/mobile
echo "<h1>This is Mobile page $(hostname -f)</h1>" > /var/www/html/mobile/index.html
```

---

### 💻 Laptop Microservice

```bash
#!/bin/bash
yum update -y
yum install -y httpd
systemctl start httpd
systemctl enable httpd
mkdir -p /var/www/html/laptop
echo "<h1>This is Laptop page $(hostname -f)</h1>" > /var/www/html/laptop/index.html
```

---

![Launch Templates](Screenshots/launch-template.png)

---

# 📈 STEP 4: Create Auto Scaling Groups

Create one ASG per microservice.

| Microservice | ASG Name   | Launch Template | Target Group |
| ------------ | ---------- | --------------- | ------------ |
| Home         | asg-home   | lt-home         | TG-Home      |
| Mobile       | asg-mobile | lt-mobile       | TG-Mobile    |
| Laptop       | asg-laptop | lt-laptop       | TG-Laptop    |

### ASG Configuration

* Minimum: 1
* Desired: 2
* Maximum: 3
* Scaling Policy: Target tracking (CPU 50%)

![Auto Scaling Groups](Screenshots/ASG.png)

---

# 🌐 STEP 5: Create Application Load Balancer

### ALB Configuration

* **Name:** `alb-store`
* Scheme: Internet-facing
* IP Address Type: IPv4
* Listener: HTTP (80)
* Security Group: `alb-sg`
* Default Target Group: `TG-Home`

![ALB Creation](Screenshots/alb.png)

---

# 🔀 STEP 6: Configure Listener Rules (Path-Based Routing)

| URL Path    | Forward To |
| ----------- | ---------- |
| `/mobile/*` | TG-Mobile  |
| `/laptop/*` | TG-Laptop  |
| `/*`        | TG-Home    |

![Listener Rules](Screenshots/listener-rules.png)

---

# ✅ STEP 7: Verify Target Groups

1. Open each Target Group
2. Navigate to the **Targets** tab
3. Ensure all instances show **Healthy**

Health Check Paths:

* Home → `/`
* Mobile → `/mobile/`
* Laptop → `/laptop/`

![Target Verification](Screenshots/Target-groups.png)

---

# 🌍 STEP 8: Test the Application

Use the ALB DNS name:

```
http://ALB-DNS/
http://ALB-DNS/mobile/
http://ALB-DNS/laptop/
```

Expected Results:

* Each URL loads the correct microservice
* Hostname appears on page

![Home Page](Screenshots/home.png)
![Mobile Page](Screenshots/mobile.png)
![Laptop Page](Screenshots/laptop.png)

---

# 🔁 STEP 9: Verify Load Balancing

Refresh each URL multiple times.

You should see:

* Different hostnames appearing
* Requests distributed across multiple instances

![Load Balancing Home](Screenshots/home.png)
![Load Balancing Mobile](Screenshots/mobile2.png)
![Load Balancing Laptop](Screenshots/laptop.png)

---

# 🧠 Additional Notes

* ALB automatically reroutes traffic from unhealthy instances
* ASG replaces failed instances automatically
* CPU-based scaling handles traffic spikes

---




