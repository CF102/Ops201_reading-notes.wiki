[What is an SMB Port? A Detailed Description of Ports 445 + 139](https://www.upguard.com/blog/smb-port)
### **Key takeaways:**

The **Server Message Block Protocol** (SMB Protocol) is a client-server communication protocol used for sharing access to files, printers, serial ports, and data on a network. It can also carry transaction protocols for authenticated inter-process communication.
In short, _the SMB protocol is a way for computers to talk to each other.
### How Does the SMB Protocol Work?
* SMB works through a **client-server approach**, where a client makes specific requests and the server responds accordingly. This is known as a _response-request protocol_. This protocol facilitates file shares between networked computers.
* Once connected, it enables users or applications to make requests to a file server and access resources like printer sharing, mail slots, and named pipes on the remote server. This means a user of the application can open, read, move, create, and update files on the remote server.
### Brief SMP Port development history
* SMB was originally designed at IBM in 1983 with the aim of turning DOS INT 21h local file access into a networked file system and was originally designed to run on top of NetBIOS over TCP/IP (NBT) using IP port 139 and UDP ports 137 and 138
* Software applications that run on a NetBIOS session service locate and identify each other via their NetBIOS names over TCP port 139
* In 1996, Microsoft launched an initiative to rename SMB to Common Internet File System (CIFS) and added more features, including support for symbolic links, hard links, larger file sizes, and an initial attempt to support direct connections over TCP port 445 without requiring NetBIOS as a transport
* By Microsoft Windows 2000, Microsoft had changed SMB to operate over port 445
* SMB 2.0, improved the protocol's efficiency by reducing its hundreds of commands and subcommand down to 19. Microsoft continues to invest in improving SMB performance and security. SMB 3.0 which was introduced with Windows 8 and Windows Server 2012 brought several significant changes that added functionality and improved SMB2 performance, notably in virtualized data centers
### SMB Protocol Dialects
The SMB protocol was created in the 1980s by IBM and has spawned multiple dialects designed to meet evolving network requirements.
* SMB 1.0 (1984); Samba (1992); CIFS (1996); NQ (1998); Netsmb (2004); SMB 2.0 (2006); Tuxera SMB (2009); Likewise (2009); SMB 2.1 (2010); SMB 3.0 (2012); MoSMB (2012); SMB 3.02 (2014); SMB 3.1.1 (2015) 
### Ports 139 and 445
* SMB is a network file sharing protocol that requires an open port on a computer or server to communicate with other systems. SMB ports are generally port numbers 139 and  445.
* Port 139 is used by SMB dialects that communicate over NetBIOS. It's a transport layer protocol designed to use in Windows operating systems over a network.
* Port 445 is used by newer versions of SMB (after Windows 2000) on top of a TCP stack, allowing SMB to communicate over the Internet. This also means you can use IP addresses in order to use SMB like file sharing.
### Are Open Ports Dangerous?
Open ports are necessary to communicate across the Internet. However, an open port can become a security risk when the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules
* While port 139 and 445 aren't inherently dangerous, there are known issues with exposing these ports to the Internet. You can check if a port is open by using the **netstat** command
* Early versions of the SMB protocol were exploited during the WannaCry ransomware attack through a zero-day exploit called EternalBlue
* An infected computer will search its Windows network for devices accepting traffic on TCP ports 135-139 or 445 indicating the system is configured to run SMB
### How to Keep Ports 139 and 445 Secure
* Avoid Exposing SMB Ports 135-139 and 445
* ‍Keep your systems up-to-date to avoid exploits of known vulnerabilities
* No Single Point of Failure - ransomware, malware, hardware failure, database error, or something else. data should be backed up, at least in one other secure location ‍
 open port on a computer or server to communicate with other systems
* ‍Most solutions will include a blacklist of known attacker IP addresses
* Use a Virtual Private Network (VPN) to encrypt and protect network traffic
* Implement Virtual Local Area Networks (VLANs) to isolate internal network traffic
* Use MAC Address Filtering to prevent unknown systems from accessing your network

NEW VOCABULARY:
1. _Server Message Block Protocol_ (SMB Protocol) - a client-server communication protocol
2. _Protocol dialects_
3. _Open port_ on a computer or server is necessary to communicate with other systems
4. _Wormable ports_, like the one that the SMB protocol uses, are the most dangerous open ports but they are open by default in some operating systems
### Why this topic matters and how it relates to what we are studying this week?
Computers, computer networks, and servers need to communicate to share information; open ports and SMB Protocol exist to enable this communication; open ports can be security risk when the service listening to the port is misconfigured, unpatched, vulnerable to exploits, or has poor network security rules. 

### Article sources from:
From UpGuard---[What is an SMB Port? A Detailed Description of Ports 445 + 139](https://www.upguard.com/blog/smb-port)





