---
tags:
  - CEH-v13
  - skill-check
  - wireless-hacking
  - mobile-hacking
  - IoT-hacking
  - OT-hacking
  - cloud-security
  - cryptography
  - PhoneSploit
  - ADB
  - MQTT
  - Modbus
  - VeraCrypt
  - CrypTool
  - MD5-integrity
  - APK-analysis
  - wireshark-expert-info
  - practical-lab
aliases:
  - CEH Skill Check Part 4
  - CEH Practical Exam Part 4
date: 2026-06-26
---

# CEH v13 Skill Check — Part IV: Wireless, Mobile, IoT/OT, Cloud & Cryptography

> [!note] Scope
> Covers **Modules 16–20**: Android PCAP DoS severity analysis, PhoneSploit keycodes/screenshot/file access, APK permission auditing, MQTT and Modbus/OT PCAP analysis, MD5 file integrity verification, CryptoForge/VeraCrypt decryption, AES encryption package usage, and CrypTool cryptanalysis.

---

## Topic Overview

| Topic | Key Tool(s) | Module |
|---|---|---|
| Android PCAP — DoS Severity Analysis | Wireshark (Expert Info) | 10/17 |
| PhoneSploit — Android Keycode Lookup | PhoneSploit | 17 |
| ADB File Access + Delete (Downloads) | ADB / PhoneSploit | 17 |
| PhoneSploit Screenshot — LOIC Attack | PhoneSploit (option 6) | 17 |
| APK Permission Audit | apktool / aapt / SISIK.hu (online) | 17 |
| MQTT PCAP — Topic Name Extraction | Wireshark | 18 |
| OT/Modbus PCAP — Alert Message Analysis | Wireshark | 18 |
| MD5 File Integrity Verification | md5sum / certutil | 20 |
| Decoding Encrypted Files | BCTextEncoder / CryptoForge / OpenSSL | 20 |
| AES Decryption — Advanced Encryption Package | Adv. Encryption Package | 20 |
| VeraCrypt Volume — File Count | VeraCrypt | 20 |
| CrypTool Cryptanalysis | CrypTool 1.4 | 20 |

---

## Android PCAP — DoS Severity Analysis

### Wireshark Expert Information Analysis

**Expert Information** classifies packet anomalies by severity — the DoS attack severity is read directly from this panel.

```
# Wireshark navigation:
Analyze → Expert Information

# Or keyboard shortcut: Shift+Ctrl+E
```

### Severity Levels in Wireshark Expert Info

| Severity | Color | Code | Meaning |
|---|---|---|---|
| **Error** | Red | Error | Serious packet-level errors (malformed, checksum fail) |
| **Warning** | Yellow | Warn | Unusual conditions (e.g., retransmission, OOO packet) |
| **Note** | Cyan | Note | Notable conditions (e.g., connection established/closed) |
| **Chat** | Grey | Chat | Low-level informational messages |

### Procedure for Andro.pcapng

```
1. Open Andro.pcapng in Wireshark
2. Analyze → Expert Information
3. The panel shows grouped severity levels with counts
4. The DoS attack packets are grouped under their severity category
5. Note the severity level name shown for the attack traffic
```

> [!important] Exam Tip
> Answer format **Aaaaaaa** = 7 chars, first cap. **Warning** = W-a-r-n-i-n-g = 7 chars. DoS attack traffic (SYN floods, UDP floods) typically generates **Warning**-level expert info entries in Wireshark. Look for the category with the highest packet count in the attack session.

### Expert Info Message Categories for DoS

```
# Common expert info entries for DoS traffic:
# - "TCP Retransmission" → Warning
# - "TCP Out-Of-Order" → Warning
# - "TCP Duplicate ACK" → Note
# - "TCP connection rejected" → Warning or Note
# - "ICMP flood" → Warning
```

---

## PhoneSploit — Android Keycode Lookup

### Android KEYCODE Reference

PhoneSploit's "Send Keycode" feature uses standard Android `KeyEvent` codes. KEYCODE 75 is a specific key in the Android keycode table.

