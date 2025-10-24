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

This basic packet capture tests capturing for up to three packets. It checks for traffic on each interface for up to three seconds until it finds an interface that is receiving traffic.

### Packet Parsing

PyShark automatically formats packets into usable Python objects. These objects can be used to easily extract packet information.

Basic Info Parsing:

`packet.number # Packet Sequence Number`

`packet.length # Total packet size in bytes`

`packet.sniff_time # Timestamp when captured`

IP Info Parsing:

`packet.ip.src # Source IP`

`packet.ip.dst # Destination IP`

Transport Info Parsing:

`packet.tcp.srcport # TCP Source Port`

`packet.tcp.dstport # TCP Destination Port`

`packet.udp.srcport # UDP Source Port`

`packet.udp.dstport # UDP Destination Port`

### Packet Filtering

Packet Protocol Filtering:

`pyshark.LiveCapture(interface=interface_path, display_filter='tcp')`

This runs a PyShark packet capture with the 'tcp' filter.

Packet IP Filtering:

`capture = pyshark.LiveCapture(interface=active_interface['path'], display_filter=f'ip.addr == {target_ip}')`

This runs a PyShark packet capture with a specific IP filter.

### Packet Export and Import


### Performance

