# UpGuard: What is an SMB Port + Ports 445 and 139 Explained 

SMB stands for _Server Message Block_ and is a Protocol created for facilitating client-server communication for the purpose of sharing access to files, printers, serial ports, and data across a network. SMB was designed by Barry Feigenbaum at IBM in 1983 as a way to create a networked version of DOS INT 21h, which was a means of invoking DOS API.  

SMB originally was designed to operate via TCP/IP Protocol on top of NetBIOS, using IP port 139, and UDP ports 137-138. Microsoft merged SMB with its LAN Manager product in the early 90s and added features to the protocol in Windows for Workgroups. 

In 1996 Microsoft launched an initiative to rename SMB to CIFS (Common Internet File System), in addition to adding more features and attempting to support direct connections over TCP port 445, the new initiative toward employing port 445 needed to be refined though, as at this point it was still largely experimental. 

By Windows 2000, Microsoft had changed SMB to operate over port 445, which it still uses to this day. SMB v2 improved on v1 by reducing it's hundreds of commands down to 19. SMB v3 came along in 2012 with improvements in security, backup, performance, and management. 

The most recent version of SMB is 3.1.1 (2015) - this version includes support for advanced encryption, preauthentication integrity, and cluster dialect fencing.
##### **All notes above paraphrased from [this article](https://www.upguard.com/blog/smb-port)**


***


This subject is extremely important as it pertains to vulnerabilities that any cybersecurity professional should be aware of.  

This article is very informative in that it seeks to explain what makes an open port dangerous, how to protect open ports, and why ports 135-139 and 445 should never be open to the internet (they are wormable).  Lastly, the article shares some tips for protecting these ports and your computer in general.

