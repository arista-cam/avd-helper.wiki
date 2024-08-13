## Physical Topology
[![avd-helper-single-dc](https://github.com/user-attachments/assets/f69ef60b-5b4b-4d6e-bcc9-128d198b83c7)](https://github.com/user-attachments/assets/f69ef60b-5b4b-4d6e-bcc9-128d198b83c7)

## Point-To-Point Links
[![avd-helper-single-peer-link](https://github.com/user-attachments/assets/32b7c920-20c9-4c8a-9aa3-e12f0326124b)](https://github.com/user-attachments/assets/d9d90dc8-4ac7-4950-a9bc-2561b6a436a4)

### Node Allocation Table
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