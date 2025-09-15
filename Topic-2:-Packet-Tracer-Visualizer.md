## Problem Statement
It can be difficult to visualize all of the devices on the network. Wireshark and other programs do not have a visual aspect to aid beginners in visualizing network connections. Learners are forced to interpret packet logs without a clear picture of which devices are involved or how they relate to one another. The dense information within popular network traffic analyzers and the connected concepts can be difficult for learners to fully understand [1]. The missing visual element makes it harder for new learners to connect packet information to the real-world information it represents. Network traffic analyzers lack visualizations that help beginners understand network structure and traffic flow.

## Proposed Solution
A diagram that is visually similar to a packet tracer network that shows all known connected devices to the network. Devices connected to the network will be represented as nodes in a visual map. Network traffic will be shown as connections between nodes. This visualizer will translate network traffic information into a diagram that is more digestible and understandable for learners. Visualizations like this can help simplify complex concepts for beginners [2]. By utilizing visualization, students can directly see how network traffic looks, bridging the gap between abstract packet data and real-world understanding.

## Scope
* Use an existing packet capture library to gather network traffic data.
* Identify and map connected devices into nodes and connections.
* Visualize packet paths between devices in real time.
* Provide basic filtering on what is being shown.

## References
1. Shrivastav, Harshada, and Starr Roxanne Hiltz. Information Overload in Technology-Based Education: A Meta-Analysis, aisel.aisnet.org/cgi/viewcontent.cgi?article=1641&context=amcis2013. Accessed 14 Sept. 2025.
2. Shatri, Kyvete, and Kastriot Buza. The Use of Visualization in Teaching and Learning Process for Developing Critical Thinking of Students, Jan. 2017, www.researchgate.net/publication/318538259_The_Use_of_Visualization_in_Teaching_and_Learning_Process_for_Developing_Critical_Thinking_of_Students. 