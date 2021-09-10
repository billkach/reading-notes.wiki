# **CIDR Block Notation Explained**



CIDR Notation is used to represent a CIDR "block", or range of IP addresses. When creating a network, the goal is efficiency.  You want to make sure there are enough IP addresses, but not too many so that the block becomes overly large and wasteful.

IPv4 addresses are represented as four 8-bit "octets" separated by dots. (ex. 127.0.0.1 [localhost]) In the decimal system, an 8-bit number has a range of 0-255. 

All four octets, with each octet being a total of 8 bits, give us a grand total of 32 bits.  This means we have a range between 0.0.0.0/255.255.255.255. In CIDR notation, this would be represented as 0.0.0.0/0  The final digit after the forward slash tells us how many bits make up the mask.

For example, what does a CIDR block like 10.0.0.0/16 tell us? It tells us that half of the available bits (32) are in use.  This could also be represented as 10.0.255.255.  In the latter example, the first two octets are _masked_ and therefore do not change. This particular example of a CIDR block then is telling us that there are a range of 65,536 IP addresses to potentially choose from. (2^16)

If we want a smaller range, we could add more bits to the _mask_ by increasing the number after the forward slash. Take 10.0.0.0/17 (2^15) which gives us 32,768 available IP addresses, or 10.0.0.0/20 (2^12) which gives us 4,096 potential addresses to choose from.

So, the higher the number, the smaller the range.  You can experiment with this further at [this awesome website which has a CIDR calculator](http://www.subnet-calculator.com/cidr.php).  

***
***

# **Network Segmentation and Why It Matters**

