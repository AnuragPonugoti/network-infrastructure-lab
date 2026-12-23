# Network Infrastructure Lab

**Status: Planned — implementation and validation pending.**

## Objective
Build a small simulated office network with separate staff and guest VLANs, then verify connectivity and isolation.

## Environment
Cisco Packet Tracer or equivalent simulator; no production network required.

## Proposed addressing

| Segment | VLAN | Subnet | Gateway |
|---|---:|---|---|
| Staff | 10 | 192.168.10.0/24 | 192.168.10.1 |
| Guest | 20 | 192.168.20.0/24 | 192.168.20.1 |

## Implementation checklist
- [ ] Build a router, switch and two client groups.
- [ ] Configure access ports and an 802.1Q trunk.
- [ ] Configure gateway interfaces and DHCP.
- [ ] Apply a policy preventing guest access to staff devices.
- [ ] Record addressing, configuration and test results.

## Acceptance tests

| Test | Expected result | Observed |
|---|---|---|
| Staff client reaches staff gateway | Pass | Pending |
| Guest client reaches guest gateway | Pass | Pending |
| Guest client reaches staff client | Blocked | Pending |
| Clients obtain intended DHCP leases | Pass | Pending |

## Evidence
Add topology screenshots, sanitised configurations and troubleshooting notes after completing the lab. Never publish real credentials or workplace network details.

## Proposed topology

![Proposed network topology](topology.svg)

---

Part of the [Anurag Ponugoti technical portfolio](https://github.com/AnuragPonugoti). Learning materials are AI-assisted; practical results will be recorded only after execution.

## Configuration examples
- [Router](configs/router-example.txt)
- [Switch](configs/switch-example.txt)

Draft simulator configurations; not tested. Adapt interface names and validate policy and DHCP behavior before recording results.
