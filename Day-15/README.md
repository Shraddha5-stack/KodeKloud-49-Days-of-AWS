# Day 15: Create an EBS Snapshot

## Task

Create a snapshot of an existing EBS volume named `xfusion-vol` in the AWS `us-east-1` region.

### Requirements

- Snapshot Name: `xfusion-vol-ss`
- Description: `xfusion Snapshot`
- Final Snapshot Status: `completed`

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | Amazon EC2 / EBS |
| Region | us-east-1 |
| Volume Name | xfusion-vol |
| Volume ID | vol-06f9850af0259accc |
| Snapshot Name | xfusion-vol-ss |
| Snapshot ID | snap-0180136bea1ca552d |
| Description | xfusion Snapshot |
| Volume Size | 5 GiB |
| Final Status | completed |

## Solution Using AWS CLI

### 1. Set AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Find the EBS Volume

```bash
aws ec2 describe-volumes \
  --filters "Name=tag:Name,Values=xfusion-vol" \
  --query "Volumes[*].[VolumeId,State,Size,AvailabilityZone]" \
  --output table
```

### 4. Create the EBS Snapshot

```bash
aws ec2 create-snapshot \
  --volume-id vol-06f9850af0259accc \
  --description "xfusion Snapshot" \
  --tag-specifications 'ResourceType=snapshot,Tags=[{Key=Name,Value=xfusion-vol-ss}]'
```

### 5. Wait for Snapshot Completion

```bash
aws ec2 wait snapshot-completed \
  --snapshot-ids snap-0180136bea1ca552d
```

### 6. Verify Snapshot Status

```bash
aws ec2 describe-snapshots \
  --snapshot-ids snap-0180136bea1ca552d \
  --query "Snapshots[*].[SnapshotId,Description,State]" \
  --output table
```

**Result:** Snapshot successfully created and verified with status `completed`.

## Screenshots

### Task Screenshot

![Day 15 Task](Picture/Screenshots/01-ebs-snapshot-task.png)

### Solution Screenshot

![Day 15 Solution](Picture/Screenshots/02-ebs-snapshot-completed.png)

## Key Learnings

- Learned how to identify EBS volumes using AWS CLI.
- Created an EBS snapshot using `create-snapshot`.
- Added a Name tag and description to the snapshot.
- Used the AWS CLI waiter to monitor snapshot completion.
- Verified the final snapshot status using `describe-snapshots`.
- Understood how EBS snapshots help with data backup and recovery.

---

**Challenge:** 49 Days of AWS  
**Day:** 

