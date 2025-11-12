# Wired Testing

## Setup

1. We connected a Raspberry Pi as well as a Windows laptop to the Champlain network via ethernet
2. We installed and ran our packet capture tool on the Raspberry Pi so that it could capture packets sent from the laptop.

## Packet Types

### ICMP
ping command from laptop directly to Raspberry Pi IP address

Result:`[Packet #20] Time: 2025-11-12 15:02:21.690338 | Length: 74 bytes
  IP: 184.171.155.182 → 184.171.155.194`


### ARP

Result:

### TCP

Result: 

### UDP

Result:


### HTTP

wget google.com

Result:
`[Packet #1] Time: 2025-11-12 15:31:35.232048 | Length: 191 bytes
  IP: 184.171.155.182 → 172.217.165.142
  Protocol: TCP | Ports: 35630 → 80
  Application: HTTP
    URI: /`

`[Packet #2] Time: 2025-11-12 15:31:35.313529 | Length: 839 bytes
  IP: 172.217.165.142 → 184.171.155.182
  Protocol: TCP | Ports: 80 → 35630
  Application: HTTP`