# Essentials

* **IAM user**: gchoy
* **Account ID**: 398018169858

## Networking

* **VPC ID**: vpc-0e505bbfc0084b071
* **VPC CIDR**: 10.0.0.0/16

### Subnets

| **Name**        | **CIDR Block**    | **ARN**                     |
|-----------------|-------------------|---------------------------------|
| `main-subnet-public1-ap-southeast-2a` | 10.0.1.0/24       | `arn:aws:ec2:ap-southeast-2:398018169858:subnet/subnet-032489051af339b0f`        |
| `main-subnet-public2-ap-southeast-2b` | 10.0.2.0/24       | `arn:aws:ec2:ap-southeast-2:398018169858:subnet/subnet-09936b1d99c57b6cf`        |
| Reserved        | 10.0.3.0/24       | Future public resources         |
| `main-subnet-private1-ap-southeast-2a`| 10.0.10.0/24      | `arn:aws:ec2:ap-southeast-2:398018169858:subnet/subnet-0803188b621d8cfda`       |
| `main-subnet-private2-ap-southeast-2b`| 10.0.11.0/24      | `arn:aws:ec2:ap-southeast-2:398018169858:subnet/subnet-04b5c4d447795d6f9`       |
| Reserved        | 10.0.20.0/24      | Future database subnet        |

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

* SSH: `ssh -i "aws-ec2.pem" ec2-user@52.62.129.136`
* Amazon Linux - some gimped down crap
* Install redis-cli: `sudo dnf install redis6.aarch64`
* Connect: `redis6-cli -h shared-cache-cluster.m18jqs.0001.apse2.cache.amazonaws.com`

# Resources

## ElastiCache

* Deployed to the private subnet group: ``
* The purpose of a subnet group is if you want it to span multiple availability zones potentially. 

Don't mix private and public subnets?

## API Gateway

Doesn't need a VPC?

# Authentication

## HCP Terraform Authenticating to AWS

* Use [OIDC provider](https://developer.hashicorp.com/terraform/cloud-docs/workspaces/dynamic-provider-credentials/aws-configuration)
* IAM Role: `arn:aws:iam::398018169858:role/HcpTerraformRole`
* The IAM policies attached would be quite extensive for any AWS services it deploys/manages
* The IAM trust relationship defines the HCP Terraform OIDC configuration

## GitHub Actions Authenticating to AWS

* Use OIDC provider
* IAM Role: `[GitHubActionsRole](GitHubActionsRole`
* The IAM policies only have Lambda deployments