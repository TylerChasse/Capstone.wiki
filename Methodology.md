# Methods and Experiments for Educational Network Analyzer

## Network Setup

For network setup, at least two devices must be connected to the same network. The receiving device must be connected via ethernet, unless a proper WiFi adapter is connected. In our case, we connected to Raspberry Pis via ethernet to a common network as well as a Windows laptop, connected wirelessly. We primarily used one of the Raspberry Pis to capture packets and the Windows laptop to send them. 

Network Diagram:

<img width="650" height="450" alt="Network Diagram" src="https://github.com/user-attachments/assets/b17300b6-e7e1-4b12-bf10-895f85294103" />

## Software Setup

### Packet Capturing

For receiving network packets, we setup a basic packet sniffer using PyShark. This is a Python script that opens a GUI that allows the user to start capturing packets on their selected interface, with filtering by IP and packet type available. This script is located in the 'Code' section of the repository and is named 'packet_capture_gui.py'. Before using this script, Python and Wireshark must first be installed and configured. The following is a step-by-step guide for the complete process that should be applied to the machine you wish to receive packets on.

1. Install Python (https://www.python.org/downloads/)<br>
  a. Within the installer, check 'Add Python to PATH' when given the option.<br>
  b. Note: On Linux, pip may need to be installed separately. To check its installation status, run this command: 'pip3 --version'.
2. Install Wireshark (https://www.wireshark.org/download.html)<br>
  a. Within the installer, ensure 'TShark' and 'Npcap' are selected within the installed components section.<br>
  b. After installation, add Wireshark to System PATH.
3. Download 'packet_capture_gui.py' from our repository and store it in a directory of your choice.
4. Create and activate a Python Virtual Environment within this directory. (Guide)[https://realpython.com/python-virtual-environments-a-primer/]
5. Once in your virtual environment, run this command: 'pip install pyshark'.<br>
  a. Note: On Linux, you may need to install tkinter separately. To check its installation status, run this command: 'python3 -c "import tkinter'. If it is not installed, run this command: 'sudo apt-get install python3-tk'.
6. Now you should be able to run the script via this command: 'python packet_capture_gui.py'.<br>
  a. Note: If you run into issues, try running your terminal as administrator before running the script.<br>

<img width="742" height="463" alt="Packet Capture GUI" src="https://github.com/user-attachments/assets/75ec8d41-6360-4e25-9cc5-8f8d51dc8088" /><br>

7. Select your currently in-use network interface.
8. Adjust any parameters and apply and filters as needed.
9. Start Capture.

### Packet Sending

For packet sending and generation, we created a Python script that uses Scapy. The following is a step-by-step guide for the complete process that should be applied to the machine you wish to send packets from.

1. Follow steps 1, 2, and 4 above for installing and configuring Python and Wireshark.
2. Within your Python virtual environment, run this command: 'pip install scapy'.
3. Download 'packet_sender.py' from our repository and store it in your previously chosen directory.
4. Run the script via this command: 'python packet_sender.py'.

Now you should be able to send packets from one machine via the Scapy script, and receive them via the GUI tool launched from the PyShark script.

## Testing

Once the network and software setups are complete. Testing for sending and receiving different types of packets can begin. The following methods allow you to send packets from a machine via command line or Scapy methods, and receive them via the packet capturing tool. Having the IP addresses of both the sending and receiving devices is recommended. When sending packets via the Scapy script (packet_sender.py), at the bottom of the file, input the receiving device's IP as the 'target'. When receiving packets via the packet capture GUI tool (packet_capture_gui.py), filter by protocol and the sender IP like so: 'protocol and ip.addr == sender IP' (replace 'protocol' and 'sender IP' as needed).

### ICMP

A ping command from the sending device directly to the receiving device's IP address

Example result within the GUI tool:

    [Packet #20] Time: 2025-11-12 15:02:21.690338 | Length: 74 bytes
       IP: ***.***.***.*** → ***.***.***.***

### TCP

The Scapy Python script running on the sending device sends TCP packets to the receiving device's IP.

Example result within the GUI tool:

    [Packet #1] Time: 2025-11-12 15:49:27.726435 | Length: 60 bytes
       IP: ***.***.***.*** → ***.***.***.***
       Protocol: TCP | Ports: 20 → 80

### UDP

The Scapy Python script running on the sending device sends UDP packets to the receiving device's IP.

Example result within the GUI tool:

    [Packet #2] Time: 2025-11-12 15:49:27.727990 | Length: 60 bytes
       IP: ***.***.***.*** → ***.***.***.***
       Protocol: UDP | Ports: 53 → 53
       Application: DNS

### HTTP

The Scapy Python script running on the sending device sends HTTP packets to the receiving device's IP.

Example result within the GUI tool:

    [Packet #1] Time: 2025-11-12 15:31:35.232048 | Length: 191 bytes
      IP: ***.***.***.*** → ***.***.***.***
      Protocol: TCP | Ports: 35630 → 80
      Application: HTTP
      URI: /

    [Packet #2] Time: 2025-11-12 15:31:35.313529 | Length: 839 bytes
      IP: ***.***.***.*** → ***.***.***.***
      Protocol: TCP | Ports: 80 → 35630
      Application: HTTP


## Software Design

For software design testing, the following tests were run to test the desired functionalities of the packet capturing tool, as well as the functionalities of the network analysis library, PyShark. These tests show a proof of concept by testing the functionality as well as the performance (where applicable) for the following aspects of the tool. These tests have been designed in Python, and the complete versions can be found within the 'tests' folder in the code section of our repository. All of these tests require Python and Wireshark to be installed, as well as PyShark to be installed and imported (see Packet Capturing Software Setup above). 


### Interface Detection

**Detect Interfaces via TShark:**

      interfaces = subprocess.run(['tshark', '-D'], capture_output=True, text=True, timeout=5)

PyShark does not have a built-in command for detecting interfaces, so TShark was directly used to do so.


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

This gets an imported/exported file's size to ensure the file size stays consistent between upload and download.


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

This tests how many packets per second were captured over a span of 30 seconds.

**Packet Processing Latency:**

      processing_time = time.time()
      capture_time = float(packet.sniff_timestamp)
      latency = (processing_time - capture_time) * 1000  # Convert to ms

This tracks how long it takes to process a packet, from TShark capture to Python object.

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

This tests to see if a packet was successfully captured by attempting to access fields within the object. If it cannot do this, it will cause an exception, adding to the error count.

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


