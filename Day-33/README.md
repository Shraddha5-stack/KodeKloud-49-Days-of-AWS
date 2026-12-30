# Day 33 – Deploy an AWS Lambda Function

## Overview

In this task, I created and deployed an AWS Lambda function using the AWS Management Console. The function returns a custom greeting message with an HTTP status code of 200.

## Services Used

- AWS Lambda
- AWS IAM
- Python

## Task Requirements

| Configuration | Value |
|---|---|
| Function Name | `nautilus-lambda` |
| Runtime | Python |
| IAM Execution Role | `lambda_execution_role` |
| Response Body | `Welcome to KKE AWS Labs!` |
| Status Code | `200` |
| AWS Region | `us-east-1` |

## Implementation

1. Opened the AWS Management Console.
2. Selected the `us-east-1` region.
3. Navigated to AWS Lambda.
4. Created a Lambda function named `nautilus-lambda`.
5. Selected Python as the runtime.
6. Created and assigned the IAM execution role `lambda_execution_role`.
7. Added the Python code to return the required greeting message.
8. Deployed the Lambda function.
9. Tested the function and verified the response.

## Python Lambda Function

```python
import json

def lambda_handler(event, context):
    return {
        'statusCode': 200,
        'body': 'Welcome to KKE AWS Labs!'
    }
```

## Expected Output

```json
{
    "statusCode": 200,
    "body": "Welcome to KKE AWS Labs!"
}
```

## Key Learnings

- Learned how to create and deploy an AWS Lambda function.
- Understood how to configure a Python runtime.
- Learned the purpose of IAM execution roles.
- Practiced returning HTTP status codes and response bodies.
- Understood the basics of serverless computing.

## Screenshots

### Task
`Pictures/Screenshots/Day-33-Task.png`

### Solution
`Pictures/Screenshots/Day-33-Solution.png`

## Conclusion

Successfully created and deployed the `nautilus-lambda` function using AWS Lambda and Python. Verified that it returns the required greeting message with HTTP status code 200.

This task provided practical experience with AWS serverless computing and Lambda deployment.


