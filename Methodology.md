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

Detect Interfaces via TShark:

`interfaces = subprocess.run(['tshark', '-D'], capture_output=True, text=True, timeout=5)`

PyShark does not have a built in command for detecting interfaces, so we directly use TShark to do so.

### Packet Capturing

Capture Packets via pyshark.LiveCapture:

        for interface_info in self.interfaces:
            interface_path = interface_info['path']
            interface_name = interface_info['name']

            try:
                capture = pyshark.LiveCapture(interface=interface_path)
                packets = []
                packet_limit = [False]

                def packet_handler(packet):
                    """Collect packets until we have enough"""
                    if not packet_limit[0]:  # Only collect if we haven't hit limit
                        packets.append(packet)
                        if len(packets) >= 3:
                            packet_limit[0] = True  # Signal we have enough

                try:
                    # Apply handler with timeout - will stop after 3 seconds
                    capture.apply_on_packets(packet_handler, timeout=3)

This basic packet capture tests capturing for up to three packets for up to three seconds

### Packet Parsing



### Packet Filtering


### Packet Export and Import


### Performance

