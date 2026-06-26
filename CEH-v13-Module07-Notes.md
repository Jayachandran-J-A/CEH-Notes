---
tags:
  - CEH-v13
  - malware-analysis
  - trojan
  - RAT
  - virus
  - worm
  - static-analysis
  - dynamic-analysis
  - reverse-engineering
  - njRAT
  - IDA-Pro
  - OllyDbg
  - process-monitor
  - sandbox
  - behavioral-analysis
  - module-07
aliases:
  - CEH Module 07 Malware Threats
  - Malware Analysis CEH
  - Static Dynamic Malware Analysis
date: 2026-06-19
---

# CEH v13 Module 07 — Malware Threats

## Overview

**Malware** (malicious software) is any program designed to disrupt, damage, or gain unauthorized access to a system. Module 07 covers malware taxonomy, creation/deployment mechanics, and two core analysis disciplines: **static analysis** (examine without execution) and **dynamic analysis** (behavioral observation during execution).

---

## Malware Taxonomy

### Trojan
- Appears legitimate but contains malicious payload hidden inside
- Does NOT self-replicate (key distinction from viruses/worms)
- Requires user interaction to execute (social engineering delivery)
- Creates a backdoor for persistent attacker access
- Subtypes: **RAT**, Downloader, Dropper, Rootkit, Banking Trojan, Ransomware Trojan

### Remote Access Trojan (RAT)
- A Trojan subtype that gives the attacker **full remote control** of the victim machine
- Capabilities:
  - File manager (upload/download/delete)
  - Process manager (view/kill processes)
  - Registry editor
  - Remote shell (command execution)
  - Remote desktop (GUI access)
  - Keylogger
  - Webcam/microphone capture
  - Botnet C2 management
  - Credential theft (browsers, saved passwords)
  - USB propagation

> [!important] Exam Trap — RAT vs Trojan
> All RATs are Trojans, but not all Trojans are RATs. A RAT specifically provides **interactive remote control** with a persistent back-channel to the attacker. A generic Trojan may only drop a payload or open a single backdoor port without providing a full interactive session.

### Virus
- Self-replicating malicious code that **attaches itself to a host file**
- Requires a host file to exist and spread
- Activates when the infected host file is executed
- Does NOT self-propagate across networks autonomously (key distinction from worm)
- Types: File infector, Boot sector, Macro, Polymorphic, Metamorphic, Multipartite

### Worm
- Self-replicating malware that spreads **autonomously across networks without a host file**
- Exploits OS/application vulnerabilities or uses network shares to propagate
- Does not need user interaction after initial execution
- Consumes bandwidth and system resources during propagation

> [!important] Exam Trap — Virus vs Worm
> **Virus:** needs a host file, needs user action to spread. **Worm:** standalone, spreads autonomously over the network. A virus converted to a worm (as in JPS Virus Maker) gains autonomous spreading capability.

### Rootkit
- Hides malware presence at the kernel or OS level
- Intercepts and modifies system calls to conceal files, processes, registry keys, and network connections
- Types: User-mode, Kernel-mode, Bootloader (bootkits), Hypervisor (virtual machine–based)
- Detection: memory forensics, integrity checkers, offline scanning (rootkits are blind to their own hiding when the OS is running)

### Spyware
- Silently monitors and exfiltrates user activity (keystrokes, screenshots, browsing, credentials)
- Does not typically cause visible damage
- Delivered via Trojans, PUPs (potentially unwanted programs), or browser extensions

### Ransomware
- Encrypts victim files or locks the system, demands payment for decryption key
- Modern variants use asymmetric encryption (RSA/ECC) — attacker holds private key
- Double extortion: encrypt AND exfiltrate for dual leverage

### Keylogger
- Records keystrokes to capture credentials, PINs, private data
- Types: Software (API hooks, kernel-level) and Hardware (USB/PS2 in-line devices)

---

## Lab 1 — Remote Access Trojans: njRAT

### njRAT Architecture

**njRAT** is an open-source RAT widely documented in CEH materials. It operates on a **C2 (Command and Control)** model:

