# Network Traffic Analysis

A practical investigation into how network protocols operate using Wireshark and Windows networking utilities. This project examines real network traffic to understand address resolution, connectivity, domain name resolution and TCP connection establishment.

## Table of Contents

- [Overview](#overview)
- [Objectives](#objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Network Environment](#network-environment)
- [Network Topology](#network-topology)
- [Protocol Analysis](#protocol-analysis)
- [Key Findings](#key-findings)
- [Repository Structure](#repository-structure)
- [Project Report](#project-report)
- [Skills Demonstrated](#skills-demonstrated)
- [Privacy and Ethics](#privacy-and-ethics)

## Overview

As part of my networking and cybersecurity learning journey, I conducted a series of packet capture experiments on my home network.

The project focuses on understanding how different networking protocols interact across multiple layers of the TCP/IP model. Each experiment involved generating network traffic, capturing packets, inspecting protocol headers and interpreting the results.

The investigation covers four fundamental networking protocols.

| Protocol | Area of investigation |
|---|---|
| ARP | IPv4-to-MAC address resolution |
| ICMP | Network reachability and latency |
| DNS | Domain name resolution |
| TCP | Connection establishment and reliability |

## Objectives

- Understand how devices communicate within and across networks.
- Analyse network packets using Wireshark.
- Examine protocol headers and their individual fields.
- Understand the relationship between IP addresses, MAC addresses and port numbers.
- Investigate network latency and packet delivery.
- Develop systematic network troubleshooting skills.
- Document practical observations and technical findings.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Wireshark | Packet capture and protocol analysis |
| Windows Command Prompt | Traffic generation and network diagnostics |
| ipconfig | Network configuration analysis |
| arp | ARP cache inspection |
| ping | Connectivity and latency testing |
| nslookup | DNS record analysis |
| route print | IPv4 routing table inspection |
| curl | Generating HTTPS traffic |
| diagrams.net | Network topology documentation |

## Network Environment

| Parameter | Configuration |
|---|---|
| Operating System | Windows 11 |
| Network Interface | Wi-Fi |
| IPv4 Address | 192.168.100.107 |
| Subnet Mask | 255.255.255.0 |
| Network ID | 192.168.100.0/24 |
| Default Gateway | 192.168.100.1 |
| DHCP Server | 192.168.100.1 |
| Local DNS Server | 192.168.100.1 |
| External DNS Resolver | 8.8.8.8 |
| VirtualBox Interface | 192.168.56.1/24 |
| Hyper-V Interface | 172.18.0.1/20 |

## Network Topology

![Network Topology](Screenshots/Network-Configuration/Network-Topology.png)

The Windows laptop connects to the home router through Wi-Fi. The router provides DHCP, DNS forwarding and default gateway services.

VirtualBox and Hyper-V interfaces operate on separate virtual subnets.

[View network configuration screenshots](Screenshots/Network-Configuration/)

## Protocol Analysis

### 1. Address Resolution Protocol (ARP)

**Objective**

Investigate how a computer discovers the MAC address associated with an IPv4 address on the local network.

**Methodology**

- Inspected the existing ARP cache.
- Removed the cached gateway entry.
- Generated traffic towards the default gateway.
- Captured the ARP request and reply.
- Examined Ethernet and ARP header fields.

**Wireshark display filter**

```wireshark
arp
```

**Observations**

| Field | ARP Request | ARP Reply |
|---|---|---|
| Frame number | 175 | 176 |
| Opcode | 1 | 2 |
| Sender IP | 192.168.100.107 | 192.168.100.1 |
| Target IP | 192.168.100.1 | 192.168.100.107 |
| Transmission | Broadcast | Unicast |
| Frame length | 42 bytes | 42 bytes |

![ARP Traffic](Screenshots/ARP/ARP.png)

The experiment demonstrated how ARP resolves the next-hop MAC address and how cached mappings reduce repeated broadcast traffic.

[View ARP screenshots](Screenshots/ARP/)

---

### 2. Internet Control Message Protocol (ICMP)

**Objective**

Examine network reachability, round-trip time, packet size and Echo Request/Reply behaviour.

**Commands**

```cmd
ping -n 5 -l 128 192.168.100.1
ping -n 5 -l 128 8.8.8.8
```

**Wireshark display filter**

```wireshark
icmp
```

**Results**

| Parameter | Default Gateway | Google Public DNS |
|---|---:|---:|
| Packets sent | 5 | 5 |
| Packets received | 5 | 5 |
| Packet loss | 0% | 0% |
| Average RTT | 53.31 ms | 7.07 ms |

**Packet size breakdown**

| Component | Size |
|---|---:|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| ICMP header | 8 bytes |
| ICMP payload | 128 bytes |
| Total captured frame | 170 bytes |

![ICMP Traffic](Screenshots/ICMP/ICMP.png)

An interesting observation was that the default gateway recorded a higher average RTT than the external DNS resolver. A single response of approximately 254.56 ms significantly affected the gateway's average.

Temporary wireless contention or router processing delays could explain this behaviour. Further testing would be required to establish the exact cause.

[View ICMP screenshots](Screenshots/ICMP/)

---

### 3. Domain Name System (DNS)

**Objective**

Understand how DNS queries are generated, transmitted and matched with their corresponding responses.

**Commands**

```cmd
nslookup -type=A example.com 8.8.8.8
nslookup -type=AAAA example.com 8.8.8.8
nslookup -type=MX gmail.com 8.8.8.8
```

**Wireshark display filter**

```wireshark
dns
```

**DNS records investigated**

| Record | Domain | Purpose |
|---|---|---|
| A | example.com | IPv4 address resolution |
| AAAA | example.com | IPv6 address resolution |
| MX | gmail.com | Mail server identification |

**A record query analysis**

| Field | Query | Response |
|---|---|---|
| Frame number | 505 | 509 |
| Source port | 59676 | 53 |
| Destination port | 53 | 59676 |
| Transaction ID | 0x0002 | 0x0002 |
| Answer records | 0 | 2 |
| Transport protocol | UDP | UDP |

![DNS Traffic](Screenshots/DNS/DNS.png)

The capture demonstrated how DNS transaction identifiers, endpoint addresses, port numbers and question fields help associate responses with their original queries.

[View DNS screenshots](Screenshots/DNS/)

---

### 4. Transmission Control Protocol (TCP)

**Objective**

Analyse the TCP three-way handshake and understand how sequence and acknowledgement numbers establish a connection.

**Command**

```cmd
curl -I https://example.com
```

**Wireshark display filter**

```wireshark
frame.number >= 489 && frame.number <= 491
```

**TCP three-way handshake**

```text
Client                                      Server
Port 60511                                  Port 443
   |                                            |
   |------------ SYN, Seq=0 ------------------>|
   |                                            |
   |<------- SYN-ACK, Seq=0, Ack=1 ------------|
   |                                            |
   |------------ ACK, Seq=1, Ack=1 ----------->|
   |                                            |
   |          Connection established            |
```

**Captured handshake**

| Frame | Flags | Source Port | Destination Port | Seq | Ack |
|---|---|---:|---:|---:|---:|
| 489 | SYN | 60511 | 443 | 0 | — |
| 490 | SYN, ACK | 443 | 60511 | 0 | 1 |
| 491 | ACK | 60511 | 443 | 1 | 1 |

*Sequence and acknowledgement numbers are displayed using Wireshark's relative numbering.*

![TCP Three-Way Handshake](Screenshots/TCP/TCP-Handshake.png)

**Observations**

- The SYN flag consumes one sequence number.
- Source and destination ports reverse when the server responds.
- Both endpoints synchronise their initial sequence numbers.
- The SYN and SYN-ACK segments contain TCP options.
- The final ACK completes the normal three-way handshake once received by the server.
- Application data follows connection establishment in this capture.

[View TCP screenshots](Screenshots/TCP/)

## Protocol Comparison

| Protocol | TCP/IP Layer | Port Usage | Primary Function |
|---|---|---|---|
| ARP | Link | None | Address resolution |
| ICMP | Internet | None | Diagnostics and error reporting |
| DNS | Application | UDP/TCP 53 | Name resolution |
| TCP | Transport | Application-dependent | Reliable, ordered delivery |

## Troubleshooting Experience

During the initial ARP experiment, Wireshark displayed no relevant ARP packets despite successful communication with the gateway.

After inspecting the ARP cache, I discovered that the gateway's MAC address was already stored locally. The operating system could therefore transmit Ethernet frames without performing another ARP resolution.

Removing the cached gateway entry and generating fresh traffic produced the expected ARP exchange.

This experiment demonstrated the importance of considering existing network state when troubleshooting packet captures.

## Key Findings

- ARP caching reduces unnecessary broadcast traffic.
- Ethernet destination addresses depend on the next hop.
- ICMP identifiers and sequence numbers help match requests and replies.
- Individual latency spikes can significantly influence average RTT.
- DNS responses can be correlated with their original queries.
- TCP establishes communication through sequence number synchronisation.
- Packet captures provide valuable evidence for diagnosing network behaviour.

## Repository Structure

```text
Network-Traffic-Analysis/
│
├── Report/
│   └── Network_Traffic_Analysis_Github.pdf
│
├── Screenshots/
│   ├── Network-Configuration/
│   ├── ARP/
│   ├── ICMP/
│   ├── DNS/
│   └── TCP/
│
├── README.md
└── LICENSE
```

## Project Report

The complete technical report contains the experimental methodology, packet-level observations, network topology, protocol comparisons, troubleshooting experience and conclusions.

[View the complete project report (PDF)](Report/Network_Traffic_Analysis_Github.pdf)

## Skills Demonstrated

- Network traffic analysis
- Packet capture and inspection
- Wireshark display filtering
- TCP/IP networking fundamentals
- IPv4 addressing and subnetting
- Ethernet frame analysis
- ARP cache interpretation
- ICMP latency analysis
- DNS record interpretation
- TCP header analysis
- Network troubleshooting
- Technical documentation

## Privacy and Ethics

All experiments were conducted using my own computer and an authorised home network environment.

The published screenshots use anonymised device identifiers where appropriate. Selected private IPv4 addresses are retained to preserve the educational context of the network topology.

No vulnerability exploitation or unauthorised network testing was performed.

## Limitations

The experiments were conducted on a single home network over a limited observation period. The results represent the behaviour observed during those particular captures.

Additional experiments across different network environments would provide a broader understanding of protocol behaviour and performance.

## Future Improvements

- DHCP DORA packet analysis
- TCP retransmission and flow control analysis
- TLS handshake analysis
- IPv6 and NDP analysis
- Automated packet analysis using Python
- Virtual network traffic comparison

## Author

**Saif Ahamed**

Integrated B.Tech + M.Tech in Information Technology  
ABV-IIITM Gwalior

[GitHub Profile](https://github.com/Red-panda-0601)

## License

This project is distributed under the [MIT License](LICENSE).
