# AWS VPC Peering Project

**Track:** AWS Architect Associate  
**Student:** Sanjay Kushwaha  
**Batch:** [Aws With Devopes Internship B-2]  
**Region:** Asia Pacific (Mumbai) — `ap-south-1`  
**Completion date:** 2026-12-04  
**Project status:** Connectivity tests completed; cleanup evidence must be added after AWS resources are deleted.

## 1. Project objective
Connect two isolated AWS VPCs using VPC Peering and validate private IPv4 connectivity between EC2 instances. Demonstrate baseline connectivity, a controlled ICMP failure, and recovery.

## 2. Architecture
See [`architecture/architecture-diagram.png`](architecture/architecture-diagram.png).

## 3. Resource inventory

| Resource | Name | Configuration / actual private IP | AWS resource ID |
|---|---|---|---|
| VPC A | `ewb-vpc-a` | `10.10.0.0/16` | **[ADD vpc- ID]** |
| VPC B | `ewb-vpc-b` | `10.20.0.0/16` | **[ADD vpc- ID]** |
| Public subnet A | `ewb-a-public` | `10.10.1.0/24` | **[ADD subnet- ID]** |
| Private subnet A | `ewb-a-private` | `10.10.2.0/24` | **[ADD subnet- ID]** |
| Private subnet B | `ewb-b-private` | `10.20.1.0/24` | **[ADD subnet- ID]** |
| Internet gateway | `ewb-igw-a` | Attached to VPC A | **[ADD igw- ID]** |
| VPC peering | `ewb-a-b-peer` | Active; A requests, B accepts | **[ADD pcx- ID]** |
| Bastion EC2 | `ewb-bastion` | Private IP `10.10.1.173` | **[ADD i- ID]** |
| App-A EC2 | `ewb-app-a` | Private IP `10.10.2.229` | **[ADD i- ID]** |
| App-B EC2 | `ewb-app-b` | Private IP `10.20.1.245` | **[ADD i- ID]** |

> IDs are deliberately marked for completion: retrieve the exact IDs from your AWS console. Do not guess them or publish account credentials.

## 4. Route tables and subnet associations

| Route table | Associated subnet | Routes |
|---|---|---|
| `ewb-rt-a-public` | `ewb-a-public` | `10.10.0.0/16 → local`; `0.0.0.0/0 → ewb-igw-a`; `10.20.0.0/16 → ewb-a-b-peer` |
| `ewb-rt-a-private` | `ewb-a-private` | `10.10.0.0/16 → local`; `10.20.0.0/16 → ewb-a-b-peer` |
| `ewb-rt-b-private` | `ewb-b-private` | `10.20.0.0/16 → local`; `10.10.0.0/16 → ewb-a-b-peer` |

Confirm the exact subnet associations in the Route Tables console and attach screenshots.

## 5. Security groups

| Security group | Attached role | Inbound rules to document |
|---|---|---|
| `ewb-sg-bastion` | Bastion | SSH TCP 22 from your administrator public IP (`My IP`) |
| `ewb-sg-app-a` | App-A | SSH TCP 22 from Bastion `10.10.1.173/32`; ICMP Echo Request from App-B `10.20.1.245/32` |
| `ewb-sg-app-b` | App-B | SSH TCP 22 from Bastion `10.10.1.173/32`; ICMP Echo Request from App-A `10.10.2.229/32` |

Add the exact security-group IDs and screenshots of the inbound rules. If you changed any rule during the controlled failure, show both the temporary test state and restored state.

## 6. Validation evidence

### Baseline / forward and reverse connectivity
- App-A → App-B: `ping -c 4 10.20.1.245` — successful, 4/4 replies, 0% packet loss.
- App-B → App-A: `ping -c 4 10.10.2.229` — successful, 4/4 replies, 0% packet loss.

### SSH proof
- Windows PowerShell → Bastion → App-B SSH access was successfully established during the lab.
- Add a screenshot showing the App-B shell prompt and `hostname` / `ip -4 addr` output. Do not include or upload the PEM private key.

### Controlled ICMP failure and recovery
- Failure test: temporarily removed the App-B security group ICMP inbound rule allowing source `10.10.2.229/32`. App-A ping to App-B then failed (100% packet loss).
- Recovery: restored the ICMP inbound rule. App-A ping to App-B succeeded again (4/4 replies, 0% loss).
- Explanation: VPC peering and routes remained in place; the security group stateful inbound filter blocked ICMP Echo Request during the failure test. Restoring the rule restored connectivity.

## 7. Cleanup evidence — REQUIRED BEFORE FINAL SUBMISSION
The lab record available for this README confirms successful tests, but does **not** confirm that AWS resources have been deleted. After capturing evidence, delete the lab resources you no longer need and add:
- Screenshot of EC2 Instances showing the three lab instances terminated.
- Screenshot of VPC Peering showing the connection deleted (if deleting the lab).
- Screenshot of VPC resources showing lab-only VPCs/subnets/route tables/security groups/IGW removed, where applicable.
- Screenshot or billing-cost view showing no remaining billable lab compute resources, if available.
- Record cleanup date and any resources intentionally retained.

Do not state that cleanup is complete until it has actually been verified in AWS.

## 8. What I learned
- How VPC CIDR blocks and subnet CIDRs define private network address space.
- How route tables and subnet associations determine where traffic is sent.
- How an active VPC Peering connection enables private routing between VPCs when both sides have reciprocal routes.
- How security group inbound rules affect ICMP and SSH access.
- How to test connectivity in both directions, isolate a security-group failure, and verify recovery.
- Why actual assigned private IPs and resource IDs must be recorded as deployment evidence.

## 9. Screenshot checklist
See [`screenshots/README.md`](screenshots/README.md).

## 10. Security
Never commit `.pem` files, private keys, passwords, AWS access keys, session tokens, or unredacted account identifiers. Review screenshots before publishing; redact account IDs and public IPs if they are not needed for assessment.
