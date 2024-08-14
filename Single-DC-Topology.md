## Physical Topology
The drawing below shows the physical topology used for the Single DC Lab
[![avd-helper-single-dc](https://github.com/user-attachments/assets/f69ef60b-5b4b-4d6e-bcc9-128d198b83c7)](https://github.com/user-attachments/assets/f69ef60b-5b4b-4d6e-bcc9-128d198b83c7)


## Point-To-Point Links
/31 Addresses are used to create the Point-to-Point (P2P) links required for the L3LS topology
[![avd-helper-single-p2p-link](https://github.com/user-attachments/assets/3f528bb3-6b00-48b9-b21d-7ee3870e8322)](https://github.com/user-attachments/assets/3f528bb3-6b00-48b9-b21d-7ee3870e8322)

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
[![avd-helper-single-bgp-underlay](https://github.com/user-attachments/assets/6c46e1a1-2ed2-4e25-8065-25b8b0f03393)](https://github.com/user-attachments/assets/6c46e1a1-2ed2-4e25-8065-25b8b0f03393)

### BGP Overlay
Loopback0 Interfaces are used to create the EVPN overlay
[![avd-helper-single-bgp-overlay](https://github.com/user-attachments/assets/9af823ef-9701-43cf-a8ad-f279d3f52d4d)](https://github.com/user-attachments/assets/9af823ef-9701-43cf-a8ad-f279d3f52d4d)


## Management Information
The Management0 interface on each device connects back to the ceos_clab Docker Bridge, this interface is used to connect to CVP
[![avd-helper-single-management](https://github.com/user-attachments/assets/60705c8e-e4dd-4478-9418-80a19a13d0d7)](https://github.com/user-attachments/assets/60705c8e-e4dd-4478-9418-80a19a13d0d7)



## Client VLAN Information
NIC Teaming is automatically configured by the script, the clients are ready for use as soon at the topology is up
[![avd-helper-single-vlans](https://github.com/user-attachments/assets/eb694110-4770-48c5-bd22-5a5ca1b32b23)](https://github.com/user-attachments/assets/eb694110-4770-48c5-bd22-5a5ca1b32b23)
