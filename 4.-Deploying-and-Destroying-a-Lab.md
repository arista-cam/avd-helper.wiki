## Lab Options
Currently there are 2 labs to choose from: <br>
[1. Single DC L3LS](https://github.com/CameronPrior/avd-helper/wiki/8.-Single-DC-Topology) <br>
[2. Dual DC L3LS with DCI](https://github.com/CameronPrior/avd-helper/wiki/9.-Dual-DC-Topology)

## Lab Deployment
Deploying a Lab is as simple as selecting `1. Deploy Topology` from the Main Menu, then using the Lab Deployment menu to pick which type of lab you would like to use.

Each lab is deployed using the same steps:
1. ContainerLab Topology file is used to deploy containers
2. Devices are registered with the CVP instance of choice
3. Move the devices from the Undefined container in CVP
4. Initial cEOS configurations are pulled from the devices and turned into configlets, then assigned to said devices (this prevents the management0 interface information from being overwritten by the AVD configuration)
5. AVD configurations and documentation is generated
6. AVD configurations are pushed to CVP which in turn pushes the configurations to the devices
7. Interface configuration is pushed to the client containers to create NIC teams

## Destroy a Lab
Once you are done with your deployment and you want to clean it up, its as simple as selecting `2. Cleanup Topology` from the Main Menu

The cleanup will complete the following steps:
1. Destroy the ContainerLab topology and delete any configuration files/folders
2. Decommission the devices from the selected CVP instance
3. Delete management configlets located on CVP for each device
4. Remove the Apache documentation container if it is running
