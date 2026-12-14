# Day 20 – Create IAM Role

## Task Overview

Created an IAM role named `iamrole_jim` using AWS CLI.

The role allows the Amazon EC2 service to assume it and has the existing customer-managed IAM policy `iampolicy_jim` attached.

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | IAM |
| Region | us-east-1 |
| Role Name | iamrole_jim |
| Trusted Entity | AWS Service |
| Use Case | EC2 |
| Attached Policy | iampolicy_jim |
| Status | Successfully created |

## Step 1: Configure AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

## Step 2: Verify AWS Identity

```bash
aws sts get-caller-identity
```

## Step 3: Check Existing IAM Policy

```bash
aws iam list-policies \
  --scope Local \
  --query "Policies[?PolicyName=='iampolicy_jim'].[PolicyName,Arn]" \
  --output table
```

## Step 4: Create EC2 Trust Policy

Create `ec2-trust-policy.json`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

## Step 5: Create IAM Role

```bash
aws iam create-role \
  --role-name iamrole_jim \
  --assume-role-policy-document file://ec2-trust-policy.json
```

## Step 6: Attach IAM Policy

```bash
aws iam attach-role-policy \
  --role-name iamrole_jim \
  --policy-arn arn:aws:iam::649428214798:policy/iampolicy_jim
```

## Step 7: Verify Attached Policy

```bash
aws iam list-attached-role-policies \
  --role-name iamrole_jim
```

## Key Learnings

- Learned how to create an IAM role using AWS CLI.
- Understood IAM trust policies.
- Learned how EC2 assumes an IAM role.
- Practiced attaching an existing customer-managed policy.
- Verified attached policies using AWS CLI.

## Screenshots

### Task Screenshot

![Day 20 Task](Picture/Screenshots/01-iam-role-task.png)

### Solution Screenshot

![Day 20 Solution](Picture/Screenshots/02-iam-role-created.png)

**Status: Completed Successfully**

