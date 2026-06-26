---
tags:
  - CEH-v13
  - sniffing
  - network-sniffing
  - passive-sniffing
  - active-sniffing
  - mac-flooding
  - arp-poisoning
  - dhcp-starvation
  - wireshark
  - macof
  - yersinia
  - cain-and-abel
  - MITM
  - network-attacks
  - reconnaissance
aliases:
  - CEH Module 08 Sniffing
  - Network Sniffing CEH
  - Packet Sniffing Techniques
date: 2026-06-24
---

# CEH v13 Module 08 — Network Sniffing

## Overview

**Sniffing** is the process of intercepting and capturing network packets traversing a network segment. It operates at Layer 2 (Data Link) and is a foundational technique for **MITM (Man-in-the-Middle)** attacks, credential harvesting, session hijacking, and network reconnaissance.

The viability of sniffing depends heavily on the **network infrastructure type** — specifically whether the environment uses hubs or switches.

---

## Hub vs Switch — The Sniffing Foundation

| Property | Hub | Switch |
|---|---|---|
| Traffic forwarding | Broadcasts all frames to **all ports** | Forwards frames only to the **destination MAC port** |
| MAC table | None | Uses **CAM (Content Addressable Memory)** table |
| Sniffing method required | **Passive** — just listen | **Active** — must bypass CAM table |
| Detection risk | Near zero | Depends on active technique used |

> [!important] Exam Trap
> The **CAM table** (Content Addressable Memory) is the switch's MAC address table — it maps MAC addresses to physical ports. This is the mechanism active sniffing attacks target.

---

## NIC Promiscuous Mode

- **Normal mode:** NIC silently discards any frame not addressed to its own MAC address
- **Promiscuous mode:** NIC captures **all frames** on the segment regardless of destination MAC — required for sniffing
- Packet sniffers instruct the OS to place the NIC into promiscuous mode at capture start

---

## Passive vs Active Sniffing

### Passive Sniffing

- **No packets injected** — purely listening/capturing
- Only viable on **hub-based networks** where all traffic is broadcast to every port
- **Leaves absolutely no trace** on the network — no source IP, no injected frames
- Undetectable via network monitoring alone

### Active Sniffing

- **Injects traffic** into the network to force traffic visibility on switched networks
- Required for **all modern switch-based environments**
- Leaves detectable artifacts (ARP storms, CAM table anomalies, duplicate IP warnings)
- Encompasses six distinct techniques (see below)

---

## Vulnerable Protocols (Plaintext Transmission)

All of the following transmit credentials and data **in cleartext** — traffic is fully readable by a sniffer with zero decryption:

| Protocol | Default Port | Vulnerable Data |
|---|---|---|
| **HTTP** | 80 | Web credentials, session cookies, form data |
| **FTP** | 21 | Usernames and passwords |
| **SMTP** | 25 | Email content and auth credentials |
| **POP** | 110 | Email and login credentials |
| **Telnet** | 23 | Full terminal session including credentials |
| **IMAP** | 143 | Email and login credentials |
| **NNTP** | 119 | Newsgroup traffic |

---

## Active Sniffing Techniques (CEH — 6 Types)

### 1. MAC Flooding

- Floods the switch's **CAM table** with thousands of forged MAC+IP pairs
- CAM table reaches capacity and can no longer learn new entries
- Switch **fails open** — enters a hub-like "repeating mode" where frames are broadcast to all ports
- Attacker's NIC in promiscuous mode captures all traffic

> [!important] Exam Trap
> MAC flooding doesn't just fill memory — it causes the switch to **fail open and behave like a hub**. The key outcome is broadcast mode, not simply a full table.

### 2. DNS Poisoning

- Tricks a DNS server into caching a **forged IP-to-domain mapping**
- Victims querying that domain are redirected to the attacker-controlled IP
- Enables phishing, credential harvesting, and traffic interception at scale

### 3. ARP Poisoning (ARP Spoofing)

- Floods the network with **forged ARP reply packets** associating the attacker's MAC with a victim's IP
- Both communicating hosts update their ARP caches with the attacker's MAC
- Attacker is inserted into the traffic path → **MITM position**
- Traffic flows: Victim A → Attacker → Victim B (attacker can read, modify, or drop packets)

