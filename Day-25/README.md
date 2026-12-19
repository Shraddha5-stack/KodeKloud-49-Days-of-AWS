# Day 25 – Create an EC2 Instance and Configure a CloudWatch CPU Alarm

## Objective
The objective of this task was to launch an AWS EC2 instance and configure an Amazon CloudWatch alarm to monitor its CPU utilization. The alarm sends notifications through an existing SNS topic when CPU utilization reaches or exceeds 90% for one consecutive 5-minute period.

## AWS Services Used
- Amazon EC2
- Amazon CloudWatch
- Amazon SNS

## Region
`us-east-1` (US East – N. Virginia)

## Resource Configuration

### EC2 Instance
- **Instance Name:** `datacenter-ec2`
- **Instance ID:** `i-03dc69f81eb4a3afd`
- **AMI:** Ubuntu 22.04 LTS
- **Instance Type:** `t2.micro`

### CloudWatch Alarm
- **Alarm Name:** `datacenter-alarm`
- **Namespace:** `AWS/EC2`
- **Metric:** `CPUUtilization`
- **Statistic:** Average
- **Threshold:** >= 90%
- **Period:** 300 seconds (5 minutes)
- **Evaluation Periods:** 1
- **Comparison Operator:** GreaterThanOrEqualToThreshold
- **Alarm Action:** `datacenter-sns-topic`

## Implementation Steps

### 1. Launch the EC2 Instance
Selected an Ubuntu 22.04 LTS AMI and launched a `t2.micro` instance with the name `datacenter-ec2`.

### 2. Retrieve the SNS Topic ARN
Used the AWS CLI to locate the existing SNS topic named `datacenter-sns-topic`.

### 3. Create the CloudWatch Alarm
Created the alarm `datacenter-alarm` using the following configuration:
- Monitor EC2 CPU utilization.
- Calculate the Average statistic.
- Trigger when CPU utilization is greater than or equal to 90%.
- Evaluate one consecutive 5-minute period.
- Send an alarm notification to the existing SNS topic.

### 4. Verify the Alarm
Used `aws cloudwatch describe-alarms` to verify the alarm configuration, including its metric, threshold, period, evaluation periods, comparison operator, and SNS action ARN.

## Verification Result
The CloudWatch alarm configuration was successfully created and verified.

The initial alarm state was `INSUFFICIENT_DATA`, which can occur while CloudWatch is waiting for sufficient metric data.

## Key Learnings
- How to launch an EC2 instance using AWS CLI.
- How to retrieve an existing SNS topic ARN.
- How to configure CloudWatch metric alarms.
- How to monitor EC2 CPU utilization.
- How to connect CloudWatch alarm actions to SNS notifications.

## Screenshots

### Task
![Day 25 Task](Picture/Screenshots/Day-25-Task.png)

### Solution
![Day 25 Solution](Picture/Screenshots/Day-25-Solution.png)

## Conclusion
Successfully launched an Ubuntu EC2 instance and configured a CloudWatch CPU utilization alarm connected to an existing SNS topic. This setup helps monitor instance performance and enables notification-based alerting.


