# Cisco Packet Tracer Routing Topologies (Static vs RIPv2)

Two comparative **Cisco Packet Tracer** enterprise topologies connecting three distinct LAN segments, each equipped with automated **DHCP address allocation**, comparing manual **Static Routing** against **Dynamic Routing (RIPv2)**.

## Topologies Included
| File | Routing Method | Key Features |
|---|---|---|
| `topologies/static_routing_3lan_dhcp.pkt` | Static Routing | 3 LANs, dedicated DHCP server per LAN, manually engineered next-hop routes |
| `topologies/dynamic_routing_ripv2_3lan_dhcp.pkt` | Dynamic Routing (RIPv2) | 3 LANs, dedicated DHCP server per LAN, classless RIPv2 route advertisement (`no auto-summary`) |

## Tech Stack
- Cisco Packet Tracer 9.x
- IPv4 Subnetting, DHCP, Static Routing, RIPv2

## How to Open
1. Install **Cisco Packet Tracer 8.2+ / 9.x**.
2. Open either `.pkt` file from `topologies/`.
3. Run end-to-end `ping` checks between PCs across different LANs to verify reachability and inspect routing tables via `show ip route`.

## Author
**Ahmed Yakout**