### 4. DHCP Attacks

Two distinct sub-attacks:

- **DHCP Starvation:** Flood the DHCP server with DISCOVER requests using spoofed MACs → exhaust the entire IP address pool → legitimate clients cannot obtain IP leases → **Denial of Service**
- **Rogue DHCP Server:** After starving the legitimate DHCP server, stand up an attacker-controlled DHCP server that issues forged gateway/DNS settings → redirect victim traffic through attacker

> [!important] Exam Trap
> DHCP starvation = **DoS by IP pool exhaustion**, not direct credential theft. Credential theft follows from the rogue DHCP server phase.

### 5. Switch Port Stealing

- Floods the switch with **gratuitous ARP packets** using the **target host's MAC address as the source**
- The switch updates its CAM table, associating the target's MAC with the attacker's port
- Frames destined for the target now arrive at the attacker's port
- Attacker reads the frames and then re-forwards them to the real target to avoid detection

### 6. Spoofing Attacks

Umbrella category covering:

- **MAC Spoofing:** Attacker changes its NIC's MAC address to match a legitimate host's MAC
- **VLAN Hopping:** Exploits 802.1Q trunk negotiation (DTP) or double-tagging to access traffic across VLANs
- **STP Attacks:** Force attacker's machine to become the root bridge in the Spanning Tree Protocol topology, redirecting all traffic through it

---

## Tool: macof (MAC Flooding)

**macof** is part of the **dsniff** toolkit — a collection of Unix/Linux network auditing and password-sniffing tools.

**What it does:**
- Generates and transmits packets with **random source MAC addresses and random source/destination IPs**
- Floods the target switch's CAM table until it overflows
- Rate: **131,000 forged MAC entries per minute**
- Default IP packet size: **1500 bytes**

```bash
# Basic CAM flood — 10 packets on eth0
macof -i eth0 -n 10

# Targeted flood — send to a specific destination IP
macof -i eth0 -d 10.10.1.11
```

| Flag | Meaning |
|---|---|
| `-i` | Network interface to use (e.g., `eth0`) |
| `-n` | Number of packets to send |
| `-d` | Destination IP (optional — targets a single host) |

**Wireshark indicator:** IPv4 packets with random source/destination MAC addresses visible under the Ethernet II layer.

---

## Tool: Yersinia (DHCP Starvation + Protocol Attacks)

**Yersinia** is a network protocol attack framework targeting weaknesses in Layer 2 and Layer 3 protocols.

**Supported protocols:** DHCP, STP, CDP, VTP, 802.1Q, 802.1X, ISL, HSRP

```bash
# Launch in interactive (ncurses) mode
yersinia -I
```

**Interactive mode key bindings:**

| Key | Action |
|---|---|
| `h` | Display help menu |
| `q` | Quit / go back |
| `F2` | Switch to DHCP protocol mode |
| `x` | Show available attack options for current protocol |
| `1` | Launch DHCP starvation attack (in DHCP mode) |

**DHCP Starvation mechanics in Yersinia:**
- Attack option 1 = "sending DHCP DISCOVER packets"
- Continuously sends DISCOVER packets with **random spoofed MAC addresses**
- Source port used by Yersinia in DHCP mode: **68** (standard DHCP client port)
- Exhausts the DHCP server's IP pool — all leases consumed by fake MACs
- Legitimate clients receive no IP → network DoS

**Wireshark indicator:** Massive flood of DHCP DISCOVER packets with distinct random source MAC addresses in Ethernet II layer.

---

## Tool: Wireshark (Packet Capture and Analysis)

**Wireshark** is the primary packet analyzer — captures and dissects frames across a wide range of protocols.

**Backend library:** Winpcap (Windows) / libpcap (Linux)
**CLI equivalent:** `tshark`

**Supported capture types:** Ethernet, IEEE 802.11 (Wi-Fi), PPP/HDLC, ATM, Bluetooth, USB, Token Ring, Frame Relay, FDDI

### Key Display Filters

