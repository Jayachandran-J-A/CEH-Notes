---
tags:
  - CEH-v13
  - footprinting
  - reconnaissance
  - OSINT
  - google-dorking
  - whois
  - dns-enumeration
  - nslookup
  - traceroute
  - recon-ng
  - sherlock
  - netcraft
  - dnsdumpster
  - email-footprinting
  - network-mapping
  - passive-recon
  - active-recon
aliases:
  - CEH Module 2
  - Footprinting and Reconnaissance
  - Information Gathering
date: 2026-06-05
---

# Footprinting and Reconnaissance

## Overview

**Footprinting** is the process of collecting information about a target network and its environment to evaluate the security posture of the target organization's IT infrastructure. It produces a **"blueprint"** — a unique system profile of the target — used to select the most effective attack strategy.

Footprinting identifies the level of risk associated with the organization's **publicly accessible information**.

### Passive vs Active Footprinting

| Type | Interaction with Target | Detection Risk |
|---|---|---|
| **Passive Footprinting** | None — uses public/open sources only | Very low — target cannot detect |
| **Active Footprinting** | Direct interaction with target systems | Target may recognize ongoing activity |

### Information Categories Targeted

- **Organization Information** — Employee details, addresses, contact info, partner details, web technologies, patents, trademarks
- **Network Information** — Domains, subdomains, network blocks, topologies, trusted routers, firewalls, IP addresses, Whois records, DNS records
- **System Information** — Operating systems, web server OS, user accounts, server locations

---

## Google Hacking (Advanced Google Dorking)

**Google Hacking** (also called Google Dorking) is the technique of crafting complex queries using **Google advanced operators** to extract sensitive or hidden information about a target from public search results.

### Core Use Cases
- Locating exposed **login pages** (targets for brute-force, injection attacks)
- Discovering **sensitive documents** (PDF, XLS, DOC) containing internal info
- Finding **misconfigured servers** or unintentionally exposed content
- Identifying **technology stack** and infrastructure details

### Google Advanced Operators Reference

| Operator | Syntax Example | What It Does |
|---|---|---|
| `intitle:` | `intitle:login site:eccouncil.org` | Returns pages with the keyword in the **page title** |
| `allintitle:` | `allintitle:detect malware` | All specified words must appear in the **title** |
| `site:` | `site:eccouncil.org` | Restricts results to a **specific domain** |
| `filetype:` | `EC-Council filetype:pdf ceh` | Returns files of a **specific extension** |
| `inurl:` | `inurl:copy site:www.eccouncil.org` | Specified word must appear in the **URL** |
| `allinurl:` | `allinurl:EC-Council career` | All words must appear in the **URL** |
| `inanchor:` | `Anti-virus inanchor:Norton` | Word in **anchor text** of links pointing to page |
| `allinanchor:` | `allinanchor:best cloud service provider` | All words in **anchor text** of inbound links |
| `cache:` | `cache:www.eccouncil.org` | Returns **cached version** of the specified webpage |
| `link:` | `link:www.eccouncil.org` | Finds pages that **link to** the specified URL |
| `related:` | `related:www.eccouncil.org` | Shows sites **similar or related** to the URL |
| `info:` | `info:eccouncil.org` | Finds **general information** about the webpage |
| `location:` | `location:EC-Council` | Returns results based on a **specific location** |

> [!important] Exam Tip
> CEH frequently tests `intitle:` vs `allintitle:` and `inurl:` vs `allinurl:`. Remember: the `all-` prefix requires ALL terms to match in that field. `site:` is often combined with other operators for precision targeting.

> [!warning] Attack Value
> Login pages discovered via `intitle:login site:target.com` are prime targets for credential brute-forcing and injection attacks. Document all discovered login endpoints during a pen test.

### Google Hacking Database (GHDB)
The **GHDB** (maintained by Exploit-DB) catalogs pre-built dork queries for finding vulnerable targets, exposed files, and sensitive directories. Always check GHDB before crafting manual dorks.

---

## Domain & Subdomain Enumeration

### Why Subdomains Matter
Top-level domains (TLDs) and subdomains reveal organizational history, services, products, and infrastructure. Subdomains can expose:
- **Development/staging environments** (often less secured)
- **Internal portals** accidentally exposed
- **Older services** with unpatched vulnerabilities
- **Attack surface** for injection, brute-force, and DoS attacks

