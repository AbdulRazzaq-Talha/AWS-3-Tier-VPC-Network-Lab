# AWS-3-Tier-VPC-Network-Lab
## Project overview
Built a production-style 3-tier AWS network architecture from scratch using the AWS
Management Console. Designed and deployed a secure, multi-AZ VPC with public and
private subnets, internet and NAT gateways, a bastion host jump server, and
application server — all secured with least-privilege security groups.

## Architecture
- VPC: 10.0.0.0/16 (us-east-1)
- Public Subnet 1a: 10.0.1.0/24 — Bastion Host + NAT Gateway
- Public Subnet 1b: 10.0.2.0/24 — Reserved for ALB (multi-AZ)
- Private Subnet 1a: 10.0.3.0/24 — App Server
- Private Subnet 1b: 10.0.4.0/24 — Reserved for RDS (multi-AZ)

## Services used
| Service | Purpose |
|---|---|
| Amazon VPC | Isolated private network |
| Internet Gateway | Bidirectional internet for public subnets |
| NAT Gateway | Outbound-only internet for private subnet |
| EC2 (Bastion) | Secure SSH jump server — public subnet |
| EC2 (App Server) | Application server — private subnet, no public IP |
| Security Groups | Stateful instance-level firewall rules |
| Route Tables | Public-RT (→ IGW), Private-RT (→ NAT) |
| VPC Flow Logs | Network traffic monitoring via CloudWatch |
| IAM | Least-privilege admin user, MFA enabled |

## Security design
- Bastion-SG: SSH port 22 restricted to MY IP only
- AppServer-SG: SSH port 22 allowed from Bastion-SG only (SG reference, not IP)
- App Server has no public IP — unreachable from internet directly
- MFA enabled on root and IAM user
- Key pair authentication (MyLabKey.pem) — no password auth

## Tests performed
| Test | Expected | Result |
|---|---|---|
| SSH laptop → Bastion (public IP) | Success | PASS |
| SSH Bastion → App-Server (private IP) | Success | PASS |
| App-Server curl checkip.amazonaws.com | Returns NAT/Elastic IP | PASS |
| SSH internet → App-Server directly | Fail (no public IP) | PASS |
| SSH without key to App-Server | Permission denied | PASS |

## Cleanup
All resources terminated and deleted to avoid charges:
EC2 instances terminated → NAT Gateway deleted → Elastic IP released → VPC deleted

## Skills demonstrated
AWS VPC, Subnetting, CIDR, Internet Gateway, NAT Gateway, Route Tables,
Security Groups, EC2, Bastion Host pattern, SSH key pair auth, VPC Flow Logs,
IAM, MFA, Multi-AZ design, AWS Console

