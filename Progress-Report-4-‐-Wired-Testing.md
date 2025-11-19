# Wired Testing

## Setup

1. We connected a Raspberry Pi as well as a Windows laptop to the Champlain network via ethernet.
2. We installed and ran our packet capture tool on the Raspberry Pi so that it could capture packets sent from the laptop.
3. We sent various packet types from the laptop to the Raspberry Pi via the methods below.
4. Within the packet capture tool on the Raspberry Pi, we filtered for the laptop's IP as well as the currently tested packet type to easily identify the packets sent.

## Packet Types

### ICMP

A ping command from the laptop directly to the Raspberry Pi IP address

Result:

    [Packet #20] Time: 2025-11-12 15:02:21.690338 | Length: 74 bytes
       IP: ***.***.***.*** → ***.***.***.***


### ARP

We had difficulties capturing ARP packets on the Raspberry Pi. Further analysis needs to be done to determine if this issue was caused by our packet sending script or our packet capturing tool.

### TCP

A Scapy Python script ran on the laptop that sent TCP packets to the Raspberry Pi IP.

Result:

    [Packet #1] Time: 2025-11-12 15:49:27.726435 | Length: 60 bytes
       IP: ***.***.***.*** → ***.***.***.***
       Protocol: TCP | Ports: 20 → 80

### UDP

A Scapy Python script ran on the laptop that sent UDP packets to the Raspberry Pi IP.

Result:

    [Packet #2] Time: 2025-11-12 15:49:27.727990 | Length: 60 bytes
       IP: ***.***.***.*** → ***.***.***.***
       Protocol: UDP | Ports: 53 → 53
       Application: DNS

### HTTP

A Scapy Python script ran on the laptop that sent HTTP packets to the Raspberry Pi IP.

Result:

    [Packet #1] Time: 2025-11-12 15:31:35.232048 | Length: 191 bytes
      IP: ***.***.***.*** → ***.***.***.***
      Protocol: TCP | Ports: 35630 → 80
      Application: HTTP
      URI: /

    [Packet #2] Time: 2025-11-12 15:31:35.313529 | Length: 839 bytes
      IP: ***.***.***.*** → ***.***.***.***
      Protocol: TCP | Ports: 80 → 35630
      Application: HTTP