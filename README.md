# Wireshark Network Traffic Analysis & Baseline Assessment

## Overview
A hands-on network traffic analysis project using Wireshark to examine DNS queries, TCP connections, and multicast DNS (mDNS) activity on a local network.

The investigation focused on understanding normal network communication patterns, identifying local network services, and analyzing the TCP three-way handshake used to establish secure connections.

## Tools & Technologies
- Wireshark
- Npcap
- TCP/IP
- DNS
- mDNS
- TLS 1.3

## Investigation Objectives
- Examine DNS queries and identify domain resolution behavior.
- Analyze TCP connection establishment through SYN, SYN-ACK, and ACK packets.
- Investigate mDNS traffic and identify advertised local network services.
- Establish a basic understanding of normal network traffic patterns.

## Key Findings
- **DNS:** Observed DNS queries and examined how devices resolve domain names through a local DNS resolver.
- **TCP:** Identified a successful TCP three-way handshake involving an HTTPS connection over port 443.
- **mDNS:** Observed multicast DNS traffic over UDP port 5353 and identified Google Cast service advertisements.

## Screenshots
Sanitized Wireshark screenshots documenting the investigation are available in the `Screenshots/` directory.

## Project Report
See [`Reports/investigation-001.md`](Reports/investigation-001.md) for the methodology, detailed findings, and limitations.

## Skills Demonstrated
- Network traffic analysis
- Packet inspection with Wireshark
- TCP/IP fundamentals
- DNS and mDNS analysis
- TCP handshake analysis
- TLS traffic identification
- Technical documentation and evidence handling

## Limitations
This was a baseline observation of network traffic in a personal lab environment. No penetration testing, vulnerability exploitation, or malicious traffic simulation was performed.

