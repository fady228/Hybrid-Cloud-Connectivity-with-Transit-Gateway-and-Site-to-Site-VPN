# Hybrid Cloud Connectivity with Transit Gateway and Site-to-Site VPN

A hub-and-spoke AWS network design that connects an on-premises data center to Dev, Staging and Prod VPCs, with hybrid DNS and centralized traffic inspection.

## Architecture

![Hybrid network architecture](./architecture.png)

The editable source is [`hybrid-network-tgw-vpn.excalidraw`](./hybrid-network-tgw-vpn.excalidraw).

## Components

| Service | Role |
|---|---|
| VPC | Isolated network per environment, plus Shared Services and Inspection VPCs |
| Transit Gateway | Central hub for VPC, VPN and Direct Connect connectivity |
| Site-to-Site VPN | Two IPsec tunnels to on-premises using IKEv2 and BGP |
| Direct Connect | Optional dedicated link through a DX Gateway and transit VIF |
| Route 53 Resolver | Inbound and outbound endpoints for hybrid DNS |
| Network Firewall | Inspects inter-VPC, hybrid and egress traffic |
| AWS RAM | Shares the Transit Gateway and resolver rules with other accounts |
| CloudTrail and Config | Audit API calls and configuration changes |

## IP and ASN plan

| Network | CIDR | ASN |
|---|---|---|
| On-premises | 192.168.0.0/16 | 65000 |
| Transit Gateway | n/a | 64512 |
| Dev VPC | 10.1.0.0/16 | n/a |
| Staging VPC | 10.2.0.0/16 | n/a |
| Prod VPC | 10.3.0.0/16 | n/a |
| Shared Services VPC | 10.10.0.0/16 | n/a |
| Inspection VPC | 10.100.0.0/16 | n/a |

## Routing

| Transit Gateway route table | Associated attachments | Routes |
|---|---|---|
| Spoke | Dev, Staging, Prod, Shared Services, VPN, DX | `0.0.0.0/0` to Inspection VPC |
| Firewall | Inspection VPC | All VPC and on-premises CIDRs (propagated) |

- Disable default route table association and propagation on the Transit Gateway.
- Enable appliance mode on the Inspection VPC attachment to keep flows symmetric.
- In the Inspection VPC, route traffic through the firewall endpoints in both directions, including return traffic from the NAT Gateway.
- Enable VPN ECMP support to use both tunnels at once.

## Hybrid DNS

- `aws.internal` is a Route 53 private hosted zone associated with the VPCs.
- On-premises DNS forwards `aws.internal` to the inbound endpoint IPs.
- A resolver rule forwards `corp.internal` through the outbound endpoint to the corporate DNS.
- Firewall rules and security groups must allow TCP and UDP 53.

## Security

- Intended policy: block Dev and Staging from reaching Prod, and allow only required egress.
- Send firewall, VPC Flow, CloudTrail and Config logs to a central, access-restricted S3 bucket.

## VPN vs Direct Connect

| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| Setup time | Minutes to hours | Often weeks |
| Bandwidth | 1.25 Gbps per standard tunnel | Dedicated ports from 1 Gbps upward |
| Reliability | Depends on the internet | Consistent private path |
| Cost | Low entry cost | Port and circuit fees, lower data transfer out rates |
| Encryption | IPsec | Not by default (MACsec or VPN over DX) |

Use VPN for quick setup, modest traffic or as a backup. Use Direct Connect for sustained high volume or predictable latency.

## Implementation order

1. Create the VPCs and subnets in two Availability Zones.
2. Create the Transit Gateway, share it with RAM, and attach the VPCs.
3. Deploy Network Firewall and NAT, then configure routes.
4. Create the VPN connection and configure BGP on the customer router.
5. Set up the hosted zone, resolver endpoints and rules.
6. Enable CloudTrail, Config and logging.

## Validation checklist

- [ ] Both VPN tunnels are up and BGP routes are exchanged
- [ ] On-premises hosts resolve and reach private AWS records
- [ ] VPC hosts resolve `corp.internal`
- [ ] Firewall logs show inter-VPC and egress traffic
- [ ] Blocked paths (Dev to Prod) are denied
- [ ] Traffic continues when one VPN tunnel is down

## Cost note

Transit Gateway attachments, VPN connections, Resolver endpoints, Network Firewall and NAT Gateways bill hourly. Delete lab resources after testing.