### Netcraft

**Netcraft** is an internet research service providing detailed **site reports** about any URL, including:
- Background and hosting history
- Technology stack and web server OS
- **Subdomains** of the target domain
- Netblock and IP address ranges

**Key workflow:**
1. Navigate to `https://www.netcraft.com` → Resources → Research Tools → **Site Report**
2. Enter the target URL to retrieve infrastructure, technology, and subdomain data
3. Click the domain link in the Network section to enumerate all subdomains with netblock and OS info

### DNSdumpster

**DNSdumpster** (`https://dnsdumpster.com`) provides:
- **DNS Server** records for the domain
- **MX Records** (mail server information)
- **Host Records (A)** with IP addresses
- **GeoIP** of host locations
- **Domain mapping** — visual network topology diagram
- Downloadable `.xlsx` report with Hostname, IP, Reverse DNS, Netblock Owner, Country

> [!note] Attack Value
> The subdomain list from Netcraft/DNSdumpster feeds directly into web application attacks: injection, brute-force credential attacks, and denial-of-service targeting specific subdomains.

### Other Subdomain Tools
- **Pentest-Tools Find Subdomains** — `https://pentest-tools.com`

---

## Social Media OSINT

### Sherlock

**Sherlock** is a Python-based OSINT tool that searches **hundreds of social networking platforms** simultaneously for a given username, locating the target's presence and returning all matching profile URLs.

```bash
sherlock "Target Name"
```

**What it reveals:**
- Active social media profiles across platforms
- Public profile URLs for OSINT chaining
- Leads to DOB, employment status, organizational affiliation, business strategy, upcoming projects

**Installation / Execution (Linux):**
```bash
sudo su
sherlock "Elon Musk"
```

**Additional Tools:**
- **Social Searcher** — `https://www.social-searcher.com` — monitors brand mentions and employee activity across social platforms

> [!important] Exam Tip
> Sherlock is a **username-based** search tool. It discovers profiles across multiple platforms by testing usernames — not by scraping content.

---

## Whois Footprinting

### Protocol Details
- **Whois** is a query/response protocol for querying databases of registered users of Internet resources (domain names, IP blocks, autonomous systems)
- Listens on **Port 43 (TCP)**
- Maintained by **Regional Internet Registries (RIRs)**:
  - ARIN (North America)
  - RIPE NCC (Europe/Middle East)
  - APNIC (Asia-Pacific)
  - LACNIC (Latin America)
  - AFRINIC (Africa)

### Information Revealed by Whois
- Domain **registrant name and organization**
- **Registrar** details
- Registration and **expiration dates**
- **Name servers** (NS records)
- **Contact information** (admin, tech, billing)
- IP address of the domain

### Tools
- **DomainTools** — `https://whois.domaintools.com` (web-based)
- **SmartWhois** — `https://www.tamos.com`
- **Batch IP Converter** — `http://www.sabsoft.com`
- Command-line: `whois domain.com` (Linux)

> [!warning] Attack Value
> Whois data enables attackers to: map the organization's network, craft targeted **social engineering** campaigns against named contacts, identify name servers for DNS-based attacks, and determine registration timeline for targeted phishing.

---

## DNS Footprinting

### Why DNS Records Matter
DNS zone data exposes:
- Domain names and computer names
- IP address mappings
- Mail server (MX) records
- Service (SRV) records
- **Authoritative name servers** — primary targets for DoS, DDoS, URL redirection attacks

### DNS Record Types

| Record Type | Purpose |
|---|---|
| **A** | Maps hostname → IPv4 address |
| **AAAA** | Maps hostname → IPv6 address |
| **CNAME** | Canonical name / alias record |
| **MX** | Mail exchange server |
| **NS** | Authoritative name server |
| **PTR** | Reverse lookup (IP → hostname) |
| **SOA** | Start of Authority — primary NS info |
| **TXT** | Text records (SPF, DKIM, etc.) |
| **SRV** | Service location records |

### Authoritative vs Non-Authoritative Answers

- **Non-authoritative answer** — Response from a **cached/recursive resolver** (e.g., 8.8.8.8), not from the domain's own name server. May be outdated.
- **Authoritative answer** — Response from the domain's **own name server**. Definitive.

### nslookup — Command-Line Usage

**Entering interactive mode:**
```bash
nslookup
```

