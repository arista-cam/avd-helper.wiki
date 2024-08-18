# Contents
[Physical Topology](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#physical-topology) <br>
[Point-To-Point Links](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#point-to-point-links) <br>
&nbsp;&nbsp;&nbsp;[Node Allocation Table](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#node-allocation-table) <br>
[BGP Information](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#bgp-information) <br>
&nbsp;&nbsp;&nbsp;[BGP Underlay](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#bgp-underlay) <br>
&nbsp;&nbsp;&nbsp;[BGP Overlay](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#bgp-overlay) <br>
[Management Information](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#management-information) <br>
[Client VLAN Information](https://github.com/CameronPrior/avd-helper/wiki/Single-DC-Topology#client-vlan-information) <br>

***

## Physical Topology
The drawing below shows the physical topology used for the Single DC Lab
[![single_dc_physical](https://github.com/user-attachments/assets/ed38b1f7-3dad-461e-84bb-7754fe634c05)](https://github.com/user-attachments/assets/ed38b1f7-3dad-461e-84bb-7754fe634c05)


## Point-To-Point Links
/31 Addresses are used to create the Point-to-Point (P2P) links required for the L3LS topology
[![single_dc_p2p](https://github.com/user-attachments/assets/d41ba758-303e-446b-a333-c4532b09b4ab)](https://github.com/user-attachments/assets/d41ba758-303e-446b-a333-c4532b09b4ab)



### Node Allocation Table
The table below shows the break down of each P2P link and associated addressing
| Node | Node Interface | Node IP Address | Peer Node | Peer Interface | Peer IP Address |
| ---- | -------------- | --------------- | --------- | -------------- | --------------- |
| dc1-leaf1a | Ethernet1 | 10.255.255.1/31 | dc1-spine1 | Ethernet1 | 10.255.255.0/31 |
| dc1-leaf1a | Ethernet2 | 10.255.255.3/31 | dc1-spine2 | Ethernet1 | 10.255.255.2/31 |
| dc1-leaf1b | Ethernet1 | 10.255.255.5/31 | dc1-spine1 | Ethernet2 | 10.255.255.4/31 |
| dc1-leaf1b | Ethernet2 | 10.255.255.7/31 | dc1-spine2 | Ethernet2 | 10.255.255.6/31 |
| dc1-leaf2a | Ethernet1 | 10.255.255.9/31 | dc1-spine1 | Ethernet3 | 10.255.255.8/31 |
| dc1-leaf2a | Ethernet2 | 10.255.255.11/31 | dc1-spine2 | Ethernet3 | 10.255.255.10/31 |
| dc1-leaf2b | Ethernet1 | 10.255.255.13/31 | dc1-spine1 | Ethernet4 | 10.255.255.12/31 |
| dc1-leaf2b | Ethernet2 | 10.255.255.15/31 | dc1-spine2 | Ethernet4 | 10.255.255.14/31 |


## BGP Information
### BGP Underlay
iBGP is used between Leaf pairs to allow for EVPN to stay up in the event of a P2P link failure
[![single_dc_bgp_underlay](https://github.com/user-attachments/assets/fae99083-e4ef-4d2f-8864-c227ac585044)](https://github.com/user-attachments/assets/fae99083-e4ef-4d2f-8864-c227ac585044)


### BGP Overlay
Loopback0 Interfaces are used to create the EVPN overlay
[![single_dc_bgp_overlay](https://github.com/user-attachments/assets/e2093202-c0e1-4a95-b890-bbf8ebe3c572)](https://github.com/user-attachments/assets/e2093202-c0e1-4a95-b890-bbf8ebe3c572)




## Management Information
The Management0 interface on each device connects back to the ceos_clab Docker Bridge, this interface is used to connect to CVP
[![single_dc_management](https://github.com/user-attachments/assets/be5625be-2191-4a70-bd48-b8a0f4060fdf)](https://github.com/user-attachments/assets/be5625be-2191-4a70-bd48-b8a0f4060fdf)




## Client VLAN Information
The clients are configured to be in a different VLAN in the same VRF.
This allows for IPERF VXLAN demonstrations showing the number of hops vs the actual traffic route on the CVP topology map
[![single_dc_vlans](https://github.com/user-attachments/assets/cfd9974e-f1de-43e2-baa7-dfba19d7c57b)](https://github.com/user-attachments/assets/cfd9974e-f1de-43e2-baa7-dfba19d7c57b)

