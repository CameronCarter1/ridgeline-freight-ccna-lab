# Addressing Plan

All internal addressing is carved from **10.50.0.0/23** using VLSM, largest subnet first. The ISP router advertises the whole block to the internet as one summary route, so the plan had to stay inside this /23.

## Design rules

- **Gateways use the first usable address** in every subnet.
- **Point-to-point links use /30s.**
- **Each router and the HQ core gets a /32 loopback** to use as its OSPF router ID.
- **Hosts needed includes the gateway.** A subnet has to fit its devices plus the router interface that serves them.
- **VLAN 99 is reused at both sites on purpose.** Each site is its own Layer 2 network, so each VLAN 99 gets its own subnet.
- **The ISP link uses 203.0.113.0/30**, outside the company block. It's a range reserved for documentation (RFC 5737). The ISP's 8.8.8.8 loopback stands in for a public website.

## Subnet plan

| Segment | VLAN | Hosts needed | Hosts available | Network | Prefix | Mask | First usable | Last usable | Broadcast |
|---|---|---|---|---|---|---|---|---|---|
| HQ Staff | 10 | 120 | 126 | 10.50.0.0 | /25 | 255.255.255.128 | 10.50.0.1 | 10.50.0.126 | 10.50.0.127 |
| HQ Finance | 20 | 50 | 62 | 10.50.0.128 | /26 | 255.255.255.192 | 10.50.0.129 | 10.50.0.190 | 10.50.0.191 |
| Branch Staff | 40 | 25 | 30 | 10.50.0.192 | /27 | 255.255.255.224 | 10.50.0.193 | 10.50.0.222 | 10.50.0.223 |
| HQ Servers | 30 | 15 | 30 | 10.50.0.224 | /27 | 255.255.255.224 | 10.50.0.225 | 10.50.0.254 | 10.50.0.255 |
| HQ Management | 99 | 10 | 14 | 10.50.1.0 | /28 | 255.255.255.240 | 10.50.1.1 | 10.50.1.14 | 10.50.1.15 |
| Branch Management | 99 | 7 | 14 | 10.50.1.16 | /28 | 255.255.255.240 | 10.50.1.17 | 10.50.1.30 | 10.50.1.31 |
| HQ-Edge ↔ HQ-Core | — | 2 | 2 | 10.50.1.32 | /30 | 255.255.255.252 | 10.50.1.33 | 10.50.1.34 | 10.50.1.35 |
| WAN Link A | — | 2 | 2 | 10.50.1.36 | /30 | 255.255.255.252 | 10.50.1.37 | 10.50.1.38 | 10.50.1.39 |
| WAN Link B | — | 2 | 2 | 10.50.1.40 | /30 | 255.255.255.252 | 10.50.1.41 | 10.50.1.42 | 10.50.1.43 |
| HQ-Edge loopback | — | 1 | 1 | 10.50.1.44 | /32 | 255.255.255.255 | N/A | N/A | N/A |
| Branch-Router loopback | — | 1 | 1 | 10.50.1.45 | /32 | 255.255.255.255 | N/A | N/A | N/A |
| HQ-Core loopback | — | 1 | 1 | 10.50.1.46 | /32 | 255.255.255.255 | N/A | N/A | N/A |

**Room to grow:** 10.50.1.47 through 10.50.1.255 is unassigned.

## Device addressing

