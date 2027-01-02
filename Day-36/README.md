# Day 36: AWS Application Load Balancer with EC2 and Nginx

## 📌 Overview

As part of my 49 Days of AWS learning journey, I completed a hands-on task to configure an AWS Application Load Balancer (ALB) and connect it to an EC2 instance running an Nginx web server.

The objective was to create an internet-facing load balancer that receives HTTP traffic and forwards requests to a registered EC2 target.

## 🏗️ Architecture

```text
                 Internet
                    |
                    v
          Application Load Balancer
                 xfusion-alb
                 HTTP : 80
                    |
                    v
              Target Group
                xfusion-tg
                    |
                    v
               EC2 Instance
               xfusion-ec2
                Ubuntu
                    |
                    v
                  Nginx
                    |
                    v
          Welcome to Nautilus DevOps!
```

## 🛠️ AWS Resources Created

| Resource | Name | Configuration |
|---|---|---|
| EC2 Instance | xfusion-ec2 | Ubuntu, t2.micro |
| Security Group | xfusion-sg | HTTP traffic on port 80 |
| Target Group | xfusion-tg | HTTP, port 80 |
| Application Load Balancer | xfusion-alb | Internet-facing |
| Listener | HTTP | Port 80 |
| Web Server | Nginx | Port 80 |

## ⚙️ Implementation Steps

1. Created an EC2 security group.
2. Configured HTTP access on port 80.
3. Created a user-data script to install and start Nginx.
4. Launched an Ubuntu EC2 instance named `xfusion-ec2`.
5. Created a target group named `xfusion-tg`.
6. Registered the EC2 instance with the target group.
7. Configured an internet-facing Application Load Balancer named `xfusion-alb`.
8. Created an HTTP listener on port 80.
9. Forwarded incoming requests to the target group.
10. Verified that the EC2 target became healthy.
11. Tested the application using the ALB DNS endpoint.

## 💻 User Data Script

```bash
#!/bin/bash
apt-get update -y
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx
echo "Welcome to Nautilus DevOps!" > /var/www/html/index.html
```

## 🔍 Verification

Checked the EC2 instance status:

```bash
aws ec2 describe-instances
```

Checked the load balancer:

```bash
aws elbv2 describe-load-balancers \
  --names xfusion-alb
```

Checked target health:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <TARGET_GROUP_ARN>
```

Tested the application:

```bash
curl http://<ALB-DNS-NAME>
```

Expected response:

```text
Welcome to Nautilus DevOps!
```

## ✅ Final Result

- EC2 instance successfully launched.
- Nginx installed and running.
- Application Load Balancer created and active.
- HTTP listener configured on port 80.
- EC2 instance registered successfully with the target group.
- Target health status: **Healthy**.
- Application successfully accessed through the ALB DNS endpoint.

## 📸 Screenshots

### Task
![Day 36 Task](Pictures/Screenshots/Day-36-Task.png)

### Solution
![Day 36 Solution](Pictures/Screenshots/Day-36-Solution.png)

## 📚 Key Learnings

- Understanding AWS Application Load Balancer.
- Configuring listeners and target groups.
- Registering EC2 instances as load balancer targets.
- Configuring security groups for HTTP communication.
- Using EC2 user data to automate Nginx installation.
- Monitoring target health and testing application connectivity.

**Learning by doing, one day at a time! 🚀**


