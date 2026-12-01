# Investigation 001: Network Traffic Analysis & Baseline Assessment

**Tools:** Wireshark, Npcap  
**Operating System:** Windows 10  
**Network Interface:** Ethernet 3  
**Protocols Analyzed:** DNS, TCP, TLS 1.3, mDNS  
**Project Type:** Network Traffic Analysis  
**Status:** Completed

---

## 1. Project Overview

The objective of this investigation was to capture and analyze network traffic using Wireshark to understand normal network communication and identify the protocols responsible for device connectivity and service discovery.

A packet capture was conducted through the Ethernet network interface while accessing YouTube and generating normal browsing activity. The captured traffic was filtered and examined to investigate DNS resolution, TCP connection establishment, encrypted communication, and multicast DNS (mDNS) activity.

The investigation focused on understanding packet-level communication, identifying network endpoints, and distinguishing conventional DNS requests from local network discovery traffic.

## 2. Tools & Technologies

- **Wireshark:** Network protocol analyzer used to capture, filter, and inspect network packets.
- **Npcap:** Packet capture library used to collect network traffic on Windows.
- **Windows 10:** Operating system used to generate and analyze network traffic.
- **Ethernet:** Network interface used for packet capture.

## 3. Methodology

The investigation was conducted through the following steps:

1. Selected the active Ethernet 3 network interface in Wireshark.
2. Initiated a live packet capture while generating normal web browsing traffic.
3. Visited YouTube and played a video to generate network requests and connections.
4. Saved the packet capture in `.pcapng` format for further analysis.
5. Applied Wireshark display filters to isolate DNS, TCP, and mDNS traffic.
6. Inspected packet headers, source and destination addresses, port numbers, and protocol-specific fields.
7. Documented observations and captured screenshots as supporting evidence.

## 4. Investigation Findings

### Finding 1: DNS Resolution Analysis

**Display Filter:**
`dns.flags.response == 0 && dns`

DNS traffic was isolated using Wireshark display filters to examine domain name resolution requests.

During an earlier exploratory capture, a DNS query for `youtube.com` was observed with the local router (`LOCAL_ROUTER`) as its destination.

The analysis demonstrated how devices submit DNS queries to resolve domain names into IP addresses before establishing network connections.

**Observations:**
- DNS queries were successfully identified and isolated.
- Domain names could be inspected through packet details.
- The local router was observed acting as the destination for a DNS query.

**Conclusion:**

DNS analysis demonstrated the role of domain name resolution in network communication and provided insight into how local devices interact with DNS infrastructure.

### Finding 2: TCP Three-Way Handshake Analysis

**Display Filter:**
`ip.addr == EXTERNAL_SERVER && tcp.port == 443`

A TCP connection between the local computer and an external server was examined to verify the TCP three-way handshake.

**Observed Connection Details:**

| Field | Value |
|---|---|
| Source IP | LOCAL_HOST |
| Destination IP | EXTERNAL_SERVER |
| Destination Port | 443 |
| Protocol | TCP |
| Subsequent Encryption | TLS 1.3 |

**Handshake Verification:**

1. **SYN:** The local computer initiated a TCP connection request.
2. **SYN-ACK:** The remote endpoint acknowledged the connection request.
3. **ACK:** The local computer acknowledged the response, completing the handshake.

All three stages were observed in the packet capture.

Following the handshake, TLS 1.3 traffic was observed, including Client Hello and Server Hello messages, followed by encrypted application data.

**Conclusion:**

Successfully verified TCP connection establishment and observed subsequent TLS 1.3 communication. This demonstrated the relationship between TCP connection establishment and encrypted application communication.

### Finding 3: Multicast DNS (mDNS) Device Discovery

**Display Filter:**
`mdns`

Multicast DNS traffic was examined to understand how devices discover and advertise available services within a local network.

One captured packet revealed a Sony BRAVIA device advertising a Google Cast service through mDNS.

**Observed Packet Details:**

| Field | Value |
|---|---|
| Source IP | LOCAL_DEVICE_01 |
| Destination IP | EXTERNAL_SERVER |
| Protocol | mDNS |
| Transport | UDP |
| Destination Port | 5353 |
| Ethernet Vendor | Sony |
| Service | `_googlecast._tcp.local` |
| Device Identifier | SONY_DEVICE_01 |

**Technical Analysis:**

The packet contained a multicast DNS response advertising a Google Cast service.

The packet included a PTR record associating the Google Cast service with the advertised device name. The Ethernet vendor identification and hostname provided additional indicators that the device was a Sony BRAVIA television.

Additional packet observations revealed service advertisements associated with Google TV, Chromecast, Google Nest, and TiVo devices.

This demonstrated how devices use multicast DNS to advertise and discover services without relying exclusively on conventional unicast DNS queries.

**Conclusion:**

Successfully identified local network service discovery activity and correlated protocol information, MAC vendor identification, and advertised hostnames to recognize network devices.

No malicious activity was established from the observed traffic.

## 5. Key Technical Skills Demonstrated

Through this investigation, the following technical skills were practiced:

- Network packet capture and inspection using Wireshark.
- DNS query identification and domain resolution analysis.
- TCP/IP communication and three-way handshake verification.
- TLS 1.3 handshake and encrypted traffic identification.
- Multicast DNS analysis and local device discovery.
- Interpretation of source and destination IP addresses.
- Analysis of network ports, protocol fields, and packet headers.
- Use of Wireshark display filters to isolate specific network traffic.
- Technical documentation and evidence-based reporting.

## 6. Limitations

This investigation focused on establishing a baseline of normal network activity rather than conducting a penetration test or comprehensive security assessment.

The following limitations apply:

- The packet capture represents a limited observation period and does not reflect all network activity.
- Encrypted TLS application data could not be interpreted as plaintext application content.
- Device identification was based on observed network metadata, advertised hostnames, and Ethernet vendor information.
- Unfamiliar domains or network connections were not automatically classified as malicious.
- No confirmed security incidents or vulnerabilities were identified during this investigation.

## 7. Conclusion

This investigation provided hands-on experience with network traffic analysis and demonstrated how Wireshark can be used to examine communication between local devices and external servers.

By analyzing DNS requests, verifying TCP three-way handshakes, observing TLS 1.3 communication, and inspecting multicast DNS traffic, the investigation established a practical understanding of common network protocols and device communication patterns.

The findings demonstrated the importance of understanding normal network behavior before attempting to identify anomalous or potentially malicious activity.

These foundational skills are applicable to security operations, network monitoring, and entry-level security analyst responsibilities.

## 8. Supporting Evidence

The following screenshots document the packet analysis performed during the investigation:

| Evidence | Description |
|---|---|
| `01-dns-analysis.png` | DNS query and domain resolution analysis |
| `02-tcp-handshake.png` | TCP SYN, SYN-ACK, and ACK verification |
| `03-mdns-analysis.png` | Multicast DNS service discovery and device identification |

**Original Packet Capture:** `investigation-001-baseline.pcapng`

---

**Project:** Network Traffic Analysis & Security Investigation  
**Investigator:** Noah Lee  
**Status:** Completed