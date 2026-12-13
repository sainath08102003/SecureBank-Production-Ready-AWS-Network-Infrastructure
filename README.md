# SecureBank: Secure Multi-Tier AWS Network

A two-Availability-Zone VPC built by hand in the AWS console, with a bastion host, NAT gateway, layered security, Flow Logs and a peered reporting VPC.

## Architecture
![alt text](<SecureBank Network Architecture.drawio.png>)

## What I built
- Production VPC 10.10.0.0/16 with 2 public and 2 private subnets
- Bastion host for SSH, NAT gateway for private outbound access
- Security groups and network ACLs
- VPC Flow Logs to CloudWatch
- Reporting VPC 10.20.0.0/16 connected by VPC peering

## Key results
- Direct SSH to a private server fails; SSH through the bastion works
- Port 8080 reachable only from the bastion
- ACCEPT and REJECT records found in Flow Logs
- Peering allows ping only, other ports blocked

## What I learned
The NACL Rule 90 incident occurs when network traffic matches a rule configured with a DENY action. This blocks the affected inbound or outbound traffic, which may cause connectivity issues between network resources. The incident does not change the rule number; Rule 90 remains the same, and it continues to control traffic based on its configured conditions and priority..

## Documents
- Full report: docs/SecureBank-VPC-Report.pdf
- Screenshots: screenshots/

## Limitations
One NAT gateway is shared by both private subnets. Production would use one per zone.