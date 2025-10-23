# Methods and Experiments for Educational Network Analyzer

## Network Setup
For our network setup we will be using two Raspberry Pis connected wirelessly over the Champlain network. If we cannot get these to work properly or produce good results. We will switch to using a Proxmox environment. This would entail two or more system connected over a LAN. These LAN connections would be wired connections. Hence why we would like to try using the raspberry pis as our environment to start. That way we can try to capture packets over wireless connections first and fall back onto wired connections if we cannot get that to work. 

## Testing

For testing the network setup we will send specific packet types from one Raspberry Pi and capture them on another via the Champlain network.

### Packet Types
ARP:

ICMP:

TCP:

UDP:

HTTP:

## Software Design

For software design testing we will test the desired functionalities of our tools as well as the functionalities of our network analysis library, PyShark. We will develop a proof of concept by testing the functionality as well as the performance (where applicable) for the following aspects of the tool. These tests have been designed in Python and the complete versions can be found within the 'tests' folder in the code section of this repository. All of these tests require PyShark to be installed and imported. 

### Interface Detection


### Packet Capturing


### Packet Parsing


### Packet Filtering


### Packet Export and Import

