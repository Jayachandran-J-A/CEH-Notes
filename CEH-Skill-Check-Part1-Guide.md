---
tags:
  - CEH-v13
  - skill-check
  - part-1
  - footprinting
  - scanning
  - enumeration
  - vulnerability-analysis
  - practical
  - red-team
aliases:
  - CEH Skill Check Part 1
  - CEH Skill Check Part 1 Notes
date: 2026-06-24
---

# CEH v13 Skill Check — Part I: Recon, Scanning, Enumeration & Vulnerability Analysis

> Covers: Module 02 (Footprinting), Module 03 (Scanning), Module 04 (Enumeration), Module 05 (Vulnerability Analysis)
> 
> Machines: EH Workstation-1 (Parrot Security `attacker/toor`), EH Workstation-2 (Windows 11 `Admin/Pa$$w0rd`)
> 
> Networks in scope: `172.16.0.0/24`, `10.10.10.0/24`, `192.168.0.0/24`, `www.certifiedhacker.com`

---

## Challenge 1 — GEO Coordinates of certifiedhacker.com Webserver

**What it tests:** Passive footprinting — IP geolocation
**Format:** `NN.NNN, *NN.NNN` (Latitude, Longitude)

**Approach:**

Step 1 — Resolve the IP address of the web server:
```bash
nslookup www.certifiedhacker.com
# or
dig A www.certifiedhacker.com +short
# Note the IP address returned
```

Step 2 — Geolocate the IP using a web service or CLI:
```bash
curl ipinfo.io/<IP_ADDRESS>
# Returns: city, region, country, loc (lat,long)

# Alternative — use the web tool:
# https://www.iplocation.net
# https://whatismyipaddress.com/ip/<IP>
```

Step 3 — The `loc` field in the ipinfo response gives coordinates directly in `Latitude,Longitude` format.

> [!tip] On Parrot Security
> `curl ipinfo.io/$(dig +short A www.certifiedhacker.com)` — pipes the IP directly into the geolocation query in one command.

---

## Challenge 2 — DNS Zone Transfer for certifiedhacker.com

**What it tests:** DNS footprinting — zone transfer attempt
**Format:** `Yes` or `No`

**Approach:**

```bash
# Step 1: Find the authoritative nameservers
dig NS certifiedhacker.com

# Step 2: Attempt zone transfer against each nameserver
dig axfr certifiedhacker.com @<nameserver1>
dig axfr certifiedhacker.com @<nameserver2>

# Alternative on Windows (EH Workstation-2):
nslookup
server <nameserver_IP>
ls -d certifiedhacker.com
```

**Interpreting results:**
- If you get a list of all DNS records → Zone transfer **allowed → Yes**
- If you get `Transfer failed` or `REFUSED` → **No**

> [!important] What to Look For
> A successful zone transfer dumps ALL DNS records: A, MX, NS, CNAME, TXT entries for the domain. If the response just shows the SOA record and refuses → it's blocked.

---

## Challenge 3 — Count Live Machines in 172.16.0.0/24

**What it tests:** Active reconnaissance — host discovery / ping sweep
**Format:** Single number `N`

**Approach:**

```bash
# Ping sweep — no port scan, just discover live hosts
nmap -sn 172.16.0.0/24

# Count results — look for "Nmap scan report for" lines
nmap -sn 172.16.0.0/24 | grep "Nmap scan report" | wc -l

# Alternative — faster with ARP (works on local subnet)
nmap -sn -PR 172.16.0.0/24
```

> [!tip] Count Accuracy
> `-sn` (ping scan, no port scan) is the correct flag for host discovery. Do NOT count the network address (172.16.0.0) or broadcast (172.16.0.255) — only actual hosts that respond.

---

## Challenge 4 — IP of Machine with Port 21 Open (172.16.0.0/24)

**What it tests:** Port scanning — finding specific open services
**Format:** `NNN.NN.N.NN` (e.g., 172.16.0.22)

**Approach:**

```bash
# Scan only port 21 across the entire subnet
nmap -p 21 172.16.0.0/24

# To also see the FTP service version
nmap -sV -p 21 172.16.0.0/24

# Quick open-only filter
nmap -p 21 172.16.0.0/24 --open
```

