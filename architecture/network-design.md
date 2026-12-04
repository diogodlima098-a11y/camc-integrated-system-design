# Network infrastructure design

## Physical and logical topology

Each site uses a physical star topology around a managed switch. The honey processing laboratory and energy bar factory connect over the internet through an encrypted IPsec site-to-site VPN between firewalls. The dashed VPN link represents a logical tunnel, not a direct physical cable. The central server is proposed at the factory; the NAS should connect directly to the factory switch.

![English portfolio adaptation of the network topology](network-topology.png)

## Initial IP addressing

| Site | Private subnet | Gateway |
| --- | --- | --- |
| Laboratory | 192.168.10.0/24 | 192.168.10.1 |
| Factory | 192.168.20.0/24 | 192.168.20.1 |

Suggested static addresses: central server `192.168.20.10`; NAS `192.168.20.20`. Other devices may use DHCP, with reservations for infrastructure. Future VLANs should have distinct subnets and inter-segment firewall policies for administration, production, servers and guests.

## Hardware

| Device | Quantity | Purpose |
| --- | --- | --- |
| Modem/ONT | 2 | ISP connectivity |
| Firewall/router | 2 | Routing, traffic filtering and IPsec VPN |
| Managed switch | 2 | LAN connections and VLAN support |
| Wireless access point | 2 | Authorized wireless connectivity |
| Central server | 1 | Applications and database |
| NAS | 1 | Local backup storage |
| UPS | As needed | Power protection for critical equipment |
| Cat6 cabling | As needed | Wired Gigabit Ethernet |

## Security and resilience

Use firewall rules to restrict traffic, secure wireless authentication, firmware updates and VPN monitoring. A secondary ISP link may be considered. A single switch at each site and the single central server remain failure points. No network simulation or connectivity test was performed.

## Original evidence

![Original diagrams.net topology in Portuguese](network-topology-original.png)

The English diagram clarifies the NAS connection to the switch, as recommended in the academic report.

## Reference

RFC 1918 — Address Allocation for Private Internets (1996): https://www.rfc-editor.org/info/rfc1918/