```
Attacker Machine (C2 Server/Builder)
        ↓  configures attacker IP + port
[njRAT Builder] → generates → Server.exe (stub/payload)
        ↓  delivered via email/USB/shared drive/social engineering
Victim Machine
        ↓  victim double-clicks Server.exe
Persistent reverse connection → back to Attacker C2 on port 5553
```

### njRAT Configuration (Builder Parameters)

| Parameter | Value / Function |
|---|---|
| Host | Attacker IP address (C2 listener) |
| Port | **5553** (default) |
| Randomize Stub | Randomizes binary signatures to evade AV |
| USB Spread | Copies payload to all connected USB drives |
| BSOD Protection | Prevents victim from triggering BSOD (keeps session alive) |
| Output | `Server.exe` (the payload delivered to victim) |

### njRAT Capabilities

- **Keylogging** — captures all keystrokes
- **Browser credential theft** — extracts saved passwords from browsers
- **File operations** — upload, download, delete, execute
- **Process manipulation** — list, kill, inject
- **Registry access** — read/write/delete keys
- **Remote shell** — full interactive cmd/bash session
- **Remote desktop** — live GUI screen capture and control
- **Webcam/microphone spy** — live feed activation
- **Botnet C2** — manage multiple infected hosts from single panel
- **USB propagation** — spreads to removable media automatically

### Persistence Mechanism

- Once `Server.exe` executes on the victim, it installs itself with **startup persistence** (registry `Run` key or scheduled task)
- Connection re-establishes **automatically after every system restart**
- No user interaction needed after initial execution

### Delivery Vectors

- Shared network drives
- Email attachments (phishing)
- USB drives
- Drive-by downloads
- Bundled with legitimate software (Trojanized installers)

> [!warning] Detection Risk
> njRAT communicates on port 5553 by default. Network monitoring tools (TCPView, CurrPorts) will expose the reverse connection as an outbound connection to an external IP on a non-standard port. AV solutions detect the njRAT stub signature unless `Randomize Stub` is enabled.

---

## Lab 2 — Virus Creation: JPS Virus Maker 4.0

### Overview

**JPS Virus Maker** is a virus construction kit used in CEH labs to understand how malware is built. Output: `Server.exe` (placed in the same directory as `jps.exe`).

### Configurable Payloads

| Option | Effect on Victim |
|---|---|
| Auto Startup | Adds registry `Run` key — executes on every boot |
| Disable Task Manager | Prevents process inspection/killing |
| Disable Windows Update | Prevents security patches |
| Disable Control Panel | Limits system configuration access |
| Disable Drives | Hides/disables drive letters |
| Hide Desktop Icons | Clears the desktop |
| Enable Remote Desktop | Opens RDP access |
| Remove Bluetooth | Disables Bluetooth adapter |
| Turn Off Windows Firewall/Defender | Removes host-based protection |
| Change Windows Password | Locks out the legitimate user |
| Change Computer Name | Alters system identity |

### Worm Conversion

To convert the virus to a self-propagating **worm**:
- Enable: **Convert to Worm** checkbox
- Set: **Worm Name** (executable name used during propagation)
- Set: **Copy After** interval (seconds between propagation attempts)

> [!important] Exam Tip — Virus → Worm Conversion
> Adding autonomous spreading logic (network copy routines with a copy interval) transforms a static virus into a worm. The CEH exam tests this distinction: a worm does NOT require a host file and spreads **without user interaction**.

### Additional Build Options

- **Trigger Event:** `None` = payload activates immediately on execution; can be set to specific triggers
- **Icon Change:** Replace default `.exe` icon with a JPG (disguise as PDF, image, or document)
- **Architecture:** x64 (64-bit) or x86 (32-bit) output

### Observed Victim Effects

Upon `Server.exe` execution:
- Desktop goes blank (icons hidden)
- User password changed (lockout)
- Task Manager disabled (no process visibility)
- Firewall/Defender disabled (exposed to further attack)

---

## Lab 3 — Static Malware Analysis

### What is Static Analysis?

Static analysis = **examine the malware binary WITHOUT executing it**.

Goal: identify what the malware is, what it might do, and how it is structured — without triggering its payload.

### Static Analysis Techniques (CEH Ordered List)

