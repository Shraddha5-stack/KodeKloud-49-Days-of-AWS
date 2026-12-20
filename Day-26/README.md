# Day 26 – Create an EC2 Instance with Nginx

## Objective
Deploy an Nginx web server on an Amazon EC2 instance using Ubuntu and automate the installation through EC2 User Data.

## AWS Configuration

| Configuration | Details |
|---|---|
| Instance Name | devops-ec2 |
| Instance ID | i-0648688a47e3dad13 |
| AMI | Ubuntu 22.04 |
| Instance Type | t2.micro |
| Region | us-east-1 |
| Security Group | devops-ec2-sg |
| HTTP Port | 80 |
| Web Server | Nginx |

## Implementation Steps

### 1. Find Ubuntu AMI

Used Canonical's official Ubuntu 22.04 AMI.

### 2. Create Security Group

Created `devops-ec2-sg` and allowed inbound HTTP traffic.

```bash
aws ec2 authorize-security-group-ingress \
  --group-id sg-0d95e2d06737b77b7 \
  --protocol tcp \
  --port 80 \
  --cidr 0.0.0.0/0 \
  --region us-east-1
```

### 3. Configure User Data

Created `userdata.sh` to automate Nginx installation.

```bash
#!/bin/bash
apt-get update -y
apt-get install -y nginx
systemctl enable nginx
systemctl start nginx
```

### 4. Launch EC2 Instance

Launched an Ubuntu EC2 instance named `devops-ec2` using AWS CLI.

```bash
aws ec2 run-instances \
  --image-id ami-052747b81684b3dd7 \
  --instance-type t2.micro \
  --security-group-ids sg-0d95e2d06737b77b7 \
  --user-data file://userdata.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=devops-ec2}]' \
  --count 1 \
  --region us-east-1
```

### 5. Verify Nginx

Checked the EC2 instance state and public IP.

```bash
aws ec2 describe-instances \
  --instance-ids i-0648688a47e3dad13 \
  --region us-east-1
```

Tested HTTP connectivity:

```bash
curl -I http://<PUBLIC-IP>
```

### Verification Result

```text
HTTP/1.1 200 OK
Server: nginx/1.18.0 (Ubuntu)
```

## Screenshots

### Task
![Day 26 Task](Pictures/Screenshots/Day-26-Task.png)

### Solution
![Day 26 Solution](Pictures/Screenshots/Day-26-Solution.png)

## Key Learnings

- EC2 instance provisioning using AWS CLI.
- Ubuntu AMI selection.
- Security Group configuration.
- Automating software installation using User Data.
- Nginx installation and service management.
- Verifying web server accessibility using curl.

**Status: Successfully Completed**


