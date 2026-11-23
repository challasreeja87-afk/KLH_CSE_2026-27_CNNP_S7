# TCP Retransmission Analysis Using Three-Point Packet Capture

## 1. Objective
To capture and analyze TCP traffic at three different network points and study packet retransmissions, duplicate acknowledgements, and network behavior.

## 2. Tools Used
- Ubuntu (WSL)
- Linux Network Namespaces
- Netcat
- TShark
- Wireshark
- MTR
- Linux Traffic Control (tc netem)

## 3. Network Topology

| Device | IP Address |
|---|---|
| Host 1 | 10.0.1.1 |
| Router (Host 1 side) | 10.0.1.2 |
| Router (Host 2 side) | 10.0.2.1 |
| Host 2 | 10.0.2.2 |

A 20 ms delay and 1% packet loss were configured using `tc netem`.

## 4. Three-Point Packet Capture

Packet captures were performed at:

1. Host 1 – `cap1.pcap`
2. Router – `cap2.pcap`
3. Host 2 – `cap3.pcap`

The captures were combined into `TCP_Retransmission_Analysis.pcapng` for Wireshark analysis.

## 5. Screenshots

The `screenshots` folder contains:
- Host 1 packet capture
- Router packet capture
- Host 2 packet capture
- Merged Wireshark analysis

## 6. Analysis

The captured traffic was analyzed using Wireshark and TShark.

The analysis included:
- TCP retransmissions
- Duplicate ACKs
- TCP connection events
- TTL values
- Packet flow between hosts

## 7. Result

Successfully captured TCP packets at three network points, merged the captures, and analyzed TCP retransmissions and related network events using Wireshark.

