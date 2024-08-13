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

