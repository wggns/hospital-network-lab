# Hospital Network Lab (Cisco Packet Tracer)

## Network Topology

![Network topology](01-topology.png)

This is a scaled down hospital network I built in Cisco Packet Tracer while studying for the CCNA. It has two sites: a main hospital and a smaller outpatient clinic. I set up everything myself, including the cabling, switching, routing, redundancy and security. The main goal was to keep guest devices and medical devices away from patient data, the same way a real hospital network would.

Every link in the topology is up. The orange link near DSW2 is spanning tree blocking the backup uplink to ASW2 so traffic does not loop. If the main path goes down, that link takes over.

## Overview

| | |
|---|---|
| Sites | Main hospital (Building A) and outpatient clinic (Building B) |
| Devices | 3 routers, 5 switches, 7 PCs and 3 servers (18 total) |
| VLANs | 9 in the main hospital and 2 at the clinic |
| Software | Cisco Packet Tracer 9.0 |

Topics covered: VLANs, 802.1Q trunking, LACP EtherChannel, Rapid PVST+, inter VLAN routing with SVIs and router on a stick, HSRP, OSPF, DHCP and DHCP relay, NAT/PAT, DNS, extended ACLs, SSH hardening and troubleshooting with show commands.

## Devices

| Device | Model | What it does |
|---|---|---|
| R1 | Cisco 2911 | Edge router. Runs OSPF, hands out DHCP and does NAT to the ISP |
| R2 | Cisco 2911 | Clinic router. Router on a stick, DHCP and the clinic guest ACL |
| ISP | Cisco 2911 | Simulated internet provider |
| DSW1 and DSW2 | Catalyst 3650 | Core switches. Inter VLAN routing, HSRP, OSPF and ACLs |
| ASW1 and ASW2 | Catalyst 2960 | Access switches for the main hospital, each connected to both core switches |
| ASW3 | Catalyst 2960 | Access switch for the clinic |
| PACS | Server | Medical imaging server. This is the patient data I wanted to protect |
| NMS | Server | IT management server |
| Internet | Server | Stands in for the internet at 8.8.8.8 with the name internet.lab |

Each access switch connects to both core switches, and the two core switches are tied together with a two cable EtherChannel. If one core switch or one cable fails, no department loses its connection.

## IP and VLAN Plan

| VLAN | Name | Subnet | Gateway | Site |
|---|---|---|---|---|
| 10 | CLINICAL | 192.168.10.0/24 | 192.168.10.1 | Main |
| 20 | ADMIN | 192.168.20.0/24 | 192.168.20.1 | Main |
| 30 | RADIOLOGY | 192.168.30.0/24 | 192.168.30.1 | Main |
| 40 | VOICE | 192.168.40.0/24 | 192.168.40.1 | Main |
| 50 | MED-IOT | 192.168.50.0/24 | 192.168.50.1 | Main |
| 60 | GUEST | 192.168.60.0/24 | 192.168.60.1 | Main |
| 99 | MGMT | 192.168.99.0/24 | 192.168.99.1 | Main |
| 100 | TRANSIT | 10.0.0.0/29 | None | R1 to the core switches |
| 110 | CLINIC-B | 192.168.110.0/24 | 192.168.110.1 | Clinic |
| 160 | GUEST-B | 192.168.160.0/24 | 192.168.160.1 | Clinic |
| 999 | BLACKHOLE | None | None | Unused ports and native VLAN |

Other addresses: R1 to ISP is 203.0.113.0/30, R1 to R2 is 10.0.0.8/30, PACS is 192.168.30.10, NMS is 192.168.99.10 and the internet server is 8.8.8.8.

In the main hospital VLANs, .1 is the shared HSRP gateway, .2 is DSW1, .3 is DSW2 and DHCP gives out addresses starting at .11.

## How I Built It

### Step 1: Securing the devices

On all 8 routers and switches I set a hostname, an encrypted enable password, a login banner and a local admin account. I also generated RSA keys and turned on SSH version 2 so Telnet is not allowed. The console requires a login and times out after 10 minutes.

![R1 base configuration](02-r1-hardening.png)

### Step 2: VLANs, trunks, EtherChannel and spanning tree

I created the VLANs on each switch and set up 802.1Q trunks between them using native VLAN 999 with only the needed VLANs allowed. DSW1 and DSW2 are connected with an LACP EtherChannel. I used Rapid PVST+ with DSW1 as the root bridge and DSW2 as the backup. PortFast and BPDU Guard are on every PC port, and every unused port is shut down and placed in VLAN 999.

![DSW1 VLANs](03-dsw1-vlans.png)

The native VLAN mismatch messages at the bottom of this screenshot were a real problem I ran into. I explain how I fixed it in the troubleshooting section.

