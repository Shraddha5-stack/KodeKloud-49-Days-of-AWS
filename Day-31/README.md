# Day 31 – Create a Private RDS Instance on AWS

## Task Overview

The Nautilus Development Team required a private and reliable database solution for application development and testing.

The objective was to provision a private Amazon RDS instance using MySQL with a Free Tier-compatible configuration.

## AWS Services Used

- Amazon RDS
- Amazon VPC
- DB Subnet Groups
- AWS CLI

## Configuration

| Parameter | Value |
|---|---|
| DB Instance Identifier | xfusion-rds |
| Database Engine | MySQL |
| Engine Version | 8.4.13 |
| Instance Class | db.t3.micro |
| Storage Type | General Purpose SSD (gp2) |
| Allocated Storage | 20 GiB |
| Maximum Storage | 22 GiB |
| Storage Autoscaling | Enabled |
| Public Access | Disabled |
| Region | us-east-1 |
| DB Subnet Group | xfusion-rds-subnet-group |
| Final Status | available |

## Implementation Steps

1. Verified AWS account identity using AWS CLI.
2. Identified the existing VPC and available subnets.
3. Created a DB subnet group across multiple Availability Zones.
4. Checked available MySQL 8.4 engine versions.
5. Created the RDS instance named `xfusion-rds`.
6. Configured the instance class as `db.t3.micro`.
7. Configured 20 GiB gp2 storage with autoscaling up to 22 GiB.
8. Disabled public accessibility to keep the database private.
9. Monitored the RDS instance until its status became `available`.

## Verification

Command used:

```bash
aws rds describe-db-instances \
  --db-instance-identifier xfusion-rds \
  --region us-east-1 \
  --query 'DBInstances[0].{Identifier:DBInstanceIdentifier,Status:DBInstanceStatus,Engine:Engine,Version:EngineVersion,Class:DBInstanceClass,Storage:AllocatedStorage,MaxStorage:MaxAllocatedStorage,PublicAccess:PubliclyAccessible}' \
  --output table
```

### Final Result

- RDS instance created successfully.
- MySQL 8.4.13 configured.
- Instance class verified as `db.t3.micro`.
- Storage autoscaling maximum verified as 22 GiB.
- Public accessibility disabled.
- Final status: **available**.

## Screenshots

### Task
![Day 31 Task](Pictures/Screenshots/Day-31-Task.png)

### Solution
![Day 31 Solution](Pictures/Screenshots/Day-31-Solution.png)

## Key Learnings

- Understanding Amazon RDS.
- Creating DB subnet groups.
- Deploying private database instances.
- Configuring storage autoscaling.
- Monitoring RDS provisioning using AWS CLI.

## Conclusion

Successfully provisioned and verified a private MySQL RDS instance using AWS CLI as part of the KodeKloud AWS challenge.

**Day 31 Completed!**


