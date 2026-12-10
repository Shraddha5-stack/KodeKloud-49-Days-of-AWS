# Day 16: Create an IAM User

## Task

Create an IAM user named `iamuser_ammar` in the AWS account using AWS CLI.

## AWS Configuration

| Property | Value |
|---|---|
| AWS Service | IAM |
| Resource Type | User |
| Username | iamuser_ammar |
| User ID | AIDAZHLBCAUMLD7G3I64F |
| Path | / |
| Region Context | us-east-1 |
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

### 3. Create IAM User

```bash
aws iam create-user \
  --user-name iamuser_ammar
```

### 4. Verify IAM User Details

```bash
aws iam get-user \
  --user-name iamuser_ammar
```

### 5. List and Verify IAM Users

```bash
aws iam list-users \
  --query "Users[?UserName=='iamuser_ammar'].[UserName,UserId,Arn]" \
  --output table
```

## Final Result

Successfully created and verified the IAM user `iamuser_ammar`.

## Screenshots

### Task Screenshot

![Day 16 Task](Picture/Screenshots/01-iam-user-task.png)

### Solution Screenshot

![Day 16 Solution](Picture/Screenshots/02-iam-user-created.png)

## Key Learnings

- Learned the fundamentals of AWS Identity and Access Management.
- Created an IAM user using AWS CLI.
- Retrieved IAM user details using `get-user`.
- Listed IAM users using `list-users`.
- Understood that IAM is a global AWS service.
- Learned how IAM helps manage identities and access to AWS resources.

---

**Challenge:** 49 Days of AWS  
**Day:** 16

