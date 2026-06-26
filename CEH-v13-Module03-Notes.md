---
tags:
  - CEH-v13
  - scanning-networks
  - nmap
  - port-scanning
  - host-discovery
  - OS-fingerprinting
  - banner-grabbing
  - IDS-evasion
  - firewall-evasion
  - metasploit
  - zenmap
  - network-reconnaissance
  - TCP-scanning
  - UDP-scanning
  - SCTP-scanning
aliases:
  - CEH Module 3
  - Scanning Networks
  - Network Scanning
date: 2026-06-05
---

# Scanning Networks

## Overview

**Network scanning** is extended, aggressive reconnaissance used to build a detailed profile of the target. It follows footprinting and focuses on discovering live hosts, open ports, running services, OS details, and exploitable vulnerabilities.

### Three Types of Scanning

| Type | Purpose |
|---|---|
| **Port Scanning** | Lists open ports and services |
| **Network Scanning** | Lists active hosts and IP addresses |
| **Vulnerability Scanning** | Identifies known weaknesses in live systems |

### Scanning Goals
- Identify **live/active hosts** in the target network
- Discover **open ports** and their services
- Perform **banner grabbing / OS fingerprinting**
- Identify **network vulnerabilities** for exploitation

---

## Host Discovery

**Host discovery** is the first task in network scanning — determining which hosts in an IP range are alive before spending time scanning every port on every address.

### Host Discovery Techniques & Nmap Flags

| Technique | Nmap Flag | How It Works |
|---|---|---|
| **ARP Ping Scan** | `-PR` | Sends ARP requests; ARP reply = host up. Most reliable on local subnets — cannot be blocked by software firewalls |
| **UDP Ping Scan** | `-PU` | Sends UDP packets; UDP reply or ICMP unreachable = active |
| **ICMP ECHO Ping** | `-PE` | Sends ICMP Echo Requests; ICMP Echo Reply = host up |
| **ICMP ECHO Ping Sweep** | `-PE [IP range]` | Same as above but across a range; used to find multiple live hosts |
| **ICMP Timestamp Ping** | `-PP` | Queries ICMP timestamp message; used when ICMP Echo is blocked |
| **ICMP Address Mask Ping** | `-PM` | Alternative to ICMP Echo; used when Echo pings are blocked by admins |
| **TCP SYN Ping** | `-PS` | Sends empty TCP SYN; ACK response = host up |
| **TCP ACK Ping** | `-PA` | Sends empty TCP ACK; RST response = host up |
| **IP Protocol Ping** | `-PO` | Sends probes using different IP protocols; any response = host up |

> [!important] Exam Tip
> `-sn` **disables port scanning** — use it with any ping flag for host discovery only (e.g., `nmap -sn -PE 10.10.1.0/24`). Without `-sn`, Nmap will also port scan. ARP ping (`-PR`) is only effective on the **local subnet**.

### Host Discovery Commands

```bash
# ARP ping scan (local subnet only — most reliable)
nmap -sn -PR 10.10.1.22

# UDP ping scan
nmap -sn -PU 10.10.1.22

# ICMP ECHO ping scan (single host)
nmap -sn -PE 10.10.1.22

# ICMP ECHO ping sweep (range of hosts)
nmap -sn -PE 10.10.1.10-23

# ICMP Timestamp ping scan
nmap -sn -PP 10.10.1.22

# ICMP Address Mask ping scan
nmap -sn -PM 10.10.1.22

# TCP SYN ping scan
nmap -sn -PS 10.10.1.22

# TCP ACK ping scan
nmap -sn -PA 10.10.1.22

# IP Protocol ping scan
nmap -sn -PO 10.10.1.22
```

---

## Port and Service Discovery

### TCP Scanning Techniques

#### TCP Connect / Full Open Scan (`-sT`)
- Completes the **full three-way TCP handshake** (SYN → SYN/ACK → ACK → RST)
- **Most reliable** scan — always works even without root/admin privileges
- **Easily logged** by the target — leaves entries in connection logs
- Uses Zenmap/Nmap's `-v` flag for verbose output

```bash
nmap -sT -v 10.10.1.22
```

#### TCP SYN / Stealth / Half-Open Scan (`-sS`)
- Sends SYN, receives SYN/ACK, then sends **RST** — never completes the handshake
- **Half-open** = connection never fully established → harder to log
- Can **bypass some firewall rules and logging mechanisms**
- **Requires root/admin** privileges
- Fastest and most popular Nmap scan type

```bash
nmap -sS -v 10.10.1.22
```

#### Xmas Scan (`-sX`)
- Sends TCP packet with **FIN + URG + PUSH** flags set (all "lit up" like a Christmas tree)
- **Open port** → no response
- **Closed port** → RST response
- Against a firewall: ports show as `open|filtered`
- Bypasses some stateless firewalls; does **not work on Windows** systems (Windows always sends RST)

