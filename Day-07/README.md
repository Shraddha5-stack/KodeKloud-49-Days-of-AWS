# Day 07: Modify EC2 Instance Type

## Task Description

The Nautilus DevOps team identified an underutilized EC2 instance and decided to change its instance type to optimize resource utilization.

The task was to modify the instance type of `nautilus-ec2` from `t2.micro` to `t2.nano` and ensure that the instance was running after the modification.

## Requirements

| Requirement | Value |
|---|---|
| Instance Name | `nautilus-ec2` |
| Previous Instance Type | `t2.micro` |
| New Instance Type | `t2.nano` |
| AWS Region | `us-east-1` |
| Final Instance State | `running` |

## Solution

### Step 1: Set AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### Step 2: Find the EC2 Instance

```bash
aws ec2 describe-instances \
  --filters "Name=tag:Name,Values=nautilus-ec2" \
  --query 'Reservations[*].Instances[*].{Name:Tags[?Key==`Name`]|[0].Value,InstanceId:InstanceId,Type:InstanceType,State:State.Name}' \
  --output table
```

### Step 3: Check Instance Status

```bash
aws ec2 describe-instance-status \
  --instance-ids i-070ce255d8559c17f \
  --include-all-instances \
  --query 'InstanceStatuses[*].{InstanceState:InstanceState.Name,SystemStatus:SystemStatus.Status,InstanceStatus:InstanceStatus.Status}' \
  --output table
```

Confirmed that both system and instance status checks were `ok`.

### Step 4: Stop the EC2 Instance

```bash
aws ec2 stop-instances \
  --instance-ids i-070ce255d8559c17f
```

Wait until the instance is stopped:

```bash
aws ec2 wait instance-stopped \
  --instance-ids i-070ce255d8559c17f
```

### Step 5: Modify Instance Type

```bash
aws ec2 modify-instance-attribute \
  --instance-id i-070ce255d8559c17f \
  --instance-type "{\"Value\":\"t2.nano\"}"
```

### Step 6: Start the EC2 Instance

```bash
aws ec2 start-instances \
  --instance-ids i-070ce255d8559c17f
```

Wait until the instance is running:

```bash
aws ec2 wait instance-running \
  --instance-ids i-070ce255d8559c17f
```

### Step 7: Verify Final Configuration

```bash
aws ec2 describe-instances \
  --instance-ids i-070ce255d8559c17f \
  --query 'Reservations[*].Instances[*].{Name:Tags[?Key==`Name`]|[0].Value,InstanceId:InstanceId,Type:InstanceType,State:State.Name}' \
  --output table
```

## Final Configuration

| Property | Value |
|---|---|
| Instance Name | `nautilus-ec2` |
| Instance ID | `i-070ce255d8559c17f` |
| Previous Type | `t2.micro` |
| Updated Type | `t2.nano` |
| Final State | `running` |
| Region | `us-east-1` |

## Screenshots

### 1. Task
![EC2 Task](Picture/Screenshots/01-ec2-task.png)

### 2. Solution
![EC2 Solution](Picture/Screenshots/02-ec2-solution.png)

## Key Learnings

- Learned how to identify EC2 instances using AWS CLI.
- Practiced checking EC2 system and instance status checks.
- Learned why an EC2 instance must be stopped before modifying its instance type.
- Practiced modifying instance attributes.
- Learned how to start and verify an EC2 instance.

**Status: Completed Successfully**