| Filter | Purpose |
|---|---|
| `http.request.method == POST` | HTTP POST requests — captures login form submissions |
| `http.request.method == GET` | HTTP GET requests |
| `ftp` | All FTP traffic |
| `telnet` | All Telnet traffic |
| `smtp` | All SMTP traffic |
| `arp` | All ARP packets — essential for ARP poisoning analysis |
| `dns` | All DNS queries and responses |
| `tcp.port == 80` | All traffic on TCP port 80 |
| `ip.addr == 10.10.1.11` | All traffic to or from a specific IP |

### Extracting HTTP Credentials

1. Apply filter: `http.request.method == POST`
2. Edit → Find Packet → String → Narrow (UTF-8/ASCII) → Packet details → search term: `pwd`
3. Expand **HTML Form URL Encoded: application/x-www-form-urlencoded** in packet details
4. Username and password visible in plaintext

### Remote Interface Capture

Wireshark can capture traffic from a **remote machine's NIC** when the attacker has valid credentials to that machine.

**On the target machine:**
- Start the **Remote Packet Capture Protocol v.0 (experimental)** service
- Service listens on port: **2002**

**On the attacker machine (Wireshark):**
- Capture → Options → Manage Interfaces → Remote Interfaces → add host
- Enter: target IP, port **2002**, authentication credentials
- Remote NIC appears as a capture interface

> [!important] Exam Trap
> Remote Wireshark capture port = **2002**. Not 22 (SSH), not 80 (HTTP), not 443 (HTTPS).

---

## Tool: Cain & Abel (ARP Poisoning — Windows)

**Cain & Abel** is a Windows-based password recovery and MITM tool with built-in **ARP Poison Routing (APR)** capability.

**Workflow:**
1. Sniffer tab → scan for live hosts and their MAC addresses
2. APR tab → select two target hosts to place the attacker between them
3. Click **Start/Stop APR** — begins sending forged ARP replies to both targets
4. Both targets update their ARP caches with the attacker's MAC → all traffic flows through attacker

**What Cain & Abel intercepts:** HTTP, FTP, SMTP, Telnet credentials; VoIP calls; hashed passwords

---

## Detecting Network Sniffing

### Detection Methods (3 CEH-Tested Methods)

| Method | Mechanism |
|---|---|
| **Ping Method** | Send a ping to the suspected sniffer's IP. If the host responds despite its NIC being in promiscuous mode (and thus not bound to normal filtering rules), it may reveal itself. A more refined version: send a ping with a deliberately wrong MAC but correct IP — a promiscuous NIC accepts it and the host responds; a non-promiscuous NIC discards it. |
| **DNS Method** | Sniffers performing reverse DNS lookups on captured IPs generate additional DNS query traffic. Monitor DNS traffic for unusual reverse-lookup spikes from a single source. |
| **ARP Method** | Send a non-broadcast ARP packet to all nodes on the segment. A host in promiscuous mode will cache the ARP and respond; a normal host will not respond to a non-broadcast ARP not addressed to it. |

### Promiscuous Mode Detection with Nmap NSE

```bash
# Detect promiscuous mode on a target host
nmap --script=sniffer-detect <target_IP>

# Example
nmap --script=sniffer-detect 10.10.1.19
```

**Positive result output:**
```
Host script results:
|_sniffer-detect: Likely in promiscuous mode (tests: "11111111")
```

> [!important] Exam Trap
> The `sniffer-detect` script detects **promiscuous mode on the NIC**, not the presence of any specific sniffer application. A NIC in promiscuous mode implies a sniffer is active — but the script tests NIC behavior, not application signatures.

### ARP Poisoning Detection with Wireshark

**Enable ARP storm and duplicate IP detection:**
- Edit → Preferences → Protocols → ARP/RARP
- Enable: **Detect ARP request storms**
- Enable: **Detect duplicate IP address configuration**

**Signs of active ARP poisoning:**
- Analyze → Expert Information → **Warning** level entries
- Warning message: `"Duplicate IP address configured (x.x.x.x)"` under ARP/RARP
- **Color: Yellow** = Warning severity

**Why duplicate IP triggers:** ARP poisoning associates the attacker's MAC with the victim's IP. Both the real host and the attacker now respond to ARP requests for that IP → the network sees two MACs claiming the same IP → duplicate IP detection fires.

