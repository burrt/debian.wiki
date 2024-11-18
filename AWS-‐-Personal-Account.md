# Essentials

* IAM user: gchoy
* Account ID: 398018169858

## Networking

VPC ID: 
VPC CIDR: 10.0.0.0/16

Proposed networking:

| **Type**        | **CIDR Block**    | **Purpose**                     |**Name**|
|-----------------|-------------------|---------------------------------|---|
| Public Subnet 1 | 10.0.1.0/24       | Public resources in AZ 1        ||
| Public Subnet 2 | 10.0.2.0/24       | Public resources in AZ 2        ||
| Reserved        | 10.0.3.0/24       | Future public resources         ||
| Private Subnet 1| 10.0.10.0/24      | Private resources in AZ 1       ||
| Private Subnet 2| 10.0.11.0/24      | Private resources in AZ 2       ||
| Reserved        | 10.0.20.0/24      | Database subnet        ||

The idea to split the IP blocks into large, obvious blocks so that they can be easily distinguished.

### Security Groups

Essentially virtual firewalls. 

* Need to allow public access 0.0.0.0/24 to VPC -> public subnets? Jump host
    * In: SSH (port 22) from your IP address (203.0.113.0/32), so you can SSH into the bastion host.
    * Out: All Traffic allowed to access resources in the VPC, including the Redis instance.
* SG for Jump host -> Redis
    * In: Allow traffic on port 6379 (the default Redis port) from the Bastion Host.
    * Out: Allow all outbound traffic to communicate with other resources in the VPC, or you can restrict as needed.

### EC2 Jump Box

Spin up a tiny EC2 instance to serve as a jump host in the public subnet. Apply a security group to the EC2 for it to allow public -> private subnet access, IAM roles/permissions for other AWS services, and then finally SSH port forwarding.

Use an AWS Elastic IP (static).

# Resources

## ElastiCache

Deploy a non-clustered Redis instance to <private subnet> but it may require a subnet group - can create a subnet group with just the single subnet. The purpose of a subnet group is if you want it to span multiple availability zones potentially. Don't mix private and public subnets?

## API Gateway

Doesn't need a VPC?

