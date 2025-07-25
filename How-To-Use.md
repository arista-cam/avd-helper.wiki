# Contents
[Getting Started](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#getting-started) <br>
&nbsp;&nbsp;&nbsp;[Prerequisites](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#prerequisites) <br>
&nbsp;&nbsp;&nbsp;[Host Requirements](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#host-requirements) <br>
&nbsp;&nbsp;&nbsp;[Installing Python](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#installing-python) <br>
&nbsp;&nbsp;&nbsp;[Cloning the AVD-Helper Repository](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#cloning-the-avd-helper-repository) <br>
&nbsp;&nbsp;&nbsp;[Importing a cEOS Image](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#importing-a-ceos-image) <br>
&nbsp;&nbsp;&nbsp;[Running the Script](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#running-the-script) <br>
[First Time Running](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#first-time-running) <br>
&nbsp;&nbsp;&nbsp;[CVP Instance Information](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#cvp-instance-information) <br>
&nbsp;&nbsp;&nbsp;[Creating a CVP Service Account](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#creating-a-cvp-service-account) <br>
&nbsp;&nbsp;&nbsp;[DNS and NTP Servers](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#dns-and-ntp-servers) <br>
[Deploying and Destroying Labs](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#deploying-and-destroying-labs) <br>
&nbsp;&nbsp;&nbsp;[Lab Options](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#lab-options) <br>
&nbsp;&nbsp;&nbsp;[Lab Deployment](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#lab-deployment) <br>
&nbsp;&nbsp;&nbsp;[Destroy a Lab](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#destroy-a-lab) <br>
[Viewing AVD Generated Documentation](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#viewing-avd-generated-documentation) <br>
&nbsp;&nbsp;&nbsp;[AVD Documentation](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#avd-documentation) <br>
&nbsp;&nbsp;&nbsp;[Document Hosting Container](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#document-hosting-container) <br>
&nbsp;&nbsp;&nbsp;[Accessing the Documentation](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#accessing-the-documentation) <br>
[Factory Reset](https://github.com/CameronPrior/avd-helper/wiki/How-To-Use#factory-reset) <br>

***

# Getting Started
## Prerequisites
* A Debian/Ubuntu/Linux Mint instance
* Python3 (Version 3.12 recommended)

The script will automatically install the following software:
```
Docker
ContainerLab
Python-Pip
Python-PyAVD
Python-CVPRAC
Python-Requests
Python-Docker
Python-Paramiko
Ansible Core
Arista's AVD Collection
```


## Host Requirements
* 32GB Ram Minimum 

The Single DC topology will consume around 10GB of RAM <br>
The Dual DC Topology will consume around 22GB of RAM <br>

You could get away running the Single DC on 16Gb however you wont be able to run the Dual DC topology.
ContainerLab doesnt inform you that you are out of memory, it just hangs. <br>
I have included a RAM check in the script and if you attempt to run a topology with less than the minimum amount of RAM required, the script will stop you.

## Installing Python
If your host doesnt already have Python installed, you can install it using the following command.

1. Update the package list <br>
```
sudo apt update
```
2. Install Python using APT <br>
```
sudo apt install python3
```
3. Verify the install was successful <br>
```
python3 --version
```

## Cloning the AVD-Helper Repository
To clone the AVD-Helper repository to your host, you can use the 'git clone' command <br>

```
cd ~
git clone https://github.com/CameronPrior/avd-clab.git
```

## Importing a cEOS Image
In order for the script to actually deploy something, there needs to be a valid cEOS-lab.tar file in the EOS folder.
So before running the script, make sure you have copied the tar file into the EOS folder using SCP/FTP/Samba/etc...

## Running the Script
After you have cloned the repo, you can run the script for the first time

```
cd avd-helper
sudo python3 avd_helper.py
```

You will now see the script running through checking the system for the required software <br>
If the software is not found, the script will automatically install it and then restart itself. <br>
The script will also import any cEOS-lab.tar files located in the EOS folder as a docker image to be used by ContainerLab

# First Time Running
## CVP Instance Information
After everything has been installed and the script is happy with the state of the host, you will be prompted to provide some CloudVision information.
If you are using CVaaS (CloudVision as a Service) it is importation to know which region your instance is located.

## Creating a CVP Service Account
The script needs a Service Account in order to connect to the CVP API.
You will be prompted to paste the Service Account token, however if you haven't created one yet, you can follow the instructions below or on the screen.


![Service Account 1](https://github.com/user-attachments/assets/6145357a-6030-4a14-bbfa-ca8e494b3679)
![Service Account 2](https://github.com/user-attachments/assets/31c313ba-019f-4dfe-bbd2-4eb5f5094c8e)

## DNS and NTP Servers
The last piece of information required is DNS and NTP server details. <br>
These servers need to be contactable from your ContainerLab host (and the lab devices hosted within) <br>

# Deploying and Destroying Labs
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


# Viewing AVD Generated Documentation
## AVD Documentation
As part of AVD's `eos_cli_config_gen` role, it will generate a series of markdown files that document the deployed topology. <br>
This files are located in the `./topologies/{SELECTED TOPOLOGY}/documentation` folder.

## Document Hosting Container
In order to provide a simpler way to access the documentation, AVD-Helper will stand up a [miniserve](https://github.com/svenstaro/miniserve) docker container and will automatically host the documentation folder.

## Accessing the Documentation
Simply select `3. Open Topology Documentation` from the Main Menu. <br>
AVD-Helper will create the miniserver container and then provide access information once operational. <br>
The documents will be accessible from http://{CLAB_HOST_IP}:8080

## Running ANTA Tests
ANTA ([Arista Network Test Automation](https://anta.arista.com/stable/) is now included in the script <br>
Simply select `4. Run ANTA Tests` from the Main Menu. <br>
AVD-Helper will run the ansible playbook and let you know when it is done. <br>
Reports are stored on the `./topologies/{SELECTED TOPOLOGY}/reports` folder. <br>
You can also use Option 3 to view the reports via the web server.

# Factory Reset
As AVD-Helper retains CVP Information (Type, Service Account) as well as DNS and NTP settings to avoid requiring them every time you start the script, there might come a time when you need to blow all that away and start again. <br>
Selecting `6. Reset All Files` from the Main Menu will delete all supporting script generated files.

