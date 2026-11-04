# ICMP (Internet Control Message Protocol)
ICMP is a network-layer protocol used to send error messages and diagnostic information between network devices. It helps administrators check network connectivity and identify communication problems.

## Common Uses of ICMP
1. Ping: Checks whether a destination device or server is reachable and measures the response time.
2. Traceroute: Identifies the network path that packets follow to reach a destination.
3. Error Reporting: Reports network problems such as Destination Unreachable and Time Exceeded.

 ### ICMP Type and Code
Unlike TCP and UDP, ICMP does not use port numbers. Instead, it uses Type and Code to identify different messages.
- Type: Defines the category of the ICMP message.
- Code: Provides additional details about that message.
#### Example:
- Type 8 – Echo Request (Ping request).
- Type 0 – Echo Reply (Ping response).
- Type 3 – Destination Unreachable.
- Type 11 – Time Exceeded.