1. **File fingerprinting** — compute MD5/SHA1/SHA256 hash; compare to known malware databases
2. **Local and online malware scanning** — upload to VirusTotal, Hybrid Analysis; check AV engines
3. **Performing strings search** — extract readable ASCII/Unicode strings (URLs, IPs, registry keys, error messages, C2 domains)
4. **Identifying packing and obfuscation** — detect UPX, custom packers using entropy analysis or tool signatures
5. **Finding Portable Executable (PE) information** — parse PE header: imports, exports, sections, timestamps, compiler artifacts
6. **Identifying file dependencies** — determine which DLLs/APIs are called (imports table)
7. **Malware disassembly** — convert binary to assembly instructions for logic analysis

### Tool: Hybrid Analysis (Online Sandbox)

**URL:** https://www.hybrid-analysis.com

- Free automated malware sandbox (submit file or URL)
- Detects: viruses, worms, Trojans, ransomware, exploits
- Supported environments: **Windows 11 64-bit**, other OS profiles
- Report outputs:
  - **Threat Score:** 0–100 (100 = confirmed malicious)
  - **SHA hash** of submitted file
  - **AV Results:** CrowdStrike Falcon, MetaDefender (OPSWAT)
  - Network connections, dropped files, registry changes, process trees
- Lab file: `tini.exe` → Threat Score **100** (confirmed malicious)

**Alternative/Similar Online Sandbox Tools:**

| Tool | Notes |
|---|---|
| Any.Run | Interactive online sandbox — user can interact with malware in real time |
| Valkyrie Sandbox | Comodo's threat intelligence platform |
| JOESandbox Cloud | Deep behavioral analysis, detailed reporting |
| Jotti | Multi-AV scanner (similar to VirusTotal) |
| VirusTotal | 70+ AV engine scan, community reports, YARA rules |

### Tool: Detect It Easy (DIE) — File Type and Packer Detection

**DIE** (Detect It Easy) performs signature-based detection on binary files to identify:
- File type (PE, ELF, Mach-O, etc.)
- Compiler/linker used
- Packer (UPX, MPRESS, ASPack, Themida, etc.)
- Protector (VMProtect, Enigma, etc.)
- Entropy (high entropy = likely packed/encrypted)

**Supported platforms:** Windows, Linux, macOS

**Analysis outputs per file:**
- OS, compiler, programming language
- MD5 / SHA1 hash
- Entry point address
- File size
- Tabs: File Info, Hash, Entropy Graph, MIME, Hex view, Signatures

**Open architecture:** users can write and add custom signature scripts (JavaScript-based)

#### ELF File Format (Linux Executables)

**ELF** = Executable and Linkable Format — the standard binary format for Linux/Unix executables, shared libraries, and core dumps.

Three main components:
1. **ELF Header** — magic bytes (`\x7fELF`), architecture, entry point, program/section header offsets
2. **Sections** — `.text` (code), `.data` (initialized data), `.bss` (uninitialized data), `.rodata` (read-only strings), `.symtab` (symbols)
3. **Segments (Program Headers)** — describes how to map sections into memory at runtime (LOAD, DYNAMIC, NOTE)

> [!important] Exam Tip — PE vs ELF
> Windows executables use **PE (Portable Executable)** format. Linux executables use **ELF** format. Magic bytes: PE files start with `MZ` (4D 5A); ELF files start with `\x7fELF` (7F 45 4C 46). DIE and file command can identify both.

**Alternative packer/analysis tools:**

| Tool | Purpose |
|---|---|
| UPX | Most common open-source executable packer; also used for unpacking |
| ASPack | Commercial PE packer |
| VMProtect | Code virtualization/obfuscation protector |
| Macro_Pack | Generate/obfuscate Office macro payloads |

### Tool: IDA Pro (Disassembler)

**IDA** (Interactive DisAssembler) converts binary machine code into assembly instructions for human analysis.

**Version used in CEH:** IDA Pro Freeware 8.4

**Core capabilities:**
- Generates **execution flow charts** (control flow graphs)
- Generates **function call graphs**
- Identifies API calls, imports, string references
- Detects code obfuscation and anti-analysis tricks
- Supports multiple architectures (x86, x64, ARM, MIPS, etc.)

**Key IDA Views:**

