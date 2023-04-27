[Article](https://www.upguard.com/blog/smb-port)

SMB Protocol stands for Server Message Block Protocol. It is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. 

SMB functions in a client-server fashion - the client makes specific requests and the server responds accordingly. This type of flow is called a response-request protocol. The protocol allows computers connected in a network to communicate and share files. 

Designed by Barry Feigenbaum at IBM in 1983. It was designed to run on top of NetBIOS over TCP/IP (NBT) via IP port 139 and UDP ports 137 & 138. Applications that are run on a NetBIOS session are identified by their NetBIOS names over TCP port 139. Microsoft merged the SMB protocol with their LAN manager product and continues to add features to the protocol in Windows for Workgroups.

In 1996, Microsoft decided to rename SMB to Common Internet File System (CIFS). They also added more features, such as support for symbolic links, hard links, larger file sizes, and attempted to support direct connections over TCP port 445 without the NetBIOS requirement. In 2000, Microsoft changed SMB to operate over 445, which it still does to this day.

Microsoft continues to invest into SMB performance and security. 