**What to look for:** The line `21/tcp open ftp` under a host's scan result — that host's IP is your answer.

---

## Challenge 5 — IP of Domain Controller in 10.10.10.0/24

**What it tests:** Network scanning — DC identification via Kerberos/LDAP ports
**Format:** `NN.NN.NN.NN`

**Approach:**

```bash
# A Domain Controller will have port 88 (Kerberos) AND port 389 (LDAP) open
nmap -p 88,389,445 10.10.10.0/24 --open

# If needed, run a more complete scan to confirm
nmap -sV -p 88,389,636,3268 10.10.10.0/24 --open
```

**DC Fingerprint — ports that identify a DC:**

| Port | Service | Significance |
|---|---|---|
| 88 | Kerberos | KDC — strongest DC indicator |
| 389 | LDAP | Active Directory queries |
| 636 | LDAPS | LDAP over SSL |
| 3268 | Global Catalog | AD forest-wide LDAP |
| 53 | DNS | DCs run DNS by default |
| 445 | SMB | Windows file sharing |

> [!important] Key Rule
> Port 88 (Kerberos) open = Domain Controller. No other Windows server type runs Kerberos by default.

---

## Challenge 6 — NetBIOS Name of 10.10.10.25

**What it tests:** Host discovery + NetBIOS enumeration
**Format:** 9-character name `AAAAAAAAA`

**Approach:**

```bash
# Primary: Nmap with default scripts (-sC) — runs nbstat + smb-os-discovery + more
nmap -sC 10.10.10.25 --top-ports=20
# -sC = shorthand for --script=default (runs the full default NSE script set)
# NetBIOS name appears in the output under "nbstat" or smb-related entries

# Explicit nbstat script:
nmap -sV --script=nbstat 10.10.10.25

# Alternative Linux command
nmblookup -A 10.10.10.25

# On Windows (EH Workstation-2)
nbtstat -A 10.10.10.25
```

> [!tip] `-sC` vs `--script=nbstat`
> `-sC` runs the **entire default script set** — it reveals NetBIOS name, FQDN, DNS Computer Name, SMB info, and more all in one scan. In the lab, a single `nmap -sC [IP] --top-ports=20` typically answers Challenges 6, 7, AND 8 simultaneously.

**Reading nbtstat output:**
```
Name               Type         Status
--------------------------------------------
WORKSTATIONNAME    <00>  UNIQUE  Registered   ← This is the NetBIOS name
DOMAIN             <00>  GROUP   Registered
WORKSTATIONNAME    <20>  UNIQUE  Registered
```

The `<00>` entry with UNIQUE status next to the machine name = NetBIOS name.

---

## Challenge 7 — FQDN of 10.10.10.25

**What it tests:** Intense/aggressive scanning — service and host detail extraction
**Format:** `AaaaaAaaa.AAAAAA.aaa` (e.g., `WorkstName.DOMAIN.com`)

**Approach:**

```bash
# Intense scan = -A flag (OS detection + version + scripts + traceroute)
nmap -A 10.10.10.25

# Or specifically target DNS/host info
nmap -sV --script=nbstat,smb-os-discovery 10.10.10.25
```

**What to look for in output:**
- `Computer name:` or `DNS_Computer_Name:` field in the smb-os-discovery script output
- Or in the NBSTAT output the domain-qualified name

> [!tip]
> The FQDN format is `hostname.DOMAIN.tld` — e.g., `EHWorkstation.CEHORG.com`. The domain part will match what you found in Challenge 5.

---

## Challenge 8 — DNS Computer Name of the Domain Controller

**What it tests:** OS discovery + SMB enumeration on the DC found in Challenge 5
**Format:** Same as Challenge 7 — `AaaaaAaaa.AAAAAA.aaa`

**Approach:**

```bash
# Run intense scan on the DC IP identified in Challenge 5
nmap -A <DC_IP>

# Or use the smb-os-discovery script directly
nmap --script=smb-os-discovery -p 445 <DC_IP>
```

