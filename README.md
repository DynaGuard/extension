# DynaGuard – Secure Communication & Data Control Layer

> **Repository status:** Closed Source (Documentation Only)

DynaGuard is a next-generation privacy and security platform that introduces a cryptographic control layer over everyday digital communication and cloud storage platforms. Rather than replacing existing apps, DynaGuard integrates alongside them, giving users cryptographically enforced ownership, access control, and privacy for their messages and files.

This repository is intentionally documentation-only. Core cryptographic logic, SDK internals, and enforcement mechanisms are proprietary and not publicly available at this stage.

---

## Problem

Modern digital communication relies heavily on platform-level trust. Messages, emails, and files are protected only as long as the platform chooses to protect them. Users have limited control over:

* Who can access their data after it is sent
* How long the data remains accessible
* Whether content can be copied, forwarded, or reused
* Exposure through platform breaches, insider access, or policy changes

End-to-end encryption alone is not sufficient when access rules, lifecycle control, and enforcement remain platform-dependent.

---

## Solution

DynaGuard introduces **policy-based, cryptographically enforced security** that operates above existing platforms. Users encrypt messages or files locally, define access policies, and distribute controlled access without trusting the underlying service.

DynaGuard currently integrates with and protects workflows across platforms such as WhatsApp, X (formerly Twitter), Gmail, Google Drive, and other web-based communication and storage services.

Key principles:

* User-owned cryptographic keys
* Policy-bound encryption and decryption
* No new communication platform required
* Cryptographic enforcement instead of platform trust

---

## Core Components

### 1. DCT SDK (Dynamic Control Technology SDK)

The DCT SDK is the cryptographic foundation of DynaGuard. It provides policy evaluation, key derivation, and secure execution guarantees that are independent of any single application or platform.

Key characteristics:

* Policy-bound encryption and access control
* Zero-Knowledge Proof verification using RISC Zero (zkVM) for policy validation
* Deterministic key derivation (k1/k2 model) bound to identity and policy context
* WASM-based sandboxed execution for policy logic
* No plaintext exposure to host applications

### 2. DynaGuard Browser Extension

The DynaGuard extension acts as the user-facing control layer. It integrates directly into the browser to protect messages and files before they are sent or uploaded.

Capabilities:

* Intercepts content at the browser layer
* Encrypts data locally before transmission
* Applies user-defined access rules
* Works with existing web platforms without modifying them

### 3. Platform Layer

DynaGuard does not modify or replace third-party platforms. Encrypted content passes through platforms as opaque data, remaining inaccessible without valid cryptographic authorization.

---

## High-Level Architecture

```
+-------------------+        +----------------------+        +----------------------+
|   User / Browser  |        |  DynaGuard Extension |        |   Target Platform    |
|                   |        |                      |        | (WhatsApp, Gmail,    |
|  Message / File   | -----> | Encrypt + Apply      | -----> |  Drive, X, etc.)     |
|                   |        | Policy (Local)       |        |                      |
+-------------------+        +----------------------+        +----------------------+
                                      |
                                      v
                          +---------------------------+
                          |        DCT SDK             |
                          |  - Policy Evaluation      |
                          |  - ZKP Verification       |
                          |  - Key Derivation         |
                          |  - WASM Sandbox           |
                          +---------------------------+
```

---

## DCT SDK – Internal Flow (Conceptual)

```
[ User Action ]
      |
      v
[ Policy Definition ]
      |
      v
[ ZKP Policy Verification (RISC Zero) ]
      |
      v
[ Key Derivation (k1 + k2) ]
      |
      v
[ Encrypt / Decrypt Operation ]
      |
      v
[ Secure Output (No Plaintext Leak) ]
```

---

## Security Model

DynaGuard enforces security through cryptography, not trust in applications or platforms.

Protected against:

* Platform-side data inspection
* Unauthorized access after sharing
* Policy tampering or bypass
* Server-side compromise of stored content

Out of scope:

* Preventing screen capture or manual copying after authorized decryption
* Device-level malware on compromised endpoints

---

## Project Status

* Browser Extension: Live (Chrome Web Store)
* DCT SDK: Active internal development
* Whitepaper: Available
* Security audits: Planned for future milestones

---

## Links

* Website: [https://dynaguard.tech](https://dynaguard.tech)
* Browser Extension: [https://chromewebstore.google.com/detail/dynaguard/aaofglmbpjlffdkbcgjdbkalbddgemfm](https://chromewebstore.google.com/detail/dynaguard/aaofglmbpjlffdkbcgjdbkalbddgemfm)
* Whitepaper: [https://drive.google.com/file/d/158N-3cDDocSrcTnSPULsAz4qrJAK3PYx/view](https://drive.google.com/file/d/158N-3cDDocSrcTnSPULsAz4qrJAK3PYx/view)

---

## Licensing & Disclosure

This repository contains descriptive documentation only. All cryptographic designs, SDK implementations, policy engines, and enforcement mechanisms are proprietary to DynaGuard.

Source code is intentionally not published at this stage due to security, intellectual property, and audit considerations.
