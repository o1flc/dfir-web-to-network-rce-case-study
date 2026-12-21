# A DFIR Case Study of a Web-to-Network RCE Attack

**Integrated Cybersecurity Project — WAS · NDF · CT (DFIR)**  
**Taif University · The Applied College · Group 1**  
**Academic Year:** 1448 AH / 2026 AD  

---

## 📌 Project Overview

This repository documents an end-to-end, isolated **Purple Team** cybersecurity case study investigating an unrestricted file upload vulnerability (**CWE-434**) in **DVWA (Medium)**. In a segmented virtual lab built with **GNS3** and **pfSense**, the team simulated a controlled web-to-network compromise, preserved forensic evidence with strict chain-of-custody verification, contained outbound callback traffic at the firewall level, analyzed the incident with **Wireshark** and **YARA**, and remediated the root cause at the application layer.

**Integrated Cycle:**  
`Prepare (Threat Modeling)` → `Test (Upload Bypass)` → `Preserve (Hashing & Custody)` → `Contain (Egress Block)` → `Investigate (PCAP/Log Correlation & YARA)` → `Restore & Patch (Server-Side Validation)` → `Retest & Verify`

---

## 👨‍💻 My Role & Contributions

**Anas Alqurashi — Secure Developer (Web Application Security / WAS)**

I was responsible for remediating the root cause vulnerability (`CWE-434`) in the DVWA Medium file upload handler and verifying both security and functionality:

* **Server-Side Input Validation:** Replaced trust in client-supplied `$_FILES['type']` with strict server-side verification using `finfo_open(FILEINFO_MIME_TYPE)` and `@getimagesize()` to validate real MIME types and image content.
* **Allow-List & Size Limits:** Enforced an extension allow-list (`jpg`, `jpeg`, `png`) and a maximum file size limit of **100 KB** (`100000` bytes).
* **Safe Storage & Retrieval:** Saved uploaded files with randomized filenames **outside the web root** to prevent direct execution, and implemented a controlled retrieval script (`retrieve.php`) to serve legitimate images safely.
* **Remediation Verification & Retesting:**
  * **Negative Test (Blocked):** Disguised PHP payload renamed to `.png` was cleanly rejected by the upload handler.
  * **Positive Test (Passed):** Genuine PNG images were accepted, stored safely, and successfully retrieved and displayed in the browser.

---

## 🏗️ Lab Architecture & Segmentation

The environment consists of **4 virtual machines** isolated across **3 segmented network zones** routed by **pfSense** (v2.9.0-RELEASE) inside **GNS3**:

| Zone | Interface | VM / Host | IP Address | Role |
| :--- | :--- | :--- | :--- | :--- |
| **Attacker** | `em1` | Kali Linux | `192.168.197.100` | Authorized web test client (Burp Suite / curl) |
| **Server** | `em2` | Ubuntu Server | `10.0.2.100` | Apache, PHP, MariaDB, DVWA (Medium) |
| **Investigation** | `em3` | CSI Linux | `10.0.3.100` | Evidence analysis, SHA-256 verification, YARA |

*Passive packet capture was performed via **Wireshark** on the GNS3 server link.*

---

## 🔍 Key Technical Findings (Case IR-2026-001)

* **Vulnerability Exploited:** CWE-434 (Unrestricted Upload of File with Dangerous Type) — DVWA Medium trusted client-supplied `Content-Type: image/jpeg` headers for `.php` files.
* **Network Containment (NDF):** Applied an egress firewall rule on pfSense (`SERVER` interface) blocking outbound `TCP/4444` from `10.0.2.100` to `192.168.197.100` with logging enabled, while keeping HTTP service reachable. (Verified: 1 baseline Pass vs. 6 logged Blocks).
* **Forensic Integrity (DFIR):** 3/3 evidence artifacts (`IR-2026-001.pcap`, `callback.php`, `access.log`) preserved read-only with matching **SHA-256** hashes across the server, working copies, and CSI Linux.
* **Detection & ATT&CK Mapping:**
  * Custom **YARA** rule (`IR_2026_001_PHP_Outbound_Upload`) accurately flagged `callback.php` with zero false positives against benign images.
  * **MITRE ATT&CK:** `T1190` (Exploit Public-Facing Application) & `T1059` (Command and Scripting Interpreter — safe PoC callback only; no interactive OS shell).

### SHA-256 Evidence Register

| Artifact | Size (Bytes) | SHA-256 Hash |
| :--- | :--- | :--- |
| `IR-2026-001.pcap` | 18,800 | `60afb13bf90cd3c926923c6e6341371b44d87993f809b656c6ad734f24f98708` |
| `callback.php` | 102 | `4038f6883b40d2d54b4674059b215cc6aa52791bfe04a9a5b7c9d7e12b52d230` |
| `access.log` | 1,278 | `91eae48bf669c742ca1ff16848644868f005156442f77f900fb8d4a57e2460cf` |
| `IR-2026-001.yar` | 176 | `37c28cd7d8de1fc4ca20fded718cc4cd03f147f28bd51064c8eab91514dc5b97` |

---

## 📂 Repository Structure

```text
├── docs/
│   ├── DFIR-Case-Study-Group-1-Committee-Precision_2.pptx
│   └── GroupNumber1_ProjectProposal.docx
├── patch/
│   ├── upload_medium_patch.diff    # Server-side validation diff
│   └── retrieve.php                # Safe image retrieval handler
├── detection/
│   └── IR-2026-001.yar             # Custom YARA detection rule
├── diagrams/
│   ├── system-architecture.png
│   ├── workflow.png
│   └── data-flow.png
└── README.md
