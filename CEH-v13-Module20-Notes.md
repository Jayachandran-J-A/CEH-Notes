---
tags:
  - CEH-v13
  - cryptography
  - hashing
  - encryption
  - CyberChef
  - CryptoForge
  - VeraCrypt
  - self-signed-certificate
  - MD5
  - SHA1
  - HMAC
  - AES
  - RSA
  - PKI
  - SSL-TLS
  - disk-encryption
  - symmetric-encryption
  - asymmetric-encryption
aliases:
  - Cryptography
  - Module 20
  - CEH Cryptography
date: 2026-06-25
---

# Cryptography — Module 20

## Core Concepts

### Symmetric vs Asymmetric Encryption

| Feature | Symmetric | Asymmetric |
|---|---|---|
| **Keys** | Same key for encrypt and decrypt | Different keys: public (encrypt) + private (decrypt) |
| **Speed** | Fast — suitable for bulk data | Slow — suitable for key exchange and authentication |
| **Key distribution** | Problem: how to securely share the key? | Solved: public key shared openly, private kept secret |
| **Use cases** | File/disk encryption, TLS bulk data | Digital signatures, key exchange, certificates |
| **Algorithms** | AES, DES, 3DES, RC4, Blowfish, Twofish | RSA, ECC, DSA, Diffie-Hellman, ElGamal |

> [!important] Exam Tip
> CEH defines two types of cryptography by **number of keys**: **Symmetric = one key** (same for encrypt/decrypt); **Asymmetric = two keys** (public + private). This is the fundamental distinction.

---

## Encryption Algorithms Reference

### Symmetric Algorithms

| Algorithm | Key Size | Block Size | Notes |
|---|---|---|---|
| **AES** (Advanced Encryption Standard) | 128/192/256-bit | **128-bit** | Current gold standard; NIST standard; used in WPA2, TLS, VeraCrypt |
| **DES** (Data Encryption Standard) | 56-bit | 64-bit | ❌ Broken — 56-bit key too short; crackable in hours |
| **3DES** (Triple DES) | 112/168-bit | 64-bit | DES applied 3× — deprecated but still in legacy systems |
| **Blowfish** | 32–448-bit | 64-bit | Fast; used in password hashing (bcrypt) |
| **Twofish** | 128/192/256-bit | 128-bit | AES finalist; used in VeraCrypt |
| **RC4** | 40–2048-bit | Stream cipher | ❌ Broken in WEP and old SSL/TLS |
| **RC5** | 0–2040-bit | Variable | Parameterized: block/key/rounds all configurable |
| **RC6** | 128/192/256-bit | 128-bit | AES finalist; based on RC5 |
| **IDEA** (International Data Encryption Algorithm) | 128-bit | 64-bit | Used in PGP |

### Asymmetric Algorithms

| Algorithm | Key Size | Use Case |
|---|---|---|
| **RSA** | 1024–4096-bit | Key exchange, digital signatures, certificates |
| **ECC** (Elliptic Curve Cryptography) | 160–521-bit | Same security as RSA at smaller key size; IoT, mobile |
| **DSA** (Digital Signature Algorithm) | 512–3072-bit | Digital signatures only (not encryption) |
| **Diffie-Hellman** | 1024–4096-bit | Key exchange protocol (not encryption itself) |
| **ElGamal** | 1024–4096-bit | Based on DH; encryption + signatures |

> [!important] Exam Tip — AES Block Size
> **AES always uses a 128-bit block size** regardless of key length (128/192/256-bit). CEH directly tests this. VeraCrypt default = AES = 128-bit block. Answer to Q20.3.1.1 = **AES**.

---

## Hash Functions

### Properties of Cryptographic Hash Functions

1. **One-way** — computationally infeasible to reverse
2. **Deterministic** — same input always produces same output
3. **Fixed-size output** — regardless of input size
4. **Avalanche effect** — tiny input change → completely different hash
5. **Collision resistance** — infeasible to find two inputs with the same hash

### Hash Algorithm Comparison

