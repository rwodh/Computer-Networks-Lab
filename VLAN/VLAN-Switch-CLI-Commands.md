# VLAN configuration in the switch CLI

These commands create two VLANs on a Cisco switch, assign the PC ports to them, and make port `fa0/5` a trunk so the VLANs can be carried to another switch.

| VLAN | Name | Access ports |
|------|------|--------------|
| 10 | IT | fa0/3, fa0/4 |
| 20 | HQ | fa0/1, fa0/2 |
| Trunk | all VLANs | fa0/5 |

First, enter global configuration mode on the switch:

```
enable
configure terminal
```

Then run:

```
vlan 10
name IT
exit
vlan 20
name HQ
exit
int fa0/1
switchport access vlan 20
exit
int fa0/2
switchport access vlan 20
exit
int fa0/3
switchport access vlan 10
exit
int fa0/4
switchport access vlan 10
exit
int fa0/5
switchport mode trunk
exit
interface range fa0/1-4
switchport mode access
exit
```

To check the result, run `show vlan brief` (VLANs and their ports) and `show interfaces trunk` (trunk port).
