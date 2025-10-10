# Review of Programming Languages for Network Analysis Use

## C
### Libcrafter
 [libcrafter](http://code.google.com/p/libcrafter/) Is a library written primarily in C++. It is able to craft or decode packets of most common network protocols, send them on the wire, capture them and match requests and replies. It also claims "to allow the creation of networking tools in a few lines with an interface very similar to Scrapy". <br/>
### PcapPlusPlus
[PcapPlusPlus](https://pcapplusplus.github.io/) is another C++ library it allows the capturing and sending of network packets. PcapPlusPlus is designed to be efficient and lightweight allowing for fast speeds with minimum system draw. It also has native support for multiple operating systems like windows, Linux, and apple.

## Rust

### Pcap

Pcap is a packet capturing library that connects Rust to libpcap which is the same library that Wireshark uses. It is cross-platform and would allow for the same capturing functionality as Wireshark. It would require libpcap/WinPcap to be installed which could make installation a little more complicated. This seems like the most comprehensive option for Rust.

### Pnet

Pnet is a Rust library for low-level network packet capturing and construction. It does not include all of the features that libpcap does but it is completely in Rust, which means there aren't any external dependencies that would need to be downloaded separately. It's low-level nature would also mean that more code would need to be written to implement it.

## Python

### Scapy

Scapy is a cross-platform Python library that enables packet crafting, capturing, and manipulation. It is a more lightweight option which means that it does not have some of the more advanced protocols and features that Wireshark does. But this also means that setup and installation for the user can be more straightforward and that setting up these features may be easier. 

### PyShark

PyShark is a cross-platform wrapper around TShark, the command-line engine of Wireshark. This means that it supports the same protocols and features that Wireshark does, but also means that Wireshark/TShark must be installed. This can make the application heavier and possibly allow for more setup complications. PyShark does not allow for packet creation/injection which may be useful for educational purposes and demos.

### Scapy vs PyShark

Scapy may be a better solution for learners because it is lightweight and has an easier setup. At the same time, it lacks some of the features that PyShark includes. If we want to prioritize these features we could primarily use PyShark and integrate Scapy for packet creation/injection which could be useful for teaching purposes, while configuring the setup of PyShark in a way that makes it as easy as possible.

## Conclusions

Python seems like the best option between the three languages because of the ease of implementation in general, and especially for frontend development. When deciding between Scapy and PyShark we have decided to start with PyShark because of its expanded features. There may be times where we decide to implement other libraries like Scapy for performance or specific feature needs.

***


# Review of Current Network Analyzers

### Wireshark

Wireshark is a powerful and widely used network analyzer that provides detailed network traffic information. It has become an industry standard because it is free, cross-platform, provides many features, is thoroughly documented, and trusted by professionals. For more knowledgeable users, it is a great tool that can be utilized in many ways. For less knowledgeable users, this can become a complex and overwhelming experience. We will look into how Wireshark accommodates as well as overlooks these users.

The primary source of information within Wireshark is the packet list that is continuously updated as new packets are captured. The column headers describing the information being shown are all one word headers that when hovered over, can show slightly more information. For example, hovering over the "Destination" column reveals that it is the "Destination address" column. These details will most likely only be used by inexperienced individuals, so brief explanations could be more useful for these users. Each packet in this list is also color coded to provide another layer of information on it. The meanings of these colors are not apparent. To find this, you must navigate to the "Coloring Rules" in the "View" tab in the toolbar. In this window you are met with twenty one different color coding rules, all enabled by default. Ideally, these rules would be available on first opening for those who need it, and could be closed by those who do not. Another crucial area for new users is the "Help" tab. The notable resources within this are the User's Guide, a Manual, an FAQ, a Wiki, and Sample Captures. All of these resources are external to the tool and provide thorough and detailed information and documentation on the tool. This much information can make it difficult for someone new to find out where to start, and the lack of visuals make the information feel less digestible and easily applicable. To make this a better experience, there could be pages within the tool itself that guide the user through the tool step by step. This is much more convenient and approachable for inexperienced users. It could also help students who find the layout of Wireshark to inhibit their productivity within the program [1], because they would have an avenue to build a better understanding of it. Wireshark is evidently an excellent tool for those with previous knowledge that they can apply, but for users without this, learning the tool and the concepts within it can be challenging.

### References
* VAN DER LINDE, P.L., et al. A Comparative Study of Three ICT Network Programs Using Usability Testing, 2013, journals.co.za/doi/pdf/10.10520/EJC150360.