# Two-Site Enterprise Network Lab (Cisco Packet Tracer)

Two-site enterprise network lab in Cisco Packet Tracer: VLANs, inter-VLAN routing, DHCP, DNS, OSPF, NAT, and ACLs, built and documented phase by phase.

**Status:** Complete (all 7 phases done)

---

## Overview

A small company with a headquarters (HQ) and a branch office, connected over a WAN link. HQ has three VLANs (Staff, Servers, Guest) and the branch has one staff network. Both sites reach each other through OSPF, get addresses automatically from DHCP, resolve names through DNS, and reach a simulated internet through NAT. An ACL restricts the Guest VLAN to internet access only.

Built and tested in Cisco Packet Tracer, one phase at a time. Each phase below lists what I built, the key commands, and how I verified it.

## Skills Demonstrated

- IPv4 subnetting and IP planning (/24 and /30 subnets)
- VLANs and 802.1Q trunking
- Router-on-a-stick (inter-VLAN routing)
- DHCP and DNS services
- OSPF (single area) with passive interfaces and default route advertisement
- NAT overload (PAT)
- Extended named ACLs applied inbound
- Verifying and troubleshooting with ping and show commands

## Topology

<p>
<img width="608" height="466" alt="image" src="https://github.com/user-attachments/assets/495dd810-2338-4781-a211-02841e2da300" />
</p>

## IP Plan

| Network | Subnet | Gateway |
|---|---|---|
| VLAN 10 Staff | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 Servers | 192.168.20.0/24 | 192.168.20.1 |
| VLAN 30 Guest | 192.168.30.0/24 | 192.168.30.1 |
| Branch Staff | 192.168.40.0/24 | 192.168.40.1 |
| HQ to Branch WAN | 10.0.0.0/30 | HQ-R1 .1, Branch-R1 .2 |
| HQ to ISP link | 203.0.113.0/30 | HQ-R1 .1, ISP-R1 .2 |
| Internet server network | 198.51.100.0/24 | 198.51.100.1 |

## Devices

| Device | Model | Role |
|---|---|---|
| HQ-R1 | Cisco 2911 | HQ router, inter-VLAN routing, DHCP, NAT |
| HQ-SW1 | Cisco 2960 | HQ switch, VLANs, trunk to HQ-R1 |
| Server1 | Server-PT | DNS and web server (192.168.20.10, static) |
| PC-Staff, PC-Guest | PC-PT | HQ clients |
| Branch-R1 | Cisco 2911 | Branch router, DHCP |
| Branch-SW1 | Cisco 2960 | Branch switch |
| PC-Branch | PC-PT | Branch client |
| ISP-R1 | Cisco 2911 | Simulated ISP router |
| Internet-Server | Server-PT | Simulated internet web server (198.51.100.10, static) |

## Phases

| Phase | Topic | Status |
|---|---|---|
| 1 | HQ and VLANs | Done |
| 2 | DHCP and DNS | Done |
| 3 | Branch site and WAN link | Done |
| 4 | OSPF | Done |
| 5 | NAT and internet | Done |
| 6 | ACL | Done |
| 7 | Final documentation | Done |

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

<p>
<img width="693" height="407" alt="show-vlan-brief" src="https://github.com/user-attachments/assets/b71b6509-b88f-464a-8236-87babacf898e" />
</p>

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

<p>
<img width="1297" height="533" alt="show-ip-dhcp-binding" src="https://github.com/user-attachments/assets/0ca6fbe3-97f8-4f22-80a2-2b4d0d97fae3" />
</p>

<p>
<img width="483" height="446" alt="image" src="https://github.com/user-attachments/assets/215ac7ce-c49d-47b8-a15d-95317312014b" />
</p>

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

**Verification:** routers ping each other over the WAN, and PC-Branch gets a DHCP address. 

<p>
<img width="573" height="308" alt="image" src="https://github.com/user-attachments/assets/7c0dbd7b-eff2-4dea-bbd2-dc6789723a50" />
</p>

<p>
<img width="526" height="250" alt="image" src="https://github.com/user-attachments/assets/5d1d3bff-ccd2-41f1-9e9e-c43a1d520aab" />
</p>

<p>
<img width="475" height="354" alt="image" src="https://github.com/user-attachments/assets/9b0ee498-56bd-4965-a760-6fcb6b5536b3" />
</p>

---

### Phase 4: OSPF

**Goal:** Let HQ and branch learn each other's networks automatically, so devices at both sites can reach each other.

**What I built**
- OSPF process 1 in area 0 on HQ-R1 (router-id 1.1.1.1) and Branch-R1 (router-id 2.2.2.2)
- Advertised the HQ VLAN networks, the branch network, and the WAN link
- Set LAN-facing interfaces as passive so OSPF only talks over the WAN link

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
<p>
<img width="602" height="75" alt="image" src="https://github.com/user-attachments/assets/0e7e3342-d453-4537-af3d-5720696613fc" />
</p>

**HQ-R1 show ip route**
<p>
<img width="565" height="327" alt="image" src="https://github.com/user-attachments/assets/c75bf953-e778-4e43-a86e-452efd51b25d" />
</p>