| Algorithm | Output Size | Hex Chars | Status | Notes |
|---|---|---|---|---|
| **MD4** | 128-bit | 32 | ❌ Broken | Predecessor to MD5 |
| **MD5** | 128-bit | 32 | ❌ Broken | Fast; collision attacks known; still used for integrity checks |
| **SHA-1** | 160-bit | 40 | ❌ Deprecated | Collision found 2017; no longer acceptable for TLS |
| **SHA-256** | 256-bit | 64 | ✅ Secure | SHA-2 family; Bitcoin, TLS 1.3 |
| **SHA-384** | 384-bit | 96 | ✅ Secure | SHA-2 family |
| **SHA-512** | 512-bit | 128 | ✅ Secure | SHA-2 family; strongest SHA-2 variant |
| **SHA-3** (Keccak) | Variable | Variable | ✅ Secure | Completely different construction from SHA-2 |
| **HMAC** | Depends on H | — | ✅ Secure | Hash-based MAC; uses key + hash function |
| **CRC32** | 32-bit | 8 | ❌ Not crypto | Error detection only (Ethernet, ZIP); not collision-resistant |
| **RIPEMD-160** | 160-bit | 40 | ✅ Secure | Used in Bitcoin address generation |
| **bcrypt** | 192-bit | — | ✅ Secure | Password hashing; intentionally slow; adaptive cost |

> [!important] Exam Tips — Hash Sizes
> - **MD5** = 128-bit = **32 hex characters**
> - **SHA-1** = 160-bit = **40 hex characters**  
> - **SHA-256** = 256-bit = **64 hex characters**
> - **SHA-512** = 512-bit = **128 hex characters**
> CEH frequently asks the output size of specific hash functions.

### HMAC (Hash-based Message Authentication Code)

**HMAC** combines a hash function with a secret key to provide both integrity AND authentication:

```
HMAC(K, m) = H((K ⊕ opad) ∥ H((K ⊕ ipad) ∥ m))
```

- `K` = secret key
- `m` = message
- `H` = hash function (MD5, SHA-1, SHA-256, etc.)
- Produces: keyed-hash value that verifies both integrity and origin

---

## Phase 1: Multi-Layer Hashing with CyberChef

**CyberChef** (github.com/gchq/CyberChef) is a browser-based "cyber Swiss army knife" — transforms, encodes, hashes, and analyses data through a drag-and-drop recipe system.

### CyberChef Concepts

| Feature | Description |
|---|---|
| **Operations** | Library of transforms (hash, encode, cipher, compress, etc.) |
| **Recipe** | Pipeline of operations applied in sequence to input |
| **Input** | Source data (text, file, hex, Base64, etc.) |
| **Output** | Result after all recipe operations |
| **Auto Bake** | Automatically recalculates output when input or recipe changes |
| **Set Breakpoint** | **Pauses execution before running that operation** in the recipe |
| **Disable Operation** | Skips an operation without removing it from the recipe |

### Multi-Layer Hashing Workflow

```
Input file (Secret.txt: "My Account number is 0234569198")
          ↓ MD5
    [128-bit MD5 hash]
          ↓ SHA1 (80 rounds)
    [160-bit SHA1 hash of MD5 output]
          ↓ HMAC (Key: "12", Function: MD5)
    [128-bit HMAC-MD5 of SHA1 output]
```

**In CyberChef:**
1. Open file → `Secret.txt`
2. Drag **MD5** from Operations → Recipe
3. Drag **SHA1** → Recipe (set rounds = 80)
4. Drag **HMAC** → Recipe (key = `12`, hash function = `MD5`)

> [!important] Exam Tip
> The **Set breakpoint** button in a CyberChef recipe **pauses execution before running** that specific operation. This is the direct answer to Q20.1.1.1.

### CyberChef Useful Operations

| Category | Operations |
|---|---|
| **Hashing** | MD5, SHA1, SHA2 (256/384/512), SHA3, HMAC, CRC32 |
| **Encoding** | Base64, Base32, Hex, Binary, URL encode, HTML entity |
| **Ciphers** | AES Encrypt/Decrypt, DES, Blowfish, XOR, ROT13, Caesar |
| **Compression** | Gzip, Zlib, Bzip2 |
| **Data format** | JSON to CSV, XML to JSON, Extract emails/URLs/IPs |
| **Forensics** | Entropy, Magic (auto-detect encoding), File carving |

---

## Phase 2: File Encryption with CryptoForge

**CryptoForge** is file encryption software using symmetric encryption (multiple algorithm choices).

### CryptoForge Encryption Workflow

**File Encryption:**
1. Right-click file → **Show more options** → **Encrypt**
2. Enter **Passphrase** (and confirm)
3. Original file deleted; encrypted file created

