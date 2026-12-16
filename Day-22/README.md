# Day 22: Configuring Secure SSH Access to an EC2 Instance

## Task Overview

The objective of this task was to launch an EC2 instance and configure secure, passwordless SSH access to its root user using an RSA key pair.

## AWS Configuration

| Configuration | Value |
|---|---|
| EC2 Instance Name | `xfusion-ec2` |
| Instance Type | `t3.micro` |
| Region | `us-east-1` |
| Operating System | Amazon Linux 2023 |
| SSH Port | `22` |
| SSH User | `root` |
| Authentication | RSA SSH Key |
| Instance State | Running |

## Steps Performed

1. Generated an RSA 4096-bit SSH key pair on the AWS client.
2. Created a security group for the EC2 instance.
3. Configured an inbound SSH rule on port 22.
4. Launched an EC2 instance named `xfusion-ec2`.
5. Configured the root user's SSH `authorized_keys` file using EC2 user data.
6. Configured SSH to allow root login using public-key authentication.
7. Connected to the EC2 instance using the private key.
8. Verified root access using the `whoami` command.

## Important AWS CLI Commands

### Generate SSH Key Pair

```bash
ssh-keygen -t rsa -b 4096 -f /root/.ssh/id_rsa -N ""
```

### Create Security Group

```bash
aws ec2 create-security-group \
  --group-name xfusion-ec2-sg \
  --description "Allow SSH access to xfusion-ec2" \
  --vpc-id <vpc-id>
```

### Allow SSH Traffic

```bash
aws ec2 authorize-security-group-ingress \
  --group-id <security-group-id> \
  --protocol tcp \
  --port 22 \
  --cidr <trusted-ip>/32
```

### Launch EC2 Instance

```bash
aws ec2 run-instances \
  --image-id <ami-id> \
  --instance-type t3.micro \
  --count 1 \
  --subnet-id <subnet-id> \
  --security-group-ids <security-group-id> \
  --associate-public-ip-address \
  --user-data file:///root/user-data.sh \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=xfusion-ec2}]'
```

### Connect Through SSH

```bash
ssh -i /root/.ssh/id_rsa root@<public-ip>
```

### Verify Root Access

```bash
whoami
```

Expected output:

```text
root
```

## Screenshots

### Task Screenshot
![SSH Task](Picture/Screenshots/01-ssh-task.png)

### Solution Screenshot
![SSH Solution](Picture/Screenshots/02-ssh-success.png)

## Key Learnings

- Understanding public and private SSH keys.
- Generating RSA key pairs using `ssh-keygen`.
- Configuring SSH access through AWS Security Groups.
- Using EC2 user data to configure an instance during launch.
- Configuring root SSH authentication.
- Connecting to EC2 instances securely using AWS CLI and SSH.

## Conclusion

Successfully launched an Amazon Linux EC2 instance and configured passwordless root SSH access using RSA public-key authentication.