---

### Phase 5: NAT and internet

**Goal:** Let HQ and branch devices reach a simulated internet server by translating private addresses to one public address.

**What I built**
- ISP-R1 and Internet-Server (198.51.100.10) to simulate the internet
- A 203.0.113.0/30 link between HQ-R1 (Gi0/2) and ISP-R1
- NAT overload (PAT) on HQ-R1 covering the three HQ VLANs and the branch network
- A default route on HQ-R1 pointing to ISP-R1, shared with Branch-R1 through OSPF
- A DNS record on Server1 so `www.example.com` resolves to the Internet-Server

**Key commands**
```
interface gi0/2
 ip address 203.0.113.1 255.255.255.252
 ip nat outside
interface gi0/0.10
 ip nat inside
ip nat inside source list NAT-ADDRESSES interface gi0/2 overload
ip route 0.0.0.0 0.0.0.0 203.0.113.2
router ospf 1
 default-information originate
```

**Verification:** PC-Staff and PC-Branch can ping the Internet-Server (198.51.100.10), `ping www.example.com` resolves and replies, and the web browser loads the Internet-Server page. `show ip nat translations` on HQ-R1 lists the PCs' private addresses translated to 203.0.113.1.

**PC-Staff ping to Internet-Server**
<p>
<img width="427" height="330" alt="image" src="https://github.com/user-attachments/assets/1dc1dc21-d0ed-4e71-8572-aa794213a2fa" />
</p>

**HQ-R1 show ip nat translations**
<p>
<img width="561" height="87" alt="image" src="https://github.com/user-attachments/assets/c318c7e6-7fe6-4adb-b8f2-912d1cdabcf5" />
</p>

**Web browser reaching the Internet-Server**
<p>
<img width="697" height="401" alt="image" src="https://github.com/user-attachments/assets/820958fb-e410-4670-bc80-a0918dee3c07" />
</p>

---

### Phase 6: ACL

**Goal:** Restrict the Guest VLAN so guests can reach the internet but not internal networks.

**What I built**
- An extended ACL (GUEST-IN) applied inbound on the Guest subinterface of HQ-R1
- Allowed DHCP and DNS (to Server1 only) so guests can still get an address and resolve names
- Blocked Guest access to Staff, Servers, Branch, and the WAN link
- Allowed all other Guest traffic, which gives internet access

**Key commands**
```
ip access-list extended GUEST-IN
 permit udp 192.168.30.0 0.0.0.255 host 192.168.20.10 eq 53
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip 192.168.30.0 0.0.0.255 any
interface gi0/0.30
 ip access-group GUEST-IN in
```

**Verification:** From PC-Guest, pings to the Staff, Servers, and Branch networks fail, while pings to the Internet-Server and `www.example.com` succeed and the web browser loads the Internet-Server page. PC-Guest still receives a DHCP address after the ACL is applied, and PC-Staff can still reach Server1, so the ACL only affects the Guest VLAN.

<!-- Add Phase 6 screenshots here: failed pings from PC-Guest, working ping and browser, and show access-lists output -->

---

## Problems and Fixes

| Phase | Problem | Cause | Fix |
|---|---|---|---|
| 4 | Ping from PC-Branch to 192.168.10.10 timed out | PC-Staff had moved to DHCP in Phase 2, so that address no longer existed | Ran `ipconfig` on PC-Staff to find its real address (192.168.10.21) and pinged that |
| 4 | `show ip route` on HQ-R1 showed no OSPF route to the branch, though pings worked | Not determined. The neighbor, database, and pings all confirmed OSPF was working | Verified with ping and `show ip ospf neighbor` instead |

## What I Learned

Building this lab one phase at a time showed me how each layer depends on the one before it: VLANs and trunking first, then routing, DHCP, OSPF, NAT, and finally ACLs. I learned to check every step with ping and show commands before moving on, and that a test is only useful if it uses the real setup, since moving PC-Staff to DHCP broke my first OSPF test. Writing the Guest ACL taught me that rule order matters and that DHCP and DNS have to be allowed on purpose, or guests lose basic connectivity. Keeping a Problems and Fixes table also taught me to document only what I actually verified, including one issue I could not fully explain.

## Files

- `HQ-Branch-Network.pkt`: 
- `configs/`: saved device configurations
  - [HQ-R1.txt](https://github.com/user-attachments/files/36748378/HQ-R1.txt)
  - [HQ-SW1.txt](https://github.com/user-attachments/files/36748437/HQ-SW1.txt)
  - [Branch-R1.txt](https://github.com/user-attachments/files/36748456/Branch-R1.txt)
  - [Branch-SW1.txt](https://github.com/user-attachments/files/36748469/Branch-SW1.txt)
  - [ISP-R1.txt](https://github.com/user-attachments/files/36748474/ISP-R1.txt)

## How to Open

1. Install Cisco Packet Tracer (free from Cisco Networking Academy).
2. Download `HQ-Branch-Network.pkt` from this repository.
3. Open it in Packet Tracer.
