# Day 10: Attach Elastic IP to EC2 Instance

## Task
The Nautilus DevOps team has an EC2 instance named `nautilus-ec2` and an Elastic IP named `nautilus-ec2-eip` in the `us-east-1` region.

The task was to attach the Elastic IP to the EC2 instance using AWS CLI.

## AWS Configuration

| Property | Value |
|---|---|
| Region | us-east-1 |
| EC2 Instance Name | nautilus-ec2 |
| Instance ID | i-0dfb22beb09c33268 |
| Instance State | running |
| Elastic IP | 34.236.179.155 |
| Allocation ID | eipalloc-09408b6387c8c85fb |
| Association ID | eipassoc-084a79f9be540bc71 |
| Private IP | 172.31.36.59 |

## Step 1: Configure AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

## Step 2: Verify AWS Identity

```bash
aws sts get-caller-identity
```

## Step 3: Find the EC2 Instance

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=nautilus-ec2" \
  --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`]|[0].Value,State.Name]' \
  --output table
```

## Step 4: Find the Elastic IP

```bash
aws ec2 describe-addresses \
  --filters "Name=tag:Name,Values=nautilus-ec2-eip" \
  --query 'Addresses[*].[AllocationId,PublicIp,AssociationId]' \
  --output table
```

## Step 5: Attach the Elastic IP

```bash
aws ec2 associate-address \
  --instance-id i-0dfb22beb09c33268 \
  --allocation-id eipalloc-09408b6387c8c85fb
```

## Step 6: Verify the Association

```bash
aws ec2 describe-addresses \
  --allocation-ids eipalloc-09408b6387c8c85fb \
  --query 'Addresses[*].[PublicIp,AllocationId,AssociationId,InstanceId,PrivateIpAddress]' \
  --output table
```

**Result:** The Elastic IP `34.236.179.155` was successfully associated with EC2 instance `i-0dfb22beb09c33268`.

## Screenshots

### 1. Task Instructions
![Day 10 Task](Picture/Screenshots/01-eip-task.png)

### 2. Elastic IP Attached Successfully
![Elastic IP Attached](Picture/Screenshots/02-eip-attached.png)

## Key Learnings

- Learned how to find EC2 instances using AWS CLI.
- Learned how to identify Elastic IP addresses using tags.
- Understood the difference between Allocation ID and Association ID.
- Learned how to associate an Elastic IP with an EC2 instance.
- Verified the Elastic IP association using AWS CLI.

**Status: Completed**


