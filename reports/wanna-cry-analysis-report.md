# Malware Analysis Report — WannaCry Ransomware
## Cryptoworm | Ransomware | EternalBlue Exploitation | Lazarus Group (DPRK)

![Ransomware](https://img.shields.io/badge/Type-Ransomware%20Cryptoworm-darkred)
![MITRE ATT&CK](https://img.shields.io/badge/ATT%26CK-S0366-red)
![Lazarus Group](https://img.shields.io/badge/Attribution-Lazarus%20Group%20%7C%20DPRK-blue)
![TLP:CLEAR](https://img.shields.io/badge/TLP-CLEAR-white)
![Status](https://img.shields.io/badge/Status-Final-darkgreen)

**Analyst:** Millie Altman
**Classification:** UNCLASSIFIED // FOR PORTFOLIO USE  
**Date:** June 2026  
**MITRE ATT&CK Software ID:** S0366  
**Status:** Final — sandbox analysis pending (screenshots to be added)  
**Primary Sources:** MITRE ATT&CK S0366, LogRhythm Technical Analysis (2017), US-CERT TA17-132A, DOJ Indictment (2018), Europol reporting  

---

## Executive Summary

WannaCry is a self-propagating ransomware cryptoworm first observed on May 12, 2017. Unlike traditional ransomware that relies on user interaction for initial delivery, WannaCry autonomously scanned for and exploited vulnerable systems using EternalBlue, which is an NSA-developed exploit for a critical SMBv1 vulnerability (CVE-2017-0144) leaked by the Shadow Brokers threat actor group one month prior to the attack.

Within hours of initial deployment, WannaCry infected approximately 200,000 systems across 150 countries, encrypting files and demanding Bitcoin ransoms of $300–$600 per host. The attack was inadvertently halted when security researcher Marcus Hutchins registered an unregistered domain hardcoded into the malware's code as a killswitch mechanism.

The U.S. Department of Justice formally attributed WannaCry to the Lazarus Group, a North Korean state-sponsored threat actor operating under the Reconnaissance General Bureau (RGB). In a 2018 indictment naming three DPRK nationals. WannaCry remains one of the most analytically significant malware samples in modern history, combining nation-state exploitation capability with criminal ransomware mechanics.

**Key analytical finding:** WannaCry's design prioritized propagation speed over ransom collection effectiveness — the Bitcoin payment infrastructure was poorly implemented and garnered relatively little revenue (~$140,000) relative to the damage caused. This is consistent with Lazarus Group's history of prioritizing disruption and intelligence objectives alongside financial operations.

---

## Sample Metadata

| Property | Value |
|---|---|
| **Common Name** | WannaCry, WannaCrypt, WCry, WanaCrypt0r 2.0 |
| **Type** | Ransomware cryptoworm |
| **First Seen** | May 12, 2017 |
| **Platform** | Windows (x86/x64) |
| **Language** | C/C++ |
| **Packer** | None — not packed |
| **MD5** | db349b97c37d22f5ea1d1841e3c89eb4 |
| **SHA1** | e889544aff85ffaf8b0d0da705105dee7c97fe26 |
| **SHA256** | 24d004a104d4d54034dbcffc2a4b19a11f39008a575aa614ea04703480b1022c |
| **File Size** | 3.4 MB |
| **VirusTotal Detections** | 70/72 engines |
| **MITRE ATT&CK ID** | S0366 |

---

## Static Analysis

### File Properties

WannaCry is a Windows PE (Portable Executable) binary. Static examination reveals several analytically significant properties:

**Imports and libraries:** The binary imports functions from `kernel32.dll`, `advapi32.dll`, `ws2_32.dll` (Windows Sockets — network operations), and `msvcrt.dll`. The presence of Winsock imports is consistent with the malware's self-propagation capability via SMB network scanning.

**Embedded resources:** WannaCry contains a password-protected ZIP archive embedded as a resource within the PE file. This archive contains the encryption components, Tor client, ransom note files (in 28 languages), and the payment desktop background image. The ZIP password is hardcoded in the binary.

**Strings of interest:**

Key strings extracted from the binary include:
```
.onion                          ← Tor hidden service C2 addresses
WannaDecryptor                  ← ransom note window title
tasksche.exe                    ← dropped executable name
mssecsvc.exe                    ← service name used for persistence
C:\%s\qeriuwjhrf               ← staging directory pattern
\\.\pipe\                       ← named pipe usage
icacls . /grant Everyone:F /T /C /Q    ← permission modification command
```

**Killswitch domain:** The binary contains a hardcoded URL check against a long, nonsensical domain. Before proceeding with encryption, WannaCry sends an HTTP GET request to this domain. If the domain resolves (returns any response), the malware terminates. This was likely implemented as a sandbox evasion mechanism because sandbox environments typically resolve all domains, but it functioned as an inadvertent killswitch when Hutchins registered it on May 12, 2017.

**Killswitch domain:** `www[.]iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea[.]com`

> **Note:** Sandbox screenshots from Any.run and PE Studio analysis will be added here.

---

## Dynamic Analysis

### Execution Behavior

Upon execution, WannaCry follows a consistent behavioral sequence:

**Phase 1 — Killswitch Check**
The malware immediately sends an HTTP GET request to the hardcoded killswitch domain. If the domain fails to resolve (as it did in May 2017 before registration), execution continues. If it resolves, the process exits.

**Phase 2 — Privilege Escalation and Service Installation**
WannaCry attempts to install itself as a Windows service named `mssecsvc2.0` with display name `Microsoft Security Center (2.0) Service` — masquerading as a legitimate Windows security service. This service handles the worm propagation component independently from the encryption component.

**Phase 3 — Propagation via EternalBlue (CVE-2017-0144)**
The worm component scans both the local network and randomly generated external IP ranges on TCP port 445 (SMB). Vulnerable systems — those running unpatched SMBv1 — are exploited using EternalBlue, which achieves remote code execution via a buffer overflow in the Windows SMB implementation. The DoublePulsar backdoor implant is then installed on the victim to facilitate payload delivery.

**Phase 4 — File Encryption**
WannaCry drops and executes `tasksche.exe` as the ransomware component. This component:
- Searches all drives, including network shares, for files matching 176 targeted extensions (.doc, .docx, .xls, .xlsx, .pdf, .jpg, .zip, .rar, and many others)
- Generates a unique AES-128 key per file
- Encrypts the AES key with an RSA-2048 public key embedded in the malware
- Appends the `.WNCRY` extension to encrypted files
- Deletes Volume Shadow Copies to prevent recovery without the decryption key

**Phase 5 — Ransom Note Delivery**
Drops `@Please_Read_Me@.txt` ransom notes in every directory containing encrypted files and launches a GUI window (`WannaDecryptor`) displaying ransom demand, countdown timer, and Bitcoin payment instructions. Changes the desktop wallpaper to a ransom notification.

### Network Behavior

| Activity | Detail |
|---|---|
| SMB scanning | TCP port 445 — local subnet and random external IPs |
| Killswitch check | HTTP GET to hardcoded domain before encryption |
| Tor C2 | Bitcoin payment verification via Tor hidden services |
| DoublePulsar | Backdoor implant installed on exploited hosts for payload delivery |

### Registry Modifications

| Key | Purpose |
|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Services\mssecsvc2.0` | Service registration for persistence |
| `HKCU\Software\WanaCrypt0r` | Stores encryption key material and infection state |

### File System Activity

| Path | Purpose |
|---|---|
| `C:\Windows\mssecsvc.exe` | Worm service component dropped here |
| `C:\Windows\tasksche.exe` | Ransomware encryption component |
| `C:\%ProgramData%\%random%\` | Staging directory for extracted ZIP contents |
| `[all drives]\@Please_Read_Me@.txt` | Ransom note dropped in every directory |
| `[all drives]\@WanaDecryptor@.exe` | Decryptor GUI executable |

> **Note:** Any.run and Hybrid Analysis sandbox screenshots will be added here showing process tree, network connections, and file system activity.

---

## MITRE ATT&CK TTP Mapping

WannaCry maps to 8 ATT&CK tactics covering Execution, Persistence, Privilege Escalation, Defense Evasion, Discovery, Lateral Movement, Command and Control, and Impact.

| Tactic | Technique | ID | Observed Behavior |
|---|---|---|---|
| **Execution** | Windows Management Instrumentation | T1047 | WMI used during execution chain |
| **Execution** | Service Execution | T1569.002 | Executes ransomware component via installed service |
| **Persistence** | Create or Modify System Process: Windows Service | T1543.003 | Installs `mssecsvc2.0` masquerading as Microsoft Security Center service |
| **Privilege Escalation** | Create or Modify System Process: Windows Service | T1543.003 | Service installation achieves elevated execution context |
| **Defense Evasion** | Hide Artifacts | T1564 | Drops components in system directories, uses legitimate service name for camouflage |
| **Defense Evasion** | File and Directory Permissions Modification | T1222 | Runs `icacls` to grant full permissions to dropped files |
| **Discovery** | File and Directory Discovery | T1083 | Enumerates all drives and directories for target file extensions |
| **Discovery** | Peripheral Device Discovery | T1120 | Scans for removable drives and network shares to encrypt |
| **Discovery** | Remote System Discovery | T1018 | Enumerates local network hosts for SMB propagation targeting |
| **Discovery** | System Network Configuration Discovery | T1016 | Enumerates network configuration to identify propagation targets |
| **Lateral Movement** | Exploit Remote Services: SMB/Windows Admin Shares | T1210 | EternalBlue exploitation of CVE-2017-0144 via SMBv1 on port 445 |
| **Lateral Movement** | Lateral Tool Transfer | T1570 | Transfers ransomware payload to exploited hosts via DoublePulsar |
| **Lateral Movement** | Remote Service Session Hijacking | T1563 | DoublePulsar backdoor enables remote code execution on victim |
| **Command & Control** | Encrypted Channel: Asymmetric Cryptography | T1573.002 | RSA-2048 used to protect per-file AES encryption keys |
| **Command & Control** | Proxy: Multi-hop Proxy | T1090 | Tor hidden services used for Bitcoin payment verification C2 |
| **Impact** | Data Encrypted for Impact | T1486 | AES-128 per-file encryption with RSA-2048 key protection |
| **Impact** | Inhibit System Recovery | T1490 | Deletes Volume Shadow Copies via `vssadmin delete shadows /all /quiet` |
| **Impact** | Service Stop | T1489 | Terminates database and backup services prior to encryption |

---

## Threat Actor Attribution — Lazarus Group

### Attribution Assessment

**Confidence: High** — formally attributed by U.S. DOJ, UK NCSC, and Five Eyes partners.

WannaCry is attributed to Lazarus Group (MITRE ATT&CK G0032) — a North Korean state-sponsored threat actor operating under the Reconnaissance General Bureau (RGB), the DPRK's primary intelligence and cyber operations directorate.

### Attribution Evidence

**Code similarities:** Security researchers at Google, Kaspersky, and Symantec independently identified code overlaps between WannaCry and previously attributed Lazarus Group malware families, specifically Contopee and Backdoor.Lazarus. Shared code segments included network propagation routines and encryption implementations.

**Infrastructure overlap:** Command and control infrastructure used during WannaCry operations overlapped with infrastructure previously attributed to the Lazarus Group in the 2014 Sony Pictures hack and 2016 Bangladesh Bank SWIFT theft.

**DOJ indictment:** In September 2018, the U.S. Department of Justice indicted Park Jin Hyok, a North Korean national and RGB employee, for his role in developing and deploying WannaCry alongside the Sony Pictures attack and $81 million Bangladesh Bank theft. Two additional DPRK nationals (Jon Chang Hyok and Kim Il) were indicted in February 2021 in connection with the broader Lazarus Group cyber operations program.

**UK attribution:** The UK's National Cyber Security Centre (NCSC) formally attributed WannaCry to the Lazarus Group in December 2017 as one of the first formal government attributions of a destructive cyberattack to a nation-state actor.

### Lazarus Group Context

| Attribute | Detail |
|---|---|
| **Sponsoring State** | Democratic People's Republic of Korea (DPRK) |
| **Parent Organization** | Reconnaissance General Bureau (RGB) |
| **MITRE ATT&CK ID** | G0032 |
| **Also Known As** | Hidden Cobra, ZINC, NICKEL ACADEMY, Diamond Sleet |
| **Primary Motivations** | Financial theft, espionage, disruption |
| **Notable Operations** | Sony Pictures (2014), Bangladesh Bank SWIFT theft (2016), WannaCry (2017), Cryptocurrency exchange theft (ongoing) |

**Analytical note on motivation:** WannaCry's deployment is analytically unusual for a financially motivated operation — the ransom payment infrastructure was poorly designed, Bitcoin tracing was trivial, and the total ransom collected (~$140,000 USD) was negligible relative to the damage inflicted (~$4–8 billion by some estimates). This suggests WannaCry's primary objective may have been disruption or operational testing of the EternalBlue/DoublePulsar toolchain rather than revenue generation — consistent with Lazarus Group's history of conducting both financially motivated and strategically disruptive operations simultaneously.

---

## Indicators of Compromise (IOCs)

> All domains and URLs are defanged. Validate against current threat intelligence feeds before actioning; infrastructure from 2017 has long since rotated.

### File Indicators

| Indicator | Type | Notes |
|---|---|---|
| `24d004a104d4d54034dbcffc2a4b19a11f39008a575aa614ea04703480b1022c` | SHA256 | Primary WannaCry dropper |
| `db349b97c37d22f5ea1d1841e3c89eb4` | MD5 | Primary WannaCry dropper |
| `.WNCRY` | File extension | Appended to all encrypted files |
| `@Please_Read_Me@.txt` | Filename | Ransom note dropped in every directory |
| `tasksche.exe` | Filename | Ransomware encryption component |
| `mssecsvc.exe` | Filename | Worm propagation service component |

### Network Indicators

| Indicator | Type | Notes |
|---|---|---|
| `www[.]iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea[.]com` | Domain | Killswitch domain — registered May 12, 2017 by Marcus Hutchins |
| TCP/445 | Port | SMB scanning and EternalBlue exploitation |
| Tor hidden services | C2 | Bitcoin payment verification infrastructure |

### Registry Indicators

| Key | Notes |
|---|---|
| `HKLM\SYSTEM\CurrentControlSet\Services\mssecsvc2.0` | WannaCry service registration |
| `HKCU\Software\WanaCrypt0r` | Infection state and key material storage |

---

## Defensive Implications

**1. Patch SMBv1 immediately — CVE-2017-0144 was patched in MS17-010**  
Microsoft released MS17-010 on March 14, 2017, nearly two months before WannaCry was deployed. Organizations that had applied this patch were immune to the EternalBlue propagation vector. Maintaining a 30-day patch SLA for critical vulnerabilities directly prevents this attack class.

**2. Disable SMBv1 across the environment**  
SMBv1 is an obsolete protocol with no legitimate modern use case. Disabling it entirely removes the attack surface EternalBlue requires — regardless of patch status.

**3. Block SMB at network boundaries**  
TCP port 445 should never be exposed to the internet. Internal network segmentation, limiting SMB traffic to necessary host pairs, reduces lateral propagation velocity dramatically.

**4. Maintain offline, immutable backups**  
WannaCry specifically deletes Volume Shadow Copies, which are the default Windows recovery mechanism. Offline backups following the 3-2-1 rule (3 copies, 2 media types, 1 offline) are the only reliable recovery path when VSS is destroyed.

**5. Detection opportunities**  
Organizations with Sysmon deployed can detect WannaCry-related activity via:
- EID 1 — Process creation for `tasksche.exe`, `mssecsvc.exe`, `vssadmin.exe`
- EID 3 — Mass outbound connections to TCP/445 from a single host (worm scanning)
- EID 13 — Registry value set under `HKCU\Software\WanaCrypt0r`
- Windows Event ID 7045 — New service installed (`mssecsvc2.0`)

---

## Sandbox Analysis

> This section will be updated with screenshots from personal Any.run and Hybrid Analysis sandbox execution.

**Planned evidence to add:**
- Any.run interactive session — process tree, network connections, file system changes
- Hybrid Analysis report — behavioral indicators and threat score
- PE Studio — PE header analysis, imports, strings extraction
- VirusTotal — detection ratio and community comments

**Public sandbox references (until personal analysis is complete):**
- Any.run public report: [any.run/tasks/WannaCry](https://app.any.run/tasks/f9e38efc-2b23-4a90-b5a4-29437d14d063/)
- Hybrid Analysis: [hybrid-analysis.com](https://www.hybrid-analysis.com/sample/24d004a104d4d54034dbcffc2a4b19a11f39008a575aa614ea04703480b1022c)

---

## References

| Source | Publisher | Date |
|---|---|---|
| WannaCry — MITRE ATT&CK S0366 | MITRE | Updated 2024 |
| Lazarus Group — MITRE ATT&CK G0032 | MITRE | Updated January 2025 |
| Alert TA17-132A: WannaCry Ransomware Indicators | US-CERT | May 2017 |
| A Technical Analysis of WannaCry Ransomware | LogRhythm (Noerenberg, Costis, Quist) | May 2017 |
| WannaCry Malware Profile | FireEye (Berry, Homan, Eitzman) | May 2017 |
| DOJ Indictment — Park Jin Hyok | U.S. Department of Justice | September 2018 |
| DOJ Indictment — Jon Chang Hyok, Kim Il | U.S. Department of Justice | February 2021 |
| UK Attribution of WannaCry to North Korea | NCSC UK | December 2017 |
| APT Profile: Lazarus Group | EURepoC | February 2024 |

---

*This report was produced for portfolio demonstration purposes using exclusively open-source and publicly available intelligence. Personal sandbox analysis screenshots will be added upon completion. This is an UNCLASSIFIED document.*