**In the smb-os-discovery output:**
```
| smb-os-discovery:
|   OS: Windows Server 2019 (...)
|   Computer name: DCName
|   NetBIOS computer name: DCNAME
|   Domain name: CEHORG.com
|   FQDN: DCName.CEHORG.com     ← This is your answer
```

---

## Challenge 9 — OpenSSH Version on Vulnerable Machine (192.168.0.0/24)

**What it tests:** Version scanning — identifying vulnerable service versions
**Format:** `N.NaN` (e.g., `7.4p1`)

**Approach:**

```bash
# Scan port 22 across the subnet with version detection
nmap -sV -p 22 192.168.0.0/24

# For more detail on the specific version string
nmap -sV --version-intensity 9 -p 22 192.168.0.0/24

# Banner grab alternative
nmap --script=banner -p 22 192.168.0.0/24
```

**What to look for:**
```
22/tcp open  ssh     OpenSSH 7.4p1 Debian 10+deb9u7 (protocol 2.0)
```
The version string `7.4p1` is what the format `N.NaN` matches.

> [!tip] Cross-reference
> After finding the version, you can verify which CVEs it's vulnerable to by searching the NVD. The challenge just asks for the version number — the vulnerability is implied by context.

---

## Challenge 10 — OS of Machine Hosting MySQL (Blind SQLi target)

**What it tests:** OS fingerprinting — identifying the OS behind a vulnerable web app / database server
**Format:** `Aaaaaa` (6 chars — likely `Ubuntu`, `Debian`, `CentOS`, or `Windows`)

**Approach:**

Step 1 — Identify which machine is running MySQL (port 3306):
```bash
nmap -p 3306 192.168.0.0/24 --open
# or check the web targets identified earlier
```

Step 2 — OS detection on that machine:
```bash
nmap -O <target_IP>
# -O enables OS fingerprinting
# Requires sudo/root for raw socket access

sudo nmap -O <target_IP>
```

Step 3 — If the web app is accessible and running MySQL, sqlmap can also reveal OS:
```bash
sqlmap -u "http://<target>/page?id=1" --os
# or
sqlmap -u "http://<target>/page?id=1" --banner
```

**Expected output format:** `Ubuntu` (6 chars) is a likely answer given the format `Aaaaaa`.

---

## Challenge 11 — Number of User Accounts in Domain (LDAP)

**What it tests:** LDAP enumeration — querying AD user objects
**Format:** Single digit `N`

**Approach:**

```bash
# ldapsearch against the DC (found in Challenge 5)
ldapsearch -x -H ldap://<DC_IP> -b "dc=cehorg,dc=com" "(objectClass=user)" | grep "^dn:" | wc -l

# Nmap wildcard NSE approach (matches any script with "user" in name)
nmap <DC_IP> --script=*user*
# This runs: ldap-brute, smb-enum-users, snmp-win32-users, etc.
# Quick way to dump user-related info without knowing exact script names

# Or use Nmap's LDAP script
nmap --script ldap-search -p 389 <DC_IP>

# If anonymous bind is not allowed, provide credentials:
ldapsearch -x -H ldap://<DC_IP> -D "cn=admin,dc=cehorg,dc=com" -w <password> \
  -b "dc=cehorg,dc=com" "(objectClass=user)" cn
```

**Counting results:**
```bash
# Count only user accounts
ldapsearch -x -H ldap://<DC_IP> -b "dc=cehorg,dc=com" \
  "(objectClass=user)" dn | grep -c "^dn:"
```

> [!tip] Filter for User Objects Only
> `objectClass=user` returns both user accounts AND computer accounts in AD. To get only human users: `(&(objectClass=user)(objectCategory=person))`. The question asks for "user accounts" — try both and see which count matches the format.

---

## Challenge 12 — Latest LDAP Protocol Version on DC

**What it tests:** LDAP query — reading server capabilities (RootDSE)
**Format:** `AAAAaN` — answer is `LDAPv3`

**Approach:**

```bash
# Query the RootDSE (base DN = "") for supported LDAP versions
ldapsearch -x -H ldap://<DC_IP> -b "" -s base "(objectClass=*)" supportedLDAPVersion

# The response will list:
# supportedLDAPVersion: 2
# supportedLDAPVersion: 3
```

