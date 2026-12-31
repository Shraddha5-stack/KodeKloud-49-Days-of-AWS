# Day 34 – Create a Lambda Function Using CLI

## Overview

In this task, I created and deployed an AWS Lambda function using the AWS CLI on the KodeKloud AWS client host.

The objective was to package a Python script into a ZIP archive and deploy it as a serverless Lambda function.

## AWS Services and Tools Used

- AWS Lambda
- AWS IAM
- AWS CLI
- Python
- ZIP

## Task Requirements

| Configuration | Value |
|---|---|
| Lambda Function Name | `datacenter-lambda-cli` |
| Runtime | Python |
| Python Script | `lambda_function.py` |
| Deployment Package | `function.zip` |
| IAM Execution Role | `lambda_execution_role` |
| Region | `us-east-1` |
| HTTP Status Code | `200` |
| Response Body | `Welcome to KKE AWS Labs!` |

## Implementation Steps

### 1. Create the Python Script

Created `lambda_function.py` with the required Lambda handler.

### 2. Python Code

```python
def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Welcome to KKE AWS Labs!'
    }
```

### 3. Package the Python Script

Created a ZIP deployment package:

```bash
zip function.zip lambda_function.py
```

### 4. Create the Lambda Function

Used AWS CLI to create the Lambda function with:
- Function name: `datacenter-lambda-cli`
- Runtime: Python
- Execution role: `lambda_execution_role`
- Deployment package: `function.zip`

### 5. Verify the Function

Verified the Lambda function configuration and its response.

Expected response:

```json
{
  "statusCode": 200,
  "body": "Welcome to KKE AWS Labs!"
}
```

## Key Learnings

- Learned how to create AWS Lambda functions using AWS CLI.
- Practiced writing Python Lambda handler functions.
- Learned how to package Python code into ZIP deployment files.
- Understood how IAM execution roles are associated with Lambda functions.
- Practiced deploying serverless applications using the command line.

## Screenshots

### Task Screenshot
![Day 34 Task](Pictures/Screenshots/Day-34-Task.png)

### Solution Screenshot
![Day 34 Solution](Pictures/Screenshots/Day-34-Solution.png)

## Conclusion

Successfully completed Day 34 by creating and deploying a Python-based AWS Lambda function using the AWS CLI.

This hands-on exercise strengthened my understanding of serverless computing, Lambda deployment packages, and AWS IAM roles.