**File Decryption:**
1. Double-click encrypted `.CFE` file
2. Enter passphrase
3. Original file restored

**Text Message Encryption:**
1. Launch **CryptoForge Text**
2. Type message → **Encrypt** (toolbar)
3. Enter passphrase
4. Save as `.CFD` file

### CryptoForge File Extensions

| Extension | Type |
|---|---|
| `.CFE` | **CryptoForge Encrypted** — encrypted file |
| `.CFD` | **CryptoForge Data** — encrypted text/message |

> [!important] Exam Tip
> CryptoForge encrypted file extension = **`.CFE`** (direct answer to Q20.1.2.1). The original file is **automatically deleted** after encryption — the passphrase must be shared through a secure out-of-band channel.

---

## Phase 3: Public Key Infrastructure (PKI)

### PKI Components

| Component | Role |
|---|---|
| **CA (Certificate Authority)** | Trusted third party that issues and signs digital certificates |
| **RA (Registration Authority)** | Verifies identity before CA issues certificate |
| **Digital Certificate** | Binds public key to identity; signed by CA |
| **Certificate Revocation List (CRL)** | List of revoked certificates |
| **OCSP** | Online Certificate Status Protocol — real-time revocation check |
| **PKI Repository** | Stores issued certificates and CRLs |

### X.509 Certificate Structure

A digital certificate (X.509) contains:
- **Subject** — identity it certifies (domain, organization)
- **Issuer** — CA that signed it
- **Public key** — the certified public key
- **Validity period** — not before / not after dates
- **Serial number** — unique identifier
- **Signature** — CA's digital signature (integrity + authenticity)
- **Extensions** — SAN (Subject Alternative Names), Key Usage, etc.

### Self-Signed Certificates

A **self-signed certificate** is signed by its own private key (not by a trusted CA):
- Used in: testing, internal environments, development servers
- Browser shows: `Warning: Potential Security Risk Ahead` (untrusted CA)
- Risk: MITM — no third-party validation of identity

**Creating in Windows IIS:**
1. IIS Manager → Server name → **Server Certificates**
2. **Create Self-Signed Certificate…**
3. Friendly name (e.g., `GoodShopping`) → Store: **Personal**
4. Sites → GoodShopping → **Bindings** → Add → Type: **https**, Port: **443**, SSL cert: `GoodShopping`

> [!important] Exam Tip
> HTTPS runs on port **443**. Self-signed certificates trigger browser warnings because they're not issued by a trusted CA. Port 80 = HTTP (plain); Port 443 = HTTPS (TLS). Answer to Q20.2.1.1 = **443**.

### SSL/TLS Handshake (TLS 1.2 Overview)

```
Client                          Server
  |──── ClientHello ──────────►|  (supported cipher suites, TLS version)
  |◄─── ServerHello ───────────|  (chosen cipher suite)
  |◄─── Certificate ───────────|  (server's X.509 cert with public key)
  |──── ClientKeyExchange ────►|  (pre-master secret encrypted with server's public key)
  |◄─── Finished ──────────────|
  |──── Finished ─────────────►|
  |════ Encrypted Application Data ════|
```

---

## Phase 4: Disk Encryption with VeraCrypt

**VeraCrypt** performs **on-the-fly encryption (OTFE)** — data is transparently encrypted/decrypted as it is written/read from the volume. No user intervention needed during normal use.

### VeraCrypt Volume Types

| Type | Description |
|---|---|
| **Encrypted file container** | Creates a single encrypted file that mounts as a virtual drive |
| **Encrypted non-system partition** | Encrypts an entire drive partition (USB, external HDD) |
| **Encrypted system drive** | Encrypts the OS drive — requires pre-boot authentication |

### VeraCrypt Encryption Algorithms

| Algorithm | Block Size | Notes |
|---|---|---|
| **AES** (default) | **128-bit** | NIST standard; fastest on hardware with AES-NI |
| **Twofish** | 128-bit | AES finalist |
| **Serpent** | 128-bit | Most conservative AES finalist |
| **Camellia** | 128-bit | Japanese standard; co-developed with Mitsubishi |
| **AES-Twofish** | 128-bit | Cascaded cipher |
| **AES-Twofish-Serpent** | 128-bit | Triple cascaded |

> [!important] Exam Tip
> VeraCrypt **default** encryption algorithm = **AES** with **128-bit block size**. This directly answers Q20.3.1.1.