| View | Access | Purpose |
|---|---|---|
| IDA View-A (Graph mode) | Default | Visual control flow graph of disassembled code |
| IDA View-A (Text mode) | Space bar toggle | Linear disassembly listing |
| HexView-1 | Hex tab | Raw hex dump of the binary |
| Imports tab | View → Open Subviews → Imports | All imported functions and DLLs |
| Flow chart | View → Graphs → Flow chart | Full execution path visualization |
| Function calls | View → Graphs → Function calls | Call hierarchy diagram |

**Lab file analyzed:** `face.exe` (Klez worm/virus sample)
**Detected file type:** `Portable Executable for 80386 (PE) [pe64.dll]`

**Use cases in malware analysis:**
- Understand program logic and intent
- Identify C2 communication routines
- Find hardcoded IPs, domains, registry keys (via string references)
- Detect anti-debugging / anti-VM tricks
- Reconstruct packer stubs for unpacking

### Tool: OllyDbg (Dynamic Debugger for Static Inspection)

**OllyDbg** is a 32-bit (x86) user-mode debugger that emphasizes **binary code analysis** — particularly useful when IDA's static view is obscured by packing or obfuscation.

> [!important] Key Distinction — IDA vs OllyDbg
> **IDA** = disassembler — reads the binary statically and reconstructs code flow without execution. **OllyDbg** = debugger — executes the binary under controlled conditions, allowing single-stepping, live register inspection, and breakpoints. Use IDA first for structure; use OllyDbg when packed code must be traced at runtime.

**OllyDbg capabilities:**
- Traces CPU registers (EAX, EBX, ECX, EDX, EIP, ESP, EBP, flags)
- Recognizes procedure calls, loops, and API calls
- Extracts strings and constants from executing memory
- Maps executable modules and memory regions

**OllyDbg Views:**

| View | Purpose |
|---|---|
| Log window | Entry point, loaded modules, initial API calls |
| Executable Modules | All DLLs and EXEs loaded into process space |
| Memory Map | Virtual memory layout (code, data, heap, stack segments) |
| Threads | All running threads, their current EIP |

**Permanent breakpoints on system calls (anti-analysis bypass):**
When enabled, OllyDbg breaks on:
- `KERNEL32.UnhandledExceptionFilter`
- `NTDLL.KiUserExceptionDispatcher`
- `NTDLL.ZwContinue`
- `NTDLL.NtQueryInformationProcess`

These are commonly used by malware for **anti-debugging detection** — breaking on them allows analysis to proceed past the checks.

**Lab file analyzed:** `tini.exe`

**Strengths for malware analysis:**
- Bypasses obfuscation via single-stepping through encrypted/packed code
- Reveals decrypted payload in memory after unpacking routine executes
- Identifies self-modifying code
- Exposes runtime API calls hidden from static imports table

---

## Lab 4 — Dynamic Malware Analysis

### What is Dynamic Analysis?

Dynamic analysis = **execute the malware in a controlled/sandboxed environment and observe its runtime behavior**.

Also called **behavioral analysis**.

**Reveals information unavailable from static analysis:**
- Domain names and IP addresses contacted
- File paths created, modified, or deleted
- Registry keys added/modified
- Additional files downloaded (droppers/stagers)
- DLLs injected into other processes
- Installation persistence mechanisms
- Network traffic patterns and protocols

> [!important] Exam Tip — Static vs Dynamic
> Static analysis is **safer** (no execution risk) but can be defeated by packing/obfuscation. Dynamic analysis **bypasses obfuscation** because the malware must decrypt/unpack itself to run, but requires a **safe, isolated sandbox** to prevent actual infection.

### System Baselining

Before executing malware, capture a **clean system snapshot** (baseline):
- Running processes
- Open ports and active connections
- Registry state
- File system state
- Loaded drivers and services
- Startup entries

After execution, compare current state against baseline → **delta = malware behavior**.

### Host Integrity Monitoring Domains

During dynamic analysis, monitor these system areas:

