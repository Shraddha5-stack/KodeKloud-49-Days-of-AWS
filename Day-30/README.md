# Day 30 – Configure a NAT Instance for Private EC2 Internet Access

## Objective

Configure a NAT instance to provide internet access to an EC2 instance running in a private subnet without assigning a public IP address to the private instance.

## AWS Services Used

- Amazon EC2
- Amazon VPC
- Internet Gateway (IGW)
- Route Tables
- Security Groups
- NAT Instance
- Amazon S3

## Implementation

1. Used the existing VPC `xfusion-priv-vpc` with CIDR `10.1.0.0/16`.
2. Created a public subnet `xfusion-pub-subnet`.
3. Attached an Internet Gateway to the VPC.
4. Configured the public route table with a default route to the Internet Gateway.
5. Launched an Amazon Linux 2023 EC2 instance named `xfusion-nat-instance`.
6. Created a security group allowing traffic from the VPC CIDR.
7. Disabled source/destination checking on the NAT instance.
8. Installed and enabled iptables.
9. Enabled IPv4 forwarding.
10. Configured iptables masquerading and forwarding rules.
11. Updated the private subnet route table to send internet-bound traffic through the NAT instance.

## Verification

Verified that the private EC2 instance could access the internet through the NAT instance.

The scheduled upload successfully created `xfusion-test.txt` in the S3 bucket:

`xfusion-nat-27611716`

Verified successful uploads using:

```bash
aws s3 ls s3://xfusion-nat-27611716/ --region us-east-1
```

## Key Learnings

- How a NAT instance provides internet access to private EC2 instances.
- Difference between public and private subnets.
- How route tables control network traffic.
- Why source/destination checking must be disabled on a NAT instance.
- How Linux IP forwarding and iptables masquerading work.
- How to troubleshoot traffic blocked by iptables FORWARD rules.

## Result

Successfully configured and tested a NAT instance. The private EC2 instance uploaded files to Amazon S3 without requiring a public IP address.