| Device | Hostname | Interface | IP address | Subnet mask | Default gateway | Notes |
|---|---|---|---|---|---|---|
| ISP | ISP | Gi0/0 | 203.0.113.1 | 255.255.255.252 | N/A | To HQ-Edge |
| ISP | ISP | Lo0 | 8.8.8.8 | 255.255.255.255 | N/A | Simulated internet / web host |
| HQ Edge | HQ-Edge | Gi0/0 | 203.0.113.2 | 255.255.255.252 | N/A | To ISP |
| HQ Edge | HQ-Edge | Gi0/1 | 10.50.1.33 | 255.255.255.252 | N/A | To HQ-Core |
| HQ Edge | HQ-Edge | S0/3/0 | 10.50.1.37 | 255.255.255.252 | N/A | WAN Link A (DCE) |
| HQ Edge | HQ-Edge | S0/3/1 | 10.50.1.41 | 255.255.255.252 | N/A | WAN Link B (DCE) |
| HQ Edge | HQ-Edge | Lo0 | 10.50.1.44 | 255.255.255.255 | N/A | OSPF router ID |
| Branch Router | Branch-Router | Gi0/0.40 | 10.50.0.193 | 255.255.255.224 | N/A | Branch Staff gateway |
| Branch Router | Branch-Router | Gi0/0.99 | 10.50.1.17 | 255.255.255.240 | N/A | Branch Management gateway |
| Branch Router | Branch-Router | S0/3/0 | 10.50.1.38 | 255.255.255.252 | N/A | WAN Link A (DTE) |
| Branch Router | Branch-Router | S0/3/1 | 10.50.1.42 | 255.255.255.252 | N/A | WAN Link B (DTE) |
| Branch Router | Branch-Router | Lo0 | 10.50.1.45 | 255.255.255.255 | N/A | OSPF router ID |
| HQ Core | HQ-Core | Gi1/0/1 | 10.50.1.34 | 255.255.255.252 | N/A | Routed port to HQ-Edge |
| HQ Core | HQ-Core | VLAN 10 SVI | 10.50.0.1 | 255.255.255.128 | N/A | HQ Staff gateway |
| HQ Core | HQ-Core | VLAN 20 SVI | 10.50.0.129 | 255.255.255.192 | N/A | HQ Finance gateway |
| HQ Core | HQ-Core | VLAN 30 SVI | 10.50.0.225 | 255.255.255.224 | N/A | HQ Servers gateway |
| HQ Core | HQ-Core | VLAN 99 SVI | 10.50.1.1 | 255.255.255.240 | N/A | HQ Management gateway |
| HQ Core | HQ-Core | Lo0 | 10.50.1.46 | 255.255.255.255 | N/A | OSPF router ID |
| HQ Access 1 | HQ-Access-1 | VLAN 99 SVI | 10.50.1.2 | 255.255.255.240 | 10.50.1.1 | Management |
| HQ Access 2 | HQ-Access-2 | VLAN 99 SVI | 10.50.1.3 | 255.255.255.240 | 10.50.1.1 | Management |
| Branch Access | Branch-Access | VLAN 99 SVI | 10.50.1.18 | 255.255.255.240 | 10.50.1.17 | Management |
| HQ Staff 1 | — | NIC | 10.50.0.2 | 255.255.255.128 | 10.50.0.1 | VLAN 10, HQ-Access-1 Fa0/3 |
| HQ Staff 2 | — | NIC | 10.50.0.3 | 255.255.255.128 | 10.50.0.1 | VLAN 10, HQ-Access-2 Fa0/2 |
| HQ Finance 1 | — | NIC | 10.50.0.130 | 255.255.255.192 | 10.50.0.129 | VLAN 20, HQ-Access-1 Fa0/1 |
| HQ Finance 2 | — | NIC | 10.50.0.131 | 255.255.255.192 | 10.50.0.129 | VLAN 20, HQ-Access-2 Fa0/1 |
| HQ Server 1 | — | NIC | 10.50.0.226 | 255.255.255.224 | 10.50.0.225 | VLAN 30, HQ-Access-1 Fa0/2 |
| HQ Server 2 | — | NIC | 10.50.0.227 | 255.255.255.224 | 10.50.0.225 | VLAN 30, HQ-Access-2 Fa0/3 |
| HQ Management 1 | — | NIC | 10.50.1.4 | 255.255.255.240 | 10.50.1.1 | VLAN 99, HQ-Access-2 Fa0/4 |
| Branch Staff 1 | — | NIC | 10.50.0.194 | 255.255.255.224 | 10.50.0.193 | VLAN 40, Branch-Access Fa0/3 |
| Branch Staff 2 | — | NIC | 10.50.0.195 | 255.255.255.224 | 10.50.0.193 | VLAN 40, Branch-Access Fa0/4 |
| Branch Management 1 | — | NIC | 10.50.1.19 | 255.255.255.240 | 10.50.1.17 | VLAN 99, Branch-Access Fa0/2 |