### Wireshark Expert Information Severity Levels

| Color | Severity | Meaning |
|---|---|---|
| Red | **Error** | Malformed packets, protocol violations, critical issues |
| Yellow | **Warning** | Suspicious activity — includes ARP poisoning duplicate IP alerts |
| Cyan | **Note** | Notable events, not necessarily malicious |
| Grey | **Chat** | Normal connection establishment information |

> [!important] Exam Trap
> ARP poisoning triggers a **Warning (yellow)** in Wireshark Expert Information — **not** an Error (red). Know the color coding.

---

## Exam Cheatsheet

### Passive vs Active Sniffing

| Property | Passive Sniffing | Active Sniffing |
|---|---|---|
| Network type | Hub-based | Switch-based (modern standard) |
| Packets injected | None | Yes — required |
| Detection risk | None — leaves no trace | Yes — generates anomalous traffic |
| Mechanism | NIC in promiscuous mode, just listens | Must bypass CAM table via one of 6 techniques |
| Example tools | Wireshark (passive capture on hub segment) | macof, Yersinia, Cain & Abel |

---

### All 6 Active Sniffing Techniques

| Technique | One-Line Description |
|---|---|
| **MAC Flooding** | Flood CAM table with fake MAC+IP pairs → switch fails open → all traffic broadcast → attacker sniffs |
| **DNS Poisoning** | Forge DNS responses to redirect domain resolution to attacker-controlled IP |
| **ARP Poisoning** | Send forged ARP replies associating attacker's MAC with victim's IP → MITM position |
| **DHCP Attacks** | Starvation = exhaust IP pool → DoS; Rogue DHCP = issue forged gateway/DNS to redirect traffic |
| **Switch Port Stealing** | Flood gratuitous ARPs with target's MAC as source → hijack target's switch port |
| **Spoofing Attack** | MAC spoofing, VLAN hopping (DTP/double-tagging), STP root bridge takeover |

---

### Vulnerable Protocols (Plaintext — All Sniffable)

| Protocol | Port | Why Sniffable |
|---|---|---|
| HTTP | 80 | No encryption — creds and session data in cleartext |
| FTP | 21 | Username/password sent in cleartext |
| SMTP | 25 | Email and auth credentials cleartext |
| POP | 110 | Email retrieval credentials cleartext |
| Telnet | 23 | Full terminal session cleartext — most dangerous |
| IMAP | 143 | Email and login cleartext |
| NNTP | 119 | Newsgroup traffic cleartext |

---

### macof Quick Reference

| Item | Value |
|---|---|
| **Collection** | dsniff toolkit |
| **Platform** | Unix/Linux |
| **Purpose** | MAC flooding — CAM table overflow |
| **Rate** | 131,000 forged MAC entries per minute |
| **Default packet size** | 1500 bytes |
| `-i <interface>` | Specify network interface (e.g., eth0) |
| `-n <count>` | Number of packets to send |
| `-d <IP>` | Optional destination IP (target single host) |
| **CAM overflow result** | Switch enters hub-like repeating mode — all traffic broadcast |

```bash
macof -i eth0 -n 10          # Flood 10 packets on eth0
macof -i eth0 -d 10.10.1.11  # Target specific host
```

---

### Yersinia Quick Reference

| Item | Value |
|---|---|
| **Launch command** | `yersinia -I` |
| **F2** | Switch to DHCP protocol mode |
| **x** | Show available attacks for current protocol |
| **1** (in DHCP mode) | Launch DHCP starvation (sends DISCOVER packets) |
| **h** | Help menu |
| **q** | Quit / back |
| **DHCP source port** | **68** (DHCP client port) |
| **Attack mechanism** | Sends DISCOVER packets with random spoofed MACs |
| **Result** | IP pool exhausted → legitimate clients denied leases → DoS |

---

### Wireshark Display Filters

| Filter | Captures |
|---|---|
| `http.request.method == POST` | HTTP form submissions — credential hunting |
| `http.request.method == GET` | HTTP GET requests |
| `ftp` | All FTP traffic |
| `telnet` | All Telnet traffic |
| `smtp` | All SMTP traffic |
| `arp` | All ARP packets — detect poisoning |
| `dns` | All DNS queries/responses |
| `tcp.port == 80` | All TCP port 80 traffic |
| `ip.addr == <IP>` | All traffic to/from specific IP |

