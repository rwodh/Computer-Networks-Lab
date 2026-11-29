# Computer Networks Lab

**Author:** Anuruddha Saha

Network topologies I built and configured in **Cisco Packet Tracer** for my Computer Networks lab. They range from simple peer-to-peer and routed networks to VLANs with trunking and dynamic routing with OSPF and BGP.

![OSPF simulation: an ICMP packet from PC0 travels through three OSPF areas to PC2](OSPF/ospf-simulation.gif)

*Multi-area OSPF in simulation mode: a ping from PC0 crosses areas 1, 0 and 2 to reach PC2.*

## Labs

| Topic | Lab | What it shows |
|-------|-----|---------------|
| [Basics](Basics/) | [Peer-to-Peer-Network.pkt](Basics/Peer-to-Peer-Network.pkt) | PCs connected directly, without a server |
| | [Router-Connecting-2-Networks.pkt](Basics/Router-Connecting-2-Networks.pkt) | A router linking two separate IP networks so their hosts can communicate |
| [VLAN](VLAN/) | [VLAN-1-Switch-4-PCs.pkt](VLAN/VLAN-1-Switch-4-PCs.pkt) | Splitting one switch into separate VLANs |
| | [VLAN-2-Switches-8-PCs.pkt](VLAN/VLAN-2-Switches-8-PCs.pkt) | VLANs spanning two switches over a trunk link |
| | [VLAN-Switch-CLI-Commands.md](VLAN/VLAN-Switch-CLI-Commands.md) | The switch CLI commands: create VLANs 10 (IT) and 20 (HQ), assign access ports, set up the trunk |
| [OSPF](OSPF/) | [OSPF-3-Routers-3-PCs.pkt](OSPF/OSPF-3-Routers-3-PCs.pkt) | Multi-area OSPF across three 1841 routers (areas 0, 1, 2), shown in the animation above |
| | [OSPF-3-Routers-2-Switches-2-PCs.pkt](OSPF/OSPF-3-Routers-2-Switches-2-PCs.pkt) | OSPF routing between three routers with switched LANs |
| [BGP](BGP/) | [BGP-Implementation.pkt](BGP/BGP-Implementation.pkt) | Routing between autonomous systems with BGP |

## How to open

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer) (free with a Cisco Networking Academy account). These files were made with version 8.x.
2. Download a `.pkt` file. On GitHub, open the file and click **Download raw file**.
3. Open it in Packet Tracer. Click a router or switch and open the **CLI** tab to see its configuration.
4. To watch packets move, switch to **Simulation** mode (bottom right), add a simple PDU from one PC to another, and press **Play**.

Useful commands in a router or switch CLI: `show running-config`, `show ip route`, `show ip ospf neighbor`, `show ip bgp`, `show vlan brief`.

---

More of my work: [github.com/rwodh](https://github.com/rwodh)