**Query for IPv4 address (A record):**
```bash
set type=a
www.certifiedhacker.com
```

**Query for canonical name / authoritative NS (CNAME):**
```bash
set type=cname
certifiedhacker.com
```
> Returns authoritative name server (e.g., `ns1.bluehost.com`) and mail server

**Resolve authoritative name server IP:**
```bash
set type=a
ns1.bluehost.com
```

**Query for IPv6 address (AAAA record):**
```bash
set type=aaaa
www.certifiedhacker.com
```

**Single-line queries (non-interactive):**
```bash
nslookup -type=mx certifiedhacker.com
nslookup -type=ns certifiedhacker.com
nslookup -type=soa certifiedhacker.com
```

> [!important] Exam Tip
> CEH tests the **CNAME lookup against the authoritative name server** workflow. Remember: CNAME query reveals the authoritative NS. Then query the NS with `set type=a` to get its IP — that IP is a high-value attack target.

### Online DNS Tools
- **NSLOOKUP online** — `http://www.kloth.net/services/nslookup.php`
- **DNSdumpster** — `https://dnsdumpster.com`

> [!warning] Attack Value
> Identifying the **authoritative name server** and its IP enables targeted attacks: **DoS/DDoS** against the NS, **DNS cache poisoning**, and **URL redirection** by compromising the name server.

---

## Network Footprinting

### Traceroute / Tracert

**Network tracerouting** identifies the path and intermediate hosts between source and destination, revealing:
- **IP addresses of intermediate hops** (routers, firewalls)
- **Network topology mapping**
- **Trusted router** identification
- **Firewall locations** (hops where packets are dropped/filtered)
- **TTL (Time-To-Live)** values per hop

**Windows — `tracert`:**
```cmd
tracert www.certifiedhacker.com
```

```cmd
tracert -h 5 www.certifiedhacker.com
```
> `-h` — Sets maximum number of hops (default: 30)

```cmd
tracert /?
```
> View all available options

**Linux — `traceroute`:**
```bash
traceroute www.certifiedhacker.com
```

> [!important] Exam Tip
> Windows uses **`tracert`**, Linux uses **`traceroute`**. Both use **ICMP Echo** (Windows) or **UDP** (Linux, by default). The `-h` flag (Windows) / `-m` flag (Linux) sets max hops. Know both.

### How Traceroute Works
Each probe packet is sent with incrementally increasing **TTL values** (starting at 1). When TTL expires at a router, that router sends back an **ICMP "Time Exceeded"** message, revealing its IP address. This maps each hop along the route.

### Other Network Footprinting Tools
- **PingPlotter** — `https://www.pingplotter.com/`
- **Traceroute NG** — `https://www.solarwinds.com`

---

## Email Footprinting

### What Email Headers Reveal

**Email footprinting** (email tracking) analyzes email headers to extract:
- Recipient's and relay servers' **IP addresses**
- **GPS coordinates and geolocation** of the sender/relay
- **Timestamp** of when email was received and opened
- **Type of mail server** used
- Sender's **OS and browser information**
- Whether the recipient **clicked links** in the email
- **PDF/attachment** interaction tracking
- Message **routing path** (all hops from sender to recipient)

### Email Header Structure
An email header contains:
- `From:` / `To:` / `CC:` — Addressing
- `Received:` headers — **Each mail relay** that handled the message (most recent first)
- `X-Originating-IP:` — Original sender IP (sometimes)
- `Message-ID:` — Unique message identifier
- `MIME-Version:` / `Content-Type:` — Format information

### Extracting Email Headers

**Gmail:**
Open email → More (⋮) → **Show original** → full header in new tab

**Outlook:**
Open email → More actions (…) → **View** → message source window

### eMailTrackerPro
A Windows-based email header analyzer that:
- Parses pasted email headers
- Maps routing hops on a **world map GUI**
- Shows IP and **suspected geolocation** for each hop
- Provides **Network Whois** data for each relay IP

**Workflow:**
1. Extract raw email header from Gmail/Outlook
2. Paste into eMailTrackerPro → Trace Headers → **Trace an email I have received**
3. Review map, Email Summary, and Table of hops with IPs/locations
4. Click **Network Whois** for registrant data on each relay IP

### Other Email Tracking Tools
- **MxToolbox** — `https://mxtoolbox.com/` — MX records, blacklist check, header analysis
- **Social Catfish** — `https://socialcatfish.com/` — Identity verification
- **IP2Location Email Header Tracer** — `https://www.ip2location.com/`

