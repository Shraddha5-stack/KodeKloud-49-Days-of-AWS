# Day 21: Setting Up an EC2 Instance with an Elastic IP for Application Hosting

## Task Overview

The objective was to create an EC2 instance named `xfusion-ec2` and associate an Elastic IP named `xfusion-eip` with it.

## AWS Configuration

| Configuration | Value |
|---|---|
| AWS Service | Amazon EC2 |
| Region | us-east-1 |
| Instance Name | xfusion-ec2 |
| AMI | Ubuntu 24.04 |
| Instance Type | t2.micro |
| Instance ID | i-0c679d8f37ec66661 |
| Elastic IP Name | xfusion-eip |
| Elastic IP | 100.61.77.124 |
| Instance State | running |
| Status | Successfully Completed |

## Implementation Using AWS CLI

### 1. Configure AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Find Ubuntu AMI

```bash
aws ec2 describe-images \
  --owners 099720109477 \
  --filters "Name=name,Values=ubuntu/images/hvm-ssd-gp3/ubuntu-noble-24.04-amd64-server-*" \
            "Name=state,Values=available" \
  --query 'Images | sort_by(@, &CreationDate)[-1].[ImageId,Name]' \
  --output table
```

### 4. Create EC2 Instance

```bash
aws ec2 run-instances \
  --image-id ami-0a084a1652a5603a3 \
  --instance-type t2.micro \
  --count 1 \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=xfusion-ec2}]'
```

### 5. Wait for EC2 Instance

```bash
aws ec2 wait instance-running \
  --instance-ids i-0c679d8f37ec66661
```

### 6. Allocate Elastic IP

```bash
aws ec2 allocate-address \
  --domain vpc \
  --tag-specifications 'ResourceType=elastic-ip,Tags=[{Key=Name,Value=xfusion-eip}]'
```

### 7. Associate Elastic IP with EC2

```bash
aws ec2 associate-address \
  --instance-id i-0c679d8f37ec66661 \
  --allocation-id eipalloc-04281958f03fdb827
```

### 8. Verify EC2 Instance

```bash
aws ec2 describe-instances \
  --instance-ids i-0c679d8f37ec66661 \
  --query 'Reservations[0].Instances[0].[InstanceId,State.Name,InstanceType,PublicIpAddress]' \
  --output table
```

### 9. Verify Elastic IP

```bash
aws ec2 describe-addresses \
  --allocation-ids eipalloc-04281958f03fdb827 \
  --output table
```

## Screenshots

### Task Screenshot
![Day 21 Task](Picture/Screenshots/01-ec2-eip-task.png)

### Solution Screenshot
![Day 21 Solution](Picture/Screenshots/02-ec2-eip-solution.png)

## Key Learnings

- Learned how to launch an EC2 instance using AWS CLI.
- Practiced selecting an Ubuntu AMI.
- Learned how to allocate an Elastic IP address.
- Understood how to associate an Elastic IP with an EC2 instance.
- Verified the EC2 instance and Elastic IP association.

## Result

Successfully created the `xfusion-ec2` instance and associated the `xfusion-eip` Elastic IP.

**Status: Completed Successfully!**

