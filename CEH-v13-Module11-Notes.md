---
tags:
  - CEH-v13
  - session-hijacking
  - MITM
  - caido
  - hetty
  - bettercap
  - wireshark
  - ARP-poisoning
  - HTTP-interception
  - web-proxy
  - MITRE-T1563
  - MITRE-T1557
aliases:
  - CEH Module 11 Session Hijacking
  - Session Token Theft
  - HTTP Session Hijacking
date: 2026-06-24
---

# Session Hijacking

## Overview

**Session hijacking** is the exploitation of a valid session token to establish an unauthorized connection with a target server — bypassing authentication entirely. The attacker steals or guesses a legitimate **session ID**, which the server then treats as belonging to an authenticated user.

**Goal:** Not to crack credentials, but to reuse a pre-authenticated session token so the server believes the attacker is the legitimate user.

> [!important] Application vs Network Level
> - **Application-level hijacking** — stealing HTTP session cookies/tokens (e.g., intercepting `Set-Cookie` headers, modifying GET/POST requests)
> - **Network-level hijacking** — TCP sequence number prediction or injection; mitigated by **IPsec, SSL/TLS, SSH**

### Active vs Passive Hijacking

| Type | Attacker Behavior |
|---|---|
| **Active** | Takes over the session; sends commands/requests as the victim |
| **Passive** | Monitors and records session traffic silently without taking control |

---

## Session Hijacking Phases (CEH Three-Phase Model)

Session hijacking follows a structured attack lifecycle:

### Phase 1 — Tracking the Connection
- Attacker uses a **network sniffer** to track victim ↔ host communication
- Alternatively, uses **Nmap** to scan the network for targets with **predictable TCP sequence numbers**
- Goal: identify an active, authenticated session to target

### Phase 2 — Desynchronizing the Connection
- Attacker creates a **desynchronized state** between client and server
- Desynchronization occurs when: `server's sequence number ≠ client's acknowledgment number` (or vice versa)
- Achieved via: sending forged packets that shift the sequence/ACK counters out of sync, causing the legitimate client's packets to be dropped

### Phase 3 — Injecting the Attacker's Packet
- Once the legitimate connection is disrupted, the attacker injects packets to:
  - Impersonate the client to the server (active takeover)
  - Position themselves as **man-in-the-middle** — reading and injecting data in both directions

> [!important] Exam Tip — Desynchronization
> CEH tests the desynchronization concept: the attack succeeds when the server accepts the attacker's forged sequence number and drops the legitimate client's (now out-of-sequence) packets.

---

## Tool 1: Caido — Session Hijacking via HTTP Proxy Interception

**Caido** is a web application security proxy — a modern alternative to Burp Suite. It intercepts, inspects, and modifies HTTP/HTTPS requests and responses in transit.

### Key Capabilities
- **Intercept** — capture requests/responses before they are forwarded; toggle between `Forwarding` (pass-through) and `Queuing` (hold for inspection)
- **History / Sitemap** — browse all proxied traffic
- **Automate** — replay requests against large wordlists for fuzzing
- **Forward / Tamper** — modify captured requests before forwarding them to the server

### Attack Scenario: HTTP Request Manipulation (MITM Redirect)
1. Attacker runs Caido listening on **all interfaces (`0.0.0.0`) port `8080`**
2. Victim's browser proxy is configured to point at **attacker IP:8080**
3. Caido captures each outgoing HTTP request from the victim
4. Attacker switches Intercept to **Queuing** mode — requests are held
5. In captured `GET` requests: the `Host` header and URL path are modified (e.g., `www.moviescope.com` → `www.goodshopping.com`)
6. Attacker clicks **Forward** — modified request is sent to the server
7. Victim's browser renders the attacker-chosen content while the address bar still shows the original URL

**Caido intercept location:** Responses tab is located under the **Intercept** section in the left navigation pane.

> [!warning] Prerequisite: Proxy Trust
> For HTTPS interception, the victim must import Caido's CA certificate (`http://<attacker_IP>:8080/ca.crt`) and trust it. Without this, the browser shows an SSL error.

### Caido Proxy Configuration (Victim Side)
- Firefox: Settings → Search `proxy` → Manual Proxy Configuration → HTTP Proxy: `<attacker_IP>`, Port: `8080`, check **Also use this proxy for HTTPS**
- Import CA cert: Firefox → Settings → View Certificates → Authorities → Import → select `ca.crt` → Trust this CA to identify websites

---

## Tool 2: Hetty — HTTP Credential Capture via Proxy Logging

