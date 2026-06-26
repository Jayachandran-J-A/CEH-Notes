---
tags:
  - CEH-v13
  - wireless-hacking
  - WPA2
  - WEP
  - aircrack-ng
  - airodump-ng
  - airmon-ng
  - aireplay-ng
  - wireshark
  - 802.11
  - four-way-handshake
  - deauthentication
  - evil-twin
  - rogue-AP
  - wireless-attacks
aliases:
  - Wireless Network Hacking
  - Module 16
  - Aircrack-ng WPA2
date: 2026-06-25
---

# Hacking Wireless Networks — Module 16

## Overview

Wireless networks transmit data via **radio frequency (RF)** — packets are airborne and available to anyone in range with the right hardware. The absence of a physical medium is the fundamental security challenge.

**IEEE 802.11** is the standard governing WLANs. Understanding the standard variants and encryption mechanisms is foundational to wireless pentesting.

---

## IEEE 802.11 Standards Reference

| Standard | Frequency | Max Speed | Notes |
|---|---|---|---|
| **802.11a** | 5 GHz | 54 Mbps | Older; less interference |
| **802.11b** | 2.4 GHz | 11 Mbps | First widely deployed |
| **802.11g** | 2.4 GHz | 54 Mbps | Backward compatible with 802.11b |
| **802.11n** (Wi-Fi 4) | 2.4/5 GHz | 600 Mbps | MIMO antennas |
| **802.11ac** (Wi-Fi 5) | 5 GHz | ~3.5 Gbps | MU-MIMO |
| **802.11ax** (Wi-Fi 6) | 2.4/5/6 GHz | ~9.6 Gbps | OFDMA; improved dense environments |

---

## Wireless Encryption Protocols

| Protocol | Year | Encryption | Key Length | Security Status |
|---|---|---|---|---|
| **WEP** | 1997 | RC4 (stream cipher) | 64/128-bit | ❌ Broken — crackable in minutes |
| **WPA** | 2003 | TKIP (RC4-based) | 128-bit | ❌ Deprecated — vulnerable to TKIP attacks |
| **WPA2-Personal** | 2004 | CCMP/AES | 128-bit | ⚠️ Vulnerable to offline dictionary attack on 4-way handshake |
| **WPA2-Enterprise** | 2004 | CCMP/AES + 802.1X/EAP | 128-bit | ✅ Strong — per-user auth via RADIUS |
| **WPA3-Personal** | 2018 | SAE (Dragonfly) | 192-bit | ✅ Resistant to offline dict attacks; forward secrecy |
| **WPA3-Enterprise** | 2018 | GCMP-256 | 256-bit | ✅ Strongest current standard |

> [!important] Exam Tip — WPA2 Encryption
> **WPA2** uses **CCMP (Counter Mode with CBC-MAC Protocol)** based on **AES**. This is mandatory per the standard. WPA used TKIP (RC4). CEH frequently tests: WPA2 encryption = **AES-CCMP**. WPA encryption = **TKIP**.

### WEP Weaknesses (Why WEP is Broken)

- Uses **RC4 stream cipher** with a 24-bit **Initialization Vector (IV)** — IV space too small, reuse is inevitable
- IV reuse allows statistical attacks to recover the key with enough captured packets (~5,000–10,000 IVs)
- No message integrity protection — frames can be forged
- Static keys — no per-session key negotiation

---

## Wireless Terminology

| Term | Definition |
|---|---|
| **SSID** | Service Set Identifier — human-readable network name broadcasted by AP |
| **BSSID** | Basic Service Set Identifier — MAC address of the access point radio |
| **ESSID** | Extended SSID — same SSID across multiple APs in a distributed network |
| **AP (Access Point)** | Device bridging wireless clients to a wired network |
| **Infrastructure mode** | Clients connect via an AP (most common) |
| **Ad-hoc mode** | Peer-to-peer; no AP required |
| **Monitor mode** | NIC captures ALL 802.11 frames (not just frames addressed to it) |
| **Managed mode** | Normal NIC operation — only receives frames addressed to it |
| **Channel** | 2.4 GHz has 14 channels (1–14); 1, 6, 11 are non-overlapping |

