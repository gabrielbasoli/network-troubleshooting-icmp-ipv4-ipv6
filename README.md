
# Network Troubleshooting — ICMP, IPv4 & IPv6

## Project Overview

This project demonstrates network troubleshooting in a simulated enterprise environment using Cisco Packet Tracer.

The objective was to identify, diagnose and resolve network connectivity issues affecting IPv4 and IPv6 hosts through ICMP testing, route tracing and Cisco IOS configuration analysis.

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- IPv4 and IPv6
- ICMP and ICMPv6
- Ping and Traceroute
- EIGRP
- Network Troubleshooting

## Network Topology

The simulated enterprise network consists of:

- 3 routers
- 4 switches
- 6 end-user devices
- 2 servers
- IPv4 and IPv6 network segments

## Troubleshooting Methodology

1. Identify affected devices.
2. Inspect IP addressing and default gateway configurations.
3. Test local and remote connectivity using ICMP.
4. Trace packet paths to investigate connectivity failures.
5. Analyze router interfaces and routing tables.
6. Identify and correct configuration errors.
7. Validate connectivity after remediation.

## Issues Identified and Resolved

### Issue 01 — Incorrect IPv4 Default Gateway

**Affected device:** PC-4

**Problem:**
The host was unable to communicate with remote networks due to an incorrect default gateway.

| Parameter | Incorrect | Correct |
|---|---|---|
| Default Gateway | 10.10.5.11 | 10.10.5.1 |

**Resolution:**
Corrected the default gateway configuration and successfully restored remote network connectivity.

### Issue 02 — Missing IPv4 Configuration

**Affected device:** Server1

**Problem:**
The server had no valid IPv4 addressing configuration.

**Resolution:**

| Parameter | Configuration |
|---|---|
| IPv4 Address | 10.10.5.20 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 10.10.5.1 |

Connectivity was successfully restored after applying the correct addressing parameters.

### Issue 03 — Incorrect IPv6 Network Prefix

**Affected device:** RTR-3

**Interface:** GigabitEthernet0/0/1

**Problem:**
An incorrect IPv6 prefix prevented communication between the local IPv6 network and remote destinations.

| Parameter | Incorrect | Correct |
|---|---|---|
| IPv6 Address | 2001:DB8:6::1/64 | 2001:DB8:5::1/64 |

**Resolution:**
Corrected the IPv6 interface addressing and validated connectivity between remote IPv6 networks and the corporate server.

## Diagnostic Commands

| Command | Purpose |
|---|---|
| `ipconfig /all` | Inspect host network configuration |
| `ping` | Test network connectivity |
| `tracert` | Trace packet paths |
| `show ip interface brief` | Inspect IPv4 interfaces |
| `show ipv6 interface brief` | Inspect IPv6 interfaces |
| `show ipv6 route` | Analyze IPv6 routing tables |

## Results

- Three network configuration issues identified and resolved.
- IPv4 connectivity restored.
- IPv6 connectivity restored.
- Corporate server accessibility validated.
- Zero packet loss in final documented connectivity tests.
- Cisco Packet Tracer activity completed with a score of 100%.

## Skills Developed

- Network troubleshooting
- Root cause analysis
- IPv4 and IPv6 addressing
- Default gateway configuration
- ICMP and ICMPv6 diagnostics
- Cisco IOS command-line interface
- Routing table analysis
- Connectivity validation
- Technical documentation

## Relevance to Cybersecurity

Network troubleshooting is a fundamental skill for cybersecurity, SOC, NOC and network infrastructure professionals.

Understanding normal network behavior and identifying connectivity failures provides a foundation for network monitoring, incident investigation and security analysis.

## Lab Source

Cisco Networking Academy

Course: Networking Devices and Initial Configuration

Activity 12.3.1 — Use ICMP to Test and Correct Network Connectivity.

This project documents the completion of a guided educational laboratory.


## Technical Evidence

### 01 — Network Topology

![Network Topology](screenshots/01-network-topology.png)

### 02 — Incorrect IPv4 Default Gateway

![IPv4 Gateway Issue](screenshots/02-ipv4-gateway-issue.png)

### 03 — IPv4 Connectivity Restored

![IPv4 Connectivity Restored](screenshots/03-ipv4-connectivity-restored.png)

### 04 — Missing Server IPv4 Configuration

![Server IPv4 Issue](screenshots/04-server-ipv4-issue.png)

### 05 — IPv6 Connectivity Failure

![IPv6 Connectivity Failure](screenshots/05-ipv6-connectivity-failure.png)

### 06 — Incorrect Router IPv6 Prefix

![IPv6 Router Issue](screenshots/06-ipv6-router-issue.png)

### 07 — IPv6 Connectivity Restored

![IPv6 Connectivity Restored](screenshots/07-ipv6-connectivity-restored.png)

### 08 — Successful Lab Completion

![Lab Completion](screenshots/08-lab-completion.png)

---


## Project Status

Completed — 100%
