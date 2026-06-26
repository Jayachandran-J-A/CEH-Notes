---
tags:
  - CEH-v13
  - enumeration
  - NetBIOS
  - SNMP
  - LDAP
  - NFS
  - DNS
  - SMTP
  - nbtstat
  - snmpwalk
  - active-directory
  - zone-transfer
  - nmap-scripts
  - network-enumeration
aliases:
  - CEH Module 4
  - Enumeration
  - Network Enumeration
date: 2026-06-07
---

# Enumeration

## Overview

**Enumeration** creates an **active connection** with the target system and performs directed queries to extract detailed information about network resources. It goes deeper than scanning — rather than just identifying open ports, enumeration extracts actual data from running services.

### What Enumeration Extracts
- Machine names, OSes, services, and ports
- **Network resources** (shares, printers)
- **Usernames and user groups**
- Lists of shares on individual hosts
- **Policies and passwords**
- Routing tables
- Audit and service settings
- **SNMP data and FQDN details**
- NetBIOS names, DNS records, mail users

> [!important] Legal Note
> Enumeration involves active connections to target systems. Unlike passive footprinting, this may be **illegal** depending on jurisdiction and organizational policy. Always obtain written authorization before enumerating.

### Enumeration vs Scanning
| Phase | Interaction | Depth |
|---|---|---|
| **Scanning** | Semi-active; probes ports | Open/closed ports, OS type |
| **Enumeration** | Active connection; directed queries | Usernames, shares, policies, service details |

---

## NetBIOS Enumeration

### Protocol Background
- **NetBIOS** (Network Basic Input Output System) — Windows uses it for **file and printer sharing**
- NetBIOS name = **16-character ASCII string** identifying a network device over TCP/IP
  - **First 15 characters**: device name
  - **16th character**: reserved for service/name record type (identifies the service using the name)
- Runs on Windows systems even when **not actively in use** — commonly targeted because of this
- Allows attackers to: read/write to remote systems, enumerate shares, or launch **DoS attacks**

### NetBIOS Name Table Record Types (16th character)

| Suffix (hex) | Type | Description |
|---|---|---|
| `<00>` | UNIQUE | Workstation service name |
| `<03>` | UNIQUE | Messenger service (username) |
| `<06>` | UNIQUE | RAS Server service |
| `<20>` | UNIQUE | File Server service (shares) |
| `<1B>` | UNIQUE | Domain Master Browser |
| `<1C>` | GROUP | Domain Controllers |
| `<1D>` | UNIQUE | Master Browser |

### nbtstat — Command Reference

`nbtstat` — troubleshoots NetBIOS name resolution; can enumerate NetBIOS tables, cache, and statistics.

```cmd
# Display NetBIOS name table of a REMOTE computer (by IP)
nbtstat -a 10.10.1.11

# Display NetBIOS name table of a REMOTE computer (by name)
nbtstat -A COMPUTERNAME

# List contents of NetBIOS name CACHE (local + recently resolved remote names)
nbtstat -c

# Display local NetBIOS name table and MAC address
nbtstat -n

# Display NetBIOS statistics
nbtstat -s
```

> [!important] Exam Tip
> `-a` (lowercase) = query by **IP address**. `-A` (uppercase) = query by **hostname**. The NetBIOS name cache (`-c`) can be read **without creating a null session** — no authentication required. This is a key CEH exam point.

### Net Use — Connection & Share Enumeration

```cmd
# View current connections and shared resources
net use

# Connect to a remote share (null session — no credentials)
net use \\10.10.1.11\IPC$ "" /u:""

# List shares on remote machine (after null session)
net view \\10.10.1.11
```

> [!warning] Attack Value
> **Null sessions** (connecting with empty username and password to the IPC$ share) historically allowed unauthenticated enumeration of shares, users, and groups on Windows systems. Modern Windows blocks null sessions by default, but legacy systems remain vulnerable.

---

## SNMP Enumeration

### Protocol Background
- **SNMP** (Simple Network Management Protocol) — Application layer protocol, runs on **UDP**
- Manages routers, hubs, switches, and other network devices on IP networks
- Two components:
  - **SNMP Agent** — runs on the managed network device
  - **SNMP Management Station** — queries agents to retrieve/set data
