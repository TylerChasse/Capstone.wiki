# Testing
Testing will be done on one of the raspberry pis. The raspberry pi that will be designated for testing will have our chosen libraries on it and early stage application. The other raspberry pi will be used to generate the different packets we are trying to capture. The main preliminary testing will be to generate packets from one raspberry pi and see if our application can capture said packets over a wireless connection. This test will also include how well our application can filter for the different kinds of packets we are generating. The network tool we are trying to create should be able to capture all of the main types of network packets. It should also be able to filter by packet type or ip address to start. 

## Things to Test
| Packet | Sender | Receiver | Capture |
| :------: | :------: | :------: | :------: |
| IMCP | Pi2 | Pi1 | Pi1 |
| ARP | Pi2 | Pi1 | Pi1 |
| UDP | Pi2 | Pi1 | Pi1 |
| TCP | Pi2 | Pi1 | Pi1 |
| HTTP Request | Pi2 | Pi1 | Pi1 |
| IMCP | Pi1 | Pi2 | Win Laptop |
| ARP | Pi1 | Pi2 | Win Laptop |
| UDP | Pi1 | Pi2 | Win Laptop |
| TCP | Pi1 | Pi2 | Win Laptop |
| HTTP Request | Pi1 | Pi2 | Win Laptop |
