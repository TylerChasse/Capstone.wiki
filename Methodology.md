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

**Detect Interfaces via TShark:**

      interfaces = subprocess.run(['tshark', '-D'], capture_output=True, text=True, timeout=5)

PyShark does not have a built in command for detecting interfaces, so we directly use TShark to do so.

### Packet Capturing

**Capture Packets via pyshark.LiveCapture:**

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

**Basic Info Parsing:**

      packet.number # Packet Sequence Number
      packet.length # Total packet size in bytes
      packet.sniff_time # Timestamp when captured
 
**IP Info Parsing:**

      packet.ip.src # Source IP
      packet.ip.dst # Destination IP

**Transport Info Parsing:**

      packet.tcp.srcport # TCP Source Port
      packet.tcp.dstport # TCP Destination Port
      packet.udp.srcport # UDP Source Port
      packet.udp.dstport # UDP Destination Port

### Packet Filtering

**Packet Protocol Filtering:**

      pyshark.LiveCapture(interface=interface_path, display_filter='tcp')

This runs a PyShark packet capture with the 'tcp' filter.

**Packet IP Filtering:**

      capture = pyshark.LiveCapture(interface=active_interface['path'], display_filter=f'ip.addr == {target_ip}')

This runs a PyShark packet capture with a specific IP filter.

### Packet Export and Import

**Packet Export:**

        with open(self.test_file, 'w') as f:
            json.dump([self.packet_data], f, indent=2)

This exports packets to a JSON file.

**Packet Import:**

        with open(self.test_file, 'r') as f:
            loaded_data = json.load(f)

This imports a JSON file to intake packets.

**Get File Size:**

      file_size = os.path.getsize(self.test_file)

This gets an imported/exported file's size to ensure the file size stays consistent.

### Performance

**Packet Capture Rate:**

            capture = pyshark.LiveCapture(interface=self.active_interface['path'])
            packets = []
            
            start_time = time.time()
            
            def packet_handler(packet):
                packets.append(packet)
            
            try:
                capture.apply_on_packets(packet_handler, timeout=30)
            except:
                pass
            
            end_time = time.time()
            capture.close()
            
            elapsed_time = end_time - start_time
            packets_captured = len(packets)
            
            if packets_captured > 0:
                packets_per_second = packets_captured / elapsed_time

This tests how many packets per second over a span of 30 seconds.

**Packet Processing Latency:**

      processing_time = time.time()
      capture_time = float(packet.sniff_timestamp)
      latency = (processing_time - capture_time) * 1000  # Convert to ms

This tracks how long it takes to process a packet from TShark capture to Python object.

**Packet Capture Stability:**

      error_count = [0]
                  
      def packet_handler(packet):
         try:
               # Try to access packet attributes
               _ = packet.number
               _ = packet.length
               packets.append(packet)
         except Exception:
               error_count[0] += 1

This tests to see if a packet was successfully captured by attempting to access fields within the object. If it cannot do this it will cause an exception, adding to the error count.

**Memory Usage:**

      process = psutil.Process(os.getpid())
      baseline_memory = process.memory_info().rss / 1024 / 1024  # MB

      (Capture packets...)

      after_memory = process.memory_info().rss / 1024 / 1024  # MB
      memory_increase = after_memory - baseline_memory
      memory_per_packet = memory_increase / len(packets)

This tests how much memory is used through the packet capturing process and how much memory is used per packet.

**Filter Performance:**

      start_time = time.time()
      (Capture packets without a filter)
      time_no_filter = time.time() - start_time
      start_time = time.time()

      (Capture packets with a filter)

      time_with_filter = time.time() - start_time

This tests how much additional time is used by filtering for specific packets.


