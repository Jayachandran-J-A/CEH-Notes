---
tags:
  - CEH-v13
  - vulnerability-analysis
  - vulnerability-assessment
  - OpenVAS
  - CWE
  - CVE
  - NVD
  - network-scanning
  - active-scanning
  - passive-scanning
aliases:
  - CEH Module 5 - Vulnerability Analysis
  - Vulnerability Assessment CEH
date: 2026-06-18
---

# Vulnerability Analysis & Assessment

## Overview

**Vulnerability Analysis** is the phase following footprinting, scanning, and enumeration. The goal is to discover exploitable weaknesses in the target's systems before an attacker does.

A **vulnerability** is a weakness in the design or implementation of a system — typically a security loophole that allows an attacker to bypass authentication or controls.

### Root Causes of Vulnerable Systems

- **Software or hardware misconfiguration** — services exposed, default credentials, unnecessary open ports
- **Poor programming practices** — buffer overflows, injection flaws, improper input validation

### What a Vulnerability Assessment Identifies

- Missing patches and outdated OS/application versions
- IP/TCP/UDP ports and services actively listening
- Application and service configuration errors
- Accounts with weak passwords
- Files and folders with insecure permissions
- Default services that should be disabled or removed
- OS-level and app-level misconfigurations
- Systems exposed to publicly known vulnerabilities

---

## Scanning Approaches

| Type | Description |
|---|---|
| **Active Scanning** | Directly interacts with the target — sends probes, queries services, performs authentication attempts |
| **Passive Scanning** | Observes network traffic without direct interaction — lower detection risk, but less complete picture |

> [!important] Exam Tip
> Active scanning generates noise on the network and can be detected by IDS/IPS. Passive scanning is stealthier but limited to observable traffic — it cannot query closed or filtered services.

---

## Vulnerability Databases & Scoring Systems

### Common Weakness Enumeration (CWE)

- **Website:** https://cwe.mitre.org/
- A **category system** for classifying software vulnerabilities and weaknesses maintained by MITRE
- Used as a baseline for weakness **identification, mitigation, and prevention**
- Supports advanced search by:
  - **Research Concepts** — abstract theoretical weaknesses
  - **Development Concepts** — weaknesses introduced at the code level
  - **Architectural Concepts** — design-level flaws

**Key Resource: CWE Top 25 (2023)**
- Published annually — lists the **25 most dangerous software weaknesses**
- Found under: `CWE List → External Mappings → CWE Top 25 (2023)`
- High value for prioritizing what to look for during assessments

> [!important] Exam Tip
> CWE covers *weakness classes* (e.g., improper input validation, buffer overflow patterns), not specific product vulnerabilities. CVE covers specific instances in specific products.

### Common Vulnerabilities and Exposures (CVE)

- A standardized dictionary of **publicly known** cybersecurity vulnerabilities
- Each CVE entry = one specific flaw in one specific product/version
- Maintained by MITRE, sponsored by US-CERT
- Format: `CVE-YEAR-NNNNN` (e.g., `CVE-2017-0144` = EternalBlue)

### National Vulnerability Database (NVD)

- US government repository maintained by **NIST**
- Enriches CVE entries with:
  - **CVSS scores** (Common Vulnerability Scoring System — v2, v3.x)
  - Weakness type (CWE mapping)
  - References, patch links, and remediation guidance
- URL: https://nvd.nist.gov/

### Relationship Between CWE, CVE, and NVD

```
CWE (Weakness Classes)
  └── CVE (Specific vulnerability instances)
        └── NVD (CVE + CVSS scores + patch info)
```

> [!important] Exam Tip
> - **CWE** = *type* of weakness (e.g., CWE-79 = XSS)
> - **CVE** = *specific* vulnerability in a product
> - **NVD** = CVE + scoring + remediation
> - Know this 3-layer distinction — it is commonly tested.

---

## OpenVAS — Vulnerability Scanner

### What Is OpenVAS?

**OpenVAS** (Open Vulnerability Assessment System) is an open-source framework of services and tools for comprehensive vulnerability scanning and vulnerability management.

**Key Capabilities:**
- **Unauthenticated testing** — scan without credentials (external attacker view)
- **Authenticated testing** — deeper scan with credentials (internal/white-box view)
- Supports high-level and low-level **Internet and industrial protocols**
- Built-in **NVT (Network Vulnerability Tests) feed** — 50,000+ tests, regularly updated
- Internal **NASL programming language** for custom vulnerability tests
- Performance tuning for **large-scale scans**

