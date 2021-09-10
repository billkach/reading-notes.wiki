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


### **What Is Network Segmentation?**

Network segmentation is a discipline and a framework that can be applied at data centers, on prem at an organizational facility, or even in the cloud virtually.  In practice, it is the process of separating a network, or network zones, with devices like bridges, switches, and routers. Some of the benefits of network segmentation include:

* Limiting access privileges
* Protecting the network from cyberattack
* Boosting network performance
* Damage control and limitation in case of an incident via the smaller attack surface
* Improved access control for external and internal network security
* Reducing scope of compliance requirements related auditing
* Better analytics around network monitoring, network access and network devices
* Endpoint device protection, especially important with IoT devices


### **Why Is Network Segmentation Important?**

Systems and services need to be isolated from one another to prevent a small breach from becoming a massive incident that leads to a data breach. Firewalls have to do far too much these days: from real-time learning behavioral analytics all the way down to allowing necessary cookies for user experience. Firewalls are very strict and follow established firewall rules, but they don’t do everything to protect your digital assets. What happens when a threat actor penetrates the firewall via a phishing attempt, for example?

If an organization practices proper network segmentation and is hacked via IoT, the threat actor will find another obstacle. The threat actor will have to work their way backward and attempt to find other access points to the systems and data they are attempting to compromise. At this point, most attackers are going to give up and look for an easier target.


### **Types of Network Segmentation**

Here are some examples of network zones that any organization should consider establishing:

**Users:** Users are a network in and of themselves. Make sure you have correct access control on your users in your active directory. Who needs the least privilege on your network? Privilege levels should be based on the user’s role in switching administration. How many admins have full access rights? Make sure you have less than a handful. Access control lists are typically already a part of your active directory server. The idea here is you are extending that practice to more components of your network.

**Screened Subnet:** This includes the subnetworks that expose externally facing systems – where the handshakes take place on your network. For example, it may include public-facing websites or other resources accessible via the internet. You want to separate things that the public can access from your local area network (LAN) and internal data that needs to be protected.

**Guest Network:** Guest Wi-Fi should be separate from the corporate Wi-Fi. This may seem like a no brainer, but I find a lot of smaller businesses never bother to set it up. Even residential routers include this feature – you can easily set up a guest Wi-Fi in your home!

**IT Workstations:** This is the dev network zone for IT. It’s where your IT staff does non-administrative work, and it should be segmented for testing. I would also recommend giving IT a dedicated internet circuit for testing. 

**Servers by Department:** Create a public drive and a private drive, and then segment access on the private drives to those within each team or department. This can limit the crawl of malware.

**VoIP/Communications:** Placing communications systems on their own network zone boosts performance and enhances quality. SaaS based attacks are also become more ubiquitous.

**Traditional Physical Security:** Cameras, ID card scanners, etc.

**Customer Databases:** Due to compliance requirements, customer databases need to be secured more intently than, for instance, your print server. PCI-DSS, HIPAA, HiTRUST, FINRA, GDPR and other pieces of data legislation will determine the level of segmentation and cybersecurity that would be best practice in terms of implementation.

Configure your intrusion detection and intrusion prevention system (IDS/IPS) tools to monitor your internal segmented network zones, just as you would set them to monitor your public-facing networks. Make sure to review your logs or work with an IT partner to increase visibility.

### **Who Needs Network Segmentation?**

Everyone running internal systems, whether physical or virtualized, to meet business needs network security. The more complicated the architecture, the more important the need for segmentation. 

If you’re running a flat network to simplify the number of switches, you’re going to be an ideal target for a threat actor. While a flat network may save you time and money in the initial setup, you are leaving yourself open to being burned on the back end. That type of easy, lateral movement across the entire network will allow the bad guys to get wherever they want to go with little to no resistance.

Each customer will require a different level of segmentation.

There is no substitute for network segmentation. Micro-segmentation requires some time to initially set up, but the benefits highly outweigh the upfront time cost.



*** 

This content pertains to what we are studying in class because masking allows us to employ subnets and routers more efficiently. This reduces bandwidth and saves time/money, and network segmentation is a discipline that allows an organization to benefit in the form of time/money from a more secure and stable network. 