# **VirtualBox Network Settings: Complete Guide**

***

Networking is inseparably part of modern business.  Without networks to exchange data over, computers wouldn't hold nearly as much value in the modern world as they do presently.  Hardware virtualization is all about exploring how we can use virtual machines in nearly every instance where a physical computer could be used.  Because networking is such an indispensable part of modern business, for virtual machines to retain their usefulness in the digital space, they must be able to connect to physical and virtual networks with their virtual adapters. In VirtualBox, virtual machines can be connected to different networks. The modes provided by VirtualBox are as follows;

* Not Attached
* NAT
* NAT Network
* Bridged Adapter
* Internal Network
* Host-Only Network
* Generic Driver

 ### **How do Virtual Network Adapters Work?**
> A VM in VirtualBox is capable of using up to eight virtual network adapters, referred to as a Network Interface Controller (NIC). Four virtual network adapters can be configured in the VirtualBox GUI for a VM by clicking "Settings" and going to the "Network" section of the settings window. If you were to navigate there, you'd see 4 adapter tabs, the first one is always enabled by default once a VM has been created.  There's a checkbox to enable or disable the adapter called "Enable Network Adapter". There is also a nested menu under "Advanced" that can be opened by clicking the arrow to the left of it. In the "Advanced" settings, you will be able to select the various types of virtual network adapters available in VirtualBox.  They are as follows;

> **AMD PCnet-PCI II (Am79C970A).** This network adapter is based on AMD chip and can be used in many situations. As for Windows guests, this network adapter can be used for older Windows versions (such as Windows 2000) because newer Windows versions such as Windows 7, 8 and 10 do not contain a built-in driver for this adapter. Originally, the Am79C970A PCI device contained a single chip 10-Mbit controller and the DMA engine was integrated. This network adapter also supports AMD’s Magic Packet technology for remote wake-up.

> **AMD PCnet-FAST III (Am79C973).** This virtualized network adapter is supported by almost all guest operating systems that can run on VirtualBox. GRUB (the boot loader) can use this adapter for network boot. Similarly to the previous network adapter, this one is based AMD chip.

> **Intel PRO/1000 MT Desktop (82540EM).** This adapter works perfectly with Windows Vista and newer Windows versions. The most of Linux distributions support this adapter as well.

> **Intel PRO/1000 T Server (82543GC).** Windows XP recognizes this adapter without installing additional drivers.

> **Intel PRO/1000 MT Server (82545EM).** This adapter model is useful to import OVF templates from other platforms and can facilitate import process.
> Paravirtualized Network Adapter (virtio-net) is a special case. Instead of virtualizing networking hardware that is supported by most operating systems, a guest operating system must provide a special software interface for virtualized environments. This approach allows you to avoid the complexity of networking hardware emulating and, as a result, can improve network performance.

Cited from [Nakivo](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)


