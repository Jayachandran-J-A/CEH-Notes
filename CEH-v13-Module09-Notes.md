---
tags:
  - CEH-v13
  - social-engineering
  - phishing
  - SET
  - credential-harvesting
  - netcraft
  - human-exploitation
  - vishing
  - SMiShing
  - spear-phishing
  - whaling
  - pharming
  - MITRE-TA0001
aliases:
  - CEH Module 09 Social Engineering
  - Social Engineering Attacks CEH
date: 2026-06-24
---

# Social Engineering — CEH v13 Module 09

## Overview

**Social engineering** is the art of manipulating people into divulging confidential or sensitive information that can then be used to carry out malicious actions. It exploits **human psychology** rather than technical vulnerabilities — making it uniquely dangerous because no purely technological defense exists.

**Core principle:** The weakest link in any security chain is the human element.

**Why organizations remain vulnerable:**
- Insufficient security awareness training
- Unregulated access to information
- Siloed organizational structure with multiple independent units lacking cross-communication
- Non-existent or inadequately enforced security policies

**Impact of successful attacks:**
- Economic and financial losses
- Reputational and goodwill damage
- Loss of privacy (PII, credentials, trade secrets)
- Risk of terrorism or nation-state exploitation
- Legal liability, lawsuits, arbitration
- Temporary or permanent business closure

---

## Social Engineering Attack Categories

CEH v13 classifies attacks into three primary vectors. This taxonomy is heavily tested.

### Human-Based Social Engineering

Relies on **direct human-to-human interaction** — in person, by phone, or through impersonation.

| Technique | Description |
|---|---|
| **Impersonation** | Attacker poses as a trusted individual (IT staff, vendor, auditor, executive) to extract information or gain access |
| **Vishing** | Voice phishing — phone calls impersonating banks, IT helpdesk, or government agencies to extract credentials or OTPs |
| **Eavesdropping** | Passive interception of conversations (in-person, phone) to harvest sensitive information |
| **Shoulder Surfing** | Directly observing someone entering credentials, PINs, or sensitive data — in person or via camera |
| **Dumpster Diving** | Searching discarded physical documents, printouts, storage media for sensitive information |
| **Tailgating / Piggybacking** | Physically following an authorized person through a secured door — tailgating is without consent, piggybacking is with the person's (unwitting or willing) knowledge |

### Computer-Based Social Engineering

Uses **technology or digital systems** as the primary attack medium.

| Technique | Description |
|---|---|
| **Phishing** | Mass, untargeted fraudulent emails impersonating trusted entities to harvest credentials |
| **Spear Phishing** | Highly targeted phishing aimed at a specific individual, using personalized context (name, role, recent activity) |
| **Whaling** | Spear phishing targeting **senior executives** (CEO, CFO, CISO) — higher value target, higher effort |
| **Spamming** | Bulk unsolicited emails — often a delivery mechanism for phishing or malware |
| **Instant Messaging Attacks** | Phishing, malware links, or social engineering via IM platforms |
| **Fake Websites / Pop-ups** | Cloned or lookalike sites designed to capture credentials; pop-ups mimicking system alerts |

### Mobile-Based Social Engineering

Exploits **mobile platforms and SMS** as attack vectors.

| Technique | Description |
|---|---|
| **Malicious Apps** | Rogue applications published to legitimate app stores (Google Play, App Store) disguised as utilities |
| **Repackaged Apps** | Legitimate popular apps re-bundled with malware and distributed outside official stores |
| **Fake Security Apps** | Apps posing as antivirus or security tools — often request elevated permissions |
| **SMiShing** | SMS phishing — fraudulent text messages containing malicious links or requests for sensitive info |

> [!important] Exam Trap — Category Placement
> **Vishing** = Human-based (voice/phone). **SMiShing** = Mobile-based (SMS). Neither belongs in the computer-based category. Exam questions specifically test these boundaries.

---

## Phishing Variants — Taxonomy

Understanding the precise distinctions between phishing types is high-yield for CEH MCQs.

| Type | Medium | Targeting | Key Characteristic |
|---|---|---|---|
| **Phishing** | Email | Mass / untargeted | Generic lure, broad audience |
| **Spear Phishing** | Email | Specific individual | Personalized content, reconnaissance-driven |
| **Whaling** | Email | Senior executives only | High-value target, executive-themed lures (board memos, financial filings) |
| **Vishing** | Voice / Phone | Varies | Live or automated voice interaction |
| **SMiShing** | SMS | Mobile users | SMS link or callback lure |
| **Pharming** | DNS / Browser | Any | DNS cache poisoning — victim redirected without clicking any link |