### VeraCrypt Volume Creation Workflow

```
Create Volume → Create encrypted file container
→ Standard VeraCrypt volume
→ Select File (e.g., Desktop/MyVolume)
→ Encryption: AES (default), Hash: SHA-512
→ Volume Size: e.g., 5 MB
→ Filesystem: FAT (for small volumes) or exFAT/NTFS
→ Move mouse randomly for 30 seconds (entropy collection)
→ Format
→ Volume created
```

**Mount and use:**
```
VeraCrypt → Select File (MyVolume) → Select drive letter (I:) → Mount → Enter password
→ I: appears as virtual disk → copy files to I:
→ Dismount → I: disappears (encrypted at rest)
```

### Key VeraCrypt Features

- **On-the-fly encryption** — no manual encrypt/decrypt step
- **Hidden volume** — creates a second encrypted volume inside the first (plausible deniability)
- **Entropy from mouse movement** — random pool seeded by mouse trajectory
- **All metadata encrypted** — file names, folder names, free space, allocation tables
- **Cross-platform** — Windows, macOS, Linux

### VeraCrypt vs BitLocker vs FileVault

| Feature | VeraCrypt | BitLocker (Windows) | FileVault (macOS) |
|---|---|---|---|
| Open source | ✅ | ❌ | ❌ |
| Hidden volumes | ✅ | ❌ | ❌ |
| Cross-platform | ✅ | Windows only | macOS only |
| Algorithm | AES/Twofish/Serpent | AES | AES-XTS |
| TPM integration | ❌ | ✅ | ✅ |

---

## Encoding vs Encryption vs Hashing

| Type | Reversible? | Key Required? | Purpose |
|---|---|---|---|
| **Encoding** | ✅ Yes | ❌ No | Data representation/transfer (Base64, URL encoding) |
| **Encryption** | ✅ Yes | ✅ Yes | Confidentiality — only keyholder can decrypt |
| **Hashing** | ❌ No (one-way) | ❌ No | Integrity verification, password storage |
| **MAC/HMAC** | ❌ No | ✅ Yes | Integrity + Authentication |

> [!warning] Common Confusion
> **Base64 is NOT encryption** — it is encoding. Anyone can decode Base64 without a key. It only makes data look unreadable, not actually secret. CEH tests this distinction.

### Base64 Reference

- `Hello World` → `SGVsbG8gV29ybGQ=` (direct answer to Q20.4.1.1)
- Base64 encodes 3 bytes → 4 ASCII characters (33% size increase)
- Uses: A-Z, a-z, 0-9, +, / with `=` padding
- Common in: email attachments (MIME), JWT tokens, data URIs

```bash
# Encode
echo -n "Hello World" | base64
# Output: SGVsbG8gV29ybGQ=

# Decode
echo "SGVsbG8gV29ybGQ=" | base64 --decode
# Output: Hello World
```

---

## Cryptographic Attacks

| Attack | Description |
|---|---|
| **Brute Force** | Try every possible key/password |
| **Dictionary Attack** | Test words from a wordlist against hashes |
| **Rainbow Table** | Precomputed hash-to-plaintext lookup tables |
| **Birthday Attack** | Exploit hash collision probability — find two inputs with same hash |
| **Known-Plaintext Attack** | Attacker has plaintext + ciphertext pairs — derives key |
| **Chosen-Plaintext Attack** | Attacker can choose plaintext to encrypt — analyzes output |
| **MITM Attack** | Intercept key exchange (against Diffie-Hellman without authentication) |
| **Side-Channel Attack** | Exploit implementation — power consumption, timing, EM emissions |
| **Padding Oracle Attack** | Exploit CBC padding validation errors to decrypt without key |
| **Length Extension Attack** | Append data to message with valid hash (affects MD5, SHA-1, SHA-2) |

### Hash Cracking Tools

| Tool | Method | Notes |
|---|---|---|
| **Hashcat** | GPU-accelerated; dictionary, brute force, rule-based, mask | Fastest; supports 300+ hash types |
| **John the Ripper** | CPU-based; dictionary + incremental brute force | Classic; excellent wordlist mutation rules |
| **CrackStation** | Online rainbow table lookup | Fast for common hashes; no GPU needed |
| **hash-identifier** | Identifies hash algorithm from sample | First step in hash cracking workflow |

