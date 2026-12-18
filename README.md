# Hospital Network Lab (Cisco Packet Tracer)

A scaled model of a two-site hospital network, built and configured from scratch in Cisco Packet Tracer as CCNA practice. It covers switching, routing, redundancy and security, and it isolates guest and medical-device traffic from patient data the way a real hospital network should.

![Final topology](screenshots/01-topology.png)

*Final topology with every link up. The orange link at DSW2 is Rapid PVST+ blocking the redundant uplink to ASW2. That is intended behaviour, and the link takes over if the primary path fails.*

---

## At a glance

| | |
|---|---|
| **Sites** | Main hospital (Building A) and an outpatient clinic (Building B) |
| **Devices** | 3 routers, 5 switches, 7 PCs, 3 servers (18 total) |
| **VLANs** | 9 in Building A, 2 at the clinic |
| **Tool** | Cisco Packet Tracer 9.0 |

**Skills shown:** VLANs · 802.1Q trunking · LACP EtherChannel · Rapid PVST+ · inter-VLAN routing (SVIs and router-on-a-stick) · HSRP · OSPF · DHCP and DHCP relay · NAT/PAT · DNS · extended ACLs · SSH device hardening · troubleshooting with show commands

---

## Topology

| Device | Model | Role |
|---|---|---|
| R1 | Cisco 2911 | Edge router: OSPF, DHCP server, NAT to the ISP |
| R2 | Cisco 2911 | Clinic router: router-on-a-stick, DHCP, guest ACL |
| ISP | Cisco 2911 | Simulated internet provider |
| DSW1 / DSW2 | Catalyst 3650-24PS | Layer 3 core: inter-VLAN routing, HSRP, OSPF, ACLs |
| ASW1 / ASW2 | Catalyst 2960-24TT | Main building access switches, dual-homed to both cores |
| ASW3 | Catalyst 2960-24TT | Clinic access switch |
| PACS | Server | Medical imaging server (the "patient data" to protect) |
| NMS | Server | Network management (IT) server |
| Internet | Server | Stand-in for the internet (8.8.8.8, `internet.lab`) |

Each access switch has uplinks to **both** core switches, and the two cores are joined by a two-link **LACP EtherChannel**. Losing one core switch or one cable does not cut off a department.

---

## IP and VLAN plan

| VLAN | Name | Subnet | Gateway | Site |
|---|---|---|---|---|
| 10 | CLINICAL | 192.168.10.0/24 | 192.168.10.1 (HSRP) | Main |
| 20 | ADMIN | 192.168.20.0/24 | 192.168.20.1 (HSRP) | Main |
| 30 | RADIOLOGY | 192.168.30.0/24 | 192.168.30.1 (HSRP) | Main |
| 40 | VOICE | 192.168.40.0/24 | 192.168.40.1 (HSRP) | Main |
| 50 | MED-IOT | 192.168.50.0/24 | 192.168.50.1 (HSRP) | Main |
| 60 | GUEST | 192.168.60.0/24 | 192.168.60.1 (HSRP) | Main |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 (HSRP) | Main |
| 100 | TRANSIT | 10.0.0.0/29 | none | R1 ↔ cores |
| 110 | CLINIC-B | 192.168.110.0/24 | 192.168.110.1 (R2) | Clinic |
| 160 | GUEST-B | 192.168.160.0/24 | 192.168.160.1 (R2) | Clinic |
| 999 | BLACKHOLE | none | none | Unused ports and native VLAN |

| Link | Addressing |
|---|---|
| R1 ↔ ISP | 203.0.113.0/30 |
| R1 ↔ R2 | 10.0.0.8/30 |
| PACS (static) | 192.168.30.10 |
| NMS (static) | 192.168.99.10 |
| Internet server | 8.8.8.8/24 |

In each user VLAN, **.1** is the HSRP virtual gateway, **.2** is DSW1, **.3** is DSW2, and DHCP hands out addresses from **.11** up.

---

## How it was built