> [!important] Pharming — No Click Required
> **Pharming** does NOT require the victim to click a link. The attacker poisons DNS so that even typing the legitimate URL into the browser resolves to the attacker's fake site. This distinguishes it from all other phishing variants.

---

## Lab 1 — Credential Harvesting with SET (Social-Engineer Toolkit)

### What SET Is

**SET (Social-Engineer Toolkit)** is an open-source, Python-driven penetration testing framework purpose-built for social engineering attacks. It is not just a phishing tool — it covers multiple attack vectors including email, web, and USB.

**Core capabilities:**
- Spear phishing with malicious email attachments
- Website cloning and credential harvesting
- Java applet attacks
- Metasploit browser exploits
- Credential Harvester and Tabnabbing
- Multi-attack method support (concurrent attack vectors)

**Attack vectors SET supports:**
- **Email** — spear phishing, mass mailer
- **Web** — site cloning, credential harvester, tabnabbing, BeEF hook injection
- **USB/Physical** — infectious USB/CD/DVD payloads

### Launching SET

```bash
sudo su
setoolkit
```

Accept the terms of service when prompted (`y`).

### Credential Harvester — Site Cloner

**Menu navigation (memorize the number sequence):**

```
1) Social-Engineering Attacks
  → 2) Website Attack Vectors
    → 3) Credential Harvester Attack Method
      → 2) Site Cloner
```

**Number sequence: 1 → 2 → 3 → 2**

**Site Cloner workflow:**