```bash
nmap -sX -v 10.10.1.22
```

#### TCP Maimon Scan (`-sM`)
- Sends **FIN/ACK** probe
- **Open|Filtered port** → no response
- **Closed port** → RST response
- Based on Uriel Maimon's discovery that many BSD-derived systems drop the packet when port is open

```bash
nmap -sM -v 10.10.1.22
```

#### ACK Flag Probe Scan (`-sA`)
- Sends TCP packet with **only ACK flag** set with random sequence number
- **No response** → port is **filtered** (stateful firewall present)
- **RST response** → port is **unfiltered** (no stateful firewall)
- **Does NOT determine if port is open or closed** — only maps firewall rulesets

```bash
nmap -sA -v 10.10.1.22
```

> [!important] Exam Tip
> ACK scan (`-sA`) does **not** show open/closed ports — it only reveals **filtered vs unfiltered** to map firewall rules. This is a critical distinction in CEH MCQs.

#### IDLE / IPID Header Scan (`-sI`)
- **Completely stealthy** — uses a third-party "zombie" host to send spoofed packets
- Source IP never appears in target logs — all probes appear to come from the zombie

```bash
nmap -sI -v 10.10.1.22
```

### UDP Scanning (`-sU`)
- Uses **UDP protocol** — no three-way handshake
- **No response** → port is **open** (or filtered)
- **ICMP Port Unreachable** message → port is **closed**
- Slow — can take 20+ minutes to complete
- Important: many valuable services run on UDP (DNS/53, DHCP/67-68, SNMP/161, TFTP/69)

```bash
nmap -sU -v 10.10.1.22
```

### SCTP Scanning

#### SCTP INIT Scan (`-sY`)
- Sends SCTP **INIT chunk**
- **INIT+ACK chunk** response → port is **open**
- **ABORT chunk** response → port is **closed**

```bash
nmap -sY -v 10.10.1.22
```

#### SCTP COOKIE ECHO Scan (`-sZ`)
- Sends SCTP **COOKIE ECHO chunk**
- **No response** → port is **open**
- **ABORT chunk** response → port is **closed**

```bash
nmap -sZ -v 10.10.1.22
```

### Service Version Detection (`-sV`)
- Interrogates open ports to determine the **exact version of the running service**
- Critical for identifying which exploits a service is vulnerable to

```bash
nmap -sV 10.10.1.22
```

### Aggressive Scan (`-A`)
Enables four scan types simultaneously:
- **OS detection** (`-O`)
- **Version detection** (`-sV`)
- **Script scanning** (`-sC` — default NSE scripts)
- **Traceroute** (`--traceroute`)

```bash
# Single host
nmap -A 10.10.1.22

# Entire subnet (wildcard)
nmap -A 10.10.1.*
```

> [!warning] Detection Risk
> Never use `-A` against targets without explicit written authorization. It is highly visible and will trigger IDS alerts.

---

## OS Discovery / Banner Grabbing

**Banner grabbing** (OS fingerprinting) determines the OS running on a remote target system.

### Active vs Passive Banner Grabbing

| Type | Method | Description |
|---|---|---|
| **Active** | Sending crafted packets | Specially crafted packets sent to target; responses compared against OS database. Differences in TCP/IP stack implementation distinguish OSes |
| **Passive** | Sniffing/observing traffic | No packets sent to target; observe network traffic, error messages, page extensions |

### TTL and TCP Window Size Reference

Key OS fingerprinting parameters found in the **IP header** of the first packet of a TCP session:

| Operating System | TTL Value | TCP Window Size |
|---|---|---|
| **Linux** | 64 | 5840 |
| **Windows** | 128 | 65535 |
| **Cisco IOS** | 255 | 4128 |
| **FreeBSD** | 64 | 65535 |

> [!important] Exam Tip
> **TTL 64 = Linux/FreeBSD**, **TTL 128 = Windows**, **TTL 255 = Cisco/network devices**. These values are tested directly in CEH MCQs. If you see TTL 128 in a packet capture, the target is almost certainly Windows.

### Nmap OS Discovery Commands

```bash
# Aggressive scan — reveals OS, computer name, NetBIOS name, domain
nmap -A 10.10.1.22

# Dedicated OS detection
nmap -O 10.10.1.22

# SMB OS discovery via NSE script
# Reveals: OS, computer name, domain, workgroup, system time
nmap --script smb-os-discovery.nse 10.10.1.22
```

### NSE — Nmap Scripting Engine
- **NSE** extends Nmap with powerful scripts for specific protocol enumeration
- `smb-os-discovery.nse` — probes **SMB ports 445 and 139** to extract:
  - OS name
  - Computer name
  - Domain name
  - Forest name
  - NetBIOS computer name
  - NetBIOS domain name
  - Workgroup
  - System time