---

## WPA2 Four-Way Handshake

The **4-way handshake** is the critical attack target for WPA2 cracking. It occurs when a client authenticates to an AP. Capturing it allows **offline dictionary attacks** to recover the PSK (Pre-Shared Key).

```
Client                                    Access Point
  |                                            |
  |  ←── EAPOL Message 1 (ANonce) ────────────|
  |                                            |
  |  ─── EAPOL Message 2 (SNonce + MIC) ──────→|
  |                                            |
  |  ←── EAPOL Message 3 (GTK + MIC) ─────────|
  |                                            |
  |  ─── EAPOL Message 4 (ACK) ───────────────→|
  |                                            |
         PTK derived from PSK + ANonce + SNonce + MACs
```

- **PTK (Pairwise Transient Key)** = derived from the PSK + both nonces + both MAC addresses
- Capturing **messages 2 & 3** (or any 2 containing MIC) is sufficient for offline cracking
- Attacker captures the handshake, then tests PSK candidates from a wordlist

### Forcing a Handshake Capture (Deauth Attack)

In real engagements (not this lab's pre-captured file), attackers force clients to re-authenticate:

```bash
# Step 1: Enable monitor mode
airmon-ng start wlan0

# Step 2: List nearby APs and capture traffic on target channel
airodump-ng -c [channel] --bssid [target_BSSID] -w capture wlan0mon

# Step 3: Deauthenticate a connected client (forces re-authentication + handshake)
aireplay-ng --deauth 10 -a [AP_BSSID] -c [client_MAC] wlan0mon
# --deauth 10 = send 10 deauth frames
# -a = AP BSSID
# -c = specific client MAC (omit to broadcast deauth to all clients)

# Handshake appears in airodump-ng terminal: "WPA handshake: [BSSID]"
```

---

## Phase 1: Wireless Traffic Analysis

### 802.11 in Wireshark

**Wireshark** with **Npcap** (Windows) or **libpcap** (Linux) can analyze captured 802.11 frames. In live capture with a wireless adapter in monitor mode, Wireshark captures:

- **Management frames** — Beacon, Probe Request/Response, Authentication, Association, Deauthentication
- **Control frames** — ACK, RTS, CTS
- **Data frames** — actual user data (encrypted payload)

### Radiotap Header

The **Radiotap header** is prepended to 802.11 frames by the capture driver and contains:
- Signal strength (dBm RSSI)
- Noise floor
- Data rate / MCS index
- Channel frequency
- Frame flags (FCS valid/invalid)

### Key Wireshark Filters for Wireless Analysis

```wireshark
# Show only 802.11 frames
wlan

# Filter by BSSID (AP MAC)
wlan.bssid == aa:bb:cc:dd:ee:ff

# Management frames only (beacons, probes, auth, deauth)
wlan.fc.type == 0

# Control frames
wlan.fc.type == 1

# Data frames
wlan.fc.type == 2

# Deauthentication frames specifically
wlan.fc.type_subtype == 0x000c

# WPA handshake (EAPOL frames)
eapol

# Probe requests (SSIDs clients are looking for)
wlan.fc.type_subtype == 4
```

> [!important] Exam Tip
> **802.11** is the protocol identifier for wireless packets in Wireshark. Capturing on a standard wired interface shows Ethernet frames — capturing on a wireless adapter in monitor mode shows **802.11** frames. This is the answer to the lab question (Q16.1.1.1).

### Other Wireless Traffic Analyzers

| Tool | Notes |
|---|---|
| **AirMagnet WiFi Analyzer PRO** | Commercial; layer 1/2 analysis, interference detection |
| **OmniPeek** | Commercial protocol analyzer with wireless decode |
| **CommView for Wi-Fi** | Windows-based; VoIP analysis, 802.11 decode |
| **SteelCentral Packet Analyzer** | Enterprise traffic analysis |

---

## Phase 2: Wireless Attacks

### Wireless Attack Types (CEH Taxonomy)

| Attack | Description |
|---|---|
| **Fragmentation Attack** | Obtains 1,500 bytes of **PRGA (Pseudo Random Generation Algorithm)** keystream; used to forge ARP packets or inject custom packets against WEP |
| **MAC Spoofing Attack** | Attacker clones an authenticated client's MAC to bypass MAC filtering on the AP |
| **Disassociation Attack** | Destroys the connectivity between client and AP — a form of wireless DoS |
| **Deauthentication Attack** | Floods client(s) with forged deauth frames; disconnects them from the AP; used to force WPA handshake re-capture |
| **MITM Attack** | Intercept/modify traffic between wireless client and AP or internet |
| **Wireless ARP Poisoning** | Corrupt ARP cache to associate attacker's MAC with a legitimate IP — hijacks traffic |
| **Rogue Access Point** | Unauthorized AP installed on the network by attacker; not under admin control; used to intercept traffic |
| **Evil Twin** | AP that mimics a legitimate AP's SSID — tricks clients into connecting to attacker's AP |
| **Wi-Jacking** | Gaining access to a large number of wireless networks simultaneously |
| **Wardriving** | Driving around to discover and map wireless networks using a laptop + antenna |
| **Warchalking** | Marking discovered wireless networks using chalk symbols on physical locations |

> [!important] Exam Tip — Rogue AP vs Evil Twin
> - **Rogue AP** = unauthorized AP placed inside the network by an insider threat or attacker who gained physical access; connects to the internal LAN
> - **Evil Twin** = AP set up outside the network mimicking the SSID of a legitimate AP; tricks users into connecting to the wrong AP
> These are distinct attack types. CEH tests this distinction frequently.

---

## Aircrack-ng Suite

**Aircrack-ng** is a comprehensive wireless auditing toolkit. It consists of multiple tools that work together for a complete wireless attack workflow.

### Aircrack-ng Suite Components

| Tool | Purpose |
|---|---|
| **airmon-ng** | Enable/disable monitor mode on wireless interfaces |
| **airodump-ng** | Packet capture — discovers APs, captures handshakes, records BSSID/SSID/channel |
| **aireplay-ng** | Packet injection — deauth attacks, fake authentication, ARP replay |
| **aircrack-ng** | Password cracker — cracks WEP keys and WPA/WPA2 PSK from captured handshakes |
| **airdecap-ng** | Decrypt captured WEP/WPA files |
| **packetforge-ng** | Create custom encrypted packets (used with fragmentation attacks) |
| **airbase-ng** | Multi-purpose tool — set up fake APs (evil twin), MITM |

### Complete WPA2 Cracking Workflow

#### In Real Engagements (with physical wireless adapter)

```bash
# Step 1: Check wireless interfaces
airmon-ng

# Step 2: Kill conflicting processes
airmon-ng check kill

# Step 3: Enable monitor mode
airmon-ng start wlan0
# Creates wlan0mon interface

# Step 4: Survey nearby APs
airodump-ng wlan0mon

# Step 5: Target a specific AP and capture on its channel
airodump-ng -c [channel] --bssid [target_BSSID] -w wpa2capture wlan0mon
# -c = channel
# --bssid = filter to target AP only
# -w = output file prefix

# Step 6: Force re-authentication (in separate terminal)
aireplay-ng --deauth 10 -a [AP_BSSID] -c [client_MAC] wlan0mon

# Step 7: Confirm handshake captured
# airodump-ng shows: "WPA handshake: [BSSID]" in top-right

# Step 8: Crack the handshake
aircrack-ng -a2 -b [target_BSSID] -w /path/to/wordlist.txt wpa2capture-01.cap
```

#### In CEH Lab (pre-captured .cap file)

```bash
aircrack-ng -a2 -b [BSSID] -w /path/to/Wordlist/password.txt '/path/Sample Captures/WPA2crack-01.cap'
```

### aircrack-ng Flag Reference

| Flag | Meaning |
|---|---|
| `-a` | Attack mode: `1` = WEP, `2` = WPA/WPA2 |
| `-a2` | WPA/WPA2 cracking mode |
| `-b` | Target BSSID (MAC address of AP) |
| `-w` | Wordlist file path |
| `-e` | Target ESSID (network name) — use instead of `-b` if needed |
| `-q` | Quiet mode (less output) |
| `[capture.cap]` | Path to captured .cap file containing the handshake |

**Success output:**
```
KEY FOUND! [ password_value ]
```

### airodump-ng Output Fields

| Column | Meaning |
|---|---|
| **BSSID** | MAC address of the AP |
| **PWR** | Signal strength (dBm — higher negative = weaker) |
| **Beacons** | Number of beacon frames received |
| **#Data** | Number of data packets captured |
| **CH** | Channel the AP operates on |
| **ENC** | Encryption type (WEP / WPA / WPA2 / WPA3 / OPN) |
| **CIPHER** | Cipher used (CCMP / TKIP / WEP) |
| **AUTH** | Authentication type (PSK / MGT for Enterprise) |
| **ESSID** | Network name (SSID) |

---

## WPA2 Cracking Mechanics

### Why Dictionary Attacks Work Against WPA2-Personal

1. AP and client derive the **PMK (Pairwise Master Key)** from: `PMK = PBKDF2(PSK, SSID, SSIDlen, 4096, 256)`
2. PMK is used to derive the **PTK** during the 4-way handshake
3. The handshake contains a **MIC (Message Integrity Code)** that is a function of the PTK
4. Attacker captures handshake → tests each password candidate from wordlist → derives candidate PMK/PTK → checks if MIC matches

**Without the correct PSK, the MIC verification fails. With the correct PSK, KEY FOUND.**

### PMKID Attack (WPA2 — No Client Required)

A newer WPA2 attack that doesn't require capturing a client handshake:
- PMKID is transmitted in the first EAPOL frame from the AP
- `PMKID = HMAC-SHA1-128(PMK, "PMK Name" + AP_MAC + STA_MAC)`
- Attackers can request this from the AP without a connected client
- Tool: `hcxdumptool` (capture PMKID) + `hashcat` (crack)

> [!note] PMKID vs Handshake
> PMKID attack only requires one frame from the AP (no client needed). Traditional handshake capture requires an active client to connect or be deauthenticated. Both result in offline dictionary cracking.

---

## Other WPA2/WEP Cracking Tools

| Tool | Notes |
|---|---|
| **Hashcat** | GPU-accelerated password cracker; supports WPA-PBKDF2-PMKID+EAPOL hash mode (-m 22000) |
| **Cowpatty** | WPA-PSK dictionary/rainbow table cracker; generates precomputed hash tables with `genpmk` |
| **Portable Penetrator** | Commercial wireless auditing tool |
| **Fern Wi-Fi Cracker** | GUI-based wireless attack tool on Kali/Parrot |
| **WepCrackGui** | GUI frontend for WEP cracking |

---

## Defense and Countermeasures

### Wireless Network Hardening

| Control | Description |
|---|---|
| **Use WPA3** | Strongest current standard; SAE prevents offline dictionary attacks |
| **Use WPA2-Enterprise** | Per-user authentication via RADIUS/802.1X — PSK not used |
| **Strong PSK** | Long, random passphrase (20+ characters); defeats dictionary attacks |
| **Disable WPS** | WPS PIN is vulnerable to brute force (8 digits, split into two 4-digit halves = ~11,000 attempts) |
| **MAC Filtering** | Weak — easily bypassed via MAC spoofing; use as supplementary control only |
| **Hidden SSID** | Not a security control — SSID is visible in probe requests and association frames |
| **WIPS (Wireless IPS)** | Detects rogue APs, deauth floods, evil twins |
| **Wireless IDS** | Monitor for deauth storms, unusual probe patterns, BSSID conflicts |
| **Client Isolation** | Prevents wireless clients from communicating directly with each other |
| **Disable Management Frame Protection** check | Enable **802.11w (MFP)** — encrypts deauth/disassoc management frames, preventing deauth attacks |

> [!important] Exam Tip — WPS Vulnerability
> **WPS (Wi-Fi Protected Setup)** is vulnerable to brute force because the 8-digit PIN is validated in two halves independently — effectively only 10^4 + 10^3 = ~11,000 guesses needed. Tool: **Reaver** or **Bully**. CEH tests this as a known WPA2 bypass vector.

> [!warning] Hidden SSID Myth
> **Hiding the SSID provides NO real security.** The SSID is still transmitted in Probe Request frames from clients and in Probe Response/Association frames. Passive monitoring reveals it immediately.

---

## Exam Cheatsheet

### Wireless Encryption Quick Reference

| Protocol | Encryption | Status |
|---|---|---|
| WEP | RC4 + 24-bit IV | ❌ Broken |
| WPA | TKIP (RC4) | ❌ Deprecated |
| WPA2-Personal | **AES-CCMP** | ⚠️ Vulnerable to handshake dict attack |
| WPA2-Enterprise | AES-CCMP + 802.1X | ✅ Strong |
| WPA3-Personal | SAE (Dragonfly) | ✅ Forward secrecy |

### Aircrack-ng Suite Commands

| Command | Purpose |
|---|---|
| `airmon-ng start wlan0` | Enable monitor mode → creates `wlan0mon` |
| `airmon-ng check kill` | Kill processes that interfere with monitor mode |
| `airodump-ng wlan0mon` | Survey all nearby APs |
| `airodump-ng -c [ch] --bssid [MAC] -w out wlan0mon` | Targeted capture on specific AP |
| `aireplay-ng --deauth 10 -a [AP] -c [client] wlan0mon` | Send 10 deauth frames to force handshake |
| `aircrack-ng -a2 -b [BSSID] -w wordlist.txt capture.cap` | Crack WPA2 with dictionary |

### aircrack-ng Flags

| Flag | Meaning |
|---|---|
| `-a1` | WEP cracking mode |
| `-a2` | WPA/WPA2 cracking mode |
| `-b` | Target BSSID (AP MAC) |
| `-w` | Wordlist path |
| `-e` | Target ESSID (network name) |

### Wireless Attack Types

| Attack | Key Detail |
|---|---|
| Fragmentation | Obtains **1,500 bytes of PRGA** keystream (WEP) |
| Deauthentication | Forged deauth frames; forces client to reconnect → captures handshake |
| Disassociation | Destroys client–AP connectivity (wireless DoS) |
| MAC Spoofing | Clone authenticated MAC to bypass MAC filter |
| Rogue AP | Unauthorized AP **inside** network (insider/physical attacker) |
| Evil Twin | Fake AP **mimicking legitimate SSID** (outside/remote attacker) |
| MITM | Intercept wireless traffic between client and AP |
| Wardriving | Map wireless networks while mobile (car + antenna + laptop) |

### Key Distinctions for CEH MCQs

| Concept | Answer |
|---|---|
| WPA2 encryption algorithm | **AES-CCMP** |
| WPA encryption algorithm | **TKIP** |
| 802.11 wireless protocol identifier in Wireshark | **802.11** |
| Radiotap header purpose | Metadata about capture — signal, rate, channel (added by driver) |
| 4-way handshake uses | Derive PTK from PSK + ANonce + SNonce + MACs |
| Aircrack-ng `-a2` | WPA/WPA2 mode |
| Rogue AP vs Evil Twin | Rogue = inside network; Evil Twin = mimics SSID from outside |
| WPS vulnerability | 8-digit PIN split into two halves = ~11,000 guesses; tool = Reaver |
| Hidden SSID security value | None — SSID visible in probe frames |
| Best defense against WPA2 dict attack | Long random PSK or switch to WPA3/WPA2-Enterprise |
| 802.11w (MFP) protects against | Deauthentication/Disassociation attacks (encrypts mgmt frames) |
| Monitor mode vs Managed mode | Monitor = captures all 802.11 frames; Managed = only own frames |
