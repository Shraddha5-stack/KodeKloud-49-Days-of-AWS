# Day 35 – Deploying and Managing Applications on AWS

## Overview

In this task, I deployed and configured a PHP application on an AWS EC2 instance and connected it to a private Amazon RDS MySQL database.

The goal was to establish secure communication between the EC2 web server and the RDS database and verify the application through a web browser.

## AWS Services and Technologies Used

- Amazon EC2
- Amazon RDS
- MySQL 8.4.5
- AWS IAM
- Security Groups
- Linux
- PHP
- SSH

## Task Configuration

| Component | Configuration |
|---|---|
| EC2 Instance | `xfusion-ec2` |
| RDS Instance | `xfusion-rds` |
| Database Engine | MySQL 8.4.5 |
| DB Instance Class | `db.t3.micro` |
| Storage Type | gp2 |
| Allocated Storage | 20 GiB |
| Master Username | `xfusion_admin` |
| Initial Database | `xfusion_db` |
| Web Server Port | 80 |
| MySQL Port | 3306 |
| Region | us-east-1 |

## Implementation Steps

### 1. Create the RDS Instance

- Created a private RDS instance named `xfusion-rds`.
- Selected MySQL 8.4.5.
- Configured the instance as `db.t3.micro`.
- Selected gp2 storage with 20 GiB.
- Created the initial database `xfusion_db`.

### 2. Configure Security Groups

- Allowed MySQL traffic on port 3306 from the EC2 instance.
- Allowed HTTP traffic on port 80 for web application access.

### 3. Configure SSH Access

- Generated an SSH key on the AWS client host if one did not already exist.
- Added the public key to the root user's authorized keys on the EC2 instance.
- Established passwordless SSH access.

### 4. Deploy the PHP Application

- Copied `index.php` from the AWS client host to `/var/www/html/` on EC2.
- Updated the PHP database connection settings to connect to the private RDS endpoint.
- Configured the application to use the `xfusion_db` database.

### 5. Verify the Application

Accessed the EC2 instance through its public IP address in a browser.

Expected application message:

```text
Connected successfully
```

## Key Learnings

- Learned how to deploy a PHP application on Amazon EC2.
- Practiced creating and configuring a private Amazon RDS instance.
- Understood EC2-to-RDS connectivity.
- Configured security groups for HTTP and MySQL traffic.
- Practiced SSH key-based authentication.
- Connected a PHP application to a MySQL database.

## Screenshots

### Task Screenshot

![Day 35 Task](Pictures/Screenshots/Day-35-Task.png)

### Solution Screenshot

![Day 35 Solution](Pictures/Screenshots/Day-35-Solution.png)

## Conclusion

Successfully completed Day 35 by deploying a PHP application on Amazon EC2 and connecting it to a private Amazon RDS MySQL database.

Verified the database connectivity through the browser with the expected `Connected successfully` message.


