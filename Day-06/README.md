# Day 06: Create an AWS EC2 Instance

## Task Description

The Nautilus DevOps team is planning to migrate part of its infrastructure to AWS in smaller, manageable steps.

The task was to create an EC2 instance with the following requirements:

| Requirement | Configuration |
|---|---|
| Instance Name | `datacenter-ec2` |
| AMI | Amazon Linux 2023 |
| Instance Type | `t2.micro` |
| Key Pair Name | `datacenter-kp` |
| Key Pair Type | RSA |
| Security Group | Default |
| AWS Region | `us-east-1` |

## Solution

### Step 1: Set the AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### Step 2: Verify AWS Identity

```bash
aws sts get-caller-identity
```

### Step 3: Create an RSA Key Pair

```bash
aws ec2 create-key-pair \
  --key-name datacenter-kp \
  --key-type rsa \
  --key-format pem \
  --query 'KeyMaterial' \
  --output text > datacenter-kp.pem
```

Set secure permissions:

```bash
chmod 400 datacenter-kp.pem
```

Verify the key pair:

```bash
aws ec2 describe-key-pairs \
  --key-names datacenter-kp \
  --query 'KeyPairs[*].{Name:KeyName,Type:KeyType}' \
  --output table
```

### Step 4: Find the Amazon Linux AMI

```bash
AMI_ID=$(aws ec2 describe-images \
  --owners amazon \
  --filters "Name=name,Values=al2023-ami-2023.*-x86_64" \
            "Name=state,Values=available" \
  --query 'Images | sort_by(@, &CreationDate)[-1].ImageId' \
  --output text)

echo "$AMI_ID"
```

### Step 5: Find the Default Security Group

```bash
aws ec2 describe-security-groups \
  --filters Name=group-name,Values=default \
  --query 'SecurityGroups[*].{GroupName:GroupName,GroupId:GroupId,VpcId:VpcId}' \
  --output table
```

### Step 6: Launch the EC2 Instance

```bash
INSTANCE_ID=$(aws ec2 run-instances \
  --image-id ami-0ba6f88277b01a779 \
  --instance-type t2.micro \
  --key-name datacenter-kp \
  --security-group-ids sg-0b8aa06d9f7f45019 \
  --count 1 \
  --query 'Instances[0].InstanceId' \
  --output text)

echo "Instance ID: $INSTANCE_ID"
```

### Step 7: Add the Instance Name

```bash
aws ec2 create-tags \
  --resources i-011f862c3d9d69adb \
  --tags Key=Name,Value=datacenter-ec2
```

### Step 8: Verify the EC2 Instance

```bash
aws ec2 describe-instances \
  --instance-ids i-011f862c3d9d69adb \
  --query 'Reservations[*].Instances[*].{Name:Tags[?Key==`Name`]|[0].Value,InstanceId:InstanceId,InstanceType:InstanceType,State:State.Name,KeyName:KeyName}' \
  --output table
```

## Final Configuration

| Property | Value |
|---|---|
| Instance Name | `datacenter-ec2` |
| Instance ID | `i-011f862c3d9d69adb` |
| AMI ID | `ami-0ba6f88277b01a779` |
| Instance Type | `t2.micro` |
| Key Pair | `datacenter-kp` |
| Key Type | RSA |
| Security Group | `default` |
| Region | `us-east-1` |
| Instance State | Running |

## Screenshots

### 1. EC2 Instance Creation
![EC2 Creation](Picture/Screenshots/01-ec2-creation.png)

### 2. EC2 Instance Verification
![EC2 Verification](Picture/Screenshots/02-ec2-verification.png)

## Key Learnings

- Learned how to create an RSA key pair using AWS CLI.
- Practiced finding Amazon Linux AMIs.
- Learned how to identify the default security group.
- Created an EC2 instance using `aws ec2 run-instances`.
- Learned how to assign tags to AWS resources.
- Verified EC2 instance configuration using AWS CLI.

**Status: Completed Successfully**