**Android KeyEvent KEYCODE-75 = `APOSTROPHE`**

```
# Android KeyEvent number → Key Name mapping (relevant range):
69  = KEYCODE_MINUS
70  = KEYCODE_EQUALS
71  = KEYCODE_LEFT_BRACKET
72  = KEYCODE_RIGHT_BRACKET
73  = KEYCODE_BACKSLASH
74  = KEYCODE_SEMICOLON
75  = KEYCODE_APOSTROPHE   ← Answer
76  = KEYCODE_GRAVE
```

> [!important] Exam Tip
> **KEYCODE_75 = APOSTROPHE** — 10 uppercase letters (A-P-O-S-T-R-O-P-H-E) matching format **AAAAAAAAAA** exactly.

### PhoneSploit Navigation for Keycodes

```
# In PhoneSploit menu:
# Select option for "Send keycode" or "Android keyboard" actions
# Press 'p' for next page to scroll through keycodes
# Find the entry where the code number = 75
# The name displayed = the answer
```

### PhoneSploit Menu Reference

| Option | Action |
|---|---|
| 1 | Connect to device |
| 6 | Take screenshot |
| 8 | List apps |
| 10 | Pull file from device |
| 13 | List installed applications |
| 14 | Open interactive shell |
| 23 | Open URL in device browser |
| 27 | Device info |
| (keycode section) | Send specific Android keycode |

---

## ADB File Access — Android Downloads

### ADB Command Chain for File Access

```bash
# Step 1: Connect to device (confirm ADB is already connected from Challenge 2)
adb devices
# or
adb connect [device_IP]:5555

# Step 2: List files in Android Downloads folder
adb shell ls /sdcard/Download/
# or
adb shell ls /sdcard/Downloads/

# Step 3: Read the confidential file
adb shell cat /sdcard/Download/[filename]
# Note: record only the NUMERIC VALUES from the file content

# Step 4: Delete the file covertly
adb shell rm /sdcard/Download/[filename]

# Verify deletion
adb shell ls /sdcard/Download/
```

### Alternative via PhoneSploit

```
# PhoneSploit → Option 10 (Pull a file from device)
# Enter path: /sdcard/Download/[filename]
# File is saved locally on attacker machine
# Read content: cat [filename]
# Then use adb shell rm to delete remotely
```

> [!note] Answer Format
> **NNNNNNNN** = 8 digits = numeric account ID/code found in the file. Strip any non-numeric characters (dashes, spaces, text labels) and enter only the 8-digit number.

---

## PhoneSploit Screenshot — LOIC Attack

### Taking Screenshot via PhoneSploit

```
# PhoneSploit → Option 6 (Take screenshot of device)
# Screenshot is saved locally (typically as screenshot.png or similar)
# Open the screenshot to read the LOIC attack parameters shown on the mobile screen
```

### Reading LOIC Screenshot

The screenshot shows the LOIC (Low Orbit Ion Cannon) tool running on the Android device:
- **Target IP** = the machine being attacked
- **Send method** = the attack type (HTTP, TCP, UDP)

```
# LOIC Android attack parameters visible in screenshot:
# IP: [target IP in format NNN.NN.N.NN]
# Method: HTTP / TCP / UDP
```

> [!note] Answer Format
> **NNN.NN.N.NN/AAAA** = IP address + `/` + method. Example: `192.10.1.22/HTTP`. LOIC methods: **HTTP** (4 chars = AAAA ✓), TCP (3 chars), UDP (3 chars). The 4-char format confirms **HTTP** is the method shown.

---

## APK Permission Audit

### Method 1: apktool Decompile + grep

```bash
# Decompile the APK
apktool d /path/to/AntiMalwarescanner.apk -o /tmp/apk_output/

# Search AndroidManifest.xml for call log permission
grep -i "READ_CALL_LOG" /tmp/apk_output/AndroidManifest.xml
grep -i "call_log" /tmp/apk_output/AndroidManifest.xml

# If output shows:
# <uses-permission android:name="android.permission.READ_CALL_LOG"/>
# → Answer: Yes

# If no output:
# → Answer: No
```

