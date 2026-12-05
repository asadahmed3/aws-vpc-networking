# AWS VPC Networking with a Bastion Host

I built a VPC from scratch with a public subnet, a private subnet, and three EC2 instances. I wanted to SSH into the private instance from my MacBook without giving it a public IP, while still letting it make outbound internet requests.

## Architecture

![AWS VPC showing SSH through the bastion, separate access to the public EC2, and outbound internet routing through the NAT Gateway](aws-vpc-photos/docs/images/aws-vpc-architecture.png)

## What I built

I put the public EC2 and the bastion in `as1-public-sub`, then launched the private EC2 in `as1-private-sub` without a public IP. Both subnets belong to `as1-vpc`.

| Instance | Security group | Inbound access |
| --- | --- | --- |
| `as1-public-ec2` | `as1-public-sg` | SSH and HTTP from my public IP |
| `as1-bastion` | `as1-bastion-sg` | SSH from my public IP |
| `as1-private-ec2` | `as1-private-sg` | SSH from the bastion only |

![EC2 console listing the public instance, private instance, and bastion](aws-vpc-photos/docs/images/ec2-instances.png)

![EC2 console listing the security groups and showing the bastion security group details](aws-vpc-photos/docs/images/security-groups.png)

I attached `as1-igw` to the VPC and put `as1-nat` in the public subnet with an Elastic IP. Each subnet had a different default route.

| Subnet | Route table | IPv4 default route |
| --- | --- | --- |
| `as1-public-sub` | `as1-public-route` | `0.0.0.0/0` → `as1-igw` |
| `as1-private-sub` | `as1-private-route` | `0.0.0.0/0` → `as1-nat` |

The private EC2 sends internet-bound traffic to the NAT Gateway. The NAT Gateway then uses the public subnet’s route to the Internet Gateway.

## What broke

### SSH and HTTP to the public EC2 failed

I had added the Internet Gateway route to `as1-public-route`, but I’d forgotten to associate that table with the public subnet. The subnet was still using the VPC’s main route table, so replies to my MacBook had no route through the Internet Gateway.

I associated `as1-public-route` with `as1-public-sub`. That made the subnet use the route I’d already created.

![Public subnet details showing the association with as1-public-route](aws-vpc-photos/docs/images/public-subnet-route-association.png)

### An outbound rule blocked an SSH test

While testing, I tried to SSH from the public EC2 to the private EC2. I’d set the public instance’s outbound rule to allow traffic only to my laptop’s public IP, so it couldn’t start an SSH connection to the private instance’s IP.

For that test, I allowed all outbound traffic on the public instance and retried the connection. It worked. That told me to check the source instance’s outbound rules when it starts a new connection. In the final design, only the bastion can SSH into the private EC2.

## How I verified bastion access

From my MacBook, I connected to the bastion using SSH agent forwarding. Once I was on the bastion, I opened a second SSH session to the private EC2 using its private IP. The terminal capture shows both logins.

![Terminal capture showing an SSH login to the bastion followed by a login to the private EC2](aws-vpc-photos/docs/images/bastion-ssh-verification.png)
