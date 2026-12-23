# macOS Network Diagnostics Lab

**Author:** Tiffany Bednarczyk, MS  
**Date:** December 22, 2026  
**Environment:** macOS  
**Certification Alignment:** CompTIA Network+ (N10-009)

## Project Overview

This hands-on project demonstrates foundational networking
and troubleshooting skills using native macOS command-line
utilities. The objective was to evaluate network configuration,
local and external connectivity, DNS resolution, latency,
and routing behavior.

## Project Objectives

- Identify network interfaces and hardware addressing.
- Analyze IPv4 addressing and subnet configuration.
- Identify the default gateway.
- Evaluate connectivity using ICMP.
- Analyze DNS resolution.
- Examine network paths using traceroute.
- Document technical findings and troubleshooting observations.

## Tools and Commands

| Command | Purpose |
|---|---|
| networksetup -listallhardwareports | Identify network interfaces |
| ipconfig getifaddr en0 | Identify IPv4 address |
| ipconfig getoption en0 subnet_mask | Identify subnet mask |
| route -n get default | Identify default gateway |
| ping | Test connectivity and latency |
| nslookup | Analyze DNS resolution |
| traceroute | Examine network paths |

## Network Configuration

| Property | Result |
|---|---|
| Operating system | macOS |
| Network interface | en0 |
| Connection type | Wi-Fi |
| IPv4 address type | Private |
| Subnet mask | 255.255.255.0 |
| CIDR prefix | /24 |
| Usable subnet addresses | 254 |
| Maximum Transmission Unit | 1500 bytes |
| Default gateway | Identified |

## Network Topology

```mermaid
flowchart TD
    A[MacBook Pro - Wi-Fi en0] --> B[Local Network Gateway]
    B --> C[Upstream Network Infrastructure]
    C --> D[Public Internet]
    D --> E[Google Public DNS]
```

## Connectivity Testing

Four ICMP echo requests were sent to each destination.

| Destination | Average RTT | Packet Loss | Status |
|---|---:|---:|---|
| Local gateway | 16.978 ms | 0% | Passed |
| 8.8.8.8 | 41.448 ms | 0% | Passed |
| google.com | 40.050 ms | 0% | Passed |

All 12 ICMP echo requests received responses.

The initial request in each test exhibited higher latency
than subsequent requests. Potential explanations include
temporary network queuing, address resolution, or Wi-Fi
power-saving behavior. Further testing would be required
to identify the root cause.

## DNS Analysis

The DNS lookup successfully resolved google.com.

The configured DNS resolver was accessed using IPv6
on port 53 and returned an IPv4 address for the requested
domain.

## Routing Analysis

Traceroute successfully reached 8.8.8.8 at hop 11.

Some intermediate hops returned multiple router addresses,
suggesting possible alternate paths or load balancing.

Several intermediate probes did not receive replies.
These responses do not establish end-to-end packet loss,
as the intended destination remained reachable.

## OSI Model Alignment

| OSI Layer | Concepts Demonstrated |
|---|---|
| Layer 1 - Physical | Network interfaces and connectivity |
| Layer 2 - Data Link | MAC addressing |
| Layer 3 - Network | IP addressing, subnetting, ICMP and routing |
| Layer 7 - Application | DNS resolution |

## Key Findings

- Local gateway connectivity was successful.
- External network connectivity was successful.
- No packet loss was observed in the limited ping tests.
- DNS name resolution was functioning.
- Traceroute successfully reached the external destination.
- Initial latency spikes were observed and documented.

## Security and Privacy Considerations

Testing was performed on a personally authorized network.

MAC addresses, specific private IP addresses, DNS resolver
addresses, device identifiers, and intermediate routing
addresses have been omitted to minimize unnecessary exposure
of network infrastructure.

## Skills Demonstrated

- Network troubleshooting
- IPv4 addressing and subnetting
- ICMP analysis
- DNS resolution
- Routing analysis
- macOS command-line utilities
- Technical documentation
- Network security awareness

## Conclusion

This project strengthened my practical understanding
of networking fundamentals and their relationship to
cybersecurity. By performing and documenting network
diagnostics, I applied concepts relevant to CompTIA
Network+ preparation and cybersecurity operations.
