# Project notes

## Lab configuration
- Region: `ap-south-1` (Mumbai)
- VPC A: `ewb-vpc-a`, `10.10.0.0/16`
- VPC B: `ewb-vpc-b`, `10.20.0.0/16`
- Subnets: A public `10.10.1.0/24`; A private `10.10.2.0/24`; B private `10.20.1.0/24`
- Peering: `ewb-a-b-peer` (Active)
- Bastion private IP: `10.10.1.173`
- App-A private IP: `10.10.2.229`
- App-B private IP: `10.20.1.245`

## Evidence-based results
- App-A to App-B ping: 4/4 received, 0% loss.
- App-B to App-A ping: 4/4 received, 0% loss.
- Controlled App-B inbound ICMP rule removal caused App-A ping to fail (100% loss).
- Restoring the inbound ICMP rule restored successful ping (4/4, 0% loss).
- SSH from Bastion to App-B was successfully established.

## Complete before submission
- [ ] Add batch name/number.
- [ ] Add exact AWS resource IDs from console.
- [ ] Capture route-table subnet associations.
- [ ] Capture all three security-group inbound rule sets.
- [ ] Add App-B SSH screenshot.
- [ ] Add cleanup screenshots and cleanup date after actually deleting resources.