**Answer:** The latest (highest) LDAP version will be `3` → formatted as `LDAPv3`

> [!important] Exam Note
> LDAPv3 is the current standard (RFC 4511, 2006). LDAPv2 is legacy. Active Directory supports both but v3 is the latest. The format `AAAAaN` = `LDAPv3` exactly.

---

## Challenge 13 — Machine with NFS Service (192.168.0.0/24)

**What it tests:** Service discovery — finding NFS (Network File System)
**Format:** `NNN.NNN.N.NN`

**Approach:**

```bash
# NFS runs on port 2049 (TCP/UDP)
nmap -p 2049 192.168.0.0/24 --open

# Full NFS enumeration with scripts
nmap -p 2049 --script=nfs-ls,nfs-showmount,nfs-statfs 192.168.0.0/24

# Also check portmapper (port 111) which helps locate RPC/NFS
nmap -p 111,2049 192.168.0.0/24 --open

# List NFS shares on a specific host:
showmount -e <target_IP>
```

---

## Challenge 14 — Name Servers for certifiedhacker.com

**What it tests:** DNS footprinting — NS record lookup
**Format:** `aaN.aaaaaaaa.aaa, aaN.aaaaaaaa.aaa` (two nameservers, e.g., `ns1.bluehost.com, ns2.bluehost.com`)

**Approach:**

```bash
# Query NS records
dig NS certifiedhacker.com

# Alternative
nslookup -type=NS certifiedhacker.com

# On Windows
nslookup
set type=NS
certifiedhacker.com
```

**Reading dig output:**
```
certifiedhacker.com.    3600    IN    NS    ns1.bluehost.com.
certifiedhacker.com.    3600    IN    NS    ns2.bluehost.com.
```

The NS records are your nameservers. Strip the trailing `.` — format matches `ns1.bluehost.com, ns2.bluehost.com`.

---

## Challenge 15 — IP of SMTP Service Machine (192.168.0.0/24)

**What it tests:** Port scanning — finding mail server
**Format:** `NNN.NNN.N.NN`

**Approach:**

```bash
# SMTP runs on port 25 (primary), also 587 (submission), 465 (SMTPS)
nmap -p 25,587,465 192.168.0.0/24 --open

# Get service version too
nmap -sV -p 25 192.168.0.0/24 --open

# Banner grab from the SMTP server
nmap --script=smtp-commands -p 25 192.168.0.0/24
```

---

## Challenge 16 — SMB Message Signing Status on 192.168.0.51

**What it tests:** SMB enumeration — security configuration check
**Format:** `Yes` or `No`

**Approach:**

```bash
# Method 1: Nmap SMB security script
nmap --script=smb-security-mode -p 445 192.168.0.51

# Method 2: smb2-security-mode (for SMBv2)
nmap --script=smb2-security-mode -p 445 192.168.0.51

# Method 3: CrackMapExec
crackmapexec smb 192.168.0.51

# Method 4: Metasploit module
msfconsole
use auxiliary/scanner/smb/smb_signing
set RHOSTS 192.168.0.51
run
```

**Reading Nmap output:**
```
| smb-security-mode:
|   account_used: guest
|   authentication_level: user
|   challenge_response: supported
|_  message_signing: disabled   ← or "required"
```

- `message_signing: disabled` → **No**
- `message_signing: required` or `enabled` → **Yes**

> [!important] Why SMB Signing Matters
> Without SMB signing, the connection is vulnerable to NTLM relay attacks (e.g., Responder → ntlmrelayx). This is a critical misconfiguration finding.

---

## Challenge 17 — CVE-2022-30171 Base Score and Impact

**What it tests:** Vulnerability research — reading CVE details from NVD
**Format:** `N.N Aaaaaa` (e.g., `6.5 Medium`)

**Approach:**

Step 1 — Go to NVD directly:
```
https://nvd.nist.gov/vuln/detail/CVE-2022-30171
```

Step 2 — On the CVE detail page, read:
- **CVSS v3.1 Base Score** — the number (e.g., 5.5)
- **Severity** — the word (Critical / High / Medium / Low)

