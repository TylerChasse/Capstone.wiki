# Software Design

In this progress report we executed the tests from our Software Design Methodology to evaluate the functionality and performance of PyShark and to determine if it will meet our needs. The complete tests can be found in our 'tests' folder in the code section of this repository. These tests were run on a windows machine. IP addresses will be omitted from the test results. Our conclusions follow the test results.

Here are our results:

## Packet Export and Import

### Packet Export

Original Packet Data:

    Packet Number: 1
    Timestamp: 2025-10-23 22:53:18.685709
    Length: 86 bytes
    Layers: ['eth', 'ip', 'udp', 'mdns']
    Source IP: ####
    Destination IP: ####
    Protocol: UDP
    Source Port: 5353
    Destination Port: 5353

  Export Status: ✓ Success

  File Size: 319 bytes

### Packet Import

  File Size Verification:

    Exported File Size: 154 bytes
    Imported File Size: 154 bytes
    Match: ✓

  ORIGINAL PACKET:

    Packet Number: 1
    Timestamp: 2025-10-23 22:53:30.224890
    Length: 60 bytes
    Layers: ['eth', 'arp']

  IMPORTED PACKET:

    Packet Number: 1
    Timestamp: 2025-10-23 22:53:30.224890
    Length: 60 bytes
    Layers: ['eth', 'arp']

  FIELD-BY-FIELD VERIFICATION:

    number               ✓ Match
    timestamp            ✓ Match
    length               ✓ Match
    layers               ✓ Match

  Overall Status: ✓ All fields match!

## Interface Detection
  1. \Device\NPF_{9FFF2258-15FC-4F78-A2DB-A6785FB80E9B} (Local Area Connection* 5)
  2. \Device\NPF_{6765FD84-914C-4EA7-88BB-646952321AEB} (Local Area Connection* 4)
  3. \Device\NPF_{7081E34B-4F31-43E9-9451-9842EF7A746F} (Local Area Connection* 3)
  4. \Device\NPF_{BCCBDB67-1833-4C11-8519-0F641FF69E15} (Wi-Fi)
  5. \Device\NPF_{487228F2-34B8-49D3-B76E-DA58803B314F} (Ethernet 3)
  6. \Device\NPF_{28B4751F-7BBE-45E2-97F5-DE9F1974B00C} (Local Area Connection* 10)
  7. \Device\NPF_{6A74B43B-5DB8-4CFD-8F34-21C0A4FA41AD} (Local Area Connection* 8)
  8. \Device\NPF_Loopback (Adapter for loopback traffic capture)
  9. \\.\USBPcap1 (USBPcap1)
  10. \\.\USBPcap2 (USBPcap2)
  11. etwdump (Event Tracing for Windows (ETW) reader)

## Packet Capture

  Trying: Local Area Connection* 5

    Path: \Device\NPF_{9FFF2258-15FC-4F78-A2DB-A6785FB80E9B}
    Status: ✗ No traffic detected

  Trying: Local Area Connection* 4

    Path: \Device\NPF_{6765FD84-914C-4EA7-88BB-646952321AEB}
    Status: ✗ No traffic detected

  Trying: Local Area Connection* 3

    Path: \Device\NPF_{7081E34B-4F31-43E9-9451-9842EF7A746F}
    Status: ✗ No traffic detected

  Trying: Wi-Fi

    Path: \Device\NPF_{BCCBDB67-1833-4C11-8519-0F641FF69E15}
    Status: ✗ No traffic detected

  Trying: Ethernet 3

    Path: \Device\NPF_{487228F2-34B8-49D3-B76E-DA58803B314F}
    Status: ✓ SUCCESS - Captured 3 packet(s)

SUCCESSFULLY CAPTURED ON: Ethernet 3

  Captured Packet #1:

    Timestamp: 2025-10-23 22:53:46.227751
    Length: 60 bytes
    Layers: [ETH Layer, ARP Layer]

  Captured Packet #2:

    Timestamp: 2025-10-23 22:53:46.262063
    Length: 60 bytes
    Layers: [ETH Layer, ARP Layer]

  Captured Packet #3:

    Timestamp: 2025-10-23 22:53:46.333753
    Length: 60 bytes
    Layers: [ETH Layer, REALTEK Layer]

## Packet Filtering

### TCP Filtering

  Trying: Local Area Connection* 5

    Status: ✗ No TCP traffic

  Trying: Local Area Connection* 4

    Status: ✗ No TCP traffic

  Trying: Local Area Connection* 3

    Status: ✗ No TCP traffic

  Trying: Wi-Fi

    Status: ✗ No TCP traffic

  Trying: Ethernet 3

    Status: ✓ Found TCP traffic

  Filtered Packet #1:

    Has TCP: True
    TCP Ports: 443 → 4161
    IP: #### → ####

  Filtered Packet #2:

    Has TCP: True
    TCP Ports: 4164 → 443
    IP: #### → ####

### IP Filtering

  Step 1: Finding an active IP address...

    Found IP: #### on Ethernet 3

  Step 2: Filtering for IP address ####...

    Status: ✓ Successfully filtered

  Results:

    Target IP: ####
    Packets Found: 3

  Packet #1:

    IP: #### → ####
    Contains Target IP: ✓

  Packet #2:

    IP: #### → ####
    Contains Target IP: ✓

  Packet #3:

    IP: #### → ####
    Contains Target IP: ✓

## Packet Parsing

### Basic Packet Info

  Packet Number: 1

  Packet Length: 56 bytes

  Timestamp: 2025-10-23 22:54:49.519174

### Packet IP Info

  Has IP Layer: True

  Source IP: ####

  Destination IP: ####


### Transport Layer Info

  Has TCP Layer: False

  Has UDP Layer: True

  Protocol: UDP

  Source Port: 9999

  Destination Port: 9999

## Performance

### Capture Rate

  Interface: Ethernet 3

  Results:

    Packets Captured: 1541
    Time Elapsed: 30.05 seconds
    Capture Rate: 51.27 packets/second
    Status: ✓ PASS (>= 10 packets/sec)

### Capture Stability

  Interface: Ethernet 3

  Capturing for 10 seconds...

  Results:

    Duration: 11.02 seconds
    Packets Captured: 575
    Processing Errors: [0]
    Success Rate: 100.0%
    Status: ✓ PASS (>= 95% success)

### Filter Performance Impact

  Interface: Ethernet 3

  Test 1: No filter

    Packets: 204
    Time: 5.06s

  Test 2: With TCP filter

    Packets: 11
    Time: 5.06s

  Results:

    Filter Overhead: 0.1%
    Status: ✓ MINIMAL IMPACT (< 20%)

### Memory Usage

  Interface: Ethernet 3

  Baseline Memory: 97.64 MB

  Capturing 50 packets...

  Results:

    Packets Captured: 711
    Memory After Capture: 115.17 MB
    Memory Increase: 17.53 MB
    Memory per Packet: 0.0247 MB
    Status: ✓ EFFICIENT (< 0.1 MB/packet)

### Packet Processing Time

  Interface: Ethernet 3

  Results (817 packets sampled):

    Average Latency: 246.97 ms
    Min Latency: 33.48 ms
    Max Latency: 536.32 ms
    Status: ⚠ SLOW (>= 100ms average)

## Conclusions

PyShark meets our needs as it is capable of interface detection, packet capture, packet filtering, packet parsing, and packet import/export. It seems to do so with solid performance in terms of packet capture rate, packet capture stability, filtering performance, and memory usage. Packet processing time could be an area for us to look into improving, whether that is how the library itself is utilized or how the code around it is written.
