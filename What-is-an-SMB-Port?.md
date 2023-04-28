[Article](https://www.upguard.com/blog/smb-port)

SMB Protocol stands for Server Message Block Protocol. It is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. 

SMB functions in a client-server fashion - the client makes specific requests and the server responds accordingly. This type of flow is called a response-request protocol. The protocol allows computers connected in a network to communicate and share files. 

Designed by Barry Feigenbaum at IBM in 1983. It was designed to run on top of NetBIOS over TCP/IP (NBT) via IP port 139 and UDP ports 137 & 138. Applications that are run on a NetBIOS session are identified by their NetBIOS names over TCP port 139. Microsoft merged the SMB protocol with their LAN manager product and continues to add features to the protocol in Windows for Workgroups.

In 1996, Microsoft decided to rename SMB to Common Internet File System (CIFS). They also added more features, such as support for symbolic links, hard links, larger file sizes, and attempted to support direct connections over TCP port 445 without the NetBIOS requirement. In 2000, Microsoft changed SMB to operate over 445, which it still does to this day.

Microsoft continues to invest into SMB performance and security.

# What are Ports 139 and 445?
SSMB requires to have an open port on a computer or server to communicate with other systems. Port 139 is used by SMB to communicate over NetBios. It is an application layer network protocol for device communication in Windows over a network. (Printers and serial ports communicate via 139).

After 2000, newer versions of Windows use Port 445. SMB communicates over the internet on Port 445 on top of a TCP stack. This allows computers to communicate using IP addresses for file sharing.

# Are Open Ports Dangerous?
A common misconception is that open ports are dangerous. Open ports are necessary parts to communicate over the Internet. Open ports only become dangerous if the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules. 
For example, wormable ports, which can carry and replicate malware, are open by default in some OS. Therefore, if malware is designed to infect using open ports, it is only a matter of time until the network is infected. 

# Safety Measures
Ports 135-139 and 445 are not safe to publicly expose.
Keeping the system up-to-date on security updates is also important to protect yourself.
Always backup your data in another location.
Use a firewall or endpoint protection to protect your network.
Use a VPN.
Implement Virtual Local Area Networks(VLANS) to isolate internal network traffic.
Use MAC address filtering to prevent unknown systems from accessing your network.