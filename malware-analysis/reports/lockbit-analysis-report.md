# Malware Analysis Report — LockBit Ransomware

## Ransomware-as-a-Service | Double Extortion | LockBit 3.0 | Cybercriminal Ecosystem

![Ransomware](https://img.shields.io/badge/Type-Ransomware%20RaaS-darkred)
![MITRE ATT\&CK](https://img.shields.io/badge/ATT%26CK-S1202-red)
![Attribution](https://img.shields.io/badge/Attribution-Cybercriminal%20RaaS-blue)
![TLP](https://img.shields.io/badge/TLP-CLEAR-white)
![Status](https://img.shields.io/badge/Status-Draft-orange)

**Analyst:** Millie Altman
**Classification:** UNCLASSIFIED // FOR PORTFOLIO USE
**Date:** June 2026
**MITRE ATT&CK Software ID:** S1202
**Status:** Draft — sandbox analysis pending
**Primary Sources:** MITRE ATT&CK S1202, CISA/FBI StopRansomware LockBit advisories, open-source ransomware reporting

---

## Executive Summary

LockBit is a ransomware-as-a-service operation that became one of the most active and damaging ransomware ecosystems globally. First observed in 2019, LockBit evolved through multiple major versions, including LockBit 2.0 and LockBit 3.0, also known as LockBit Black.

LockBit operates through an affiliate model. Core operators maintain the ransomware platform, leak site, negotiation infrastructure, and affiliate recruitment process, while affiliates conduct intrusions and deploy payloads against victim organizations. This structure allows LockBit to scale quickly across sectors and geographies.

LockBit attacks typically involve initial access through compromised credentials, exposed remote services, phishing, vulnerability exploitation, or access purchased from initial access brokers. After gaining access, affiliates commonly perform reconnaissance, privilege escalation, lateral movement, data exfiltration, backup deletion, and ransomware deployment.

**Key analytical finding:** LockBit’s impact comes less from a single malware binary and more from the maturity of its criminal business model. Its affiliate ecosystem, public leak site, rapid encryption capability, and double extortion strategy made it a high-volume ransomware threat.

---

## Sample Metadata

| Property                  | Value                                            |
| ------------------------- | ------------------------------------------------ |
| **Common Name**           | LockBit, LockBit 2.0, LockBit 3.0, LockBit Black |
| **Type**                  | Ransomware-as-a-Service                          |
| **First Seen**            | 2019                                             |
| **Platform**              | Windows, Linux, VMware ESXi                      |
| **Language**              | Varies by version                                |
| **Packer**                | Varies by sample                                 |
| **MD5**                   | Pending personal sample collection               |
| **SHA1**                  | Pending personal sample collection               |
| **SHA256**                | Pending personal sample collection               |
| **File Size**             | Pending personal sample collection               |
| **VirusTotal Detections** | Pending personal sample collection               |
| **MITRE ATT&CK ID**       | S1202                                            |

---

## Static Analysis

### File Properties

LockBit samples vary depending on version, affiliate configuration, target environment, and payload builder settings. LockBit 3.0 introduced a more configurable ransomware builder and stronger operational security compared to earlier variants.

**Common static characteristics may include:**

* Windows PE executable or Linux/ESXi-compatible payload
* Embedded configuration data
* Encryption-related routines
* Command-line arguments for customized execution
* Anti-analysis and defense evasion logic
* References to services, processes, or file extensions to exclude

**Strings of interest:**

```txt
lockbit
.lockbit
Restore-My-Files.txt
vssadmin
bcdedit
wmic
wevtutil
shadowcopy
```

**Analytical note:**
Because LockBit is an affiliate-operated ransomware family, static indicators can differ significantly between samples. A strong report should avoid overgeneralizing one sample’s behavior as universal across all LockBit intrusions.

> **Note:** PE Studio, Detect It Easy, FLOSS, and VirusTotal screenshots will be added after personal sample review.

---

## Dynamic Analysis

### Execution Behavior

LockBit infections commonly follow a multi-stage intrusion pattern rather than a simple “execute-and-encrypt” event.

**Phase 1 — Initial Access**

LockBit affiliates may gain access through:

* Stolen credentials
* Exposed RDP or VPN services
* Phishing
* Exploitation of known vulnerabilities
* Initial access broker purchases

**Phase 2 — Reconnaissance and Privilege Escalation**

After access is obtained, affiliates commonly enumerate:

* Domain controllers
* Active Directory users and groups
* Network shares
* Backup servers
* Security tools
* High-value data repositories

**Phase 3 — Defense Evasion**

LockBit operators and affiliates may attempt to disable or bypass:

* Endpoint detection and response tools
* Antivirus services
* Backup software
* Logging tools
* Windows recovery mechanisms

**Phase 4 — Data Exfiltration**

Before encryption, LockBit affiliates often exfiltrate sensitive files. This enables double extortion: victims are pressured to pay not only for decryption but also to prevent public data leaks.

**Phase 5 — Encryption and Ransom Note Delivery**

LockBit encrypts files across local systems and reachable network shares. Ransom notes are dropped to provide payment instructions and direct victims to negotiation portals.

### Network Behavior

| Activity         | Detail                                                                 |
| ---------------- | ---------------------------------------------------------------------- |
| Initial access   | VPN, RDP, exposed services, compromised accounts                       |
| Lateral movement | SMB, RDP, PsExec-style remote execution                                |
| Exfiltration     | Cloud storage, attacker-controlled infrastructure, file transfer tools |
| Leak site        | Public pressure through data leak publication                          |
| Negotiation      | Tor-based victim portals                                               |

### Registry Modifications

| Key                     | Purpose                                                         |
| ----------------------- | --------------------------------------------------------------- |
| Pending sample analysis | Registry artifacts vary by sample and deployment method         |
| Windows service entries | May be used for execution or persistence depending on intrusion |
| Run keys                | Possible persistence depending on affiliate tooling             |

### File System Activity

| Path / Artifact                   | Purpose                              |
| --------------------------------- | ------------------------------------ |
| `Restore-My-Files.txt`            | Common ransom note naming convention |
| `.lockbit`                        | Possible encrypted file extension    |
| Shadow copy deletion artifacts    | Recovery inhibition                  |
| Exfiltration staging directories  | Temporary storage before data theft  |
| Security tool tampering artifacts | Defense evasion                      |

> **Note:** Any.run and Hybrid Analysis screenshots will be added showing process tree, ransom note creation, encryption behavior, and network activity.

---

## MITRE ATT&CK TTP Mapping

LockBit maps across the ransomware intrusion lifecycle, including Initial Access, Execution, Persistence, Privilege Escalation, Defense Evasion, Discovery, Lateral Movement, Exfiltration, and Impact.

| Tactic                   | Technique                                        | ID        | Observed Behavior                                               |
| ------------------------ | ------------------------------------------------ | --------- | --------------------------------------------------------------- |
| **Initial Access**       | Phishing                                         | T1566     | Affiliates may use phishing to gain access                      |
| **Initial Access**       | Exploit Public-Facing Application                | T1190     | Known vulnerabilities may be exploited for entry                |
| **Initial Access**       | Valid Accounts                                   | T1078     | Stolen credentials are commonly used                            |
| **Execution**            | Command and Scripting Interpreter                | T1059     | PowerShell, batch scripts, or command-line tools may be used    |
| **Execution**            | System Services: Service Execution               | T1569.002 | Payloads may execute through services or remote execution tools |
| **Persistence**          | Create or Modify System Process: Windows Service | T1543.003 | Services may be created during intrusion activity               |
| **Privilege Escalation** | Abuse Elevation Control Mechanism                | T1548     | Affiliates may attempt privilege escalation                     |
| **Defense Evasion**      | Impair Defenses                                  | T1562     | Security tools may be disabled before encryption                |
| **Defense Evasion**      | Indicator Removal                                | T1070     | Logs and forensic traces may be deleted                         |
| **Discovery**            | Account Discovery                                | T1087     | Domain users and privileged accounts may be enumerated          |
| **Discovery**            | File and Directory Discovery                     | T1083     | Files and shares are searched for encryption and theft          |
| **Discovery**            | Network Share Discovery                          | T1135     | Network shares are located for lateral impact                   |
| **Lateral Movement**     | Remote Services                                  | T1021     | RDP/SMB and other services may be used to move laterally        |
| **Collection**           | Archive Collected Data                           | T1560     | Data may be compressed before exfiltration                      |
| **Exfiltration**         | Exfiltration Over Web Service                    | T1567     | Stolen data may be uploaded to cloud or attacker services       |
| **Impact**               | Data Encrypted for Impact                        | T1486     | Files are encrypted to disrupt operations                       |
| **Impact**               | Inhibit System Recovery                          | T1490     | Backups and shadow copies may be deleted                        |
| **Impact**               | Service Stop                                     | T1489     | Services may be stopped before encryption                       |

---

## Threat Actor Attribution — LockBit RaaS Ecosystem

### Attribution Assessment

**Confidence: High** — LockBit is widely tracked as a cybercriminal ransomware-as-a-service operation.

LockBit is not a single traditional threat actor in the same way as a nation-state group. Instead, it is best understood as a criminal ecosystem consisting of core developers/operators and independent affiliates.

### Attribution Evidence

**Ransomware branding:** LockBit ransom notes, encrypted file extensions, negotiation portals, and leak site activity provide operational branding.

**Affiliate structure:** Public advisories and incident reporting describe LockBit as a RaaS model where affiliates conduct attacks using LockBit infrastructure and payloads.

**Victimology:** LockBit has targeted organizations across many sectors, including critical infrastructure, healthcare, manufacturing, government, education, and professional services.

**TTP consistency:** LockBit intrusions commonly include credential abuse, lateral movement, data exfiltration, backup deletion, and ransomware deployment.

### LockBit Ecosystem Context

| Attribute              | Detail                                                      |
| ---------------------- | ----------------------------------------------------------- |
| **Category**           | Cybercriminal ransomware ecosystem                          |
| **Model**              | Ransomware-as-a-Service                                     |
| **Known Versions**     | LockBit, LockBit 2.0, LockBit 3.0 / LockBit Black           |
| **Primary Motivation** | Financial extortion                                         |
| **Primary Tactics**    | Double extortion, data leak pressure, affiliate recruitment |
| **Targeting**          | Opportunistic and high-value organizations across sectors   |

**Analytical note on motivation:**
LockBit’s primary motivation is financial. The group’s operational model is designed to increase payment pressure through encryption, data theft, public leaks, and reputational harm.

---

## Indicators of Compromise (IOCs)

> Indicators vary by LockBit version and affiliate deployment. Validate all indicators against current threat intelligence feeds before actioning.

### File Indicators

| Indicator                        | Type           | Notes                             |
| -------------------------------- | -------------- | --------------------------------- |
| `.lockbit`                       | File extension | Possible encrypted file extension |
| `Restore-My-Files.txt`           | Filename       | Common ransom note artifact       |
| LockBit-branded ransom note text | File content   | Directs victim to payment portal  |
| Pending sample hash              | SHA256         | Add after personal sample review  |

### Network Indicators

| Indicator                       | Type       | Notes                                |
| ------------------------------- | ---------- | ------------------------------------ |
| Tor negotiation portals         | Network    | Used for victim communication        |
| Data leak site activity         | Network    | Used for extortion pressure          |
| Unusual outbound file transfers | Behavioral | Possible pre-encryption exfiltration |
| RDP/SMB lateral movement        | Behavioral | Common enterprise intrusion behavior |

### Host Indicators

| Indicator                      | Notes                         |
| ------------------------------ | ----------------------------- |
| Sudden mass file renaming      | Possible encryption activity  |
| Volume Shadow Copy deletion    | Recovery inhibition           |
| Security service termination   | Defense evasion               |
| Unexpected archive creation    | Possible exfiltration staging |
| Unusual privileged account use | Possible lateral movement     |

---

## Defensive Implications

**1. Protect identity systems first**
LockBit affiliates frequently rely on valid credentials. Enforce phishing-resistant MFA where possible, monitor privileged accounts, and review authentication logs for impossible travel, unusual VPN logins, and new device enrollments.

**2. Reduce exposed remote access**
RDP, VPN, and remote management tools should not be publicly exposed without strong controls. Use conditional access, network restrictions, MFA, and logging.

**3. Segment the network**
Network segmentation limits the blast radius of ransomware. Critical servers, backups, domain controllers, and file shares should not be reachable from every endpoint.

**4. Maintain offline and immutable backups**
LockBit attacks often attempt to delete or disrupt backups. Recovery plans should include offline or immutable backups and tested restoration procedures.

**5. Detect pre-ransomware activity**
Many ransomware incidents are detectable before encryption. Monitor for:

* Mass file discovery
* Credential dumping
* Lateral movement
* Archive creation
* Large outbound transfers
* EDR tampering
* Shadow copy deletion

---

## Sandbox Analysis

> This section will be updated with screenshots from personal Any.run, Hybrid Analysis, VirusTotal, and PE Studio review.

**Planned evidence to add:**

* PE Studio static analysis
* FLOSS strings output
* VirusTotal detection ratio
* Any.run behavioral report
* Hybrid Analysis process tree
* MITRE ATT&CK mapping screenshot

**Public sandbox references until personal analysis is complete:**

* Any.run: https://app.any.run/
* Hybrid Analysis: https://www.hybrid-analysis.com/
* VirusTotal: https://www.virustotal.com/

---

## References

| Source                                          | Publisher        | Date          |
| ----------------------------------------------- | ---------------- | ------------- |
| LockBit 3.0 — MITRE ATT&CK S1202                | MITRE            | Updated 2025  |
| Understanding Ransomware Threat Actors: LockBit | CISA/FBI/MS-ISAC | June 2023     |
| #StopRansomware: LockBit 3.0                    | FBI/CISA/MS-ISAC | March 2023    |
| LockBit 3.0 Affiliates Exploit CitrixBleed      | CISA/FBI/MS-ISAC | November 2023 |
| MITRE ATT&CK Enterprise Techniques              | MITRE            | Current       |

---

*This report was produced for portfolio demonstration purposes using exclusively open-source and publicly available intelligence. Personal sandbox analysis screenshots will be added upon completion. This is an UNCLASSIFIED document.*