- Data is organized in a **MIB (Management Information Base)** — hierarchical database of OIDs (Object Identifiers)

### SNMP Versions

| Version | Security |
|---|---|
| **SNMPv1** | Community string only (plaintext) — no encryption |
| **SNMPv2c** | Community string (plaintext) — improved performance |
| **SNMPv3** | Authentication + encryption — most secure |

### Community Strings
- Act as **passwords** for SNMP access
- **Default public community string**: `public` (read-only access)
- **Default private community string**: `private` (read-write access)
- If defaults are not changed, attackers can read full device/system configuration

> [!important] Exam Tip
> SNMP runs on **UDP port 161** (agent queries) and **UDP port 162** (traps/notifications). Community strings are transmitted in **plaintext** in SNMPv1 and SNMPv2c — making them vulnerable to sniffing.

### SnmpWalk — Command Reference

`snmpwalk` — scans SNMP nodes and retrieves all OIDs and variables from the MIB tree starting from the root node.

```bash
# SNMPv1 enumeration with public community string
snmpwalk -v1 -c public 10.10.1.22

# SNMPv2c enumeration with public community string
snmpwalk -v2c -c public 10.10.1.22

# SNMPv3 with auth (example)
snmpwalk -v3 -l authNoPriv -u admin -a MD5 -A password 10.10.1.22
```

> `-v` = SNMP version (`1`, `2c`, or `3`); `-c` = community string

**Output reveals:**
- System description and hostname
- User accounts and credentials (if misconfigured)
- Network interfaces and IP addresses
- Running processes and installed software
- ARP and routing tables
- Traffic statistics

### Other SNMP Enumeration Tools
- **snmp-check** — `snmp-check -t 10.10.1.22 -c public`
- **Nmap NSE scripts** — `nmap -sU -p 161 --script snmp-* 10.10.1.22`
- **Metasploit** — `auxiliary/scanner/snmp/snmp_enum`

---

## LDAP Enumeration

### Protocol Background
- **LDAP** (Lightweight Directory Access Protocol) — Internet protocol for **accessing distributed directory services** over a network
- Uses **DNS** for quick lookups and fast query resolution
- Client connects to a **DSA** (Directory System Agent) on **TCP port 389** (LDAP) or **TCP port 636** (LDAPS — encrypted)
- Data transmitted between client and server using **BER** (Basic Encoding Rules)
- **Anonymous queries** are often allowed — can expose usernames, addresses, departmental details, server names

### What LDAP Enumeration Extracts
- **Usernames** and user attributes (email, department, phone)
- **Organizational structure** — OUs, DCs, CNs
- Server names and domain controllers
- **Group memberships** and policies
- User principal names (UPN)

### LDAP Directory Structure (Active Directory)

```
DC=CEH,DC=com          ← Domain Component (root)
├── CN=Users           ← Container
│   ├── CN=Jason M     ← User object
│   ├── CN=Administrator
│   └── ...
├── CN=Computers
├── OU=Finance
└── ...
```

### Active Directory Explorer (AD Explorer)
A **Sysinternals tool** — advanced AD viewer/editor. Allows:
- Browsing the entire AD database tree
- Viewing all object properties and attributes
- **Modifying** user attributes (if privileged)
- Searching with complex LDAP queries
- Saving and replaying searches

**Connection:** Enter the target DC's IP address → connects via LDAP port 389

### LDAP Enumeration Commands (Linux)

```bash
# Anonymous LDAP query — dump all objects
ldapsearch -x -h 10.10.1.22 -b "DC=CEH,DC=com"

# Enumerate users
ldapsearch -x -h 10.10.1.22 -b "CN=Users,DC=CEH,DC=com"

# Query specific user attributes
ldapsearch -x -h 10.10.1.22 -b "DC=CEH,DC=com" "(objectClass=user)" cn mail
```

### Other LDAP Tools
- **Softerra LDAP Administrator** — `https://www.ldapadministrator.com`
- **LDAP Admin Tool** — `https://www.ldapsoft.com`
- **LDAP Account Manager** — `https://www.ldap-account-manager.org`
- **LDAP Search** — `https://securityxploded.com`

> [!warning] Attack Value
> LDAP enumeration can reveal the **entire user directory** of an organization — names, email addresses, phone numbers, and organizational structure — without authentication if anonymous binding is enabled.

