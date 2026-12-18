# Day 24: Set Up an Application Load Balancer Using AWS CLI

## Objective
Set up an Application Load Balancer (ALB) in front of an existing EC2 instance running an Nginx web server.

The ALB receives public HTTP traffic on port 80 and forwards requests to the EC2 instance through a target group.

## AWS Services Used
- Amazon EC2
- Application Load Balancer (ALB)
- Target Groups
- Security Groups
- AWS CLI

## Resource Configuration

| Resource | Name / Configuration |
|---|---|
| Region | us-east-1 |
| EC2 Instance | datacenter-ec2 |
| ALB | datacenter-alb |
| Target Group | datacenter-tg |
| Security Group | datacenter-sg |
| ALB Listener | HTTP port 80 |
| Target Port | HTTP port 80 |
| Target Health | Healthy |

## Implementation Steps

### 1. Create ALB Security Group

Created `datacenter-sg` and allowed public HTTP traffic on port 80.

### 2. Create Target Group

Created `datacenter-tg` using:
- Target type: Instance
- Protocol: HTTP
- Port: 80
- Health check path: `/`

### 3. Register EC2 Instance

Registered `datacenter-ec2` with the target group on port 80.

### 4. Update EC2 Security Group

Allowed inbound TCP traffic on port 80 from the ALB security group.

### 5. Create Application Load Balancer

Created an internet-facing Application Load Balancer named `datacenter-alb` in two Availability Zones.

### 6. Configure Listener

Created an HTTP listener on port 80 and configured it to forward requests to `datacenter-tg`.

### 7. Verify Target Health

Used the following command:

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn> \
  --region us-east-1
```

The target health status was `healthy`.

## Architecture

```text
             Internet
                 |
                 v
       datacenter-alb
            HTTP :80
                 |
                 v
        HTTP Listener
                 |
                 v
        datacenter-tg
            HTTP :80
                 |
                 v
        datacenter-ec2
           Nginx Server
              :80
```

## Verification

Successfully accessed the Nginx sample page using the ALB DNS name.

**ALB DNS:**
`datacenter-alb-21851248.us-east-1.elb.amazonaws.com`

**Result:** HTTP traffic successfully routed through the Application Load Balancer to the EC2 instance.

## Screenshots

### Task Screenshot
![Day 24 Task](Picture/Screenshots/Day-24-Task.png)

### Solution Screenshot
![Day 24 Solution](Picture/Screenshots/Day-24-Solution.png)

## Key Learnings
- Creating an Application Load Balancer using AWS CLI.
- Configuring target groups and listeners.
- Registering EC2 instances as targets.
- Configuring security groups for ALB-to-EC2 communication.
- Understanding ALB health checks.
- Testing applications using ALB DNS.

**Status:** Completed successfully.

