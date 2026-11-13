# Telnet vs Ping

Telnet and Ping are network troubleshooting commands used to check connectivity between two devices. However, they work differently and are used for different purposes.

1. Ping

Ping is a network command used to check whether another device or server is reachable over an IP network.

It uses the ICMP (Internet Control Message Protocol).

It sends an ICMP Echo Request to the destination.

If the destination is reachable and allows ICMP traffic, it sends back an ICMP Echo Reply.

It helps identify network connectivity and response time.

Example:

`ping 192.168.1.10`

This command checks whether the device with IP address 192.168.1.10 is reachable.

2. Telnet

Telnet is a network protocol and command-line tool used to check whether a specific port on a remote server is accessible.

It uses the TCP (Transmission Control Protocol).

It checks whether a TCP connection can be established with a specific port.

It helps identify whether a particular service or application is accessible.

It is commonly used to troubleshoot port connectivity.

Example:

`telnet 192.168.1.10 80`

This command checks whether port 80 is accessible on the device with IP address 192.168.1.10.