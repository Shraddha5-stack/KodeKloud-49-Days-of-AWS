# Day 12: Attach EBS Volume to EC2 Instance

## Task

The Nautilus DevOps team required attaching an existing EBS volume named `datacenter-volume` to an EC2 instance named `datacenter-ec2` in the `us-east-1` region.

The volume had to be attached using the device name `/dev/sdb`.

## AWS Configuration

| Property | Value |
|---|---|
| Region | us-east-1 |
| EC2 Instance Name | datacenter-ec2 |
| Instance ID | i-0b41f795164175404 |
| Instance State | running |
| Volume Name | datacenter-volume |
| Volume ID | vol-0bdc5d1b0542b4fe6 |
| Volume Size | 5 GiB |
| Volume Type | gp2 |
| Device Name | /dev/sdb |
| Volume State | in-use |
| Attachment State | attached |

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
  --filters "Name=tag:Name,Values=datacenter-ec2" \
  --query 'Reservations[*].Instances[*].[InstanceId,Tags[?Key==`Name`]|[0].Value,State.Name,Placement.AvailabilityZone]' \
  --output table
```

## Step 4: Find the EBS Volume

```bash
aws ec2 describe-volumes \
  --filters "Name=tag:Name,Values=datacenter-volume" \
  --query 'Volumes[*].[VolumeId,Size,VolumeType,State,AvailabilityZone,Attachments[0].InstanceId]' \
  --output table
```

## Step 5: Attach EBS Volume

```bash
aws ec2 attach-volume \
  --volume-id vol-0bdc5d1b0542b4fe6 \
  --instance-id i-0b41f795164175404 \
  --device /dev/sdb
```

## Step 6: Verify Volume Attachment

```bash
aws ec2 describe-volumes \
  --volume-ids vol-0bdc5d1b0542b4fe6 \
  --query 'Volumes[*].[VolumeId,State,Attachments[0].InstanceId,Attachments[0].Device,Attachments[0].State]' \
  --output table
```

### Verification Result

- Volume state: `in-use`
- Attachment state: `attached`
- Instance ID: `i-0b41f795164175404`
- Device name: `/dev/sdb`

**Result:** The EBS volume was successfully attached to the EC2 instance using the required device name.

## Screenshots

### 1. Task Instructions

![Day 12 Task](Picture/Screenshots/01-ebs-volume-task.png)

### 2. EBS Volume Attached Successfully

![EBS Volume Attachment](Picture/Screenshots/02-ebs-volume-attached.png)

## Key Learnings

- Learned how to identify EC2 instances using AWS CLI.
- Learned how to find EBS volumes using tags.
- Understood the relationship between EC2 and EBS.
- Learned how to attach an EBS volume using `attach-volume`.
- Practiced specifying a device name using `/dev/sdb`.
- Verified the attachment state using `describe-volumes`.

**Status: Completed**


