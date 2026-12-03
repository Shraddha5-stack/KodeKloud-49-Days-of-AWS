# Day 09 – Enable EC2 Termination Protection

## Task Description

The Nautilus DevOps team had an existing EC2 instance named `devops-ec2` in the `us-east-1` region.

The task was to enable **Termination Protection** to prevent accidental deletion of the EC2 instance.

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | Amazon EC2 |
| Region | us-east-1 |
| Instance Name | devops-ec2 |
| Instance ID | i-0859c1d660eb08351 |
| Initial State | running |
| Termination Protection | Enabled |

## Solution Using AWS CLI

### 1. Configure AWS Region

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

### 4. Enable Termination Protection

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-0859c1d660eb08351 \
  --disable-api-termination
```

### 5. Verify Termination Protection

```bash
aws ec2 describe-instance-attribute \
  --instance-id i-0859c1d660eb08351 \
  --attribute disableApiTermination
```

Expected output:

```json
{
    "DisableApiTermination": {
        "Value": true
    },
    "InstanceId": "i-0859c1d660eb08351"
}
```

The lab required validation two minutes after making the change. The setting was checked again and confirmed as `true`.

## Screenshots

### Task

![EC2 Termination Protection Task](Picture/Screenshots/01-ec2-task.png)

### Solution

![Termination Protection Enabled](Picture/Screenshots/02-termination-protection-enabled.png)

## Key Learnings

- Learned how to identify EC2 instances using AWS CLI filters.
- Learned how to modify EC2 instance attributes.
- Enabled Termination Protection using `--disable-api-termination`.
- Verified the configuration using `describe-instance-attribute`.
- Understood how Termination Protection helps prevent accidental EC2 termination.

## Result

Successfully enabled and verified Termination Protection for the EC2 instance `devops-ec2` in the `us-east-1` region.