### Method 2: aapt (Android Asset Packaging Tool)

```bash
# Dump permissions list from APK
aapt dump permissions AntiMalwarescanner.apk

# Or aapt2:
aapt2 dump permissions AntiMalwarescanner.apk

# Filter for call log
aapt dump permissions AntiMalwarescanner.apk | grep -i call
```

### Method 3: SISIK.hu — Online APK Analyzer

**SISIK.hu** (https://sisik.eu/apk-tool) is an online APK analysis tool. Upload the APK → get a full breakdown of permissions, activities, services, receivers, and metadata. No installation required.

```
Steps:
1. Navigate to: https://sisik.eu/apk-tool
2. Click "Choose file" → upload AntiMalwarescanner.apk
3. Wait for analysis to complete
4. Navigate to "Permissions" section in the report
5. Look for READ_CALL_LOG in the list
6. Answer: Yes (if present) / No (if absent)
```

> [!note] SISIK.hu vs apktool
> | Method | Requirement | Speed | Use When |
> |---|---|---|---|
> | **SISIK.hu** | Internet + browser only | Fast (online) | Quick check, no CLI needed |
> | **apktool** | Installed tool + CLI | Manual | Full decompile + inspect manifest |
> | **aapt** | Android SDK tools installed | Fast | Quick permission dump |

### Method 4: unzip + Manual Inspection

```bash
# APK is a ZIP archive
unzip AntiMalwarescanner.apk -d /tmp/apk_raw/

# AndroidManifest.xml is binary-encoded in APK — use apktool to get readable XML
# Raw unzip alone won't give readable manifest
```

### Key Android Permissions for CEH

| Permission | Danger Level |
|---|---|
| `READ_CALL_LOG` | Dangerous — reads call history |
| `READ_CONTACTS` | Dangerous — reads contacts |
| `READ_SMS` | Dangerous — reads SMS messages |
| `ACCESS_FINE_LOCATION` | Dangerous — GPS location |
| `RECORD_AUDIO` | Dangerous — microphone |
| `CAMERA` | Dangerous — camera |
| `SEND_SMS` | Dangerous — can incur charges |

> [!important] Exam Tip
> Answer format **Aaa** = 3 chars = **Yes** (Y-e-s) if `READ_CALL_LOG` permission is present in AndroidManifest.xml. The question implies the app is malicious ("AntiMalwarescanner" fake AV), so the answer is likely **Yes**.

---

## MQTT PCAP Analysis — Topic Extraction

### Wireshark MQTT Analysis

```
# Open IOT Traffic.pcapng in Wireshark
# Apply MQTT filter:
mqtt

# Find MQTT PUBLISH message (type = 3)
# Expand packet:
# MQ Telemetry Transport Protocol
#   ├── Header Flags: 0x30 (Publish Message)
#   ├── Topic: [topic_name]   ← THIS is the answer
#   └── Message/Payload: [message content]
```

### MQTT Message Types in Wireshark

| Message Type | Code | Direction |
|---|---|---|
| CONNECT | 1 | Client → Broker |
| CONNACK | 2 | Broker → Client |
| **PUBLISH** | **3** | **Either direction** |
| PUBACK | 4 | Receiver → Sender |
| SUBSCRIBE | 8 | Client → Broker |
| SUBACK | 9 | Broker → Client |

### MQTT Topic Naming Patterns (IoT)

```
# Common IoT MQTT topic structures:
sensor/temperature
floor/relay
device/status
home/light/1
motor/speed
```

> [!note] Answer Format
> **Aaaaa*Aaaaa** — 5 chars + separator + 5 chars. In CEH format notation, `*` = literal separator character. The topic name follows IoT naming convention: e.g., `Motor/Speed` or `Floor/Relay` or `Smart/Meter`. The MQTT topic field in Wireshark shows the exact string.

---

## OT/Modbus PCAP Analysis

### Wireshark OT Protocol Filters

```
# Try these filters on NetworkNS_Traffic.pcapng:
modbus                    # Modbus TCP (port 502)
dnp3                      # DNP3 (SCADA)
iec104                    # IEC 60870-5-104
bacnet                    # Building Automation
coap                      # CoAP (IoT)
```

### Modbus Alert Analysis

```
# For Modbus:
modbus
# Expand: Modbus/TCP
# Look for exception responses or function codes:
# FC 1 = Read Coils
# FC 3 = Read Holding Registers
# FC 16 = Write Multiple Registers
# FC 0x80+ = Exception codes (alert conditions)

# Filter Modbus exceptions:
modbus.func_code >= 128
```

### Protocol-Specific Alert Hunting

```
# If it's a custom IoT protocol, try:
# Statistics → Protocol Hierarchy → identify the dominant protocol

# Follow a TCP stream to see the full alert text:
# Right-click packet → Follow → TCP Stream
# Read the plaintext alert message

# Search for alert keywords:
# Edit → Find Packet → String → "alert" or "warning" or "error"
```

> [!note] Answer Format
> **Aaaa Aaa*aa *aaaa** — contains spaces and literal asterisks (or other separators) within the message. This matches a structured alert string. Read the exact text from the packet payload/follow-stream view.

---

## MD5 File Integrity Verification

### Concept
Compare MD5 hashes of files in the "Archive" folder against the original hashes in FileHashes.txt. A mismatch = tampered file.

### Windows — certutil (EH Workstation-2)

```cmd
# Generate MD5 hash of each file
certutil -hashfile C:\Users\Admin\Documents\Archive\[filename] MD5

# Example:
certutil -hashfile C:\Users\Admin\Documents\Archive\Report.docx MD5
certutil -hashfile C:\Users\Admin\Documents\Archive\Module.pdf MD5

# Compare output against FileHashes.txt:
type C:\Users\Admin\Documents\FileHashes.txt
```

### PowerShell (Alternative)

```powershell
# Get MD5 hash
Get-FileHash -Algorithm MD5 "C:\Users\Admin\Documents\Archive\*" | Format-Table

# Compare all files at once:
Get-FileHash -Algorithm MD5 (Get-ChildItem "C:\Users\Admin\Documents\Archive\*") |
  Select-Object Hash, Path
```

### Linux — md5sum

```bash
# Generate hashes for all files in directory
md5sum /path/to/Archive/*

# Compare against stored hashes
cat FileHashes.txt

# Automated comparison:
md5sum -c FileHashes.txt
# Files with "FAILED" = tampered
```

> [!important] Procedure
> 1. Read FileHashes.txt to get the expected (original) MD5 values per file
> 2. Run `certutil -hashfile [file] MD5` for each file in Archive folder
> 3. Compare generated hash vs stored hash — mismatch = tampered
> 4. Answer = filename WITHOUT extension (format **Aaaaaa** = 6 chars, first cap)

---

## Decoding Encrypted Files

### BCTextEncoder — BCText Format Decoding

**BCTextEncoder** is a freeware encoder/decoder that uses password-based symmetric encryption. Encoded files begin with the header text **"BCTextEncoder Utility"** — this is the key identifier.

```
# Identify BCText format:
# Open EncodedFile.txt in Notepad → first line reads:
# "BCTextEncoder Utility version X.X.X.X"
# or "BCA..."

# Decoding Steps:
1. Launch BCTextEncoder (BCTextEncoder.exe)
2. File → Open → select EncodedFile.txt
3. Enter password: Pa$$w0rd (as given in the challenge)
4. Click Decode/Decrypt
5. The decoded text reveals the IP address
```

> [!important] BCTextEncoder vs CryptoForge
> | Indicator | Tool |
> |---|---|
> | File starts with "BCTextEncoder..." header | **BCTextEncoder** |
> | File has `.CFE` extension | CryptoForge |
> | File has `.aes` extension | Advanced Encryption Package (AEP) |
>
> Check the file header/extension FIRST before choosing the decryption tool.

### CryptoForge Decryption (for `.CFE` files)

```
# CryptoForge encrypted files have .CFE extension
# If EncodedFile.txt was encrypted with CryptoForge:
1. Right-click EncodedFile.txt → CryptoForge → Decrypt
2. Enter password: Pa$$w0rd
3. File decrypts to reveal the IP address
```

### OpenSSL AES Decryption (If AES-encrypted)

```bash
# Standard AES-256-CBC (default openssl enc)
openssl enc -d -aes-256-cbc -in EncodedFile.txt -out decoded.txt -k "Pa\$\$w0rd"

# AES-128-CBC
openssl enc -d -aes-128-cbc -in EncodedFile.txt -out decoded.txt -k "Pa\$\$w0rd"

cat decoded.txt
# Output: IP address like 10.10.10.10
```

### Base64 Decode (If just encoded, not encrypted)

```bash
# Try Base64 first (no password needed for pure encoding):
base64 -d EncodedFile.txt
# If IP appears → it was just Base64 (password hint may be a red herring)

# If file is binary: 
file EncodedFile.txt
# Check if it's binary encrypted or text-encoded
```

### VeraCrypt Hidden Volume (If volume file)

```bash
veracrypt --text --mount EncodedFile.txt /mnt/vc --password "Pa\$\$w0rd"
```

> [!note] Answer Format
> **NN.NN.NN.NN** = private IP address like `10.10.10.10` or `10.10.1.22`. All four octets are 2 digits each (format NN not NNN). Private ranges: 10.x.x.x / 172.16.x.x / 192.168.x.x.

---

## Advanced Encryption Package (AEP) — Decryption

### Advanced Encryption Package (AEP)

- Windows GUI tool for symmetric file encryption
- Located at: `E:\CEH-Tools\CEHv12 Module 20 Cryptography\Cryptography Tools`
- Supports AES, Blowfish, Twofish, 3DES, etc.
- Encrypted files get `.aes` extension

### Decryption Steps

```
1. Navigate to: E:\CEH-Tools\CEHv12 Module 20 Cryptography\Cryptography Tools\
2. Launch Advanced Encryption Package (AEP.exe)
3. File → Decrypt file(s)
4. Browse to: C:\Users\Admin\Documents\AccessCode.docx.aes
5. Enter decryption password: qwerty
6. Select algorithm (auto-detect from file header)
7. Click Decrypt
8. Decrypted file: AccessCode.docx opens in Word
9. Read the access code: format AAA*AAA*NNNN
```

> [!note] Answer Format
> **AAA*AAA*NNNN** = 3 uppercase + `*` + 3 uppercase + `*` + 4 digits. Example: `CEH*KEY*2024` or `AES*SEC*2025`. The actual content is in the decrypted Word document.

---

## VeraCrypt Volume — File Count

### Mounting a VeraCrypt Volume

```bash
# Linux (command line):
veracrypt --text --mount \
  /path/to/secret \
  /mnt/veracrypt1 \
  --password test \
  --pim 0 \
  --keyfiles "" \
  --protect-hidden no \
  --truecrypt

# Count files:
ls /mnt/veracrypt1/ | wc -l

# Or with hidden files:
ls -la /mnt/veracrypt1/ | grep -v "^total" | grep -v "^\." | wc -l

# Unmount when done:
veracrypt -d /mnt/veracrypt1
```

### Windows (GUI — EH Workstation-2)

```
1. Open VeraCrypt
2. Select an empty drive slot (e.g., Z:)
3. Click "Select File" → navigate to the "secret" file in Documents
4. Click "Mount"
5. Enter password: test
6. Click OK
7. Volume mounts as drive Z: (or chosen letter)
8. Open the mounted drive in Explorer → count files
9. Click "Dismount" when done
```

> [!note] Answer Format
> **N** = single digit (1–9 files). Count ALL files in the root of the VeraCrypt volume. Don't count directories — only files.

---

## CrypTool Cryptanalysis

### Filename Analysis

```
cryt-128-06encr.hex
│    │   │  │    └─── File contains hex-encoded data
│    │   │  └──────── "encr" = encrypted
│    │   └─────────── "06" = could be a variant/offset indicator
│    └─────────────── "128" = 128-bit key length → AES-128, Serpent-128, Twofish-128, etc.
└──────────────────── "cryt" = cryptography (truncated)
```

### CrypTool Analysis Steps

```
# CrypTool 1.4 (classic, commonly used in CEH labs):
1. File → Open → select cryt-128-06encr.hex
2. Indiv. Procedures → Crypt/Decrypt → Symmetric (modern) → AES
   - Key length: 128 bits
   - Try decryption with empty key or known patterns
3. If AES doesn't work, try: Analysis → Symmetric Crypt/Decrypt → AES

# CrypTool 2 (alternative):
1. Open File
2. Drag file to workspace
3. Use "Decrypt" component
4. Try AES with 128-bit key
5. Read decrypted text
```

### Identifying the Algorithm

The filename "128" + hex encoding strongly suggests **AES-128 (Rijndael)**:
- AES = Rijndael algorithm standardized by NIST
- 128-bit key = AES-128
- "Rijndael" = 8 chars (R-i-j-n-d-a-e-l)

Other 128-bit candidates to try in CrypTool:
- Serpent (7 chars: S-e-r-p-e-n-t)
- Twofish (7 chars: T-w-o-f-i-s-h)
- Blowfish (8 chars)

> [!note] Format: Aaaaaaa/**aa**aA*a
> This complex format indicates the answer contains:
> - 7-char word (Aaaaaaa) = algorithm name like `Serpent` or `Twofish`
> - `/` = literal slash separator
> - Remaining characters = decrypted hidden text with mixed case + asterisk
>
> The hidden text (after algorithm identification) is extracted from the decrypted CrypTool output. Check the filename hint: "06" may relate to the key bytes or padding configuration in CrypTool.

### CrypTool Hex File Processing

```
# If file is raw hex, convert first:
xxd -r -p cryt-128-06encr.hex > cryt-128-06encr.bin

# Then analyze the binary in CrypTool
# Or in CrypTool: File → Open → set filter to "Hex File"
```

---

## Key Tool Summary for Part IV

### Mobile Platform Tools

```bash
# ADB commands (Android Debug Bridge)
adb devices                                    # list connected devices
adb connect [IP]:5555                         # connect wirelessly
adb shell ls /sdcard/Download/                 # list Downloads
adb shell cat /sdcard/Download/[file]          # read file
adb shell rm /sdcard/Download/[file]           # delete file
adb pull /sdcard/Download/[file] ./            # copy to local

# APK analysis
apktool d [file.apk] -o /tmp/output/           # decompile
grep "READ_CALL_LOG" /tmp/output/AndroidManifest.xml
aapt dump permissions [file.apk]               # list permissions

# PhoneSploit
python3 PhoneSploit.py                         # launch
# option 1 = connect, 6 = screenshot, 10 = pull file, 14 = shell
```

### Wireshark Filters for Part IV

```
mqtt                              # MQTT IoT traffic
modbus                            # Modbus TCP (OT/SCADA)
mqtt.msgtype == 3                 # MQTT PUBLISH messages only
```

### Cryptography Tools

```bash
# MD5 hash (Linux)
md5sum [file]
md5sum -c FileHashes.txt           # verify all at once

# MD5 hash (Windows)
certutil -hashfile [file] MD5
Get-FileHash -Algorithm MD5 [file]

# VeraCrypt (Linux)
veracrypt --text --mount [volume] [mountpoint] --password [pw] --pim 0 --keyfiles ""

# OpenSSL decrypt
openssl enc -d -aes-256-cbc -in [file] -out [out] -k "[password]"

# Base64 decode
base64 -d [file]
```

---

## Exam Cheatsheet

### Challenge Format Hints → Expected Answers

| Format | Chars | Likely Answer / Source |
|---|---|---|
| `Aaaaaaa` | 7 | **Warning** (Wireshark Expert Info severity) |
| `AAAAAAAAAA` | 10 uppercase | **APOSTROPHE** (Android KEYCODE_75) |
| `NNNNNNNN` | 8 digits | Numeric account ID from Downloads file |
| `NNN.NN.N.NN/AAAA` | IP+method | LOIC target IP + **HTTP** (4 caps) |
| `Aaa` | 3 | **Yes** (READ_CALL_LOG permission found) |
| `Aaaaa*Aaaaa` | 5+sep+5 | MQTT topic name (e.g., Motor/Speed) |
| `Aaaaaa` | 6 | Tampered filename without extension |
| `NN.NN.NN.NN` | IP | Decoded IP address |
| `AAA*AAA*NNNN` | code | Decrypted access code from AEP |
| `N` | 1 digit | File count in VeraCrypt volume |
| `Aaaaaaa/...` | complex | CrypTool algorithm/hidden text result |

### Critical Tool Reference

| Task | Tool | Key Command/Step |
|---|---|---|
| PCAP severity level | Wireshark | Analyze → Expert Information → severity column |
| Android keycode lookup | PhoneSploit | Send keycode menu, KEYCODE_75 = **APOSTROPHE** |
| ADB file access | `adb shell` | `adb shell cat /sdcard/Download/[file]` |
| ADB file delete | `adb shell` | `adb shell rm /sdcard/Download/[file]` |
| Screenshot via ADB | PhoneSploit | Option 6 = Take Screenshot |
| APK permission check | apktool | `grep "READ_CALL_LOG" AndroidManifest.xml` |
| MQTT topic | Wireshark | Filter `mqtt` → PUBLISH → Topic field |
| OT alert message | Wireshark | Filter `modbus` → Follow TCP Stream |
| MD5 hash (Windows) | certutil | `certutil -hashfile [file] MD5` |
| Tampered file | md5sum comparison | Generated hash ≠ stored hash = tampered |
| BCText-encoded file decode | BCTextEncoder | Launch → File → Open → enter `Pa$$w0rd` → Decode (file starts with "BCTextEncoder..." header) |
| CryptoForge decrypt | CryptoForge | Right-click → Decrypt → enter `Pa$$w0rd` (`.CFE` extension) |
| AEP decrypt | Adv. Encryption Package | Decrypt → select `.aes` file → enter `qwerty` |
| VeraCrypt mount | VeraCrypt | Select File → Mount → password `test` → count files |
| CrypTool analysis | CrypTool 1.4 | Open hex file → Indiv. Procedures → Crypt/Decrypt |

### Android KEYCODE Reference (Around 75)

| Code | Key Name |
|---|---|
| 73 | KEYCODE_BACKSLASH |
| 74 | KEYCODE_SEMICOLON |
| **75** | **KEYCODE_APOSTROPHE** |
| 76 | KEYCODE_GRAVE |
| 77 | KEYCODE_AT |

### Wireshark Expert Info Severity Levels

| Level | Color | Trigger Examples |
|---|---|---|
| **Error** | Red | Malformed packet, checksum error |
| **Warning** | Yellow | TCP retransmission, DoS flood packets |
| **Note** | Cyan | Connection reset, SYN-ACK |
| **Chat** | Grey | Normal connection establishment |

### Critical Distinctions

| Concept | Key Point |
|---|---|
| KEYCODE_75 = APOSTROPHE | PhoneSploit shows key names; 75 = Android KeyEvent apostrophe |
| apktool vs aapt | apktool = full decompile + readable XML; aapt = quick permission dump |
| MD5 `md5sum -c` | Compares a list of hashes in GNU format (`hash  filename`) |
| VeraCrypt PIM | `--pim 0` means no special PIM (default is required for automated CLI mount) |
| AEP vs CryptoForge vs BCTextEncoder | AEP = `.aes`; CryptoForge = `.CFE`; BCTextEncoder = file starts with "BCTextEncoder..." header |
| SISIK.hu | Online APK analyzer at https://sisik.eu/apk-tool — upload APK → check permissions instantly |
| LOIC methods | HTTP, TCP, UDP — format AAAA confirms **HTTP** (only 4-char option) |
| MQTT PUBLISH | Message type 3 — carries topic + payload; topic is the sensor channel name |
| CrypTool "128" hint | AES-128 (Rijndael) — most common 128-bit block cipher in CEH |