Step 3 — Alternatively, search via CLI using APIs:
```bash
# Using curl against NVD API
curl "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2022-30171" | python3 -m json.tool | grep -E "baseScore|baseSeverity"
```

> [!tip] CVE-2022-30171 Context
> CVE-2022-30171 is a Microsoft ODBC Driver information disclosure vulnerability. Look up the exact CVSS score on NVD — the format `N.N Aaaaaa` means something like `5.5 Medium`. The severity word matches the CVSS rating band.

**CVSS Severity Bands (for reference):**

| Score | Severity |
|---|---|
| 0.0 | None |
| 0.1–3.9 | Low |
| 4.0–6.9 | Medium |
| 7.0–8.9 | High |
| 9.0–10.0 | Critical |

---

## Challenge 18 — OpenVAS: Medium Vulnerabilities on Domain Controller

**What it tests:** Automated vulnerability scanning — OpenVAS workflow
**Format:** Single number `N`

**Approach:**

```bash
# Step 1: Launch OpenVAS on Parrot Security
docker run -d -p 443:443 --name openvas mikesplain/openvas
# OR if already running, skip this

# Step 2: Access OpenVAS
# Browser → https://127.0.0.1 → admin / password
```

In OpenVAS GUI:
1. **Scans → Tasks → Wand icon → Task Wizard**
2. Enter the **DC IP address** (found in Challenge 5)
3. Click **Start Scan** — wait ~15–20 min
4. When status = **Done**, click Done
5. In Report Results, filter by **Severity = Medium**
6. Count the number of Medium findings

> [!tip] Filtering in OpenVAS
> In the Report view, use the filter bar at the top. Set Severity = `Medium` to isolate and count only those findings. The number shown in the results count is your answer.

---

## Challenge 19 — OpenVAS: RPC Vulnerability Severity on movies.cehorg.com

**What it tests:** Targeted vulnerability scan — reading severity of a specific finding
**Format:** Single number `N` (the CVSS score, e.g., `5`)

**Approach:**

Step 1 — Resolve `movies.cehorg.com` to get its IP:
```bash
nslookup movies.cehorg.com
# or
dig A movies.cehorg.com +short
```

Step 2 — In OpenVAS:
1. Task Wizard → enter `movies.cehorg.com` IP
2. Start Scan → wait for completion
3. In Report Results, search for **RPC** in the vulnerability name filter
4. Note the **Severity Score** of the RPC-related finding

> [!tip] What RPC Vulnerabilities Look Like
> Common RPC findings in OpenVAS: "DCE/RPC and MSRPC Services Enumeration Reporting" or "RPC portmapper open". The severity (CVSS score shown as a number) is the answer.

---

## Challenge 20 — OpenVAS: Medium Vulnerabilities on Linux Host in 172.16.0.0/24

**What it tests:** Combined scanning + vulnerability assessment — identify Linux host then scan it
**Format:** Single number `N`

**Approach:**

Step 1 — Find the Linux host in 172.16.0.0/24:
```bash
# OS detection scan
sudo nmap -O 172.16.0.0/24

# Linux hosts will show TTL ~64 in ping responses
nmap -sn 172.16.0.0/24 --reason | grep "ttl 64"

# Or look for Linux services (SSH, NFS, Apache) from earlier scans
```

Step 2 — In OpenVAS:
1. Task Wizard → enter the Linux host IP
2. Start Scan → wait for completion
3. Filter results by Severity = **Medium**
4. Count Medium findings

---

## Complete Challenge → Tool Mapping Reference

