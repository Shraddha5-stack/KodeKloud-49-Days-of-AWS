# Day 18 – Create IAM Policy

## Task Overview
Created a customer-managed IAM policy named `iampolicy_kirsty` using AWS CLI.

The policy grants read-only access to EC2 information, allowing users to view:
- EC2 Instances
- Amazon Machine Images (AMIs)
- EBS Snapshots

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | IAM |
| Region | us-east-1 |
| Policy Name | iampolicy_kirsty |
| Policy Type | Customer-managed policy |
| Policy Version | v1 |
| Status | Successfully created |

## IAM Policy Permissions

The policy includes these read-only EC2 actions:

| Permission | Purpose |
|---|---|
| ec2:DescribeInstances | View EC2 instances |
| ec2:DescribeImages | View AMIs |
| ec2:DescribeSnapshots | View EBS snapshots |

## AWS CLI Commands

### 1. Set AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### 2. Verify AWS Identity

```bash
aws sts get-caller-identity
```

### 3. Create Policy JSON File

```bash
cat > iampolicy_kirsty.json <<'EOF'
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ec2:DescribeInstances",
        "ec2:DescribeImages",
        "ec2:DescribeSnapshots"
      ],
      "Resource": "*"
    }
  ]
}
EOF
```

### 4. Create IAM Policy

```bash
aws iam create-policy \
  --policy-name iampolicy_kirsty \
  --policy-document file://iampolicy_kirsty.json
```

### 5. Verify Policy

```bash
aws iam get-policy \
  --policy-arn arn:aws:iam::766182622417:policy/iampolicy_kirsty
```

### 6. Verify Policy Permissions

```bash
aws iam get-policy-version \
  --policy-arn arn:aws:iam::766182622417:policy/iampolicy_kirsty \
  --version-id v1
```

## Policy ARN

```text
arn:aws:iam::766182622417:policy/iampolicy_kirsty
```

## Screenshots

### Task
![Day 18 Task](Picture/Screenshots/01-iam-policy-task.png)

### Solution
![Day 18 Solution](Picture/Screenshots/02-iam-policy-created.png)

## Key Learnings

- Learned how to create a customer-managed IAM policy.
- Understood how IAM policies define permissions.
- Practiced granting read-only EC2 access using `Describe` actions.
- Learned how to verify policy metadata and permissions using AWS CLI.
- Understood that creating a policy does not automatically attach it to a user, group, or role.

**Status: Completed Successfully**