| Category | What to Watch |
|---|---|
| Port monitoring | New listeners, outbound connections, C2 beaconing |
| Process monitoring | New processes spawned, process injection, hollowing |
| Registry monitoring | Run keys, services, COM hijacks, persistence entries |
| Windows services monitoring | New services installed, existing services modified |
| Startup program monitoring | Registry Run/RunOnce, Startup folder, scheduled tasks |
| Event logs | Security events (4688 process creation, 4624 logon, 7045 new service) |
| Installation monitoring | New MSI/setup activity, installer files dropped |
| File and folder monitoring | New files created, existing files modified or deleted |
| Device driver monitoring | New `.sys` files, kernel modules loaded |
| Network traffic monitoring | DNS queries, HTTP/S C2 traffic, data exfiltration |
| DNS monitoring | Queries for C2 domains, DGA patterns, unusual hostnames |
| API calls monitoring | Suspicious WinAPI sequences (VirtualAllocEx, WriteProcessMemory, CreateRemoteThread) |

### Tool: TCPView (Network Connection Monitor)

**TCPView** (Sysinternals) provides real-time visibility into all **TCP and UDP endpoints** on the system.

**Key columns:**

| Column | Description |
|---|---|
| Process Name | Name of the process owning the connection |
| PID | Process ID |
| Protocol | TCP or UDP |
| State | LISTENING, ESTABLISHED, CLOSE_WAIT, TIME_WAIT |
| Local Address | Local IP and port |
| Remote Address | Remote IP (resolved to domain name if possible) |
| Remote Port | Destination port |

**Capabilities:**
- Real-time updates (color highlights: green = new, red = closed)
- Resolves remote IPs to hostnames automatically
- **Kill Process** — terminate the process owning a connection
- **Close Connection** — forcibly terminate a TCP connection
- Command-line equivalent: **Tcpvcon** (same data, scriptable output)

**Lab finding:** `Trojan.exe` visible in TCPView with outbound connection to attacker IP on port **5553** (njRAT default)

### Tool: CurrPorts (Advanced Port/Process Correlation)

**CurrPorts** lists all open TCP/IP and UDP ports with full process metadata.

**Distinguishing features over TCPView:**
- Displays **full executable path** (not just process name)
- Shows **file version info** and **product info**
- Shows **process creation time**
- Shows **user account** that created the process
- **Auto-marks suspicious ports in PINK** — processes lacking version info or icons (commonly unsigned/unrecognized malware)

**Actions available:**
- Right-click → **Kill Processes Of Selected Ports**
- Right-click → **Close Selected TCP Connections**
- Export: HTML, XML, tab-delimited

**Lab finding:** `Trojan.exe` displayed with Remote Address and Remote Port populated → confirms active C2 connection; highlighted in pink due to missing version info.

> [!important] Exam Tip — CurrPorts Pink Highlighting
> CurrPorts marks applications **without version information or icons** in pink. Legitimate Windows processes and signed applications always have version info. Unsigned/custom malware compiled without resource sections will appear pink — this is a fast visual triage signal.

### Tool: Process Monitor (Procmon)

**Process Monitor** (Sysinternals) provides real-time monitoring of **file system, Registry, and process/thread activity**.

**Historical context:** Procmon replaced the legacy tools:
- **Filemon** — file system monitoring
- **Regmon** — registry monitoring

Both capabilities are now unified in Procmon.

**Key columns:**

| Column | Description |
|---|---|
| Time | Timestamp of the event |
| PID | Process ID |
| Process Name | Executable name |
| Operation | Type of activity (ReadFile, WriteFile, RegSetValue, Process Create, etc.) |
| Path | File path or registry key affected |
| Result | SUCCESS, ACCESS DENIED, NAME NOT FOUND, etc. |
| Detail | Additional parameters (e.g., data written, flags) |

**Event Properties — three tabs:**

| Tab | Content |
|---|---|
| Event | Date, Thread ID, Event Class (File System/Registry/Process), Operation, Result, Path, Duration |
| Process | Full process details (parent PID, command line, image path, user) |
| Stack | Full thread call stack with symbol resolution (shows which DLLs called the operation) |

**Advanced Procmon features:**
- **Non-destructive filtering** — filter without losing captured events; toggle filters on/off
- **Session ID** tracking — distinguishes per-session process activity
- **Username** tracking — identifies which user context an operation ran under
- **Full thread stacks with symbol support** — resolves DLL names and function names in call chains