---

## Digital Signatures

A **digital signature** provides:
- **Authentication** — proves who signed
- **Non-repudiation** — signer cannot deny signing
- **Integrity** — detects any modification

**Process:**
```
Signer:    Hash(document) → Encrypt hash with PRIVATE key → Signature
Verifier:  Decrypt signature with PUBLIC key → Compare with Hash(document)
           Match = valid signature, document unmodified
```

---

## Steganography

**Steganography** = hiding data inside other data (image, audio, video, text) — the existence of the hidden message is concealed.

| Tool | Method |
|---|---|
| **OpenStego** | Hide data in images (BMP, PNG) |
| **Steghide** | Embed in JPEG, BMP, WAV, AU |
| **SilentEye** | GUI steganography for images and audio |
| **Snow** | Hide in whitespace of text files |

**Steganalysis** = detecting hidden steganographic content:
- Statistical analysis of pixel distribution
- File size discrepancies
- LSB (Least Significant Bit) analysis

> [!note] CEH Distinction
> **Cryptography** hides the *content* of communication. **Steganography** hides the *existence* of communication. Combining both = maximum security.

---

## Exam Cheatsheet

### Algorithm Quick Reference

| Algorithm | Type | Key/Output Size | Status |
|---|---|---|---|
| **AES** | Symmetric block | 128/192/256-bit key, **128-bit block** | ✅ Secure |
| **DES** | Symmetric block | 56-bit key, 64-bit block | ❌ Broken |
| **3DES** | Symmetric block | 112/168-bit key, 64-bit block | ❌ Deprecated |
| **RSA** | Asymmetric | 1024–4096-bit | ✅ (2048+ recommended) |
| **ECC** | Asymmetric | 160–521-bit | ✅ Secure |
| **MD5** | Hash | 128-bit output (**32 hex**) | ❌ Broken (collisions) |
| **SHA-1** | Hash | 160-bit output (**40 hex**) | ❌ Deprecated |
| **SHA-256** | Hash | 256-bit output (**64 hex**) | ✅ Secure |
| **SHA-512** | Hash | 512-bit output (**128 hex**) | ✅ Secure |
| **HMAC** | MAC | Depends on H | ✅ Secure |
| **CRC32** | Checksum | 32-bit | ❌ Not cryptographic |

### CyberChef Reference

| Feature | Action |
|---|---|
| **Auto Bake** | Auto-recalculate when input/recipe changes |
| **Set Breakpoint** | **Pauses execution before** that operation |
| **Disable Operation** | Skips operation without removing it |
| Multi-layer hash | Drag operations in sequence: MD5 → SHA1 → HMAC |

### CryptoForge Extensions

| Extension | Type |
|---|---|
| `.CFE` | **Encrypted file** |
| `.CFD` | Encrypted text/data |

### VeraCrypt

| Setting | Value |
|---|---|
| Default algorithm | **AES** |
| AES block size | **128-bit** |
| Default hash | SHA-512 |
| On-the-fly encryption | Transparent encrypt/decrypt without user action |
| Hidden volume | Plausible deniability feature |

### Key Distinctions for CEH MCQs

| Question | Answer |
|---|---|
| Symmetric = | **One key** (same for encrypt + decrypt) |
| Asymmetric = | **Two keys** (public encrypt, private decrypt) |
| AES block size | **128-bit** (regardless of 128/192/256 key size) |
| MD5 output | **128-bit = 32 hex chars** |
| SHA-1 output | **160-bit = 40 hex chars** |
| SHA-256 output | **256-bit = 64 hex chars** |
| CyberChef breakpoint | **Pauses execution before** that operation |
| CryptoForge encrypted extension | **.CFE** |
| HTTPS port | **443** |
| VeraCrypt default algorithm | **AES** |
| Base64("Hello World") | **SGVsbG8gV29ybGQ=** |
| Base64 = | Encoding (NOT encryption — no key required) |
| Steganography vs Cryptography | Stego = hides existence; Crypto = hides content |
| HMAC provides | Integrity + Authentication (needs key) |
| Hash provides | Integrity only (no key) |
| Digital signature provides | Authentication + Non-repudiation + Integrity |
| Birthday attack targets | Hash collision probability |
| Rainbow table attack on | Precomputed hash databases |
| Self-signed cert warning | "Warning: Potential Security Risk Ahead" (untrusted CA) |