### 1. Device hardening (all 8 network devices)
Hostnames, a hashed enable secret, password encryption, a login banner, a local admin account, RSA keys, **SSH version 2 only** (Telnet disabled), console login and an idle timeout.

![R1 base configuration](screenshots/02-r1-hardening.png)

### 2. Switching: VLANs, trunks, EtherChannel, STP
- 802.1Q trunks with **native VLAN 999** and explicit allowed-VLAN lists
- **LACP EtherChannel** (Po1) between DSW1 and DSW2
- **Rapid PVST+**, with DSW1 as root primary and DSW2 as root secondary
- PortFast and BPDU Guard on every access port
- All unused ports shut down and parked in VLAN 999

![DSW1 VLANs](screenshots/03-dsw1-vlans.png)

*The native VLAN mismatch messages at the bottom are a real problem I caught and fixed. See Troubleshooting below.*

### 3. Inter-VLAN routing and HSRP
SVIs on both 3650 core switches route between departments. **HSRP** gives every VLAN one virtual gateway (.1): DSW1 is active (priority 110, preempt) and DSW2 is standby. DHCP requests are relayed to R1 with `ip helper-address`.

![HSRP coming up on DSW1](screenshots/04-dsw1-hsrp.png)

### 4. Routing, DHCP and NAT
- **OSPF area 0** across R1, DSW1, DSW2 and R2, with R1 advertising the default route (`default-information originate`)
- **DHCP pools** on R1 for each main-building VLAN, and on R2 for the clinic
- **NAT overload (PAT)** on R1 translates every inside host to one public address
- **Router-on-a-stick** at the clinic: R2 subinterfaces G0/1.110 and G0/1.160
- DNS record `internet.lab → 8.8.8.8` on the internet server

### 5. Security: segmenting patient data
| Who | Policy | Enforced on |
|---|---|---|
| Guests (VLAN 60, 160) | Internet only; blocked from every internal network | DSW1/DSW2 SVI 60, R2 G0/1.160 |
| Medical IoT (VLAN 50) | Can reach clinical workstations only; no PACS, no internet | DSW1/DSW2 SVI 50 |

```
ip access-list extended GUEST-IN
 permit udp any any eq bootps
 deny   ip any 192.168.0.0 0.0.255.255
 deny   ip any 10.0.0.0 0.255.255.255
 permit ip any any

ip access-list extended MED-IOT-IN
 permit udp any any eq bootps
 permit udp any host 224.0.0.2 eq 1985
 permit ip 192.168.50.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny   ip any any
```

Design notes:
- `bootps` is permitted first so DHCP keeps working behind the ACL.
- `224.0.0.2 eq 1985` lets HSRP hellos through. Without it, the final deny would block them and both core switches would become active.

![DSW1 ACLs](screenshots/06-dsw1-acls.png)
![R2 guest ACL](screenshots/07-r2-guest-acl.png)

---

## Verification

| Test | Source | Destination | Expected | Result |
|---|---|---|---|---|
| Inter-VLAN routing | Clinical (VLAN 10) | PACS (VLAN 30) | Allowed | ✅ Replies, TTL 127 (1 hop) |
| Internet and NAT | Clinical | 8.8.8.8 | Allowed | ✅ Replies, TTL 125 (3 hops) |
| Guest isolation | Guest-Laptop | PACS | Blocked | ✅ Unreachable from DSW1 (192.168.60.2) |
| Guest internet | Guest-Laptop | 8.8.8.8 | Allowed | ✅ Replies |
| Clinic guest isolation | Clinic guest | PACS, Clinical | Blocked | ✅ Unreachable from R2 (192.168.160.1) |
| Clinic guest internet | Clinic guest | 8.8.8.8 | Allowed | ✅ 4/4 replies |
| IoT → clinical | Infusion-Pump | Clinical PC | Allowed | ✅ 4/4 replies |
| IoT → PACS | Infusion-Pump | PACS | Blocked | ✅ Unreachable from DSW1 (192.168.50.2) |
| IoT → internet | Infusion-Pump | 8.8.8.8 | Blocked | ✅ Unreachable |
| OSPF | R1 | | Core neighbors FULL | ✅ 2.2.2.2 (DSW1) and 3.3.3.3 (DSW2); R2's routes confirmed by the clinic tests |
| EtherChannel | DSW1 | | Po1 bundled | ✅ Po1(SU), Gi1/0/1(P), Gi1/0/2(P) |

