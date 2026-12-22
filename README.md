# Two-Site Enterprise Network Lab (Cisco Packet Tracer)

Two-site enterprise network lab in Cisco Packet Tracer: VLANs, inter-VLAN routing, DHCP, DNS, OSPF, NAT, and ACLs, built and documented phase by phase.

**Status:** In progress (Phases 1,2, and 3 complete, Phase 4 (OSPF) in progress)

---

## Overview

A small company with a headquarters (HQ) and a branch office, connected over a WAN link. HQ has three VLANs (Staff, Servers, Guest). The branch has one staff network. The goal is for both sites to reach each other, get addresses automatically, resolve names, and reach a simulated internet, with Guest traffic restricted.

## Skills Demonstrated

- IPv4 subnetting and IP planning (/24 and /30)
- VLANs and 802.1Q trunking
- Router-on-a-stick (inter-VLAN routing)
- DHCP and DNS services
- Static WAN link configuration
- Planned: OSPF, NAT, ACLs

## Topology

![Network topology](screenshots/topology.png)

*Add the final topology screenshot from Packet Tracer here.*

## IP Plan

| Network | Subnet | Gateway |
|---|---|---|
| VLAN 10 Staff | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 Servers | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 Guest | 192.168.30.0/24 | 192.168.30.1 |
| Branch Staff | 192.168.40.0/24 | 192.168.40.1 |
| HQ to Branch WAN | 10.0.0.0/30 | HQ-R1 .1, Branch-R1 .2 |

## Devices

| Device | Model | Role |
|---|---|---|
| HQ-R1 | Cisco 2911 | HQ router, inter-VLAN routing, DHCP |
| HQ-SW1 | Cisco 2960 | HQ switch, VLANs, trunk to HQ-R1 |
| Server1 | Server-PT | DNS and web server (192.168.20.10, static) |
| PC-Staff, PC-Guest | PC-PT | HQ clients |
| Branch-R1 | Cisco 2911 | Branch router, DHCP |
| Branch-SW1 | Cisco 2960 | Branch switch |
| PC-Branch | PC-PT | Branch client |

## Phases

| Phase | Topic | Status |
|---|---|---|
| 1 | HQ and VLANs | Done |
| 2 | DHCP and DNS | Done |
| 3 | Branch site and WAN link | Done |
| 4 | OSPF | Planned |
| 5 | NAT and internet | Planned |
| 6 | ACL | Planned |
| 7 | Final documentation | Planned |

---

### Phase 1: HQ and VLANs

**Goal:** Separate HQ into three VLANs and route between them with one router port.

**What I built**
- Created VLANs 10 (STAFF), 20 (SERVERS), and 30 (GUEST) on HQ-SW1
- Set the PC and server ports as access ports in their VLANs
- Set the switch port toward the router as a trunk
- Created one subinterface per VLAN on HQ-R1 using `encapsulation dot1Q`

**Key commands**
```
vlan 10
 name STAFF
interface fa0/2
 switchport mode access
 switchport access vlan 10
interface fa0/1
 switchport mode trunk
interface gi0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
```

**Verification:** pings between all three VLANs succeed.

<img width="693" height="407" alt="show-vlan-brief" src="https://github.com/user-attachments/assets/b71b6509-b88f-464a-8236-87babacf898e" />

---

### Phase 2: DHCP and DNS

**Goal:** Give Staff and Guest PCs addresses automatically and let them resolve names.

**What I built**
- DHCP pools STAFF and GUEST on HQ-R1, with the first 20 addresses of each range excluded
- DNS service on Server1 with a record `www.company.local` pointing to 192.168.20.10
- Server1 keeps a static address

**Key commands**
```
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp pool STAFF
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1
 dns-server 192.168.20.10
```

**Verification:** PCs receive addresses from .21 upward, and `ping www.company.local` replies.