**Hetty** is an open-source HTTP toolkit — positioned as a free alternative to **Burp Suite Pro**. It runs as a local binary and exposes a web dashboard.

### Key Capabilities
- **MITM proxy** — intercepts all HTTP traffic from proxied clients
- **Proxy Logs** — stores all captured HTTP requests and responses with full body content
- **Manual request editor** — create, edit, and replay HTTP requests
- **Project-based organization** — separate captures per engagement

### Accessing the Dashboard
```
http://localhost:8080
```

### Attack Scenario: Credential Capture via POST Interception
1. Attacker runs `hetty.exe` — a Command Prompt window appears and the service initializes
2. Attacker opens `http://localhost:8080` → Hetty dashboard → creates a new project
3. Victim's system proxy is configured to point to attacker IP:8080
4. Victim browses to a login page (e.g., `http://www.moviescope.com`) and submits credentials
5. In Proxy Logs → find the **POST** request to the login endpoint
6. Select the POST entry → **Body** tab (in the lower panel) → plaintext credentials are visible

> [!important] Why POST Bodies Are Captured
> HTTP POST bodies are not visible in the URL bar or address line — but **any proxy in the traffic path** has full access to the body. **HTTPS prevents this**, but if the proxy is trusted (or the site is HTTP), credentials are exposed in plain text.

### Hetty Proxy Configuration (Victim Side — Windows)
- Chrome Settings → System → Open your computer's proxy settings
- Manual proxy setup → **Use a proxy server: On** → Address: `<attacker_IP>`, Port: `8080` → Save

---

## Tool 3: bettercap — ARP Poisoning and Network Sniffing

**bettercap** is a comprehensive network attack and monitoring framework. It automates ARP poisoning, host discovery, and packet sniffing — enabling MITM positioning at the network layer.

### Launch

```bash
sudo su
bettercap -iface eth0
```

| Flag | Purpose |
|---|---|
| `-iface` | Bind to a specific network interface (e.g., `eth0`) |

### Core Modules

```bash
net.probe on      # Send probe packets to each IP in subnet — forces ARP responses, populates host list
net.recon on      # Periodically reads the ARP table — identifies and tracks active hosts on the LAN
net.sniff on      # Sniff all network traffic traversing the interface
```

> [!important] Module Order Matters
> `net.probe` → populates the ARP table → `net.recon` reads it to build the host list → `net.sniff` captures traffic. Run in this sequence.

### What bettercap Does (Mechanically)
- Sends **ARP broadcast requests** claiming to be each target's gateway
- Victim's ARP cache is poisoned → victim sends all traffic to the attacker's MAC
- Attacker forwards traffic to the real gateway (MITM position)
- All packets flow: `Victim → Attacker → Gateway → Internet` and back

---

## Detecting Session Hijacking with Wireshark

### Detection Method: Manual (ARP Flood Analysis)

**Indicator:** A high volume of **ARP request packets** from a single IP address is the primary indicator of an ARP-poisoning-based session hijack attempt.

**Why:** bettercap (and similar tools) sends ARP requests/broadcasts to every IP in the subnet. A host legitimately ARP-queries only for IPs it needs to communicate with. A host generating hundreds of ARP requests for all subnet IPs is either scanning or poisoning.

**Wireshark filter to isolate ARP traffic:**
```
arp
```

**What to look for:**
- Single source IP generating ARP requests for many different destination IPs
- Gratuitous ARP replies (unsolicited ARP responses updating ARP caches)
- Source IP (e.g., `10.10.1.13`) claiming to be the gateway MAC address for every host

> [!important] Exam Answer
> **Protocol that indicates session hijacking in Wireshark = ARP**. A flood of ARP requests from a single attacker IP (e.g., `10.10.1.13`) signals an ARP poisoning/MITM attempt — the precursor to session hijacking at the network layer.

### Detection Method: Automatic (IDS/IPS)

| Method | Mechanism |
|---|---|
| **IDS (Intrusion Detection System)** | Monitors incoming traffic; generates **alert** when a packet matches an attack signature in its database |
| **IPS (Intrusion Prevention System)** | Like IDS but actively **blocks** the matching traffic from entering the network |

---

## Attack Chain Comparison: Caido vs Hetty vs bettercap