1. SET prompts for the attacker's IP address — this is the POST-back address where captured credentials will be sent
2. Enter the target URL to clone (e.g., `http://www.moviescope.com`)
3. SET downloads the page and clones it, hosting the replica locally on **port 80** via Apache
4. Attacker sends a phishing email with a deceptive hyperlink:
   - Display text: `www.moviescope.com/account-information` (appears legitimate)
   - Actual href: `http://10.10.1.13` (attacker's IP hosting the clone)
5. Victim clicks link → lands on identical clone of the target site
6. Victim submits credentials → credentials POST back to attacker machine → displayed in SET terminal in **plaintext**
7. Victim is transparently redirected to the real site — attack may go unnoticed

> [!warning] Detection Risk
> This attack is trivially detected by certificate warnings (HTTP vs HTTPS), URL inspection, and browser-based anti-phishing tools like Netcraft. In real engagements, TLS and a lookalike domain are necessary to increase effectiveness.

### Three Credential Harvester Methods in SET

| Method | Description |
|---|---|
| **Web Templates** | Pre-built credential capture pages (Google, Facebook, Twitter, etc.) — no external site needed |
| **Site Cloner** | Clones any live site by URL — preserves exact visual appearance |
| **Custom Import** | Import your own custom HTML — maximum attacker control over page content |

> [!important] Exam Answer
> The **third** credential harvester method is **"Custom Import"** — not "Custom HTML", not "Import HTML". The exact label in SET is **Custom Import**.

---

## Lab 2 — Phishing Detection with Netcraft

### What Netcraft Is

**Netcraft** is an internet security company that offers an **anti-phishing browser extension** (available for Chrome and Firefox). It operates as a community-powered detection network — users who report phishing sites contribute to a shared blocklist that protects all extension users.

**Analogy used in CEH:** "A giant neighborhood watch scheme."

### Netcraft Extension Capabilities

- **Site Report** for any visited page — includes:
  - Background (site owner, hosting provider)
  - Network (BGP routing, hosting ASN)
  - IP Geolocation
  - SSL/TLS certificate details (issuer, validity, grade)
  - First seen date and site rank
- **Automatic blocking** of sites flagged as phishing in the Netcraft database
- **Community reporting** — users can report suspected phishing sites directly from the extension

### Phishing Detection Response

When Netcraft identifies a visited site as phishing, it intercepts the request and displays:

**"Suspected Phishing"**

The user is presented with two options:
- **Visit anyway** — proceed to the site (override the block, treating it as trusted)
- **Report mistake** — indicate that the site has been incorrectly classified as phishing

> [!important] Exam Answer
> The exact message displayed by Netcraft for a phishing site is **"Suspected Phishing"** — not "Blocked", not "Dangerous Site", not "Phishing Detected". The precise wording is tested.

### Other Phishing Detection Resources

- **PhishTank** — community-sourced phishing URL database (submit and verify phishing URLs)
- **Anti-Phishing Working Group (APWG)** — industry consortium tracking phishing trends and coordinating takedowns
- **Google Safe Browsing** — browser-integrated blocklist powering Chrome, Firefox, and Safari warnings
- **Microsoft SmartScreen** — integrated into Edge and Windows Defender for URL and file reputation

---

## Social Engineering Countermeasures

### Organizational Controls
- Implement and enforce clear **security policies** covering:
  - Verification procedures for any request involving sensitive access or data transfer
  - Clean desk policy
  - Visitor escort requirements
  - Data classification and handling procedures
- **Regular security awareness training** — employees are the last line of defense

### Physical Controls
- **Badge access systems** — limit physical access by role
- **Escort policies** for visitors and contractors
- **Secure document disposal** — shred all printed sensitive material (counters dumpster diving)
- Camera systems to detect shoulder surfing in sensitive areas

### Technical Controls
- **Email filters** — spam and phishing detection at the gateway
- **Anti-phishing browser extensions** (e.g., Netcraft) — endpoint-level detection
- **Multi-Factor Authentication (MFA)** — limits credential theft impact; even captured passwords are insufficient
- **URL filtering and web proxies** — block known malicious sites before the user reaches them
- **DNS security (DNSSEC)** — mitigates pharming via DNS cache poisoning

### Incident Response
- Formal process for employees to **report suspected social engineering attempts**
- Security hotline or ticketing system for SE incident reporting
- Post-incident review and awareness reinforcement

---

## Exam Cheatsheet

### Core Definition

| Concept | Key Point |
|---|---|
| Social Engineering | Exploits **human psychology**, not technology |
| Primary defense | **Education and awareness training** — no technological defense can fully stop it |
| Target | Human weakness — trust, authority, urgency, fear |

---

### Attack Categories — Quick Reference

| Category | Medium | Techniques |
|---|---|---|
| **Human-Based** | Person-to-person | Impersonation, Vishing, Eavesdropping, Shoulder Surfing, Dumpster Diving, Tailgating, Piggybacking |
| **Computer-Based** | Digital / Internet | Phishing, Spear Phishing, Whaling, Spamming, IM attacks, Fake websites/pop-ups |
| **Mobile-Based** | Mobile / SMS | Malicious apps, Repackaged apps, Fake security apps, SMiShing |

---

### Phishing Types — Quick Distinctions

| Type | Targeting | Special Feature |
|---|---|---|
| **Phishing** | Mass, untargeted | Generic lure |
| **Spear Phishing** | Specific individual | Personalized, requires recon |
| **Whaling** | Senior executives only | CEO, CFO, CISO targets |
| **Vishing** | Varies | **Voice/phone** — Human-based category |
| **SMiShing** | Mobile users | **SMS** — Mobile-based category |
| **Pharming** | Any | DNS poisoning — **no click required** |

---

### SET — Social-Engineer Toolkit

| Item | Detail |
|---|---|
| Type | Open-source, Python-based social engineering framework |
| Attack vectors | Email, Web, USB |
| Launch command | `sudo setoolkit` |
| Credential Harvester menu path | 1 → 2 → 3 → 2 |
| Menu path decoded | Social-Engineering Attacks → Website Attack Vectors → Credential Harvester → Site Cloner |
| Hosting port (Site Cloner) | **Port 80** (Apache) |
| Credentials display | Plaintext in terminal, posted back to attacker IP |

| Credential Harvester Method | Description |
|---|---|
| Web Templates | Pre-built pages (Google, Facebook, etc.) |
| Site Cloner | Clone any live URL |
| **Custom Import** | Import custom HTML (3rd method — exam tested) |

---

### Netcraft — Quick Reference

| Item | Detail |
|---|---|
| Type | Anti-phishing browser extension |
| Model | Community-powered ("neighborhood watch scheme") |
| Phishing alert message | **"Suspected Phishing"** |
| Options shown | **Visit anyway** / **Report mistake** |
| Site report shows | Background, Network, IP Geolocation, SSL/TLS, First seen date, Site rank |

---

### Key Exam Traps — Do Not Get Caught

| Trap | Correct Answer |
|---|---|
| What does Netcraft display for phishing? | **"Suspected Phishing"** — not "Blocked" or "Dangerous" |
| What is the 3rd SET credential harvester method? | **Custom Import** — not "Custom HTML" or "Import" |
| Which category is Vishing? | **Human-Based** — voice/phone interaction |
| Which category is SMiShing? | **Mobile-Based** — SMS medium |
| Does Pharming need the victim to click a link? | **No** — DNS poisoning redirects even direct URL typing |
| What is Whaling? | Spear phishing specifically targeting **senior executives** |
| What is the only real defense against social engineering? | **Education and security awareness training** — no technical defense fully stops it |
| What does SET attack via Site Cloner host on? | **Port 80** via Apache |
| SET credential sequence number? | **1 → 2 → 3 → 2** |