**Credential extraction path:** Filter `http.request.method == POST` → Edit → Find Packet → String → search `pwd` → expand **HTML Form URL Encoded** node

---

### ARP Poisoning Detection Settings (Wireshark)

| Setting | Location |
|---|---|
| Enable ARP storm detection | Edit → Preferences → Protocols → ARP/RARP → "Detect ARP request storms" |
| Enable duplicate IP detection | Edit → Preferences → Protocols → ARP/RARP → "Detect duplicate IP address configuration" |
| View poisoning alerts | Analyze → Expert Information → Warning (Yellow) |
| Alert message | `"Duplicate IP address configured (x.x.x.x)"` |

**Expert Information Severity:**

| Color | Level | When Seen |
|---|---|---|
| Red | Error | Malformed/protocol error packets |
| **Yellow** | **Warning** | **ARP poisoning duplicate IP alerts** |
| Cyan | Note | Notable but benign events |
| Grey | Chat | Normal connection events |

---

### Promiscuous Mode Detection — 3 Methods

| Method | How It Works |
|---|---|
| **Ping Method** | Send ping with wrong MAC but correct IP — promiscuous NIC accepts it and host responds; normal NIC discards it |
| **DNS Method** | Monitor for reverse DNS lookup spikes — sniffers generate extra DNS queries for captured IPs |
| **ARP Method** | Send non-broadcast ARP — promiscuous NIC caches and responds; normal NIC ignores non-addressed ARP |

**Nmap detection:**

```bash
nmap --script=sniffer-detect <target_IP>
# Returns: "Likely in promiscuous mode (tests: 11111111)" if positive
```

---

### Key Exam Traps and Distinctions

| Trap | Correct Answer |
|---|---|
| Hub sniffing requires active techniques? | **No** — hub = passive sniffing only. Switch = active required. |
| MAC flooding just fills memory? | **No** — it causes the switch to **fail open and act like a hub** (broadcast mode). That is the attack outcome. |
| DHCP starvation steals credentials? | **No** — it causes **DoS by exhausting the IP pool**. Credentials come from the rogue DHCP follow-on attack. |
| ARP poisoning = DoS? | **No** — ARP poisoning = **MITM position** (intercept traffic between two hosts). It can cause DoS but the primary purpose is interception. |
| ARP poisoning shows as Error in Wireshark? | **No** — it shows as **Warning (Yellow)**, not Error (Red). |
| Remote Wireshark capture port? | **2002** — not 22, not 80, not 443. |
| Yersinia DHCP source port? | **68** (DHCP client port). |
| sniffer-detect script detects sniffer apps? | **No** — it detects **promiscuous mode on the NIC**. Any sniffer must put NIC in promiscuous mode, but the script tests NIC state, not the app. |
| CAM table full name? | **Content Addressable Memory** — the switch's MAC address-to-port mapping table. |
| macof rate? | **131,000 forged MAC entries per minute**. |
| macof toolkit? | Part of the **dsniff** collection. |

---

### Tool Summary

| Tool | Platform | Primary Use | Key Command / Note |
|---|---|---|---|
| **macof** | Linux | MAC flooding | `macof -i eth0 -n 10`; dsniff suite; 131K MAC/min |
| **Yersinia** | Linux | DHCP starvation + L2 protocol attacks | `yersinia -I`; F2=DHCP, x=attacks, 1=starvation; port 68 |
| **Wireshark** | Win/Linux | Packet capture and analysis | Filter: `http.request.method == POST`; remote capture via port 2002 |
| **tshark** | Win/Linux | CLI Wireshark equivalent | Same filter syntax as Wireshark |
| **Cain & Abel** | Windows | ARP poisoning (APR), credential sniffing | APR tab → Start/Stop APR; Windows-only |
| **hping3** | Linux | Packet crafting / traffic generation | `hping3 <IP> -c 100000`; used to generate ICMP traffic |
| **Nmap sniffer-detect** | Cross-platform | Promiscuous mode detection | `nmap --script=sniffer-detect <IP>` |