---

## NFS Enumeration

### Protocol Background
- **NFS** (Network File System) — allows users to **access, view, store, and update files on a remote server** as if they were local
- Remote data accessed identically to local file system access
- Runs on **port 2049** (TCP and UDP)
- NFS shares configured in `/etc/exports` (Linux)
- Misconfigured NFS exports allow **IP spoofing** to gain full access to shared files

### Enumeration Tools

#### SuperEnum
A bash script performing **basic enumeration of any open port**, including NFS port 2049.

```bash
# Navigate to SuperEnum directory
cd SuperEnum

# Create target file with IP addresses (one per line)
echo "10.10.1.19" >> Target.txt

# Run SuperEnum against target file
./superenum
# When prompted: Enter IP List filename → Target.txt

# If permission error:
chmod +x superenum
```

#### RPCScan
Communicates with **RPC services** (portmapper) to check for NFS misconfigurations. Lists:
- RPC services registered with portmapper
- Mountpoints accessible via NFS
- Directories accessible via NFS (with recursive listing option)

```bash
# Navigate to RPCScan directory
cd RPCScan

# Enumerate RPC and NFS services
python3 rpc-scan.py 10.10.1.19 --rpc

# Verify NFS port is open first
nmap -p 2049 10.10.1.19
```

> [!important] Exam Tip
> **NFS runs on port 2049**. RPC portmapper runs on **port 111**. RPCScan queries port 111 to discover what RPC services are registered, then checks if NFS (port 2049) is among them.

> [!warning] Attack Value
> If NFS exports are misconfigured (e.g., `*(rw,no_root_squash)`), an attacker can **mount the share**, read sensitive files, or **write SSH keys** to gain persistent access by spoofing an authorized IP.

---

## DNS Enumeration

### DNS Zone Transfer (AXFR)
A **zone transfer** copies the entire DNS zone file from the primary DNS server to a secondary server. If misconfigured (allowed from any IP), an attacker receives:
- All hostnames and IP mappings in the domain
- Mail server (MX) records
- Internal machine names
- Subdomains and network topology

### Zone Transfer — Linux (`dig`)

```bash
# Step 1: Find the authoritative name servers
dig ns www.certifiedhacker.com

# Step 2: Attempt zone transfer from the identified name server
dig @ns1.bluehost.com www.certifiedhacker.com axfr
```

> `ns` = query for name server records; `axfr` = zone transfer request

**Expected outcomes:**
- **Success** → Full zone dump (all DNS records) — server is misconfigured
- **Transfer failed** → Server is properly secured (zone transfers restricted)

### Zone Transfer — Windows (`nslookup`)

```cmd
nslookup

# Step 1: Query SOA record to identify primary name server
set querytype=soa
certifiedhacker.com

# Step 2: Attempt zone transfer from the primary name server
ls -d ns1.bluehost.com
```

> `set querytype=soa` — queries **Start of Authority** record, which reveals the primary name server and responsible mail address; `ls -d` — requests a zone transfer

**Expected outcomes:**
- Success → Zone data returned
- `*** DNS server refused zone transfer` → Server properly configured

> [!important] Exam Tip
> `dig axfr` (Linux) and `ls -d` in nslookup (Windows) are the two zone transfer methods CEH tests. Know both. SOA record reveals: **primary name server** + **responsible mail address** — both are commonly tested answer fields.

### Other DNS Enumeration Techniques
- `dnsenum` — automated zone transfer + brute-force subdomain enumeration
- `fierce` — DNS reconnaissance tool
- `dnsrecon` — comprehensive DNS enumeration
- `nmap --script dns-zone-transfer` — Nmap NSE zone transfer script

---

## SMTP Enumeration

### Protocol Background
- **SMTP** (Simple Mail Transfer Protocol) — internet standard for **electronic mail transmission**
- Works with **POP3** and **IMAP** for message storage/retrieval
- Uses **MX (Mail Exchange) DNS records** to direct mail
- Runs on:
  - **TCP port 25** — standard SMTP (server-to-server)
  - **TCP port 587** — submission (client-to-server, with authentication)
  - **TCP port 2525** — alternative SMTP port