---

## Recon-ng Framework

**Recon-ng** is a modular, web-based **open-source reconnaissance framework** for Python, providing a structured environment for OSINT. It uses independent modules and a local database to store and correlate gathered data.

### Architecture
- **Workspaces** — isolated environments for different engagements
- **Modules** — independent units performing specific recon tasks (subdomain brute-force, Whois, ARIN lookups, social media, etc.)
- **Database** — stores domains, hosts, contacts, credentials, and other artifacts
- **Marketplace** — module repository for installing/updating modules

### Key Commands

**Launch Recon-ng:**
```bash
sudo su
recon-ng
```

**General navigation:**
```bash
help                              # View all available commands
marketplace install all           # Install all available modules
modules search                    # List all installed modules
modules search <keyword>          # Filter modules by keyword
modules load <module/path>        # Load a specific module
info                              # Show module options/requirements
run                               # Execute the loaded module
back                              # Return to workspace prompt
```

**Workspace management:**
```bash
workspaces                        # View workspace commands
workspaces create CEH             # Create a new workspace named CEH
workspaces list                   # List all workspaces
```

**Database operations:**
```bash
db insert domains                 # Add a domain to the database
show domains                      # View all domains in workspace
show hosts                        # View all harvested hosts
show contacts                     # View all harvested contacts
```

**Module options:**
```bash
options set SOURCE certifiedhacker.com    # Set target domain
options set FILENAME /path/results.html   # Set output file path
options set CREATOR "YourName"            # Set report creator
options set CUSTOMER "Target Org"         # Set report customer name
```

### Module Workflows

**1. Host Harvesting via Brute Force:**
```bash
modules load recon/domains-hosts/brute_hosts
run
```

**2. Host Discovery via Bing:**
```bash
modules load recon/domains-hosts/bing_domain_web
run
```

**3. Subdomain & IP Enumeration via HackerTarget:**
```bash
modules load recon/domains-hosts/hackertarget
options set SOURCE certifiedhacker.com
run
```

**4. Reverse DNS Resolution (IP → Hostname):**
```bash
modules load recon/hosts-hosts/reverse_resolve
run
```

**5. Contact/POC Harvesting via Whois ARIN:**
```bash
modules load recon/domains-contacts/whois_pocs
options set SOURCE facebook.com
run
```

**6. Generate HTML Report:**
```bash
modules load reporting/html
options set FILENAME /home/attacker/Desktop/results.html
options set CREATOR "Jason"
options set CUSTOMER "Certifiedhacker Networks"
run
```

> [!important] Exam Tip
> Recon-ng is a **framework** (not a single tool). The module path format is `category/input-output/module_name` (e.g., `recon/domains-hosts/brute_hosts`). Know the input-output chaining pattern.

### Module Category Reference

| Module Path Pattern | Function |
|---|---|
| `recon/domains-hosts/` | Domains → Hosts (subdomain discovery) |
| `recon/domains-contacts/` | Domains → Contacts (Whois/ARIN POC) |
| `recon/hosts-hosts/` | Hosts → Hosts (reverse resolve, ping) |
| `reporting/` | Generate output reports (HTML, CSV, JSON, XML) |

---

## Defense & Detection

### Countermeasures Against Footprinting

- **Restrict Whois data** — Use privacy/proxy registrar services to mask registrant details
- **DNS security** — Implement DNS response rate limiting (RRL); restrict zone transfers (`AXFR`) to authorized secondaries only
- **Employee OPSEC training** — Reduce exposure of sensitive information on LinkedIn, social media, and job postings
- **Web application firewall (WAF)** — Detect and block automated crawlers and scrapers
- **Google's Remove Content tool** — Request removal of sensitive cached pages from Google's index
- **Robots.txt and meta no-index** — Prevent crawling of sensitive directories (though this is not a security control — determined attackers will ignore it)
- **Monitor for brand/domain mentions** — Use alerting services (Google Alerts) to detect unauthorized disclosure
- **Network topology obfuscation** — Use firewalls and proxies to prevent full traceroute path disclosure

### Detection Indicators
- Repeated Whois queries from a single IP (active footprinting)
- DNS zone transfer attempts (`AXFR` requests in DNS logs)
- High-volume `traceroute` probes from external IPs
- Systematic subdomain brute-force patterns in DNS query logs
- Unusual crawl activity in web server logs

