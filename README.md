# Ridgeline Freight: Two-Site Network Build

*A CCNA practice lab built in Cisco Packet Tracer and documented phase by phase.*

## The story

Ridgeline Freight is a small (fictional) logistics company. Its first office ran on one flat network: every computer, server and switch shared a single subnet, with nothing separating Finance from everyone else. Now the company has leased a branch office across town. It needs a network that keeps departments apart, connects both sites over a primary and a backup link, reaches the internet, and is documented well enough that the next technician can troubleshoot it.

This repo is that build: the plan, the configurations, the proof that it works, and the mistakes caught along the way.

## The network

![Ridgeline Freight topology](topology/topology.png)

- **HQ:** edge router (HQ-Edge), Catalyst 3650 core switch handling inter-VLAN routing, two 2960 access switches
- **Branch:** router-on-a-stick (Branch-Router) with one 2960 access switch
- **WAN:** two serial links between the sites, a primary and a backup
- **Internet:** simulated ISP router
- **End devices:** 10 PCs and servers across Staff, Finance, Servers and Management VLANs

### Addressing

The whole network is carved from **10.50.0.0/23** using VLSM, largest subnet first.

| VLAN | Name | Site | Subnet |
|---|---|---|---|
| 10 | HQ-Staff | HQ | 10.50.0.0/25 |
| 20 | HQ-Finance | HQ | 10.50.0.128/26 |
| 40 | Branch-Staff | Branch | 10.50.0.192/27 |
| 30 | HQ-Servers | HQ | 10.50.0.224/27 |
| 99 | HQ-Management | HQ | 10.50.1.0/28 |
| 99 | Branch-Management | Branch | 10.50.1.16/28 |
| — | Point-to-point links | Both | 10.50.1.32/30 – 10.50.1.40/30 |
| — | Router loopbacks | Both | 10.50.1.44 – 10.50.1.46 /32 |

VLAN 99 is reused at both sites on purpose. The sites are separate Layer 2 networks joined by routers, so each VLAN 99 is its own subnet.

The full subnet plan and device addressing table are in [`docs/01-addressing-plan.md`](docs/01-addressing-plan.md). The original spreadsheet is in [`docs/ridgeline-freight-addressing.xlsx`](docs/ridgeline-freight-addressing.xlsx).

## Progress

- [x] **Planning:** topology, VLSM subnet plan, device addressing table
- [ ] **Phase 1, Switching:** VLANs, 802.1Q trunks, access ports *(in progress: native VLAN, shutting unused ports and device hardening remain)*
- [ ] **Phase 2, Inter-VLAN routing:** SVIs on the HQ core, router-on-a-stick at the branch
- [ ] **Phase 3, Routing:** EIGRP-to-OSPF migration, multi-area OSPF, ECMP and failover, default route to the ISP
- [ ] **Phase 4, Services and management:** DNS, TFTP configuration backups, CDP/LLDP, password recovery
- [ ] **Phase 5, Break/fix:** injected faults, each solved and logged with the Cisco troubleshooting method

## Lessons from planning

Four mistakes were caught before they reached a device:

1. **Two subnets were one address short.** HQ Servers and Branch Management were sized for their hosts but not their default gateways. Both were moved up one subnet size.
2. **The ISP link used a broadcast address.** Both ends were set to 203.0.113.3, the broadcast address of a /30. They were corrected to .1 and .2.
3. **One PC had the wrong mask.** A /27 mask on a /28 subnet would have made the Branch Management addresses look local to that PC, so it would never have sent that traffic to its gateway.
4. **Trunks never formed on their own.** Both ends of each uplink were left in DTP `dynamic auto`, and two `auto` ports never negotiate a trunk. Every uplink is now a static trunk with `switchport nonegotiate`.

## How to open the lab

Open `topology/ridgeline-freight.pkt` in **Cisco Packet Tracer 9.0.1** or later.

## A note on credentials

This is a lab, but credentials are handled as if it weren't. Passwords in exported configs are redacted, and none are reused anywhere real.
