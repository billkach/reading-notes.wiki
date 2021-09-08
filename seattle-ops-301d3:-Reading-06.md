# **Understanding Network Data Delivery: Layers 2 and 3 of the OSI Model**

***

OSI Stands for **Open Sytems Interconnection** Model.  The OSI model was developed by the International Organization for Standardization (ISO). It describes the layers that computer systems use to communicate over a network and was the first standard model for network communications adopted by all major computer and telecommunication companies in the early 1980s. Here's a breakdown of the 7 layers of the OSI Model:

1. Physical
2. Data Link
3. Network
4. Transport
5. Session
6. Presentation
7. Application


### **What is Layer 2?**

 Layer 2 is the "Data Link" layer.  The network layer is responsible for packet forwarding, including routing through intermediate routers. Layer 2 is split into two parts: the media access control (MAC) sub layer and the data link sub layer. These sub layers each do their part to make up the computer’s physical address. Another layer 2 function is to establish protocols that relate to the structure of data frames that are placed on the network for data transmission. 

### **What is Layer 3?**

Layer 3 is the "Network" layer. The network layer is responsible for packet forwarding, including routing through intermediate routers.  Layer 3 provides the structure relating to how data can be efficiently transferred from one network to another.  Functioning at layer 3 requires the creation of an outside envelope over the layer 2 frame, that includes the layer 3 address of the sender of the packet, along with the layer 3 address of the recipient. Layer 3 addresses are divided in a fashion that identifies a specific network address and a specific host or group of hosts. When it is determined that the recipient’s network address is different from the sender’s network address, packets are directed to the network’s router for delivery handling.

All content cited and paraphrased from [this article from CompTIA.](https://www.comptia.org/blog/layers-2-and-3-osi-model)
***

***

# **What Is Wireshark and How Is It Used?**

***

# **What Is Wireshark?**

Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. Packet is the name given to a discrete unit of data in a typical Ethernet network.

Wireshark is the most often-used packet sniffer in the world. Wireshark does three things:

1. Packet Capture
2. Filtering
3. Visualization

# **What Is Wireshark Used For and When Should it Be Used?**

Wireshark has many uses, including troubleshooting networks that have performance issues. Cybersecurity professionals often use Wireshark to trace connections, view the contents of suspect network transactions and identify bursts of network traffic. 

Wireshark is used by government agencies, educational institutions, corporations, small businesses and nonprofits alike to troubleshoot network issues. Additionally, Wireshark can be used as a learning tool.

Those new to information security can use Wireshark as a tool to understand network traffic analysis, how communication takes place when particular protocols are involved and where it goes wrong when certain issues occur.

# **What can't Wireshark do?**

Wireshark cannot

* Teach you how networks operate and the different protocols that are employed.

* It cannot grab traffic from other systems, the only traffic it can read is that between your local system and a remote host that your system is talking to.

* Wireshark has indications of malformed packets and applies color coding to questionable packets. However, it doesn't have actual alerts and is not meant to function like an IDS (Intrusion Detection System).

* Wireshark does not handle decryption.

* Wireshark cannot delineate between spoofed and real packets.


Material cited from [this article from CompTIA](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it).

*** 

This content is applicable to what we are learning in this class as it pertains to network analysis and using network analysis for digital forensics, which definitely will fall into a security analyst's wheelhouse.