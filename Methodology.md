# Methods and Experiments for Educational Network Analyzer

## Network Setup
For our network setup we will be using two Raspberry Pis connected wirelessly over the Champlain network. If we cannot get these to work properly or produce good results. We will switch to using a Proxmox environment. This would entail two or more system connected over a LAN. These LAN connections would be wired connections. Hence why we would like to try using the raspberry pis as our environment to start. That way we can try to capture packets over wireless connections first and fall back onto wired connections if we cannot get that to work. 

## Testing

For testing the network setup we will send specific packet types from one Raspberry Pi and capture them on another via the Champlain network.

Packet types will include:
- ARP
- ICMP
- TCP
- UDP
- HTTP

## Software Design

For software design testing we will test how to setup packet capturing and analysis through our network analysis library. We will then test what information is outputted by the library. We will also test what filtering and other analysis features are available through the library.