**Filters useful for malware analysis:**

```
Operation is RegSetValue  → captures all registry writes (persistence detection)
Operation is WriteFile    → captures file drops and modifications
Path contains Startup     → catches startup folder writes
Path contains Run         → catches registry Run key persistence
Result is SUCCESS         → reduces noise (focus on what actually worked)
```

**Alternative process monitoring tools:**

| Tool | Notes |
|---|---|
| Process Explorer | Sysinternals — enhanced Task Manager, shows process hierarchy, DLLs, handles |
| OpManager | Network and infrastructure monitoring (enterprise) |
| Monit | Open-source Unix process monitoring and auto-restart |
| ESET SysInspector | Snapshot-based system state analysis |
| System Explorer | GUI-based process explorer with online lookup |

---

## Key Distinctions — High-Yield Exam Content

### Virus vs Worm vs Trojan vs RAT

| Property | Virus | Worm | Trojan | RAT |
|---|---|---|---|---|
| Self-replicates | Yes (needs host file) | Yes (standalone) | No | No |
| Needs host file | Yes | No | No | No |
| Needs user action to spread | Yes | No | Yes (initial execution) | Yes (initial execution) |
| Spreads across network autonomously | No | Yes | No | No |
| Provides remote control | No | No | No | Yes (key feature) |
| Appears legitimate | Possible | Possible | Yes (defining trait) | Yes |

### Static vs Dynamic Analysis

| Dimension | Static Analysis | Dynamic Analysis |
|---|---|---|
| Execution required | No | Yes |
| Safe to perform | Yes (no risk) | Requires isolated sandbox |
| Defeated by | Packing, obfuscation, encryption | Anti-VM, anti-sandbox, timing checks |
| Reveals | Code structure, imports, strings, compiler artifacts | Runtime behavior, C2 traffic, file drops, registry changes |
| Tools | IDA, OllyDbg, DIE, Hybrid Analysis, strings | TCPView, CurrPorts, Procmon, Wireshark, sandboxes |
| Speed | Fast | Slower (must observe behavior over time) |

### IDA vs OllyDbg

| Feature | IDA Pro | OllyDbg |
|---|---|---|
| Type | Disassembler | Debugger |
| Execution | No (static) | Yes (controlled) |
| Architecture | Multi-arch (x86, x64, ARM, MIPS) | x86 32-bit only |
| Use case | Code structure, function graph, imports | Single-step through packed/obfuscated code |
| Packed binaries | Limited (sees packed stub) | Can unpack at runtime |
| Anti-debug bypass | No | Yes (breakpoints on exception handlers) |

---

## MITRE ATT&CK Mappings

| Technique | MITRE ID | Malware Behavior |
|---|---|---|
| User Execution: Malicious File | T1204.002 | Victim double-clicks Server.exe |
| Boot or Logon Autostart: Registry Run Keys | T1547.001 | njRAT/JPS persistence via Run key |
| Remote Access Software | T1219 | njRAT RAT C2 channel |
| Input Capture: Keylogging | T1056.001 | njRAT keylogger module |
| Screen Capture | T1113 | njRAT remote desktop/screenshot |
| Video Capture | T1125 | njRAT webcam capture |
| Replication Through Removable Media | T1091 | njRAT USB spread, JPS worm copy |
| Modify Registry | T1112 | JPS: disable Task Manager, Firewall |
| Impair Defenses: Disable/Modify Tools | T1562.001 | Disable Defender, Firewall |
| Masquerading: Match Legitimate Name | T1036 | Icon swap in JPS to disguise exe |

---

## Exam Cheatsheet

### Malware Type Quick Reference

| Type | Key Trait | Spreads How | Requires Host File |
|---|---|---|---|
| Virus | Attaches to host file | User runs infected file | Yes |
| Worm | Standalone executable | Network, autonomous | No |
| Trojan | Disguised as legitimate | Social engineering | No |
| RAT | Remote interactive control | Social engineering | No |
| Rootkit | Hides at kernel/OS level | Dropped by other malware | No |
| Spyware | Silent data exfiltration | PUPs, Trojans | No |
| Ransomware | Encrypts files, demands payment | Various | No |
| Keylogger | Records keystrokes | Various | No |

