![avd-helper-high-resolution-logo-small](https://github.com/user-attachments/assets/d9db0072-546f-4cb7-90d2-b33b00c13033)

1. [What is AVD-Helper?](https://github.com/CameronPrior/avd-clab/wiki#what-is-avd-helper)
2. [What is AVD-Helper For?](https://github.com/CameronPrior/avd-clab/wiki#what-is-avd-helper-for)
3. [How Does AVD-Helper Work?](https://github.com/CameronPrior/avd-clab/wiki#how-does-avd-helper-work)
4. [What Topologies are Included in AVD-Helper?](https://github.com/CameronPrior/avd-clab/wiki#what-topologies-are-included-in-avd-helper)

## What is AVD-Helper?
AVD-Helper is a Python-based automation tool designed to automate the deployment of network topologies based on Arista Validated Designs (AVD). This script automates the process of setting up a Containerlab environment, deploying AVD-based topologies, and integrating with Arista CloudVision Portal (CVP) for device management and configuration. By simplifying these complex tasks into a series of automated steps, AVD-Helper enables network engineers to quickly setup a lab for testing using a relatively small footprint.

## What is AVD-Helper For?
AVD-Helper is primarily intended for network engineers and architects who work with Arista's CloudVision and AVD frameworks. It reduces the manual effort required to set up and test AVD-based network topologies by automating tasks such as deploying Containerlab environments, registering devices with CVP, creating and applying configurations. AVD-Helper also automatically creates and attaches custom built Alpine docker containers that provide a suite of testing tools such as Iperf3 and TCPDump.

## How Does AVD-Helper Work?
AVD-Helper automates the deployment of AVD-based topologies by following a logical workflow. The script begins by installing all the necessary software and components required for a Containerlab deployment. Once the prerequisites are met, it presents the user with deployment options. After the user selects an option, AVD-Helper deploys the chosen Containerlab topology. It then registers the devices with Arista CloudVision Portal (CVP) and organizes them into the appropriate containers. Following this, AVD-Helper generates and applies configuration templates using Ansible, tailored to the selected topology type (single-l3ls or dual-l3ls). Finally, it configures the host machines within the network, ensuring that the entire topology is fully operational and ready for testing or production. Progress animations guide the user through each stage of the deployment, providing clear feedback.

## What Topologies are Included in AVD-Helper?
Right now, AVD-Helper contains two different topology options, however more will be added in the near future.

### Single DC Topology
[![single_dc_physical](https://github.com/user-attachments/assets/ed38b1f7-3dad-461e-84bb-7754fe634c05)](https://github.com/user-attachments/assets/ed38b1f7-3dad-461e-84bb-7754fe634c05)
The Single DC Topology in AVD-Helper is designed to simulate a basic single data center L3 Leaf-Spine architecture. This topology includes:
* 2 Spine Switches
* 2 Leaf Switch Pairs (MLAG)
* 2 Alpine Linux Hosts

***

### Dual DC Topology
[![dual_dc_physical](https://github.com/user-attachments/assets/815c6379-26c8-4830-a967-7bf6f9a81979)](https://github.com/user-attachments/assets/815c6379-26c8-4830-a967-7bf6f9a81979)
The Dual DC Topology in AVD-Helper is designed to simulate 2 L3 Leaf-Spine data centers with a Data Center Interconnect providing routing between both environments. This topology includes:
* 4 Spine Switches
* 4 Leaf Switch Pairs (MLAG)
* 4 Alpine Linux Hosts
* A DCI between dc1-leaf2a/2b and dc2-leaf2a/2b
