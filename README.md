# Network Traffic Analysis

I built this project while learning computer networking to get a better understanding of what actually happens when my laptop communicates with other devices over a network.

Using Wireshark and a few Windows networking commands, I captured and analysed traffic from my home network. I focused on four protocols that I had previously studied in theory — ARP, ICMP, DNS and TCP.

[Read the full project report](Report/Network_Traffic_Analysis_Github.pdf)

## Tools Used

- Wireshark
- Windows Command Prompt
- diagrams.net

## Network Setup

The experiments were performed on my Windows laptop connected to a home Wi-Fi network. I also had VirtualBox and Hyper-V network adapters configured, although the captures were taken on the active Wi-Fi interface.

![Network Topology](Screenshots/Network-Configuration/Network-Topology.png)

| Configuration | Value |
|---|---|
| IPv4 Address | 192.168.100.107 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 192.168.100.1 |
| DHCP Server | 192.168.100.1 |
| DNS Server | 192.168.100.1 |

[Network configuration screenshots](Screenshots/Network-Configuration/)

## Experiments

### 1. ARP — Address Resolution Protocol

I started by investigating how my laptop finds the MAC address of the default gateway.

Initially, I couldn't see any relevant ARP packets in Wireshark, even though I was generating traffic. After checking the ARP cache using `arp -a`, I realised that my laptop already had the gateway's MAC address stored.

I cleared the gateway's ARP entry and repeated the experiment. This time, I was able to capture both the broadcast request and the unicast reply.

![ARP Capture](Screenshots/ARP/ARP.png)

This was one of the more useful parts of the project because it helped me understand how existing cache entries affect packet captures.

[View ARP screenshots](Screenshots/ARP/)

### 2. ICMP — Internet Control Message Protocol

I used ping to compare the response times of my default gateway and Google's public DNS server.

```cmd
ping -n 5 -l 128 192.168.100.1
ping -n 5 -l 128 8.8.8.8
```

![ICMP Capture](Screenshots/ICMP/ICMP.png)

| Destination | Average RTT | Packet Loss |
|---|---:|---:|
| 192.168.100.1 | 53.31 ms | 0% |
| 8.8.8.8 | 7.07 ms | 0% |

I expected my router to respond faster than an external server. Surprisingly, the average response time was higher for the router.

Looking at the individual packets, I found that a single response took approximately 254.56 ms, which significantly increased the average. The capture alone wasn't enough to determine the exact cause of the delay.

I also examined how a 128-byte payload resulted in a 170-byte captured Ethernet frame.

| Component | Size |
|---|---:|
| Ethernet header | 14 bytes |
| IPv4 header | 20 bytes |
| ICMP header | 8 bytes |
| Payload | 128 bytes |
| **Total** | **170 bytes** |

[View ICMP screenshots](Screenshots/ICMP/)

### 3. DNS — Domain Name System

For this experiment, I used `nslookup` to retrieve different types of DNS records and examined the corresponding queries and responses in Wireshark.

```cmd
nslookup -type=A example.com 8.8.8.8
nslookup -type=AAAA example.com 8.8.8.8
nslookup -type=MX gmail.com 8.8.8.8
```

![DNS Capture](Screenshots/DNS/DNS.png)

I examined three types of records.

- **A** — IPv4 addresses
- **AAAA** — IPv6 addresses
- **MX** — Mail exchange servers

While analysing the A record lookup, I observed the following exchange.

| Field | Query | Response |
|---|---|---|
| Frame | 505 | 509 |
| Source port | 59676 | 53 |
| Destination port | 53 | 59676 |
| Transaction ID | 0x0002 | 0x0002 |

The transaction ID remained the same while the source and destination ports reversed. This helped me understand how a DNS client matches an incoming response with its original query.

[View DNS screenshots](Screenshots/DNS/)

### 4. TCP — Transmission Control Protocol

I generated HTTPS traffic using `curl` and isolated the three packets involved in establishing a TCP connection.

![TCP Handshake](Screenshots/TCP/TCP-Handshake.png)

| Frame | Flags | Source Port | Destination Port | Seq | Ack |
|---|---|---:|---:|---:|---:|
| 489 | SYN | 60511 | 443 | 0 | — |
| 490 | SYN, ACK | 443 | 60511 | 0 | 1 |
| 491 | ACK | 60511 | 443 | 1 | 1 |

Wireshark's relative sequence numbers are used in the table above.

I traced the sequence and acknowledgement numbers across all three packets. I could see how the SYN flag consumed one sequence number even though the segment carried no application data.

I also compared the TCP header lengths and examined the options negotiated during connection establishment.

[View TCP screenshots](Screenshots/TCP/)

## What I Learned

Before working on this project, I was familiar with these protocols individually. Capturing the traffic helped me understand how they operate in an actual network environment.

Some of my main takeaways were:

- How the routing table and ARP cache work together.
- Why an ARP request may be missing from a packet capture.
- How protocol headers contribute to the overall packet size.
- How a single latency spike can affect average response times.
- How DNS queries and responses are matched.
- How TCP sequence and acknowledgement numbers change during a handshake.

I also became more comfortable navigating Wireshark, applying display filters and interpreting individual packet fields.

## Repository Structure

```text
Network-Traffic-Analysis/
├── Report/
├── Screenshots/
│   ├── ARP/
│   ├── ICMP/
│   ├── DNS/
│   ├── TCP/
│   └── Network-Configuration/
├── LICENSE
└── README.md
```

## Privacy

All experiments were performed on my own laptop using my home network. Device identifiers have been anonymised in the published screenshots and report.

The original packet captures are intended to remain private, as they may contain unrelated network traffic and device-specific information.

## Author

**Saif Ahamed**  
Integrated B.Tech + M.Tech in Information Technology  
ABV-IIITM Gwalior

[GitHub](https://github.com/Red-panda-0601)
