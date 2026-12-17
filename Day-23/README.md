# Day 23: Data Migration Between S3 Buckets Using AWS CLI

## Task Overview
The objective was to migrate all objects from an existing Amazon S3 bucket to a newly created S3 bucket using the AWS CLI.

## AWS Services Used
- Amazon S3
- AWS CLI

## Source and Destination
- **Source bucket:** `nautilus-s3-615775894`
- **Destination bucket:** `nautilus-sync-615775894`
- **AWS Region:** `us-east-1`

## Steps Performed

### 1. Create the destination bucket
```bash
aws s3api create-bucket \
  --bucket nautilus-sync-615775894 \
  --region us-east-1
```

### 2. Migrate data between buckets
```bash
aws s3 sync \
  s3://nautilus-s3-615775894 \
  s3://nautilus-sync-615775894 \
  --region us-east-1
```

### 3. Verify the destination bucket
```bash
aws s3 ls s3://nautilus-sync-615775894 \
  --recursive --summarize --region us-east-1
```

### 4. Compare source and destination
Both buckets contained:
- **Total objects:** 4,127
- **Total size:** 137,468,775 bytes

### 5. Run a dry-run verification
```bash
aws s3 sync \
  s3://nautilus-s3-615775894 \
  s3://nautilus-sync-615775894 \
  --dryrun \
  --region us-east-1
```

The dry-run returned no output, indicating that AWS CLI found no objects requiring synchronization.

## Result
Successfully migrated the S3 bucket data and verified that the source and destination had matching object counts and total sizes.

## Screenshots

### Task
![Day 23 Task](Picture/Screenshots/Day-23-Task.png)

### Solution
![Day 23 Solution](Picture/Screenshots/Day-23-Solution.png)

---
**Status:** Completed  
**Challenge:** KodeKloud Engineer – Day 23

