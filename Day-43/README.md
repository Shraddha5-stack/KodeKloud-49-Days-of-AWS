# Day 43 – Attach IAM Policy to IAM User

## Task Overview
The task was to attach an existing IAM managed policy named `iampolicy_mark` to an existing IAM user named `iamuser_mark`.

## AWS Details

| Configuration | Value |
|---|---|
| AWS Service | IAM |
| Region | us-east-1 |
| IAM User | iamuser_mark |
| IAM Policy | iampolicy_mark |
| Status | Successfully attached |

## AWS CLI Commands

### 1. Set AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Find the IAM Policy ARN

```bash
aws iam list-policies --scope Local \
  --query "Policies[?PolicyName=='iampolicy_mark'].Arn" \
  --output text
```

### 4. Attach Policy to IAM User

```bash
aws iam attach-user-policy \
  --user-name iamuser_mark \
  --policy-arn arn:aws:iam::063049595469:policy/iampolicy_mark
```

### 5. Verify Policy Attachment

```bash
aws iam list-attached-user-policies \
  --user-name iamuser_mark \
  --output table
```

## Verification

The output confirmed that `iampolicy_mark` was successfully attached to `iamuser_mark`.

## Screenshots

### Task
![Day 43 Task](Picture/Screenshots/01-iam-policy-task.png)

### Solution
![Day 43 Solution](Picture/Screenshots/02-iam-policy-attached.png)

## Key Learnings

- Learned how to attach an IAM managed policy to an IAM user.
- Understood the purpose of `attach-user-policy`.
- Learned how to verify attached policies using `list-attached-user-policies`.
- Practiced IAM management using AWS CLI.

**Status: Completed Successfully**

