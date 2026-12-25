# CCNA 200-301 · Networking labs

![3D illustration of a router, switches, servers and a laptop connected across a campus network](assets/ccna-network.png)

**Lab series completed · 47 practice labs in this repository · 1 enterprise Mega Lab**

I’m Rayudu Gudipalli. I built this portfolio while preparing for the CCNA using Cisco Packet Tracer and Cisco IOS. The most useful lesson came from a PC that couldn't get an IP address even though the DHCP server had a lease for its MAC address.

[Open the Mega Lab](PacketTracer/CCNA%20Mega%20Lab%20%28Jeremy%27s%20IT%20Lab%29.pka) · [Browse all lab files](PacketTracer/) · [My portfolio](https://rayudu-portfolio-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/glvs-rayudu-ba0218190/)

## Featured project · Two-building enterprise network

**25 December 2026 · 2:00–9:30 pm Brisbane time · 7½ hours**

I configured a network with one edge router, two core switches, four distribution switches and six access switches. Each building has separate VLANs for PCs, phones and management. Building A also hosts the wireless controller, while Building B hosts the DNS and logging server.

| Network layer | What I configured |
| --- | --- |
| Edge and core | Dual ISP links, NAT/PAT, OSPF and redundant routed paths |
| Distribution | Inter-VLAN routing, HSRP, Rapid PVST+, PAgP in Building A and LACP in Building B |
| Access | Data and voice VLANs, 802.1Q trunks, port security, DHCP snooping and Dynamic ARP Inspection |
| Services and management | DHCP relay, DNS, NTP, Syslog, SNMP, SSH and controller-based Wi-Fi |

### Troubleshooting the missing DHCP lease

1. **Match the client.** PC1 had a self-assigned address in `169.254.0.0/16`. I matched its MAC address to a lease for `10.1.0.12` on R1. The server had a binding, but the client still needed a working address.
2. **Check the return path.** R1 had two OSPF paths to the client subnet. Both core switches answered every ping, while repeated tests to the distribution switches lost packets.
3. **Compare both ends of the trunk.** Both distribution switches reported themselves as HSRP Active. EtherChannel showed `Po1(SU)`, yet the two ends had no forwarding VLANs in common on that link.
4. **Test recovery.** I temporarily shut down and re-enabled the two bundled links on DSW-A1. PC1 obtained a lease after the network reconverged. The exact cause of the forwarding problem remains unconfirmed.

I used AI to compare CLI output and suggest tests. The check I’ll use again is to compare the **forwarding VLANs** at both ends of a trunk, even when every EtherChannel member is bundled.

**Assessment note.** The last results showed three outstanding checks across the VLAN 10 ACLs and the DNS A record. Packet Tracer accepted the inbound ACL command on DSW-A1, but the interface still reported no inbound list. [Another learner reported the same behaviour in Packet Tracer 9.0.0](https://www.reddit.com/r/ccna/comments/1qr54zz/).

## Practice labs

| Area | Skills | Open a lab |
| --- | --- | --- |
| Fundamentals | OSI model, Ethernet switching, IPv4 addressing and VLSM | [VLSM](PacketTracer/Day%2015%20Lab%20-%20VLSM.pkt) |
| Switching | VLANs, DTP, VTP, multilayer switching, STP and Rapid STP | [EtherChannel](PacketTracer/Day%2023%20Lab%20-%20EtherChannel.pkt) |
| Routing | Static and floating routes, EIGRP, OSPF, IPv6 and GRE | [OSPF, part 3](PacketTracer/Day%2028%20Lab%20-%20OSPF%20%28Part%203%29.pkt) |
| Redundancy | Gateway failover and alignment of STP roots with active gateways | [STP and HSRP](PacketTracer/Day%2052%20Lab%20-%20STP%20%26%20HSRP%20Synchronization.pkt) |
| Services | CDP, LLDP, DNS, DHCP, NTP, SNMP, Syslog, FTP, TFTP, NAT and QoS | [DHCP](PacketTracer/Day%2039%20Lab%20-%20DHCP.pkt) |
| Security | Standard and extended ACLs, SSH, port security, DHCP snooping and ARP inspection | [Dynamic ARP Inspection](PacketTracer/Day%2051%20Lab%20-%20Dynamic%20ARP%20Inspection.pkt) |

## Try the lab

Download a `.pkt` or `.pka` file from GitHub and open it in Cisco Packet Tracer. To trace the DHCP problem, start with `show ip dhcp binding` on R1. Then compare these commands on DSW-A1 and DSW-A2.

```text
show standby brief
show etherchannel summary
show interfaces trunk
show spanning-tree vlan 10
show ip ospf neighbor
```

## Credits

Jeremy McDowell created the lab activities and walkthroughs for [Jeremy’s IT Lab](https://www.youtube.com/watch?v=2p7-MluKAgE). The configuration work and troubleshooting notes here document my own practice.
