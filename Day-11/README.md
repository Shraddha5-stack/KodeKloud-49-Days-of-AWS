# Day 11: Attach Elastic Network Interface (ENI) to EC2 Instance

## Task

The Nautilus DevOps team required attaching an existing Elastic Network Interface named `xfusion-eni` to an EC2 instance named `xfusion-ec2` in the `us-east-1` region.

The task was completed using AWS CLI.

## AWS Configuration

| Property | Value |
|---|---|
| Region | us-east-1 |
| EC2 Instance Name | xfusion-ec2 |
| Instance ID | i-0b63605c2ce2f705b |
| Instance State | running |
| ENI Name | xfusion-eni |
| Network Interface ID | eni-09fd69c51c8921d48 |
| ENI Status | in-use |
| Attachment ID | eni-attach-0ae45c60e40c3af3d |
| Device Index | 1 |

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
  --filters "Name=tag:Name,Values=xfusion-ec2" \
  --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`]|[0].Value,State.Name,Placement.AvailabilityZone]' \
  --output table
```

## Step 4: Find the Elastic Network Interface

```bash
aws ec2 describe-network-interfaces \
  --filters "Name=tag:Name,Values=xfusion-eni" \
  --query 'NetworkInterfaces[*].[NetworkInterfaceId,Description,Status,AvailabilityZone,Attachment.InstanceId]' \
  --output table
```

## Step 5: Attach ENI to EC2

```bash
aws ec2 attach-network-interface \
  --network-interface-id eni-09fd69c51c8921d48 \
  --instance-id i-0b63605c2ce2f705b \
  --device-index 1
```

## Step 6: Verify ENI Attachment

```bash
aws ec2 describe-network-interfaces \
  --network-interface-ids eni-09fd69c51c8921d48 \
  --query 'NetworkInterfaces[*].[NetworkInterfaceId,Status,Attachment.AttachmentId,Attachment.InstanceId,Attachment.DeviceIndex]' \
  --output table
```

### Verification Result

- ENI status: `in-use`
- Attachment ID: `eni-attach-0ae45c60e40c3af3d`
- Attached EC2 instance: `i-0b63605c2ce2f705b`
- Device index: `1`

The ENI was successfully attached to the EC2 instance.

## Screenshots

### 1. Task Instructions

![Day 11 Task](Picture/Screenshots/01-eni-task.png)

### 2. ENI Attached Successfully

![ENI Attachment Verification](Picture/Screenshots/02-eni-attached.png)

## Key Learnings

- Learned how to identify an EC2 instance using AWS CLI.
- Learned how to find an Elastic Network Interface using tags.
- Understood the purpose of an ENI.
- Learned how to attach a secondary network interface to an EC2 instance.
- Understood the device index.
- Verified the ENI attachment using AWS CLI.

**Status: Completed**


