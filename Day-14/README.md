# Day 14: Terminate an EC2 Instance

## Task
Terminate the EC2 instance named `nautilus-ec2` in the AWS region `us-east-1` and verify that its final state is `terminated`.

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | Amazon EC2 |
| Region | us-east-1 |
| Instance Name | nautilus-ec2 |
| Instance ID | i-024457121008aa535 |
| Initial State | running |
| Final State | terminated |

## Solution Using AWS CLI

### 1. Set the AWS region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Identify the EC2 instance

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=nautilus-ec2" \
  --query "Reservations[*].Instances[*].[InstanceId,State.Name]" \
  --output table
```

### 3. Terminate the instance

```bash
aws ec2 terminate-instances \
  --instance-ids i-024457121008aa535
```

### 4. Wait until termination completes

```bash
aws ec2 wait instance-terminated \
  --instance-ids i-024457121008aa535
```

### 5. Verify the final state

```bash
aws ec2 describe-instances \
  --instance-ids i-024457121008aa535 \
  --query "Reservations[*].Instances[*].[InstanceId,State.Name]" \
  --output table
```

**Result:** The EC2 instance successfully reached the `terminated` state.

## Screenshots

### Task
![Day 14 Task](Picture/Screenshots/01-ec2-termination-task.png)

### Solution
![Day 14 Solution](Picture/Screenshots/02-ec2-terminated.png)

## Key Learnings

- Learned how to identify EC2 instances using AWS CLI.
- Practiced terminating an EC2 instance.
- Used the EC2 waiter command to wait for termination.
- Verified the final instance state using AWS CLI.

---
**Challenge:** 49 Days of AWS  
**Day:** 14


