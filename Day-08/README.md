# Day 08 – Enable Stop Protection for EC2 Instance

## Task Description

As part of an AWS migration, the team created an EC2 instance named `devops-ec2` in the `us-east-1` region.

The objective was to enable Stop Protection to prevent accidental stopping of the instance.

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | Amazon EC2 |
| Region | us-east-1 |
| Instance Name | devops-ec2 |
| Instance ID | i-00dd92273b5d74afd |
| Initial State | running |
| Stop Protection | Enabled |

## Solution Using AWS CLI

### 1. Set the AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Find the EC2 Instance

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=devops-ec2" \
  --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`]|[0].Value,State.Name]' \
  --output table
```

### 4. Enable Stop Protection

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-00dd92273b5d74afd \
  --disable-api-stop
```

### 5. Verify Stop Protection

```bash
aws ec2 describe-instance-attribute \
  --instance-id i-00dd92273b5d74afd \
  --attribute disableApiStop
```

Expected output:

```json
{
    "InstanceId": "i-00dd92273b5d74afd",
    "DisableApiStop": {
        "Value": true
    }
}
```

## Screenshots

### Task

![EC2 Stop Protection Task](Picture/Screenshots/01-ec2-task.png)

### Solution

![Stop Protection Enabled](Picture/Screenshots/02-stop-protection-enabled.png)

## Key Learnings

- Learned how to identify EC2 instances using AWS CLI filters.
- Understood how to modify EC2 instance attributes.
- Enabled Stop Protection using the `--disable-api-stop` option.
- Verified the setting using `describe-instance-attribute`.
- Understood how Stop Protection helps prevent accidental instance stops.

## Result

Successfully enabled and verified Stop Protection for the EC2 instance `devops-ec2` in the `us-east-1` region.