### Step 3: Routing between departments with HSRP

Both core switches route between VLANs. HSRP gives every VLAN one shared gateway address ending in .1. DSW1 is the active gateway with a priority of 110, and DSW2 is the standby. Both switches forward DHCP requests to R1 using ip helper address.

![HSRP on DSW1](04-dsw1-hsrp.png)

### Step 4: OSPF, DHCP and NAT

R1, DSW1, DSW2 and R2 all run OSPF in area 0, and R1 shares the default route to the internet with the rest of the network. R1 hands out DHCP for the main hospital and R2 does it for the clinic. NAT overload on R1 lets every inside device reach the internet using one public address. At the clinic, R2 uses router on a stick with one subinterface for each VLAN. I also added a DNS record so internet.lab points to 8.8.8.8.

### Step 5: Keeping guests and medical devices away from patient data

Guests in VLANs 60 and 160 can only reach the internet and are blocked from every internal network. Medical devices in VLAN 50 can only talk to the clinical workstations. They cannot reach PACS or the internet.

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

I allowed bootps at the top so DHCP still works for these devices. The 224.0.0.2 line lets HSRP messages through. Without it, the deny at the end would block them and both core switches would think they were the active gateway.

![DSW1 ACLs](06-dsw1-acls.png)

![R2 guest ACL](07-r2-guest-acl.png)

## Testing

| Test | From | To | Should be | Result |
|---|---|---|---|---|
| Routing between VLANs | Clinical | PACS | Allowed | Pass |
| Internet and NAT | Clinical | 8.8.8.8 | Allowed | Pass |
| Guest blocked | Guest laptop | PACS | Blocked | Pass, stopped by DSW1 |
| Guest internet | Guest laptop | 8.8.8.8 | Allowed | Pass |
| Clinic guest blocked | Clinic guest | PACS and Clinical | Blocked | Pass, stopped by R2 |
| Clinic guest internet | Clinic guest | 8.8.8.8 | Allowed | Pass |
| Medical device to clinical | Infusion pump | Clinical PC | Allowed | Pass |
| Medical device to PACS | Infusion pump | PACS | Blocked | Pass, stopped by DSW1 |
| Medical device to internet | Infusion pump | 8.8.8.8 | Blocked | Pass |
| OSPF neighbors | R1 | DSW1 and DSW2 | Full | Pass |
| EtherChannel | DSW1 | DSW2 | Bundled | Pass |

The first ping in some tests timed out while the devices learned each other's addresses through ARP. That is normal.

Clinical PC reaching PACS and the internet:

![Clinical tests](05-clinical-tests.png)

Guest laptop blocked from PACS but able to reach the internet:

![Guest laptop test](08-guest-laptop-test.png)

Clinic guest blocked by R2 but able to reach the internet:

![Clinic guest test](09-clinic-guest-test.png)

Infusion pump reaching the clinical PC but blocked from everything else:

![Infusion pump test](11-pump-test.png)

## Troubleshooting

These are real problems I ran into while building the lab and how I solved them.

**Uplinks in the wrong ports.** When I went to plug in the PCs, ports Fa0/1 and Fa0/2 were missing on ASW1 and ASW2 even though the gigabit ports were still open. The uplinks from the core switches had gone into the FastEthernet ports by mistake. ASW3 had the same issue with the cable from R2. I moved all of the uplinks to the gigabit ports and checked each one by hovering over the link.

**Native VLAN mismatch.** DSW1 kept showing native VLAN mismatch and spanning tree errors. When I ran show vlan brief, DSW1 only had the default VLANs, so the VLAN and trunk config never got applied. ASW2 had the same problem. I applied the missing config and confirmed it with show vlan brief and show interfaces trunk.

**Wrong switch model.** DSW2 had different port names than DSW1 because I had placed a 3560 instead of a 3650. They look almost the same in Packet Tracer. I replaced it and added the power supply.

**Medical device could not reach the nurses station.** The infusion pump timed out when pinging 192.168.10.11 even though the ACL allows that traffic. Running ipconfig on the pump showed it had a correct address. The ping was timing out instead of showing unreachable, which meant nothing was answering instead of something blocking it. I ran ipconfig on the clinical PC and found it had gotten .12 from DHCP instead of .11. Once I pinged the right address it worked.

![Infusion pump troubleshooting](10-pump-troubleshooting.png)

**Smaller issues.** I pasted a config into the wrong window and renamed ASW3 to ASW2, so I fixed the hostname and regenerated its keys. After the console timed out, a pasted config went into the username prompt and failed to log in, which showed the login security was working. Typing clear on a new router froze it while it tried a DNS lookup, which is why no ip domain lookup is part of my base config.