---

## IDS and Firewall Evasion

### Evasion Techniques Overview

| Technique | Nmap Flag | How It Evades |
|---|---|---|
| **Packet Fragmentation** | `-f` | Splits probe packets into tiny fragments; many IDSs skip fragmented packet processing due to high CPU cost |
| **Source Port Manipulation** | `-g <port>` or `--source-port <port>` | Disguises scan as traffic from trusted ports (80, 443, 53) — firewalls allowing inbound HTTP/DNS may pass these |
| **MTU Manipulation** | `--mtu <bytes>` | Custom packet size smaller than default; avoids detection thresholds |
| **IP Address Decoy** | `-D RND:<num>` | Generates random decoy IPs mixed with real attacker IP; IDS cannot determine true source |
| **IP Address Spoofing** | `-S <IP>` | Changes source IP to appear as a different host |
| **IDLE/Zombie Scan** | `-sI <zombie>` | Routes scan through zombie host; attacker's IP never appears |

### Evasion Commands

```bash
# Packet fragmentation — split IP packets into tiny fragments
nmap -f 10.10.1.11

# Source port manipulation — scan appears to come from port 80 (HTTP)
nmap -g 80 10.10.1.11
# or equivalently:
nmap --source-port 80 10.10.1.11

# MTU manipulation — 8-byte maximum packet size
nmap --mtu 8 10.10.1.11

# IP Decoy scan — 10 random decoy IPs mask the real attacker
nmap -D RND:10 10.10.1.11

# Manual decoy with specific IPs
nmap -D 192.168.1.1,192.168.1.2,ME 10.10.1.11
```

### Additional Evasion Techniques (Non-Nmap)
- **Source Routing** — Specify routing path for packets to bypass perimeter controls
- **Randomizing Host Order** — Scan hosts in random order to avoid pattern detection
- **Sending Bad Checksums** — Packets with bogus TCP/UDP checksums may pass some IDSs
- **Proxy Servers / Proxy Chains** — Route scans through a chain of proxies to hide origin
- **Anonymizers** — Bypass internet censors and circumvent IDS/firewall rules

> [!important] Exam Tip
> `-f` (packet fragmentation) and `-D RND:10` (IP decoy) are the two most commonly tested evasion flags in CEH. Know the difference: `-f` fragments packets; `-D` adds fake source IPs.

> [!note] Wireshark Filter
> To observe fragmented packets in Wireshark, use the display filter: `ip.fragment`

---

## Metasploit for Network Scanning

**Metasploit Framework** is a modular penetration testing platform. Its auxiliary modules can perform network and port scanning, OS/version detection, and protocol-specific enumeration — all feeding directly into its exploitation modules.

### Launching Metasploit

```bash
sudo su
msfconsole
```

### Running Nmap Inside Metasploit

Metasploit has a built-in Nmap integration. Scan results are stored in the Metasploit database for use by exploit modules.

```bash
# Full subnet scan — store results as XML for Metasploit DB import
nmap -Pn -sS -A -oX Test 10.10.1.0/24
```

> `-Pn` = skip host discovery (treat all hosts as up); `-oX Test` = output to XML file named `Test`

### Port Scanning Modules

```bash
# List all port scanning modules
search portscan
```

#### SYN Scan Module

```bash
use auxiliary/scanner/portscan/syn
set INTERFACE eth0
set PORTS 80
set RHOSTS 10.10.1.5-23
set THREADS 50
run
```

> `PORTS` — port(s) to scan (e.g., `22-25,80,443`); `RHOSTS` — target range or CIDR; `THREADS` — concurrent threads (higher = faster but noisier)

#### TCP Scan Module

```bash
use auxiliary/scanner/portscan/tcp
set RHOSTS 10.10.1.22
run
```

### SMB Version / OS Enumeration Module

Identifies Windows version (or Samba version on Linux) by probing **SMB port 445**.

```bash
use auxiliary/scanner/smb/smb_version
set RHOSTS 10.10.1.5-23
set THREADS 11
run
```

> Output reveals exact OS version: e.g., `Windows Server 2022`, `Windows 11`, `Ubuntu 20.04 (Samba 4.x)`

### Key Metasploit Options Reference

| Option | Purpose |
|---|---|
| `RHOSTS` | Target address range or CIDR (e.g., `10.10.1.5-23`, `10.10.1.0/24`) |
| `PORTS` | Port(s) to scan (e.g., `80`, `22-25,443`) |
| `THREADS` | Concurrent threads — increases speed but also noise |
| `INTERFACE` | Network interface to use (e.g., `eth0`) |

---

## Defense & Detection

