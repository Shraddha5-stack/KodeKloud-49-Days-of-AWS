# Day 17: Create IAM Group

## Task

Create an IAM group named `iamgroup_rose` in the AWS account using AWS CLI.

## Requirements

- IAM Group Name: `iamgroup_rose`
- AWS Region Context: `us-east-1`

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | IAM |
| Resource Type | Group |
| Group Name | iamgroup_rose |
| Group ID | AGPASVQZUG5JZFM7DEAQI |
| Path | / |
| Users in Group | 0 |
| Status | Successfully Created |

## Solution Using AWS CLI

### 1. Configure AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Create IAM Group

```bash
aws iam create-group \
  --group-name iamgroup_rose
```

### 4. Get IAM Group Details

```bash
aws iam get-group \
  --group-name iamgroup_rose
```

### 5. List and Verify IAM Groups

```bash
aws iam list-groups \
  --query "Groups[?GroupName=='iamgroup_rose'].[GroupName,GroupId,Arn]" \
  --output table
```

## Final Result

Successfully created and verified the IAM group `iamgroup_rose`.

The group currently has no users assigned, which is acceptable for this task.

## Screenshots

### Task Screenshot

![Day 17 Task](Picture/Screenshots/01-iam-group-task.png)

### Solution Screenshot

![Day 17 Solution](Picture/Screenshots/02-iam-group-created.png)

## Key Learnings

- Learned how to create IAM groups using AWS CLI.
- Retrieved IAM group details using `get-group`.
- Listed IAM groups using `list-groups`.
- Understood how IAM groups help manage permissions for multiple users.
- Learned that IAM is a global AWS service.

---

**Challenge:** 49 Days of AWS  
**Day:** 17


