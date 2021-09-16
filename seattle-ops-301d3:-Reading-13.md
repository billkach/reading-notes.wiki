# **How to capture network traffic? SPAN vs TAP**

### **Port Mirroring**

Also known as SPAN or roving analysis, port mirroring is a method for monitoring network traffic by forwarding a copy of incoming and/or outgoing packets from one or several ports or VLAN of a switch to another port where a monitoring device is connected. This method can be managed both locally and remotely. 

Port mirroring is the most commonly used solution for capturing traffic because it is inexpensive, flexible in terms of how much traffic can be captured at once, and remotely configurable.

Some of the drawbacks of port mirroring include:

* It can consume significant CPU resources while active
* There is a risk of not receiving some packets (such as media errors)
* In the case of traffic congestion at the switch level, port mirroring is likely to drop some traffic (because the SPAN process does not have priority)
* In some cases, a better solution for long-term monitoring may be a passive TAP or an Ethernet repeater (”hub”) 
* Not adequate for fully utilized full-duplex links (packets may be dropped)
* Filters out physical errors
* Impact on the switch’s CPU
* Can alter the timing of the frame (with an impact on response time analysis)
* SPAN has a lesser priority than port to port data transfer

Some of the advantages of port mirroring include:

* Low cost (this feature is embedded in most switches)
* Can be configured remotely through IP or Console port
* The only way to capture intra-switch traffic
* A good way to capture traffic on several ports at once


### **Network TAP**
A network TAP (Terminal Access Point) is a hardware device that can passively capture traffic on a network. It is commonly used to monitor the traffic between two points in the network. If the network between these two points consists of a physical cable, a network TAP may be the best way to capture traffic.

The network TAP has at least three ports: an A port, a B port, and a monitor port. To place a tap between points A and B, the network cable between point A and point B is replaced with a pair of cables, one going to the TAP’s A port, the other one going to the TAP’s B port. The TAP passes all traffic between the two network points, so they are still connected to each other. The TAP also copies the traffic to its monitor port, thus enabling an analysis device to listen.


Some of the drawbacks of TAP include:

* The device may require two listening interfaces on the analysis device
* Costly
* No visibility on intra-switch traffic
* Not appropriate for the observation of a narrow traffic range

Some of the benefits of TAP include: 

* No risk of dropped packets
* Monitoring of all packets (including hardware errors (MAC & media))
* Provides full visibility, including congestion situations

Content cited from [Accedian.com](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

***

This content is relevant to the materials we are studying in class because it touches on how we can monitor a network and develop a network profile, which will enable us to spot anomalies and threats much more quickly and effectively.  It also highlights techniques that attackers employ which reinforces the need to secure our network.