| Aspect | Caido | Hetty | bettercap |
|---|---|---|---|
| **Layer** | Application (HTTP/HTTPS) | Application (HTTP) | Network (ARP/Layer 2) |
| **Primary use** | Request modification in transit | Credential/traffic logging | ARP poisoning + packet sniffing |
| **Requires victim cooperation** | Yes (proxy configured) | Yes (proxy configured) | No (network-level, transparent) |
| **HTTPS capable** | Yes (with CA cert import) | HTTP only (without TLS bypass) | Captures pre-encryption at app layer with HSTS bypass modules |
| **CEH open-source alternative to** | Burp Suite | Burp Suite Pro | Ettercap / Cain & Abel |

---

## Countermeasures and Defenses

| Defense | Addresses |
|---|---|
| **HTTPS everywhere (TLS)** | Encrypts session tokens in transit — prevents plaintext capture |
| **Secure + HttpOnly cookies** | `Secure` flag prevents cookie transmission over HTTP; `HttpOnly` blocks JavaScript access |
| **Short session token expiry** | Reduces hijack window even if token is stolen |
| **Token regeneration after login** | New session ID post-authentication invalidates pre-auth tokens |
| **IPsec** | Encrypts network-layer traffic — mitigates TCP sequence injection |
| **SSH tunneling** | Encrypts application traffic end-to-end |
| **ARP inspection (DAI)** | Switch-level Dynamic ARP Inspection — validates ARP packets against DHCP snooping table |
| **IDS/IPS with ARP anomaly rules** | Automatically detects and blocks ARP flood/poisoning |
| **VPN** | Encrypts all traffic — makes network-level sniffing useless |

---

## MITRE ATT&CK Mapping

| Technique | ID | Tool |
|---|---|---|
| **Steal Web Session Cookie** | T1539 | Caido, Hetty |
| **Man-in-the-Middle** | T1557 | bettercap, Caido |
| **ARP Cache Poisoning** | T1557.002 | bettercap |
| **Network Sniffing** | T1040 | bettercap, Wireshark |
| **Remote Service Session Hijacking** | T1563 | Active TCP hijacking |

---

## Exam Cheatsheet

### Session Hijacking Key Concepts

| Concept | Detail |
|---|---|
| **Session ID purpose** | Identifies an already-authenticated user to the server — stealing it bypasses login |
| **Active hijacking** | Attacker takes over the session and interacts with the server |
| **Passive hijacking** | Attacker only monitors/records — does not interact |
| **Desynchronization** | Server seq ≠ client ACK → legitimate packets dropped → attacker injects own packets |
| **Application-level** | Targets HTTP session cookies/tokens |
| **Network-level** | Targets TCP sequence numbers; countered by IPsec/SSL/SSH |

### Three-Phase Model

| Phase | Action |
|---|---|
| 1. Tracking | Sniff or Nmap scan for predictable TCP sequences |
| 2. Desynchronizing | Shift seq/ACK numbers so server drops legitimate client packets |
| 3. Injecting | Send forged packets as the authenticated client |

### Tool Quick Reference

| Tool | Port | Dashboard | Key Feature |
|---|---|---|---|
| **Caido** | 8080 | App window | Intercept tab → Forwarding/Queuing toggle; modify requests in flight |
| **Hetty** | 8080 | `http://localhost:8080` | Proxy Logs → POST → Body tab shows captured credentials |
| **bettercap** | CLI | Terminal | `net.probe on` → `net.recon on` → `net.sniff on` |
| **Wireshark** | N/A | GUI | `arp` filter → ARP flood from single IP = session hijack indicator |

### bettercap Command Sequence

```bash
bettercap -iface eth0    # bind to interface
net.probe on             # discover hosts via probes
net.recon on             # read ARP table, track live hosts
net.sniff on             # begin sniffing all network traffic
```

### Detection Techniques

| Method | Tool | Indicator |
|---|---|---|
| **Manual** | Wireshark | High-volume ARP requests from single IP |
| **Automatic** | IDS | Signature match → alert generated |
| **Automatic** | IPS | Signature match → traffic **blocked** |

### High-Yield Exam Distinctions

| Pair | Key Difference |
|---|---|
| Caido vs Hetty | Caido = real-time intercept + modify; Hetty = log and capture only (no live modification in this lab) |
| IDS vs IPS | IDS = alerts only; IPS = **blocks** traffic |
| Active vs Passive hijack | Active = interact; Passive = monitor only |
| `net.probe` vs `net.recon` | probe = sends packets to discover hosts; recon = reads ARP table |
| ARP poisoning detection | Wireshark ARP filter + high request volume from single IP |
| Hetty dashboard URL | `http://localhost:8080` (loopback, not attacker IP) |
| Caido CA cert download path | `http://<attacker_IP>:8080/ca.crt` |
