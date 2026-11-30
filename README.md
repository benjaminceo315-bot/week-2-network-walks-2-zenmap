# Network Scanning with Zenmap - Cybersecurity Lab Project
# NETWORKWALKS B084C - Week 2 PM1

## Footprinting & Reconnaissance Report

**Student:** benjamin obi chiemego  
**Program:** Networkwalks Cybersecurity Internship  
**Batch:** B084C  
**Week:** 02  
**Module:** PM1 - Footprinting, Reconnaissance and Network Scanning  
**Target Domain:** `networkwalks.com`  
**Operating System:** window

## Overview

This project demonstrates using Zenmap, the graphical user interface (GUI) for Nmap, to discover live hosts on a local network, identify IP and MAC addresses, and visualize network topology.

> **Scope:** Only scan networks and devices you own or have permission to assess.

## Objectives

- Install Zenmap on Windows
- Identify the local IP address and LAN subnet
- Discover live hosts
- Identify IP and MAC addresses
- Generate and export a network topology

## Tools Used

- Zenmap
- Nmap
- Windows Command Prompt
- `ipconfig`

Official download: https://nmap.org/download.html

## Task 1: Install Zenmap

Downloaded and installed Zenmap from the official Nmap website. The installation included Nmap and Npcap.

![Zenmap Installation](images/zenmap-installation.png)

## Task 2: Find the Local IP Address and Subnet

Ran:

```text
ipconfig
```

| Parameter | Value |
|---|---|
| IPv4 Address | `10.0.0.5` |
| Subnet Mask | `255.255.255.0` |
| Network Subnet | `10.0.0.0/24` |

![IP Configuration](images/ipconfig-output.png)

## Task 3: Discover Live Hosts

Performed a Ping Scan against:

```text
10.0.0.0/24
```

Zenmap identified active devices on the network.

![Zenmap Scan](images/zenmap-scan.png)

## Task 4: Number of Live Hosts

Total live hosts found: **4**, including the scanning machine.

## Task 5: Live Host IP Addresses

| Device | IP Address |
|---|---|
| Host 1 | `10.138.201.81` |
| Host 2 | `10.212.134.6` |

![Live Hosts](images/live-hosts.png)

## Task 6: MAC Addresses

| IP Address | MAC Address |
|---|---|
| `10.0.0.1` | `00:50:56:E3:B3:2C` |
| `10.0.0.4` | `00:0C:29:C0:94:8F` |
| `10.0.0.19` | `00:50:56:E9:64:82` |
| `10.0.0.5` | `00:0C:29:40:C0:93` |

![MAC Addresses](images/mac-addresses.png)

## Task 7: Export Network Topology

Opened the Topology tab in Zenmap and exported the graphical network map as `network_topology.pdf` using Save Graphic.

![Network Topology](https://github.com/benjaminceo315-bot/week-2-network-walks-2-zenmap/blob/aff7c816f5930c1db9ce6f3c2733e9de82c4be16/.png)

## Key Findings

- Identified the local subnet
- Discovered four active hosts
- Retrieved IP and MAC address information
- Visualized network relationships
- Exported the network topology as a PDF

## References

- [Nmap Official Website](https://nmap.org)
- [Nmap Download Page](https://nmap.org/download.html)
- NetworkWalks Zenmap Lab Guide

## Conclusion

This lab demonstrated practical network reconnaissance using Zenmap. The exercise covered host discovery, addressing information, and graphical network topology mapping.
