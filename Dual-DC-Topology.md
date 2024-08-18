# Contents
[Physical Topology](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#physical-topology) <br>
[Point-To-Point Links](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#point-to-point-links) <br>
&nbsp;&nbsp;&nbsp;[Node Allocation Table](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#node-allocation-table) <br>
[BGP Information](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#bgp-information) <br>
&nbsp;&nbsp;&nbsp;[BGP Underlay](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#bgp-underlay) <br>
&nbsp;&nbsp;&nbsp;[BGP Overlay](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#bgp-overlay) <br>
[Management Information](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#management-information) <br>
[Client VLAN Information](https://github.com/CameronPrior/avd-helper/wiki/Dual-DC-Topology#client-vlan-information) <br>

***

## Physical Topology
The drawing below shows the physical topology used for the Dual DC Lab
[![dual_dc_physical](https://github.com/user-attachments/assets/32274280-c4ff-4f6c-bd1d-3ba9873de0ea)](https://github.com/user-attachments/assets/32274280-c4ff-4f6c-bd1d-3ba9873de0ea)

## Point-To-Point Links
/31 Addresses are used to create the Point-to-Point (P2P) links required for the L3LS topology
[![dual_dc_p2p](https://github.com/user-attachments/assets/194ba6dd-5b94-46d5-91d8-328196100a9b)](https://github.com/user-attachments/assets/194ba6dd-5b94-46d5-91d8-328196100a9b)

### Point-To-Point Links Node Allocation
| Node | Node Interface | Node IP Address | Peer Node | Peer Interface | Peer IP Address |
| ---- | -------------- | --------------- | --------- | -------------- | --------------- |
| dc1-leaf1a | Ethernet1 | 10.255.255.1/31 | dc1-spine1 | Ethernet1 | 10.255.255.0/31 |
| dc1-leaf1a | Ethernet2 | 10.255.255.3/31 | dc1-spine2 | Ethernet1 | 10.255.255.2/31 |
| dc1-leaf1b | Ethernet1 | 10.255.255.5/31 | dc1-spine1 | Ethernet2 | 10.255.255.4/31 |
| dc1-leaf1b | Ethernet2 | 10.255.255.7/31 | dc1-spine2 | Ethernet2 | 10.255.255.6/31 |
| dc1-leaf2a | Ethernet1 | 10.255.255.9/31 | dc1-spine1 | Ethernet3 | 10.255.255.8/31 |
| dc1-leaf2a | Ethernet2 | 10.255.255.11/31 | dc1-spine2 | Ethernet3 | 10.255.255.10/31 |
| dc1-leaf2a | Ethernet6 | 172.16.100.0/31 | dc2-leaf2a | Ethernet6 | 172.16.100.1/31 |
| dc1-leaf2b | Ethernet1 | 10.255.255.13/31 | dc1-spine1 | Ethernet4 | 10.255.255.12/31 |
| dc1-leaf2b | Ethernet2 | 10.255.255.15/31 | dc1-spine2 | Ethernet4 | 10.255.255.14/31 |
| dc1-leaf2b | Ethernet6 | 172.16.100.2/31 | dc2-leaf2b | Ethernet6 | 172.16.100.3/31 |
| dc2-leaf1a | Ethernet1 | 10.255.255.105/31 | dc2-spine1 | Ethernet1 | 10.255.255.104/31 |
| dc2-leaf1a | Ethernet2 | 10.255.255.107/31 | dc2-spine2 | Ethernet1 | 10.255.255.106/31 |
| dc2-leaf1b | Ethernet1 | 10.255.255.109/31 | dc2-spine1 | Ethernet2 | 10.255.255.108/31 |
| dc2-leaf1b | Ethernet2 | 10.255.255.111/31 | dc2-spine2 | Ethernet2 | 10.255.255.110/31 |
| dc2-leaf2a | Ethernet1 | 10.255.255.113/31 | dc2-spine1 | Ethernet3 | 10.255.255.112/31 |
| dc2-leaf2a | Ethernet2 | 10.255.255.115/31 | dc2-spine2 | Ethernet3 | 10.255.255.114/31 |
| dc2-leaf2b | Ethernet1 | 10.255.255.117/31 | dc2-spine1 | Ethernet4 | 10.255.255.116/31 |
| dc2-leaf2b | Ethernet2 | 10.255.255.119/31 | dc2-spine2 | Ethernet4 | 10.255.255.118/31 |

## BGP Information
### BGP Underlay
iBGP is used between Leaf pairs to allow for EVPN to stay up in the event of a P2P link failure
[![dual_dc_bgp_underlay](https://github.com/user-attachments/assets/5490ff62-0b99-4fd9-b14c-cf7df832d60d)](https://github.com/user-attachments/assets/5490ff62-0b99-4fd9-b14c-cf7df832d60d)

### BGP Overlay
Loopback0 Interfaces are used to create the EVPN overlay
[![dual_dc_bgp_overlay](https://github.com/user-attachments/assets/18d093fc-acf8-436b-8b11-b8e6db887104)](https://github.com/user-attachments/assets/18d093fc-acf8-436b-8b11-b8e6db887104)

## Management Information
The Management0 interface on each device connects back to the ceos_clab Docker Bridge, this interface is used to connect to CVP
[![dual_dc_management](https://github.com/user-attachments/assets/30e93f5e-1db5-4adf-b293-45b66d68fc52)](https://github.com/user-attachments/assets/30e93f5e-1db5-4adf-b293-45b66d68fc52)

## Client VLAN Information
The clients are configured to be in a different VLAN in the same VRF.
This allows for IPERF VXLAN demonstrations showing the number of hops vs the actual traffic route on the CVP topology map
[![dual_dc_vlan](https://github.com/user-attachments/assets/8a357230-ce9b-41b0-9c1d-ecb53ad8e27a)](https://github.com/user-attachments/assets/8a357230-ce9b-41b0-9c1d-ecb53ad8e27a)
