# Day 03 – Create AWS Subnet

## Task

Create a subnet named `datacenter-subnet` in the default VPC in the `us-east-1` region.

### Requirements

- Region: `us-east-1`
- VPC: Default VPC
- Subnet Name: `datacenter-subnet`
- Create the subnet inside the default VPC.

## Solution

### Step 1: Configure AWS Region

```bash
export AWS_DEFAULT_REGION=us-east-1
```

### Step 2: Find the Default VPC

```bash
aws ec2 describe-vpcs \
  --filters Name=isDefault,Values=true \
  --query 'Vpcs[*].{VpcId:VpcId,CIDR:CidrBlock}' \
  --output table
```

Default VPC ID:

`vpc-053baa8c13f8c6b40`

VPC CIDR:

`172.31.0.0/16`

### Step 3: Create the Subnet

```bash
VPC_ID=$(aws ec2 describe-vpcs \
  --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' \
  --output text)

SUBNET_ID=$(aws ec2 create-subnet \
  --vpc-id "$VPC_ID" \
  --cidr-block 172.31.96.0/20 \
  --availability-zone us-east-1a \
  --query 'Subnet.SubnetId' \
  --output text)
```

### Step 4: Add a Name Tag

```bash
aws ec2 create-tags \
  --resources "$SUBNET_ID" \
  --tags Key=Name,Value=datacenter-subnet
```

### Step 5: Verify the Subnet

```bash
aws ec2 describe-subnets \
  --subnet-ids "$SUBNET_ID" \
  --query 'Subnets[*].{Name:Tags[?Key==`Name`]|[0].Value,SubnetId:SubnetId,VPC:VpcId,CIDR:CidrBlock,AZ:AvailabilityZone}' \
  --output table
```

## Final Configuration

| Property | Value |
|---|---|
| Region | us-east-1 |
| Subnet Name | datacenter-subnet |
| Subnet ID | subnet-0dde84fd51f331d3d |
| VPC ID | vpc-053baa8c13f8c6b40 |
| VPC CIDR | 172.31.0.0/16 |
| Subnet CIDR | 172.31.96.0/20 |
| Availability Zone | us-east-1a |
| Status | Successfully Created |

## Screenshots

### 1. Subnet Creation

![Subnet Creation](Picture/Screenshots/01-subnet-creation.png)

### 2. Subnet Verification

![Subnet Verification](Picture/Screenshots/02-subnet-verification.png)

## Key Learnings

- A VPC is a logically isolated network in AWS.
- A subnet is a smaller network range inside a VPC.
- A subnet belongs to one Availability Zone.
- CIDR blocks define IP address ranges.
- AWS resource tags help identify and organize resources.

**Status: Completed Successfully**

