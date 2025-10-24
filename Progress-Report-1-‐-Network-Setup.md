# Network Setup

## Raspberry Pis
This week we got two Raspberry Pis, connected them to monitors, as well as the Champlain network. 

Network Diagram:

<img width="750" height="750" alt="Network Diagram" src="https://github.com/user-attachments/assets/b17300b6-e7e1-4b12-bf10-895f85294103" />


## Wifi Adapter + Monitor
This week We looked for network adapters that could monitor/listen to packets. One [website](https://www.cellstream.com/2024/03/25/a-list-of-usb-wi-fi-adapters-that-support-monitor-mode/#:~:text=For%20those%20looking%20for%20TP,monitoring%20mode%20and%20packet%20injection.) that was found has a lot of useful information. The website has a extensive list of network adapters, the one that the writer recommended is the _BrosTrend AC1200 Linux WiFi Adapter for Ubuntu, Kali, Mint, Debian, Lubuntu, Xubuntu, Mate, Zorin, PureOS, Raspberry Pi, Windows etc. 5GHz + 2.4GHz, Long Range USB WiFi Linux 3.0 with 2X5dBi Antennas_. The writer then wrote a few comments at the bottom of the page about how to setup monitoring mode on multiple operating namely all of the commands required to get it working on Linux.

### Packet Generation
We also found a Raspberry Pi packet generator called [PiPG](https://thelinuxchannel.org/pipg/). It doesn't seem that hard to set up or operate. Scrapy also allows you to generate packets