### Launching OpenVAS (Docker)

```bash
sudo su
docker run -d -p 443:443 --name openvas mikesplain/openvas
```

- Access via browser: `https://127.0.0.1/`
- Default credentials: `admin / admin`

### Scan Workflow

1. Navigate to **Scans → Tasks**
2. Click the **wand icon → Task Wizard**
3. Enter target IP or hostname
4. Click **Start Scan**
5. Wait for status to change from `Requested` → `Done` (~15–20 minutes)
6. Click **Done** to open the **Report: Results** view
7. Review discovered vulnerabilities by **severity** and **port**
8. Click individual vulnerabilities for detailed CVE, CVSS, and remediation info

### OpenVAS Output — What You Get

- Vulnerability name
- Severity level (Critical / High / Medium / Low / Log)
- Port and service the vulnerability is associated with
- CVE references
- Remediation guidance

### Critical Insight: Firewall ≠ Immunity

> [!warning] Key Finding
> In a controlled test, scanning a Windows Server 2022 target **before and after enabling Windows Firewall** produced **identical results**. The firewall did not reduce the discovered vulnerabilities.
>
> This demonstrates that:
> - Firewalls filter traffic but **do not patch underlying software vulnerabilities**
> - OpenVAS can still enumerate services and detect weaknesses through common allowed ports (e.g., 445, 135, 3389)
> - A **hardened system requires patching + firewall**, not firewall alone

### OpenVAS Limitations

- Vulnerability scanners are **most effective for internal/white-box testing** when credentials are provided (authenticated scan)
- Without credentials, results reflect what an unauthenticated attacker sees — may miss patch-level details
- **Manual verification** is always required after scanner output — false positives exist
- Cannot replace manual exploitation or logic-based vulnerability testing

> [!important] Exam Tip
> OpenVAS is a **grey/white-box** tool at its best. Unauthenticated scans miss credential-based checks (e.g., patch levels, local user accounts, registry keys). Always pair scanner output with manual verification.

---

## Vulnerability Assessment Methodology (Summary)

```
1. Reconnaissance (Footprinting, Scanning, Enumeration)
   └── Identify services, OS, open ports
2. Vulnerability Research
   └── CWE (weakness classes) → CVE (specific flaws) → NVD (scored/patched)
3. Automated Scanning
   └── OpenVAS → NVT feed → scan results with CVSS severity
4. Manual Verification
   └── Confirm findings, eliminate false positives
5. Reporting
   └── Severity ranking, remediation recommendations
```

---

## Exam Cheatsheet

### Databases & Scoring

| Resource | Maintained By | Purpose |
|---|---|---|
| **CWE** | MITRE | Weakness *categories/types* — CWE-79 = XSS, CWE-89 = SQLi |
| **CVE** | MITRE / US-CERT | Specific vulnerability *instances* in specific products |
| **NVD** | NIST | CVE + CVSS scores + remediation links |
| **CVSS** | FIRST.org | Severity scoring (0.0–10.0): Low / Medium / High / Critical |

### CWE Navigation

| Action | Path |
|---|---|
| Search for a service's weaknesses | CWE site → Search tab → Google Custom Search |
| View top weakness list | CWE List tab → External Mappings → CWE Top 25 (2023) |
| CWE entry format | e.g., `CWE-284` = Improper Access Control |

### OpenVAS Quick Reference

| Step | Command / Action |
|---|---|
| Run as root | `sudo su` |
| Launch OpenVAS (Docker) | `docker run -d -p 443:443 --name openvas mikesplain/openvas` |
| Access web UI | `https://127.0.0.1/` → admin / admin |
| Create scan | Scans → Tasks → Wand icon → Task Wizard |
| Scan time | ~15–20 minutes for a full host scan |
| NVT feed size | 50,000+ tests |

### Scanning Types

| Type | How It Works | Detection Risk |
|---|---|---|
| **Active Scanning** | Directly probes target — sends packets, queries services | Higher — visible on network |
| **Passive Scanning** | Monitors traffic without sending probes | Lower — no interaction with target |

### Key Distinctions (Exam Traps)

- **Vulnerability Assessment ≠ Penetration Test** — VA finds weaknesses; pentest exploits them to prove impact
- **CWE ≠ CVE** — CWE is a weakness class; CVE is a specific product flaw
- **Firewall ON ≠ Patched** — OpenVAS can still find vulnerabilities through allowed ports
- **Unauthenticated scan ≠ Full picture** — authenticated scans reveal patch levels and local config issues
- **Scanner output requires manual verification** — false positives are common
