![avd-helper-high-resolution-logo](https://github.com/user-attachments/assets/19d6f41b-7ece-4eae-9d66-228792df7de7)

1. What is AVD-Helper?
2. What is AVD-Helper For?
3. How does AVD-Helper Work?

## What is AVD-Helper?
AVD-Helper is a Python-based automation tool designed to automate the deployment of network topologies based on Arista Validated Designs (AVD). This script automates the process of setting up a Containerlab environment, deploying AVD-based topologies, and integrating with Arista CloudVision Portal (CVP) for device management and configuration. By simplifying these complex tasks into a series of automated steps, AVD-Helper enables network engineers to quickly setup a lab for testing using a relatively small footprint.

## What is AVD-Helper For?
AVD-Helper is primarily intended for network engineers and architects who work with Arista's CloudVision and AVD frameworks. It reduces the manual effort required to set up and test AVD-based network topologies by automating tasks such as deploying Containerlab environments, registering devices with CVP, creating and applying configurations. AVD-Helper also automatically creates and attaches custom built Alpine docker containers that provide a suite of testing tools such as Iperf3 and TCPDump.

## How Does AVD-Helper Work?
AVD-Helper automates the deployment of AVD-based topologies by following a logical workflow. The script begins by installing all the necessary software and components required for a Containerlab deployment. Once the prerequisites are met, it presents the user with deployment options. After the user selects an option, AVD-Helper deploys the chosen Containerlab topology. It then registers the devices with Arista CloudVision Portal (CVP) and organizes them into the appropriate containers. Following this, AVD-Helper generates and applies configuration templates using Ansible, tailored to the selected topology type (single-l3ls or dual-l3ls). Finally, it configures the host machines within the network, ensuring that the entire topology is fully operational and ready for testing or production. Progress animations guide the user through each stage of the deployment, providing clear feedback.
