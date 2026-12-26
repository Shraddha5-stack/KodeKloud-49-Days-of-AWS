# Day 29: Establishing Secure Communication Between Public and Private VPCs via VPC Peering

## Objective

Establish private network communication between a public VPC and a private VPC using AWS VPC Peering.

## AWS Resources

| Resource | Details |
|---|---|
| AWS Region | us-east-1 |
| Public VPC | Default VPC |
| Public VPC CIDR | 172.31.0.0/16 |
| Private VPC | devops-private-vpc |
| Private VPC CIDR | 10.1.0.0/16 |
| Private Subnet | devops-private-subnet |
| Private Subnet CIDR | 10.1.1.0/24 |
| Public EC2 | devops-public-ec2 |
| Private EC2 | devops-private-ec2 |
| VPC Peering Name | devops-vpc-peering |
| Peering Connection ID | pcx-0310c2d0a96116290 |

## Implementation Steps

### 1. Create VPC Peering Connection

Created a peering connection between the default public VPC and the private VPC.

```bash
aws ec2 create-vpc-peering-connection \
  --vpc-id vpc-0d193b8fcdeb8a7f6 \
  --peer-vpc-id vpc-0b6629f7e17bd44f4 \
  --region us-east-1
```

Accepted the peering connection and verified that its status became `active`.

### 2. Configure Public VPC Route Table

Added a route to direct traffic toward the private VPC through the peering connection.

- Route Table: `rtb-0334ced3f70f15031`
- Destination: `10.1.0.0/16`
- Target: VPC Peering Connection

### 3. Configure Private VPC Route Table

Added the reverse route to allow communication back to the public VPC.

- Route Table: `rtb-04a96dc5813eb8c55`
- Destination: `172.31.0.0/16`
- Target: VPC Peering Connection

### 4. Configure Security Group

Updated the private EC2 security group to allow ICMP traffic from the public VPC.

- Security Group: `sg-07e2cdf844890ad05`
- Protocol: ICMP
- Source: `172.31.0.0/16`

### 5. Configure SSH Access

Used EC2 Instance Connect to add the AWS client's public SSH key to the public EC2 instance's `ec2-user` authorized keys.

### 6. Test Connectivity

Connected to the public EC2 instance using SSH and tested network connectivity to the private EC2 instance using ping.

Private EC2 IP: `10.1.1.242`

## Screenshots

### Task
![Day 29 Task](Pictures/Screenshots/Day-29-Task.png)

### Solution
![Day 29 Solution](Pictures/Screenshots/Day-29-Solution.png)

## Key Learnings

- Understanding AWS VPC Peering.
- Connecting public and private VPCs.
- Configuring route tables for two-way communication.
- Managing security group ICMP rules.
- Using SSH keys for secure EC2 access.
- Testing private network connectivity using ping.

## Outcome

Successfully established VPC Peering between the default public VPC and the private VPC, configured bidirectional routing, and completed the connectivity test between the EC2 instances.

**Day 29 Completed!**