### SMTP Enumeration Methods
Three SMTP commands used to verify valid users:
- **VRFY** — verifies whether a user exists on the mail server
- **EXPN** — reveals the actual delivery address of mailing lists
- **RCPT TO** — specifies the recipient; server response indicates if user exists

### Nmap SMTP Scripts

```bash
# Enumerate valid mail users on SMTP server (port 25)
nmap -p 25 --script=smtp-enum-users 10.10.1.19

# Check if the SMTP server is configured as an open relay
nmap -p 25 --script=smtp-open-relay 10.10.1.19

# List all SMTP commands supported by the target server
nmap -p 25 --script=smtp-commands 10.10.1.19
```

> [!important] Exam Tip
> **`smtp-enum-users`** uses VRFY, EXPN, and RCPT TO to discover valid usernames. An **open relay** is a misconfigured mail server that forwards email from any source — it can be exploited for **spam campaigns** and **phishing** by attackers.

> [!warning] Attack Value
> Valid usernames harvested from SMTP can be used in **password spraying** and **credential stuffing** attacks. Open relays enable attackers to send mail appearing to originate from the victim organization.

---

## Global Network Inventory (Enumeration Tool)

**Global Network Inventory** — agent-free, zero-deployment audit scanner. Scans single hosts, IP ranges, or domains without installing software on target machines.

### Data Extracted per Host
| Tab | Information |
|---|---|
| **Scan Summary** | General host overview |
| **Operating System** | Full OS name and version |
| **BIOS** | BIOS version, manufacturer, serial number |
| **NetBIOS** | NetBIOS names and services |
| **User Groups** | Local groups and members |
| **Users** | User accounts and login details |
| **Services** | Running services and their state |
| **Installed Software** | All installed applications |
| **Shares** | Shared folders and their permissions |
| **Processors / Memory / Mainboard** | Hardware details |
| **SNMP Systems** | SNMP configuration |
| **Hot Fixes** | Applied Windows patches |

---

## Enumeration Protocol Reference

| Protocol | Port | Transport | Tool(s) |
|---|---|---|---|
| **NetBIOS** | 137, 138, 139 | UDP/TCP | nbtstat, net use, Nmap |
| **SNMP** | 161 (queries), 162 (traps) | **UDP** | snmpwalk, snmp-check, Metasploit |
| **LDAP** | 389 (plain), 636 (SSL) | **TCP** | AD Explorer, ldapsearch |
| **NFS** | 2049 | TCP/UDP | RPCScan, SuperEnum, showmount |
| **RPC/Portmapper** | 111 | TCP/UDP | RPCScan, rpcinfo |
| **DNS Zone Transfer** | 53 | TCP (zone transfer) | dig, nslookup, dnsenum |
| **SMTP** | 25, 587, 2525 | **TCP** | Nmap, smtp-user-enum |
| **SMB** | 445, 139 | TCP | Nmap, enum4linux, Metasploit |

> [!important] Exam Tip
> DNS normally uses **UDP port 53** for queries, but **TCP port 53** for **zone transfers** (AXFR). This TCP vs UDP distinction is frequently tested.

---

## Defense & Detection

### Countermeasures by Protocol

**NetBIOS:**
- Disable NetBIOS over TCP/IP when not required
- Block ports 137, 138, 139 at the perimeter firewall
- Disable null session connections via registry (`RestrictAnonymous`)

**SNMP:**
- Change default community strings (`public`/`private`) to complex values
- Upgrade to **SNMPv3** (authentication + encryption)
- Restrict SNMP access to management station IPs only
- Disable SNMP if not required

**LDAP:**
- Disable **anonymous LDAP binding**
- Enforce LDAPS (port 636) for encrypted directory queries
- Implement ACLs on sensitive AD attributes

**NFS:**
- Restrict NFS exports to specific IP addresses only (`/etc/exports`)
- Avoid `no_root_squash` option
- Use NFSv4 with Kerberos authentication

**DNS:**
- **Restrict zone transfers** to authorized secondary DNS servers only
- Configure `allow-transfer { <secondary_IP>; }` in BIND config
- Use split-horizon DNS (internal vs external zone separation)

**SMTP:**
- Disable VRFY and EXPN commands on mail servers
- Configure the server to **refuse open relay**
- Implement SPF, DKIM, and DMARC records

---

## Exam Cheatsheet

