What is a port?
a port is a virtual endpoint through which network services are made available to other devices on a network. 

What does a port scanner send to a port to check the current status?
a request to a specific port to check whether it is open or closed. The request can be a SYN packet, an ICMP echo request, or a UDP datagram depending on the type of port scanner being used.

When a port scanner sends a request to connect, what are the three possible responses? Describe them.
The three possible responses when a port scanner sends a request to connect are:
Open: If the port is open, the target device sends a response indicating that it is ready to receive data.
Closed: If the port is closed, the target device sends a response indicating that it received the request but the port is not accepting connections.
Filtered: If the port is filtered, the target device does not send any response or sends a response indicating that it is unreachable. This could mean that the port is being blocked by a firewall or a security device.


What is the difference between TCP and UDP?
TCP (Transmission Control Protocol) and UDP (User Datagram Protocol) are both transport layer protocols used in computer networking. The main differences between them are:
Use cases: TCP is commonly used for applications that require reliable data delivery such as file transfer, email, and web browsing. UDP is commonly used for applications that require low latency and fast data transmission such as online gaming, video streaming, and voice over IP (VoIP).


Telnet
Port number: 23
Description: Telnet is a protocol used to access remote systems over a network. It provides a terminal emulation connection that allows users to remotely access and control another computer.

SSH
Port number: 22
Description: SSH (Secure Shell) is a protocol used to access and control remote systems securely. It provides encrypted communication between the client and the server, ensuring data privacy and authentication.

DNS
Port number: 53
Description: DNS (Domain Name System) is a protocol used to translate domain names into IP addresses. It is responsible for resolving the domain name of a website into its corresponding IP address.

SMTP
Port number: 25
Description: SMTP (Simple Mail Transfer Protocol) is a protocol used for sending email messages between servers. It is responsible for sending and receiving emails over the internet.

HTTP
Port number: 80
Description: HTTP (Hypertext Transfer Protocol) is a protocol used for transmitting web pages over the internet. It is responsible for the exchange of information between a web server and a client.

HTTPS
Port number: 443
Description: HTTPS (Hypertext Transfer Protocol Secure) is a secure version of HTTP that uses SSL/TLS encryption to secure communication between a web server and a client. It is commonly used for e-commerce and online banking transactions.

RDP
Port number: 3389
Description: RDP (Remote Desktop Protocol) is a protocol used to connect and control remote computers. It provides a graphical interface for remote access and is commonly used for technical support and remote working.

Ping
Port number: Not applicable (uses ICMP protocol)
Description: Ping is a utility used to test the connectivity between two computers. It uses the ICMP (Internet Control Message Protocol) protocol and does not use a specific port number.

sources:https://www.varonis.com/blog/port-scanning-techniques & chatgrp