---

## Exam Cheatsheet

### Footprinting Fundamentals

| Concept | Key Detail |
|---|---|
| **Passive Footprinting** | No direct interaction with target; undetectable |
| **Active Footprinting** | Direct interaction; target may detect |
| **Whois Protocol Port** | TCP **43** |
| **RIR (Regional Internet Registry)** | Maintains Whois databases; ARIN, RIPE, APNIC, LACNIC, AFRINIC |
| **Footprinting Output** | "Blueprint" — unique system profile of target |

### Google Dork Operators (High-Frequency CEH Targets)

| Operator | Function |
|---|---|
| `site:` | Restrict to specific domain |
| `intitle:` | Keyword in page title |
| `allintitle:` | ALL keywords in title |
| `inurl:` | Keyword in URL |
| `allinurl:` | ALL keywords in URL |
| `filetype:` | Specific file extension |
| `cache:` | Cached version of page |
| `link:` | Pages linking to URL |
| `related:` | Similar sites |
| `inanchor:` | Keyword in anchor text of inbound link |

### DNS Record Types

| Record | Maps |
|---|---|
| `A` | Hostname → IPv4 |
| `AAAA` | Hostname → IPv6 |
| `CNAME` | Alias → canonical hostname |
| `MX` | Domain → mail server |
| `NS` | Domain → authoritative name server |
| `PTR` | IP → hostname (reverse) |
| `SOA` | Zone → primary NS authority |

### nslookup Quick Reference

| Command | Purpose |
|---|---|
| `set type=a` | Query IPv4 address records |
| `set type=aaaa` | Query IPv6 address records |
| `set type=cname` | Query CNAME / authoritative NS |
| `set type=mx` | Query mail exchange records |
| `set type=ns` | Query name server records |
| `set type=soa` | Query Start of Authority |
| `set type=ptr` | Reverse DNS lookup |

### Traceroute Commands

| Platform | Command | Max Hops Flag |
|---|---|---|
| **Windows** | `tracert target.com` | `-h <num>` |
| **Linux** | `traceroute target.com` | `-m <num>` |

### Tools by Category

| Category | Tool | Key Capability |
|---|---|---|
| **Google Dorking** | Google + GHDB | Advanced operator queries |
| **Subdomain Enum** | Netcraft | Site report + subdomain listing |
| **Subdomain Enum** | DNSdumpster | DNS records + geo IP + domain map |
| **Subdomain Enum** | Pentest-Tools | Subdomain finder |
| **Social OSINT** | Sherlock | Username-based multi-platform search |
| **Social OSINT** | Social Searcher | Brand/employee mention monitoring |
| **Whois** | DomainTools | Web-based Whois lookup |
| **Whois** | SmartWhois | Desktop Whois tool |
| **DNS** | nslookup | CLI DNS record querying |
| **DNS** | kloth.net NSLOOKUP | Web-based DNS query tool |
| **Network** | tracert / traceroute | Route/hop mapping |
| **Network** | PingPlotter | Visual traceroute + monitoring |
| **Email** | eMailTrackerPro | Email header analysis + geo mapping |
| **Email** | MxToolbox | MX records + header analysis |
| **Framework** | Recon-ng | Modular OSINT framework |

### Recon-ng Critical Module Paths

| Module | Function |
|---|---|
| `recon/domains-hosts/brute_hosts` | Brute-force subdomain enumeration |
| `recon/domains-hosts/bing_domain_web` | Bing-based host discovery |
| `recon/domains-hosts/hackertarget` | HackerTarget API subdomain + IP lookup |
| `recon/hosts-hosts/reverse_resolve` | Reverse DNS for discovered IPs |
| `recon/domains-contacts/whois_pocs` | ARIN Whois POC (contact) harvesting |
| `reporting/html` | Export findings as HTML report |

> [!important] Exam Tip
> The **authoritative name server** (found via `set type=cname`) is the highest-value DNS target. Compromising it enables DoS, DDoS, and **URL redirection** attacks against the entire domain.

> [!important] Exam Tip
> **Sherlock** searches by **username** across social platforms. **Recon-ng** is a **framework** with modules (not a single-purpose tool). **Netcraft** provides **hosting history and subdomains**. **DNSdumpster** provides **DNS records + domain topology map**.