### njRAT Key Facts

| Item | Value |
|---|---|
| Type | RAT (Remote Access Trojan) |
| Default C2 Port | **5553** |
| Builder output | `Server.exe` |
| Persistence method | Registry Run key (auto-restarts on reboot) |
| Spread vector | USB, email, shared drive |
| Evasion option | Randomize Stub (AV bypass) |

### JPS Virus Maker Key Facts

| Item | Value |
|---|---|
| Output file | `Server.exe` |
| Worm conversion | Enable "Convert to Worm" + set Worm Name + Copy After interval |
| Icon disguise | JPG icon swap |
| Architecture | x64 or x86 |
| Immediate trigger | Trigger Event = None |

### Static Analysis Tools

| Tool | Type | Key Capability |
|---|---|---|
| Hybrid Analysis | Online sandbox | Threat score 0–100, AV results, behavioral report |
| Any.Run | Interactive online sandbox | Real-time user-driven malware interaction |
| VirusTotal | Online multi-AV scanner | 70+ AV engines, YARA, community reports |
| DIE (Detect It Easy) | Local binary analyzer | File type, compiler, packer, entropy detection |
| IDA Pro | Disassembler | Assembly code, flow charts, imports, function calls |
| OllyDbg | x86 Debugger | Runtime single-step, register trace, anti-debug bypass |
| strings | CLI utility | Extract ASCII/Unicode strings from binary |
| UPX | Packer/unpacker | Pack or unpack UPX-compressed executables |

### Dynamic Analysis Tools

| Tool | Key Capability | Unique Feature |
|---|---|---|
| TCPView | Real-time TCP/UDP connections | Color highlights new/closed connections; includes Tcpvcon CLI |
| CurrPorts | Open ports with full process metadata | **Pink highlighting** for unsigned/unversioned processes |
| Process Monitor (Procmon) | File, Registry, Process activity | Non-destructive filtering, thread stacks with symbols |
| Process Explorer | Enhanced Task Manager | Process tree, DLL/handle view |
| Wireshark | Full packet capture | Protocol decode, follow TCP stream |

### ELF vs PE File Format

| Property | ELF (Linux) | PE (Windows) |
|---|---|---|
| Magic bytes | `\x7fELF` (7F 45 4C 46) | `MZ` (4D 5A) |
| Used for | Linux executables, .so shared libs | Windows .exe, .dll, .sys |
| Components | Header, Sections, Segments | DOS header, NT headers, Section table |

### Procmon Filters for Malware Analysis

| Filter | Detects |
|---|---|
| `Operation is RegSetValue` | Registry persistence writes |
| `Operation is WriteFile` | File drops, payload staging |
| `Path contains \Run` | Autorun registry key persistence |
| `Path contains Startup` | Startup folder persistence |
| `Path contains AppData\Roaming` | Common malware staging location |
| `Result is SUCCESS` | Focus on what actually executed |

### Common Exam Traps — Module 07

| Trap | Correct Answer |
|---|---|
| "Which malware spreads without user interaction?" | **Worm** (not virus — virus needs user to run host file) |
| "Which malware requires a host file?" | **Virus** (worm and Trojan are standalone) |
| "What is the key feature of a RAT vs generic Trojan?" | **Interactive remote control** (bidirectional session, not just a backdoor port) |
| "Static analysis is safer because…" | No execution = no detonation risk; packing can defeat it |
| "Dynamic analysis bypasses obfuscation because…" | Malware must unpack/decrypt itself in memory to run |
| "CurrPorts highlights suspicious processes in…" | **Pink** (processes missing version info or icons) |
| "Procmon replaced which two tools?" | **Filemon** (file system) + **Regmon** (registry) |
| "njRAT default C2 port is…" | **5553** |
| "JPS Virus Maker converts virus to worm by…" | Enabling "Convert to Worm" + setting a Copy After interval |
| "TCPView CLI equivalent is…" | **Tcpvcon** |
| "IDA vs OllyDbg — which executes the binary?" | **OllyDbg** (debugger); IDA does not execute |
| "ELF magic bytes are…" | `\x7fELF` |
| "Hybrid Analysis threat score for confirmed malicious?" | **100** (scale 0–100) |