### Enumeration by Protocol — Quick Reference

| Protocol | Default Port | Key Command / Tool | What It Returns |
|---|---|---|---|
| **NetBIOS** | 137-139 | `nbtstat -a <IP>` | Remote NetBIOS name table |
| **NetBIOS** | 137-139 | `nbtstat -c` | NetBIOS name cache |
| **NetBIOS** | 139/445 | `net use` | Current connections and shares |
| **SNMP v1** | 161 UDP | `snmpwalk -v1 -c public <IP>` | Full MIB tree (OIDs/variables) |
| **SNMP v2c** | 161 UDP | `snmpwalk -v2c -c public <IP>` | Full MIB tree + enhanced data |
| **LDAP** | 389 TCP | AD Explorer / `ldapsearch` | Users, groups, attributes, OUs |
| **NFS** | 2049 TCP/UDP | `python3 rpc-scan.py <IP> --rpc` | RPC services + NFS mountpoints |
| **NFS** | 2049 TCP/UDP | `./superenum` | Open ports + NFS enumeration |
| **DNS (AXFR)** | 53 TCP | `dig @<NS> <domain> axfr` | Full zone file (all DNS records) |
| **DNS (SOA)** | 53 | `nslookup → set querytype=soa` | Primary NS + responsible mail addr |
| **DNS (AXFR)** | 53 TCP | `nslookup → ls -d <NS>` | Zone transfer attempt (Windows) |
| **SMTP users** | 25 TCP | `nmap -p 25 --script=smtp-enum-users` | Valid mail user list |
| **SMTP relay** | 25 TCP | `nmap -p 25 --script=smtp-open-relay` | Open relay test |
| **SMTP cmds** | 25 TCP | `nmap -p 25 --script=smtp-commands` | Supported SMTP commands |

### nbtstat Flag Summary

| Flag | Function |
|---|---|
| `-a <IP>` | NetBIOS name table of remote host (by IP) |
| `-A <name>` | NetBIOS name table of remote host (by hostname) |
| `-c` | NetBIOS name **cache** (no auth required) |
| `-n` | Local NetBIOS name table |
| `-s` | NetBIOS session statistics |

### SNMP Key Facts

| Item | Value |
|---|---|
| Transport | **UDP** |
| Query port | **161** |
| Trap port | **162** |
| Default read community | `public` |
| Default write community | `private` |
| Secure version | **SNMPv3** (auth + encryption) |

### DNS Enumeration Commands

```bash
# Linux — find name servers
dig ns <domain>

# Linux — attempt zone transfer
dig @<nameserver> <domain> axfr

# Windows — query SOA record
nslookup → set querytype=soa → <domain>

# Windows — attempt zone transfer
nslookup → ls -d <nameserver>
```

### SMTP Ports

| Port | Use |
|---|---|
| **25** | Server-to-server SMTP (standard) |
| **587** | Client-to-server (authenticated submission) |
| **2525** | Alternate SMTP port |

### Protocol Ports Summary

| Protocol | Port | Transport |
|---|---|---|
| NetBIOS NS | 137 | UDP |
| NetBIOS DGM | 138 | UDP |
| NetBIOS SSN | 139 | TCP |
| SNMP | 161 | **UDP** |
| SNMP Traps | 162 | UDP |
| LDAP | 389 | TCP |
| LDAPS | 636 | TCP |
| NFS | 2049 | TCP/UDP |
| RPC Portmapper | 111 | TCP/UDP |
| SMTP | 25, 587, 2525 | TCP |
| DNS (queries) | 53 | UDP |
| DNS (zone xfer) | 53 | **TCP** |

> [!important] Exam Tip
> **DNS uses TCP for zone transfers** (AXFR) — not UDP. UDP is for regular queries. CEH MCQs test this transport protocol distinction repeatedly.

> [!important] Exam Tip
> **NetBIOS name = 16 characters**: first 15 = device name, 16th = **service identifier**. The 16th character suffix `<20>` identifies the **File Server service** (presence of shares). Know the common suffix values.

> [!important] Exam Tip
> **SNMP community strings** in v1/v2c are transmitted in **plaintext** — vulnerable to sniffing. The `public` community string grants **read-only** access. The `private` string grants **read-write** access. Changing these defaults is the primary SNMP hardening step.