<img width="1297" height="533" alt="show-ip-dhcp-binding" src="https://github.com/user-attachments/assets/0ca6fbe3-97f8-4f22-80a2-2b4d0d97fae3" />
<img width="483" height="446" alt="image" src="https://github.com/user-attachments/assets/215ac7ce-c49d-47b8-a15d-95317312014b" />

---

### Phase 3: Branch site and WAN link

**Goal:** Add the branch network and bring up the WAN link. Inter-site pings are expected to fail until OSPF is configured in Phase 4.

**What I built**
- Branch-R1 with a LAN port (192.168.40.1/24) and a WAN port (10.0.0.2/30)
- HQ-R1 WAN port Gi0/1 (10.0.0.1/30), connected with a cross-over cable
- DHCP pool BRANCH on Branch-R1
- Branch-SW1 with a single network, so no VLANs needed

**Key commands**
```
interface gi0/1
 ip address 10.0.0.1 255.255.255.252
 no shutdown
```

**Verification:** routers ping each other over the WAN, and PC-Branch gets a DHCP address. Ping from PC-Branch to HQ fails, as expected.

<img width="573" height="308" alt="image" src="https://github.com/user-attachments/assets/7c0dbd7b-eff2-4dea-bbd2-dc6789723a50" />
<img width="526" height="250" alt="image" src="https://github.com/user-attachments/assets/5d1d3bff-ccd2-41f1-9e9e-c43a1d520aab" />
<img width="475" height="354" alt="image" src="https://github.com/user-attachments/assets/9b0ee498-56bd-4965-a760-6fcb6b5536b3" />

---

### Phase 4: OSPF

**Goal:** Let HQ and branch learn each other's networks automatically, so devices at both sites can reach each other.

**What i built**
-OSPF process 1 in area 0 on HQ-R1 (router-id 1.1.1.1) and Branch-R1 (router-id 2.2.2.2)
-Advertised the HQ VLAN networks, the branch network, and the WAN link
-Set LAN-facing interfaces as passive so OSPF only talks over the WAN link

**Key commands**
```
router ospf 1
 router-id 1.1.1.1
 network 192.168.10.0 0.0.0.255 area 0
 network 10.0.0.0 0.0.0.3 area 0
 passive-interface gi0/0.10
```

**Verification:** `show ip ospf neighbor` on HQ-R1 shows Branch-R1 in FULL state, and `show ip route` on Branch-R1 lists the three HQ networks as OSPF routes. HQ-R1 pings the branch gateway (192.168.40.1), and PC-Branch pings PC-Staff (192.168.10.21) across the WAN link.

**HQ-R1 show ip ospf neighbor**

![HQ-R1 show ip ospf neighbor]
<img width="602" height="75" alt="image" src="https://github.com/user-attachments/assets/0e7e3342-d453-4537-af3d-5720696613fc" />

**HQ-R1 show ip route**
<img width="565" height="327" alt="image" src="https://github.com/user-attachments/assets/c75bf953-e778-4e43-a86e-452efd51b25d" />

### Phase 5: NAT and internet

*Planned.*

### Phase 6: ACL

*Planned.*

---

## Problems and Fixes

Record every real problem you hit, and how you found and fixed it.

| Phase | Problem | Cause | Fix |
|---|---|---|---|
| 4 | `show ip route` on HQ-R1 showed no OSPF route to the branch, though pings worked | Not determined. Neighbor, database, and pings confirmed OSPF was working | Verified with ping and `show ip ospf neighbor` instead |

## What I Learned

*Fill this in at the end: three to five sentences in your own words.*

## Files

- `HQ-Branch-Network.pkt`: the Packet Tracer project (open with Cisco Packet Tracer)
- `configs/`: saved device configurations
- `screenshots/`: verification output and topology

## How to Open

1. Install Cisco Packet Tracer (free from Cisco Networking Academy).
2. Download `HQ-Branch-Network.pkt` from this repository.
3. Open it in Packet Tracer.