The first ping in a few tests times out while ARP resolves. That is expected.

**Clinical: routing and internet work**
![Clinical tests](screenshots/05-clinical-tests.png)

**Guest-Laptop: PACS blocked, internet allowed**
![Guest laptop test](screenshots/08-guest-laptop-test.png)

**Clinic guest: blocked at R2, internet allowed**
![Clinic guest test](screenshots/09-clinic-guest-test.png)

**Infusion-Pump: reaches the clinical station only**
![Infusion pump test](screenshots/11-pump-test.png)

---

## Troubleshooting log

Real problems I hit during the build, and how I found each one.

**1. Uplinks plugged into the wrong ports**
- *Symptom:* when cabling hosts, Fa0/1 and Fa0/2 were missing from ASW1's and ASW2's port lists, while Gig0/1 and Gig0/2 were still free.
- *Cause:* the uplinks from the core switches had gone into FastEthernet ports instead of the gigabit uplink ports. On ASW3, R2's cable had taken Fa0/1.
- *Fix:* re-cabled every uplink onto Gig0/1 and Gig0/2, and checked each one by hovering over the link.

**2. Native VLAN mismatch: a switch that never got its config**
- *Symptom:* repeated `%CDP-4-NATIVE_VLAN_MISMATCH` and spanning tree "inconsistent peer VLAN" messages on DSW1.
- *Diagnosis:* `show vlan brief` on DSW1 showed only the default VLANs. The base config had applied, but the VLAN and trunk block had not. ASW2 showed the same thing.
- *Fix:* applied the missing VLAN and trunk configuration, then confirmed with `show vlan brief` and `show interfaces trunk`, which showed native VLAN 999 on every trunk.

**3. The wrong switch model**
- *Symptom:* DSW2 had different port names than DSW1.
- *Cause:* a 3560-24PS had been placed instead of a 3650-24PS. The two look almost identical in the device list.
- *Fix:* replaced it with a 3650 and added the AC power supply module.

**4. "Medical device can't reach the nurses' station"**
- *Symptom:* the Infusion-Pump timed out pinging 192.168.10.11, even though the ACL allows IoT → Clinical.
- *Diagnosis:* `ipconfig` showed the pump was correctly addressed (192.168.50.12), and the replies were *timeouts* rather than *unreachable*, which points to a missing host rather than a filter. `ipconfig` on Clinical showed it had received **.12, not .11**.
- *Fix:* pinged the correct address, and got 4/4 replies.
- *Takeaway:* "Request timed out" usually means nothing answered. "Destination host unreachable" means a router refused or could not forward the traffic.

![Pump troubleshooting](screenshots/10-pump-troubleshooting.png)

**5. Smaller mistakes**
- A config pasted into the wrong device window renamed ASW3 to "ASW2". I fixed the hostname and regenerated its RSA keys.
- After the 10-minute console timeout, a pasted config landed in the `Username:` prompt (`% Login invalid`). That was the login security working as designed.
- Typing `clear` on an unconfigured router hung it on a DNS lookup, which is why `no ip domain-lookup` is in the base config.

---

## Possible next steps
- Port security (sticky MACs) on the access ports
- An SSH access-class limiting device management to the Admin and MGMT subnets
- An HSRP failover test: shut DSW1's SVI mid-ping and confirm DSW2 takes over
- NTP and Syslog pointed at the NMS server
- Wireless guest access, and more floors (ICU, ER, surgery) as extra access switches

---

## Repo contents
```
hospital-network-lab/
├── README.md
├── hospital-network.pkt   ← add your Packet Tracer file here
└── screenshots/
```

To explore the lab, open the `.pkt` file in Cisco Packet Tracer 9.0 or later. Device login: `netadmin` / `Cisco123`, enable secret `class123` (lab credentials only).
