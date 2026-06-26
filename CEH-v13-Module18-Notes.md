---
tags:
  - CEH-v13
  - IoT-hacking
  - OT-hacking
  - MQTT
  - SCADA
  - ICS
  - CAN-bus
  - Shodan
  - replay-attack
  - can-utils
  - ICSim
  - wireshark
  - IoT-footprinting
  - industrial-control-systems
aliases:
  - IoT and OT Hacking
  - Module 18
  - MQTT Security
  - CAN Bus Attack
date: 2026-06-25
---

# IoT and OT Hacking — Module 18

## Overview

### IoT vs OT Distinction

| Domain | Definition | Examples |
|---|---|---|
| **IoT (Internet of Things)** | Consumer and enterprise smart devices connected to the Internet | Smart cameras, thermostats, wearables, medical devices, smart meters |
| **OT (Operational Technology)** | Hardware/software monitoring and controlling physical industrial processes | PLCs, SCADA systems, HMIs, RTUs, DCS |
| **ICS (Industrial Control Systems)** | Umbrella term for OT — includes SCADA, DCS, PLC systems | Power grids, water treatment, oil/gas pipelines, manufacturing |

### Why IoT/OT Is Uniquely Vulnerable

- Devices prioritize **availability** over confidentiality (can't patch live industrial systems)
- **Long lifecycle** — IoT devices often run 10–20 years without firmware updates
- **Weak/default credentials** — many ship with hardcoded or default username/password
- **No lockout mechanisms** — unlimited brute-force attempts allowed
- **No encryption** — many IoT protocols transmit in cleartext (MQTT, CoAP, Modbus, HTTP)
- **Physical exposure** — devices in public spaces are tamper-accessible

### Attacker Goals for IoT/OT

- Spy on users (cameras, microphones)
- Steal sensitive data (health records, financial data)
- **Build botnets for DDoS** (Mirai botnet was IoT-based)
- Ransomware — lock access to devices
- Manipulate physical processes (open valves, disable safety systems)
- Commit financial fraud (smart payment terminals)
- Gain physical access (smart locks)

---

## IoT Hacking Phases

| Phase | Actions |
|---|---|
| **1. Information Gathering** | Whois, GHDB, Shodan, banner grabbing, FCC ID lookup |
| **2. Vulnerability Scanning** | Identify open ports, default creds, unpatched firmware, insecure protocols |
| **3. Launch Attacks** | Exploit vulnerabilities — replay, MITM, brute force, firmware extraction |
| **4. Gain Remote Access** | Shell access, C2 connection, firmware backdoor |
| **5. Maintain Access** | Persistent malware, modified firmware, botnet enrollment |

---

## IoT Communication Protocols (CEH Reference)

| Protocol | Layer | Port | Notes |
|---|---|---|---|
| **MQTT** | Application | TCP **1883** (plain), 8883 (TLS) | Pub/Sub; M2M; IoT standard; extremely lightweight |
| **CoAP** | Application | UDP 5683 | Constrained Application Protocol; REST over UDP for IoT |
| **AMQP** | Application | TCP 5672 | Advanced Message Queuing; enterprise IoT/messaging |
| **HTTP/HTTPS** | Application | 80/443 | Web-based IoT management panels |
| **Modbus** | Application | TCP **502** | Industrial; SCADA/PLC; no auth, no encryption |
| **DNP3** | Application | TCP/UDP 20000 | Utility SCADA protocol (electric/water) |
| **Zigbee** | 802.15.4 | 2.4 GHz RF | Low-power mesh; home automation |
| **Z-Wave** | 800–900 MHz RF | — | Smart home devices; proprietary mesh |
| **BLE** | 2.4 GHz | — | Bluetooth Low Energy; wearables, beacons |
| **6LoWPAN** | Network | — | IPv6 over Low-Power Wireless PAN |
| **CAN** | Data Link | — | Controller Area Network; automotive; no auth |

> [!important] Exam Tip
> **MQTT default port = TCP 1883** (unencrypted) and **8883** (TLS-encrypted). Port **1883** is defined by IANA as MQTT over TCP. Shodan query `port:1883` finds exposed MQTT brokers. **Modbus = TCP 502** — industrial protocol with zero authentication.

---

## Phase 1: IoT Footprinting

### Whois Lookup for Protocol Organizations

Use Whois to identify organizations that develop/maintain IoT protocols. For MQTT:
- Organization: **OASIS** (oasis-open.org) — publisher of MQTT v5.0 standard
- Whois reveals: domain registration, name servers, registrant contact, IP ranges

### Google Hacking Database (GHDB) for SCADA/ICS

**GHDB** (exploit-db.com/google-hacking-database) contains pre-built dorks for ICS/SCADA:

```
# Find exposed SCADA login pages
"login" intitle:"scada login"

# Find exposed SCADA directory listings
intitle:"index of" scada

# Find HMI interfaces
intitle:"HMI" inurl:login

# Find Modbus/Schneider systems
inurl:"/ModbusGateway"
```

### Shodan — IoT Search Engine

**Shodan** indexes internet-connected devices by scanning all IPs for open ports and banners. It is the primary OSINT tool for IoT/ICS discovery.

#### Key Shodan Filters for IoT/OT

```
# Find open MQTT brokers
port:1883

# Find Modbus-enabled ICS/SCADA systems
port:502

# Find SCADA by PLC vendor
"Schneider Electric"

# Find SCADA systems by country
SCADA Country:"US"

# Find industrial systems by product
product:"Siemens S7"

# Find open industrial HMIs
"HMI" port:80

# Find default-cred IP cameras
"netcam" default password

# Find ADB-enabled Android (from Module 17)
port:5555 android
```

> [!important] Exam Tip
> Shodan is the **primary search engine for IoT/ICS reconnaissance**. The key ports to know: MQTT=**1883**, Modbus=**502**, HTTPS=443, ADB=5555. CEH directly tests the MQTT port number for Shodan queries.

### FCC ID Lookup

Every wireless device sold in the US has an **FCC ID** stamped on it. The FCC database (fcc.io or fccid.io) reveals:
- Internal device photos
- Circuit board layouts
- Technical documentation
- RF specifications
- Manufacturer information

Useful for hardware hacking and identifying chipsets/firmware update interfaces (JTAG, UART).

---

## Phase 2: MQTT Protocol Analysis

### MQTT Architecture

**MQTT (Message Queuing Telemetry Transport)** is a publish/subscribe messaging protocol:

```
Publisher (IoT Device)
       │
       │ Publish [topic: "temperature", msg: "38°C"]
       ▼
  MQTT Broker (Server)
       │
       │ Delivers to all subscribers of "temperature"
       ▼
Subscriber (Dashboard/Controller)
```

- **Broker** — central message router; receives all messages and distributes to subscribers
- **Publisher** — sends messages on a topic
- **Subscriber** — receives messages for topics it subscribed to
- **Topic** — hierarchical string path (e.g., `home/bedroom/temperature`)

### MQTT QoS Levels

| QoS | Level | Guarantee |
|---|---|---|
| **0** | At most once | Fire and forget — no acknowledgment |
| **1** | At least once | Acknowledged delivery — may duplicate |
| **2** | Exactly once | Guaranteed single delivery (4-part handshake) |

### MQTT Packet Types (Wireshark Analysis)

| Packet Type | Description |
|---|---|
| **CONNECT** | Client requests connection to broker |
| **CONNACK** | Broker acknowledges connection |
| **PUBLISH** | Client/broker sends a message on a topic |
| **PUBACK** | Acknowledgment for QoS 1 PUBLISH |
| **PUBREC** | Publish Received — QoS 2 step 1 response |
| **PUBREL** | Publish Release — QoS 2 step 2 (response to PUBREC) |
| **PUBCOMP** | Publish Complete — QoS 2 step 3 (response to PUBREL) |
| **SUBSCRIBE** | Client subscribes to a topic |
| **SUBACK** | Broker acknowledges subscription |
| **PINGREQ** | Keep-alive ping from client |
| **PINGRESP** | Broker response to keep-alive |
| **DISCONNECT** | Client requests disconnection |

### MQTT Publish Message Fields (Wireshark Dissection)

| Field | Description |
|---|---|
| **Header Flags** | Control packet type + flags |
| **DUP flag** | 0 = first attempt; 1 = possible re-send |
| **QoS** | Quality of service level (0, 1, or 2) |
| **Retain Flag** | 1 = broker stores message for future subscribers |
| **Topic Name** | UTF-8 string (hierarchical with `/`) |
| **Message** | Actual payload data being transmitted |

### MQTT QoS 2 Four-Step Exchange

```
Publisher          Broker
   │                  │
   │──── PUBLISH ────►│   (Step 1: Send message)
   │                  │
   │◄─── PUBREC ──────│   (Step 2: Broker received)
   │                  │
   │──── PUBREL ────►│   (Step 3: Publisher releases)
   │                  │
   │◄─── PUBCOMP ─────│   (Step 4: Broker complete — guaranteed delivery)
```

### MQTT Wireshark Analysis

```wireshark
# Filter MQTT packets only
mqtt

# Filter PUBLISH messages
mqtt.msgtype == 3

# Filter by topic
mqtt.topic contains "temperature"

# Filter CONNECT packets
mqtt.msgtype == 1
```

**Bevywise MQTT Ports:**
- **TCP 1883** — MQTT default (plain TCP connection between client and broker)
- **TCP 8083** — WebSocket port (browser-based IoT simulator connection)
- **HTTP :8080** — Broker web management interface (default credentials: `admin/admin`)

> [!important] Exam Tip — Bevywise Ports
> Q18.2.1.1: Default TCP port used by Bevywise MQTTRoute = **1883**. Q18.2.1.2: Default WebSocket port = **8083**.

### MQTT Security Issues

- **No authentication by default** — any client can connect and subscribe/publish
- **No transport encryption** on port 1883 — credentials and payloads in cleartext
- **Topic enumeration** — subscribing to `#` (wildcard) receives ALL messages on ALL topics
- **Broker as SPOF** — compromise broker = intercept/inject all IoT messages
- **Retained messages** — sensitive data permanently stored on broker

---

## Phase 3: CAN Bus Replay Attack

### CAN Protocol Overview

**CAN (Controller Area Network)** is a broadcast message-based protocol designed for reliable communication between microcontrollers in noisy environments.

| Attribute | Value |
|---|---|
| Developed by | Robert Bosch GmbH (1983) |
| Standard | ISO 11898 |
| Primary use | **Automotive** — connects ECUs (Engine Control Units) |
| Speed | 125 kbps – 1 Mbps |
| Security | **None** — no authentication, no encryption, no access control |
| Topology | Bus (all nodes share the same wire pair) |

**Automotive CAN Bus connects:**
- Engine control unit (ECU)
- Transmission control
- ABS / brake system
- Airbag controller
- Infotainment
- Door locks, window control
- Instrument cluster (speedometer, fuel gauge)

### Why CAN Is Vulnerable

- Any node on the bus can send any message — no sender authentication
- All nodes receive all messages — no access segmentation
- An attacker with physical access (OBD-II port) can inject arbitrary CAN frames
- **Replay attack** = capture legitimate CAN frames → replay them → trigger same physical action

### ICSim — CAN Bus Simulation Tool

**ICSim (Instrument Cluster Simulator)** simulates an automotive CAN bus with a visual dashboard for safe testing of CAN attacks.

**Components:**
- **IC Simulator** (`icsim`) — virtual dashboard (speedometer, door locks, turn signals)
- **CANBus Control Panel** (`controls`) — keyboard controller to send CAN messages

### Virtual CAN Interface Setup

```bash
# Load CAN kernel modules
sudo modprobe can
sudo modprobe vcan

# Create virtual CAN interface
sudo ip link add dev vcan0 type vcan

# Bring interface up
sudo ip link set up vcan0

# Verify interface exists
ifconfig    # vcan0 should appear
```

**Interface name:** `vcan0` (Virtual CAN interface 0)

### ICSim Launch Sequence

```bash
# Terminal 1: Start IC Simulator
cd ICSim
make              # Build executables first
./icsim vcan0

# Terminal 2: Start CANBus Control Panel
cd ICSim
./controls vcan0

# Terminal 3: Start CAN sniffer
cansniffer -c vcan0

# Terminal 4: Capture logs for replay
cd ICSim
candump -l vcan0
```

### ICSim Control Keys

| Function | Key |
|---|---|
| Accelerate | Up arrow |
| Left turn | Left arrow |
| Right turn | Right arrow |
| Unlock rear left door | Right Shift + X |
| Unlock rear right door | Right Shift + Y |
| Unlock front left door | Right Shift + A |
| Unlock front right door | Right Shift + B |
| Lock all doors | Hold Right Shift + Tap Left Shift |
| Unlock all doors | Hold Left Shift + Tap Right Shift |

### can-utils Command Reference

| Tool | Command | Purpose |
|---|---|---|
| `cansniffer` | `cansniffer -c vcan0` | Real-time CAN frame sniffer with color highlighting |
| `candump` | `candump -l vcan0` | Log CAN frames to file (`candump-[date].log`) |
| `canplayer` | `canplayer -I [logfile.log]` | **Replay attack** — replay captured CAN log |
| `cansend` | `cansend vcan0 [ID]#[data]` | Inject a single CAN frame |
| `cangen` | `cangen vcan0` | Generate random CAN traffic |

### CAN Replay Attack Workflow

```bash
# Step 1: Capture traffic while performing vehicle functions
candump -l vcan0
# Perform: accelerate, turn, lock/unlock doors
# Press Ctrl+C to stop capturing
# Log file: candump-[date]_[time].log

# Step 2: Verify log file created
ls   # Look for .log file

# Step 3: Perform replay attack
canplayer -I candump-2026-04-29_060452.log
# IC Simulator replays all recorded actions in real time
```

> [!important] Exam Tip
> The interface used for CAN sniffing in the lab = **vcan0**. This is the virtual CAN interface created via `ip link add dev vcan0 type vcan`. Direct answer to Q18.3.1.1.

### Real-World CAN Attack Implications

- OBD-II port (under dashboard) gives direct CAN bus access
- Attackers with USB CAN interface can inject frames to:
  - Falsify speedometer readings
  - Lock/unlock doors remotely
  - Enable/disable ABS or airbags
  - Control acceleration (throttle)
- Wireless CAN attacks via compromised ECUs (telematics units, Bluetooth, Wi-Fi head units)

---

## IoT Attack Taxonomy

| Attack Type | Description |
|---|---|
| **Rolling Code Attack** | Exploit keyless entry systems — capture and replay code before car owner uses it |
| **BlueBorne Attack** | Exploits Bluetooth stack vulnerabilities; no pairing required; RCE possible |
| **Jamming Attack** | RF jamming blocks IoT device communication (wireless DoS) |
| **Sybil Attack** | Attacker creates multiple fake node identities in a peer-to-peer IoT network |
| **Replay Attack** | Capture and retransmit valid messages to trigger unauthorized actions (CAN, smart locks) |
| **Firmware Analysis** | Extract and reverse-engineer device firmware for hardcoded credentials, backdoors |
| **Side-Channel Attack** | Extract cryptographic keys via power analysis, timing, EM emissions |
| **MQTT Attack** | Subscribe to `#` wildcard to receive all IoT messages; publish forged commands |
| **DNS Rebinding** | Bypass browser same-origin policy to attack local IoT device web interfaces |

---

## Defense and Countermeasures

### IoT Security Best Practices

| Control | Mitigation |
|---|---|
| **Change default credentials** | First action on any IoT device deployment |
| **Network segmentation** | Place IoT devices on dedicated VLAN; no direct access to IT network |
| **Disable unused services** | Turn off Telnet, FTP, SSH, HTTP management if not needed |
| **Firmware updates** | Patch regularly; monitor vendor security advisories |
| **Encrypted communication** | Use MQTT over TLS (port 8883), HTTPS, CoAPS |
| **MQTT authentication** | Enable broker-side username/password authentication |
| **Disable MQTT wildcard subscriptions** | Block `#` and `+` wildcard from untrusted clients |
| **Physical security** | Tamper-proof enclosures; lock OBD-II port in vehicles |
| **IoT IDS/IPS** | Detect anomalous CAN frames, MQTT injection, Modbus write commands |

---

## Exam Cheatsheet

### Key IoT Protocols and Ports

| Protocol | Port | Domain |
|---|---|---|
| MQTT | TCP **1883** (plain) / 8883 (TLS) | IoT M2M messaging |
| Modbus | TCP **502** | ICS/SCADA — industrial PLCs |
| CoAP | UDP 5683 | Constrained IoT devices |
| AMQP | TCP 5672 | Enterprise messaging |
| DNP3 | TCP/UDP 20000 | Utility SCADA |
| CAN | N/A (bus) | Automotive ECU |

### Shodan IoT Queries

```
port:1883          → Open MQTT brokers
port:502           → Modbus-enabled ICS/SCADA
"Schneider Electric" → SCADA PLC by vendor
SCADA Country:"US"  → SCADA systems by geolocation
port:5555 android   → Open ADB on Android devices
```

### MQTT QoS Levels

| QoS | Guarantee |
|---|---|
| 0 | At most once (fire and forget) |
| 1 | At least once (acknowledged, may duplicate) |
| 2 | Exactly once (4-packet exchange) |

### MQTT QoS 2 Packet Order

`PUBLISH → PUBREC → PUBREL → PUBCOMP`

### can-utils Commands

| Command | Purpose |
|---|---|
| `cansniffer -c vcan0` | Sniff CAN traffic on vcan0 |
| `candump -l vcan0` | Log CAN frames to file |
| `canplayer -I [logfile.log]` | **Replay attack** |
| `cansend vcan0 [ID]#[data]` | Inject custom CAN frame |

### Virtual CAN Setup (One-Liner Reference)

```bash
sudo modprobe can && sudo modprobe vcan && sudo ip link add dev vcan0 type vcan && sudo ip link set up vcan0
```

### Bevywise MQTT Ports

| Port | Protocol | Purpose |
|---|---|---|
| **1883** | TCP | MQTT plain — broker↔client |
| **8083** | WebSocket | Browser-based IoT simulator |
| **8080** | HTTP | Broker web management panel |

### Key Distinctions for CEH MCQs

| Question | Answer |
|---|---|
| MQTT default port | **TCP 1883** |
| MQTT encrypted port | TCP 8883 (MQTTS) |
| Modbus port | **TCP 502** |
| Shodan for open MQTT | `port:1883` |
| CAN virtual interface in lab | **vcan0** |
| candump flag for logging | `-l` |
| Replay attack tool (CAN) | `canplayer` |
| CAN sniffing tool | `cansniffer` |
| ICSim components | `icsim` (dashboard) + `controls` (keyboard input) |
| MQTT broker default creds | `admin / admin` |
| MQTT wildcard subscribe (all topics) | `#` |
| PUBREL is response to | PUBREC |
| PUBCOMP is response to | PUBREL |
| Bevywise TCP port | 1883 |
| Bevywise WebSocket port | 8083 |
| IoT botnet example | **Mirai botnet** (IoT DDoS) |
| OT vs IT distinction | OT = physical process control (SCADA/PLC); IT = data/information systems |