| # | Challenge | Tool | Key Command / Location |
|---|---|---|---|
| 1 | GEO Coordinates | dig + ipinfo.io | `curl ipinfo.io/$(dig +short A www.certifiedhacker.com)` |
| 2 | DNS Zone Transfer | dig | `dig axfr certifiedhacker.com @<NS>` |
| 3 | Live hosts in /24 | Nmap | `nmap -sn 172.16.0.0/24 \| grep report \| wc -l` |
| 4 | Port 21 open | Nmap | `nmap -p 21 172.16.0.0/24 --open` |
| 5 | DC IP | Nmap | `nmap -p 88,389 10.10.10.0/24 --open` |
| 6 | NetBIOS name | nbtstat / Nmap nbstat | `nmap --script=nbstat 10.10.10.25` |
| 7 | FQDN of host | Nmap -A | `nmap -A 10.10.10.25` |
| 8 | DC DNS Computer Name | smb-os-discovery | `nmap --script=smb-os-discovery -p 445 <DC_IP>` |
| 9 | OpenSSH version | Nmap -sV | `nmap -sV -p 22 192.168.0.0/24` |
| 10 | MySQL host OS | Nmap -O | `sudo nmap -O <MySQL_IP>` |
| 11 | LDAP user count | ldapsearch | `ldapsearch -x -H ldap://<DC> -b "dc=..." "(objectClass=user)"` |
| 12 | LDAP version | ldapsearch RootDSE | `ldapsearch -x -H ldap://<DC> -b "" -s base supportedLDAPVersion` |
| 13 | NFS host | Nmap | `nmap -p 2049 192.168.0.0/24 --open` |
| 14 | Name servers | dig NS | `dig NS certifiedhacker.com` |
| 15 | SMTP host | Nmap | `nmap -p 25 192.168.0.0/24 --open` |
| 16 | SMB signing | Nmap smb-security-mode | `nmap --script=smb-security-mode -p 445 192.168.0.51` |
| 17 | CVE-2022-30171 score | NVD | `https://nvd.nist.gov/vuln/detail/CVE-2022-30171` |
| 18 | OpenVAS DC medium count | OpenVAS | Scan DC IP → filter Medium |
| 19 | OpenVAS RPC severity | OpenVAS | Scan movies.cehorg.com → find RPC entry |
| 20 | OpenVAS Linux medium count | OpenVAS | Find Linux host → scan → filter Medium |

---

## Key Ports Cheat Sheet (for this Skill Check)

| Port | Protocol | Significance |
|---|---|---|
| 21 | FTP | File transfer |
| 22 | SSH/OpenSSH | Secure shell |
| 25 | SMTP | Mail server |
| 53 | DNS | Name resolution |
| 88 | Kerberos | DC identifier |
| 111 | RPC portmapper | Helps locate NFS |
| 389 | LDAP | Active Directory |
| 445 | SMB | Windows file sharing |
| 636 | LDAPS | LDAP over SSL |
| 2049 | NFS | Network File System |
| 3268 | Global Catalog | AD forest-wide LDAP |
| 3306 | MySQL | Database server |

---

## Workflow — Recommended Execution Order

Run these in sequence to gather all needed data efficiently before answering:

```
1. Start with subnet-wide Nmap scans (store output to files)
   nmap -sV -O 172.16.0.0/24 -oN scan_172.txt
   nmap -sV -O 10.10.10.0/24 -oN scan_10.txt
   nmap -sV -O 192.168.0.0/24 -oN scan_192.txt

2. Fingerprint the DC with aggressive scan
   nmap -A <DC_IP> -oN scan_dc.txt

3. Run DNS queries against certifiedhacker.com
   dig NS certifiedhacker.com
   dig axfr certifiedhacker.com @<NS>
   curl ipinfo.io/$(dig +short A www.certifiedhacker.com)

4. Run LDAP enumeration against DC
   ldapsearch -x -H ldap://<DC_IP> -b "" -s base supportedLDAPVersion
   ldapsearch -x -H ldap://<DC_IP> -b "dc=cehorg,dc=com" "(objectClass=user)"

5. Run targeted SMB/NFS/SMTP/SSH checks based on scan output
   nmap --script=smb-security-mode -p 445 192.168.0.51
   nmap -p 2049 --script=nfs-showmount 192.168.0.0/24

6. Start OpenVAS scans last (15-20 min each)
   Scan: DC IP, movies.cehorg.com IP, Linux host IP in 172.16.0.0/24
```

> [!important] Save All Scan Output
> Redirect Nmap output to files from the start: `-oN filename.txt`. You'll reference results from multiple challenges in later steps and rerunning scans wastes time.
