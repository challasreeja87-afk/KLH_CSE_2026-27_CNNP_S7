# Skill-01: Encapsulation Builder

## 1. Aim

To analyze the overhead introduced by protocol headers and understand how encapsulation affects network efficiency.

## 2. Objectives

- Capture real network packets using Wireshark.
- Inspect Ethernet, IP, TCP and UDP headers.
- Understand how protocol headers are added during data transmission.
- Calculate packet overhead and payload efficiency.

## 3. Tools Used

- Wireshark
- Web browser
- Windows Wi-Fi network interface

## 4. Procedure

1. Opened Wireshark and selected the active Wi-Fi interface.
2. Started packet capture.
3. Generated network traffic by visiting Google and other websites.
4. Stopped the capture after approximately 30 seconds of browsing.
5. Applied TCP and UDP display filters.
6. Inspected Ethernet, IP and transport-layer headers.
7. Recorded packet lengths and calculated overhead.
8. Saved the capture as `Skill1_Encapsulation_Analysis.pcapng`.

## 5. Display Filters Used

| Filter | Purpose |
|---|---|
| `tcp` | Displays TCP packets |
| `udp` | Displays UDP packets |
| `icmp` | Displays ICMP packets |
| `tcp.len > 0` | Displays TCP packets carrying data |
| `tcp && ip && tcp.len > 0` | Displays IPv4 TCP packets carrying data |
| `udp && ip` | Displays IPv4 UDP packets |

Note: No ICMP packets were observed in this capture.

## 6. TCP Packet Analysis

Selected Packet: 11246

| Field | Observed Value |
|---|---|
| Frame Length | 134 bytes |
| Ethernet Header Length | 14 bytes |
| IPv4 Header Length | 20 bytes |
| IPv4 Total Length | 120 bytes |
| TCP Header Length | 20 bytes |
| TCP Payload Length | 80 bytes |
| Source IP | 10.232.128.129 |
| Destination IP | 52.184.215.111 |
| Source Port | 55008 |
| Destination Port | 443 |

### TCP Length Calculation

IPv4 Total Length = IP Header + TCP Header + TCP Payload

= 20 + 20 + 80

= 120 bytes

Frame Length = Ethernet Header + IPv4 Total Length

= 14 + 120

= 134 bytes

Total observed overhead = 14 + 20 + 20 = 54 bytes.

## 7. UDP Packet Analysis

Selected Packet: 11684

| Field | Observed Value |
|---|---|
| Frame Length | 80 bytes |
| Ethernet Header Length | 14 bytes |
| IPv4 Header Length | 20 bytes |
| IPv4 Total Length | 66 bytes |
| UDP Header Length | 8 bytes |
| UDP Payload Length | 38 bytes |
| UDP Length | 46 bytes |
| Source IP | 10.232.128.129 |
| Destination IP | 10.232.128.19 |
| Source Port | 54321 |
| Destination Port | 57950 |

### UDP Length Calculation

UDP Length = UDP Header + UDP Payload

= 8 + 38

= 46 bytes

IPv4 Total Length = IP Header + UDP Length

= 20 + 46

= 66 bytes

Frame Length = Ethernet Header + IPv4 Total Length

= 14 + 66

= 80 bytes

Total observed overhead = 14 + 20 + 8 = 42 bytes.

## 8. Observation Table

| Observation | TCP Packet | UDP Packet |
|---|---:|---:|
| Frame Length | 134 bytes | 80 bytes |
| Ethernet Header Length | 14 bytes | 14 bytes |
| IP Header Length | 20 bytes | 20 bytes |
| Transport Header Length | 20 bytes | 8 bytes |
| IP Total Length | 120 bytes | 66 bytes |
| Payload Length | 80 bytes | 38 bytes |
| Total Header Overhead | 54 bytes | 42 bytes |

Note: The Ethernet FCS was not included in the captured frame lengths.

## 9. Header Overhead and Efficiency

### Theoretical Example from the Practical

Given:

- Ethernet Header = 14 bytes
- IPv4 Header = 20 bytes
- TCP Header = 20 bytes
- Application Data = 1500 bytes
- FCS = 4 bytes (if included)

Total Size = 14 + 20 + 20 + 1500 + 4

= 1558 bytes

Total Overhead = 14 + 20 + 20 + 4

= 58 bytes

Payload Efficiency = (Application Data / Total Size) × 100

= (1500 / 1558) × 100

= 96.28%

### Efficiency of Selected Captured Packets

TCP Payload Efficiency = (80 / 134) × 100 = 59.70%

UDP Payload Efficiency = (38 / 80) × 100 = 47.50%

These values use the captured frame length and exclude any unobserved FCS.

## 10. Additional Observation: IPv6 TCP

Packet 18 was also inspected.

| Field | Observed Value |
|---|---|
| Frame Length | 103 bytes |
| Ethernet Header | 14 bytes |
| IPv6 Header | 40 bytes |
| IPv6 Payload Length | 49 bytes |
| TCP Header | 20 bytes |
| TCP Payload | 29 bytes |

This packet demonstrates encapsulation using IPv6 instead of IPv4.

## 11. Viva Questions and Answers

### 1. What is encapsulation?

Encapsulation is the process of adding protocol headers (and sometimes trailers) to data as it moves through the network layers.

### 2. What is the purpose of the Ethernet header?

The Ethernet header contains source and destination MAC addresses and the EtherType field. It helps deliver frames across a local network.

### 3. What information is stored in the IP header?

The IP header contains source and destination IP addresses, version, header length, packet length, TTL or hop limit, and protocol information.

### 4. What is the difference between TCP and UDP headers?

TCP has a minimum header size of 20 bytes and provides reliable, connection-oriented communication. UDP has an 8-byte header and provides connectionless communication without guaranteed delivery.

### 5. Why does each protocol add a header?

Each protocol adds control information required for addressing, routing, delivery, error checking and communication between devices.

### 6. What is packet overhead?

Packet overhead is the additional data added by protocol headers and trailers apart from the actual application data.

### 7. How does header overhead affect network efficiency?

More header overhead means a larger portion of transmitted data is used for protocol information rather than application data. This reduces payload efficiency.

## 12. Result

Successfully captured and analyzed TCP and UDP packets using Wireshark. Inspected Ethernet, IPv4, IPv6, TCP and UDP headers, recorded packet lengths, calculated overhead and compared payload efficiency.

## 13. Project Files

- `captures/Skill1_Encapsulation_Analysis.pcapng` - Saved Wireshark capture.
- `screenshots/` - Screenshots of TCP, UDP and packet header analysis.
