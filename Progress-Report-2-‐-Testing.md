# Testing
Testing will be done on one of the raspberry pis. The raspberry pi that will be designated for testing will have our chosen libraries on it and early stage application. The other raspberry pi will be used to generate the different packets we are trying to capture. The main preliminary testing will be to generate packets from one raspberry pi and see if our application can capture said packets over a wireless connection. This test will also include how well our application can filter for the different kinds of packets we are generating. The network tool we are trying to create should be able to capture all of the main types of network packets. It should also be able to filter by packet type or ip address to start. 

## Things to Test
**Key:**

- Packet: The type of packet that we are generating. Specific packet for each test will be generated with the goal of capturing said packet with our packet sniffer.
- Sender: This will be the system that is being used to generate the packet.
- Receiver: This will be the system that is receiving the generated packet. 
- Capture: This is the system that will be running our packet sniffer, with the goal of this system being able to capture and filter for the specific packets we are generating. 
- Pi1/Pi2: These are the raspberry pis we are using to generate and send the different packet types. These raspberry pis are running PIOS, a version of linux for raspberry pis. One of these will have our packet sniffer to test running captures. 
- Win Laptop: This is a laptop running a windows OS that will also have the packet sniffer to run captures on as well. 

| Packet | Sender | Receiver | Capture |
| :------: | :------: | :------: | :------: |
| ICMP | Pi2 | Pi1 | Pi1 |
| ARP | Pi2 | Pi1 | Pi1 |
| UDP | Pi2 | Pi1 | Pi1 |
| TCP | Pi2 | Pi1 | Pi1 |
| HTTP Request | Pi2 | Webpage | Pi1 |
| ICMP | Pi2 | Pi1 | Win Laptop |
| ARP | Pi2 | Pi1 | Win Laptop |
| UDP | Pi2 | Pi1 | Win Laptop |
| TCP | Pi2 | Pi1 | Win Laptop |
| HTTP Request | Pi2 | Webpage | Win Laptop |