### Countermeasures Against Network Scanning
- **Host-based firewalls** — Block ICMP Echo requests to prevent ping sweeps
- **Network IDS/IPS** — Deploy signatures to detect SYN floods, port sweeps, and fragmented packets
- **Port knocking** — Require a secret sequence of connection attempts before opening ports
- **Honeypots** — Deploy fake services to detect and log unauthorized scanning activity
- **Rate limiting** — Throttle responses to ICMP and TCP probes to slow down scans
- **Disable unused services** — Reduce the attack surface visible to scanners
- **Ingress/egress filtering** — Block spoofed source IP packets at the perimeter (defeats decoy scans)

### Detecting Scans in Progress
- Unusual volume of **SYN packets without ACK completions** (SYN scan indicator)
- **ICMP traffic spikes** from a single source (ping sweep)
- Multiple port connection attempts from a single source in a short timeframe
- **RST storms** or fragmented packets in packet capture
- Repeated queries with **randomized source IPs** (decoy scan indicator)

---

## Exam Cheatsheet

### Scanning Type Summary

| Scan Type | Flag | Protocol | Open Port Response | Closed Port Response | Notes |
|---|---|---|---|---|---|
| TCP Connect | `-sT` | TCP | SYN/ACK | RST | Full 3-way handshake; logged; no root needed |
| TCP SYN/Stealth | `-sS` | TCP | SYN/ACK | RST | Half-open; not logged; **requires root** |
| Xmas | `-sX` | TCP | No response | RST | FIN+URG+PUSH; fails on Windows |
| TCP Maimon | `-sM` | TCP | No response | RST | FIN/ACK probe |
| ACK Flag Probe | `-sA` | TCP | (RST = unfiltered) | (RST) | Maps firewall rules only — NOT open/closed |
| UDP | `-sU` | UDP | No response | ICMP Port Unreachable | Slow; no handshake |
| SCTP INIT | `-sY` | SCTP | INIT+ACK | ABORT | |
| SCTP COOKIE ECHO | `-sZ` | SCTP | No response | ABORT | |
| IDLE/IPID | `-sI` | TCP | (zombie-based) | — | Completely anonymous |

### Host Discovery Flags

| Flag | Technique |
|---|---|
| `-sn` | Disable port scan (host discovery only) |
| `-PR` | ARP ping |
| `-PE` | ICMP ECHO ping |
| `-PP` | ICMP Timestamp ping |
| `-PM` | ICMP Address Mask ping |
| `-PU` | UDP ping |
| `-PS` | TCP SYN ping |
| `-PA` | TCP ACK ping |
| `-PO` | IP Protocol ping |

### OS Fingerprinting Flags

| Command | Purpose |
|---|---|
| `nmap -O` | OS detection |
| `nmap -A` | Aggressive (OS + version + scripts + traceroute) |
| `nmap --script smb-os-discovery.nse` | SMB-based OS/host info via ports 445/139 |
| `nmap -sV` | Service version detection |

### IDS/Firewall Evasion Flags

| Flag | Technique |
|---|---|
| `-f` | Packet fragmentation |
| `-g <port>` / `--source-port` | Source port manipulation |
| `--mtu <bytes>` | Custom MTU size |
| `-D RND:<n>` | IP decoy with n random IPs |
| `-S <IP>` | IP address spoofing |
| `-sI <zombie>` | IDLE/zombie scan (full anonymity) |

### TTL OS Fingerprint Reference

| OS | TTL | TCP Window |
|---|---|---|
| Linux | **64** | 5840 |
| Windows | **128** | 65535 |
| Cisco IOS | **255** | 4128 |
| FreeBSD | **64** | 65535 |

### Metasploit Scanning Module Paths

| Module | Purpose |
|---|---|
| `auxiliary/scanner/portscan/syn` | SYN port scan |
| `auxiliary/scanner/portscan/tcp` | TCP port scan |
| `auxiliary/scanner/smb/smb_version` | SMB version / OS enumeration |

### Nmap Output Flags

| Flag | Output Format |
|---|---|
| `-oX <file>` | XML output (importable into Metasploit DB) |
| `-oN <file>` | Normal text output |
| `-oG <file>` | Grepable output |
| `-oA <file>` | All formats simultaneously |
| `-v` | Verbose — show all hosts and ports in real time |

> [!important] Exam Tip
> **ACK scan (`-sA`)** is the only scan type that tells you about **firewall state** (filtered/unfiltered), NOT port state (open/closed). This distinction appears in CEH MCQs every time.

> [!important] Exam Tip
> **Xmas scan** works on **Linux/Unix** targets but returns incorrect results on **Windows** — Windows always sends RST regardless of port state. CEH tests this OS-specific behavior.

> [!important] Exam Tip
> `-sS` (SYN scan) **requires root/administrator privileges**. `-sT` (connect scan) does not. This is frequently tested.
