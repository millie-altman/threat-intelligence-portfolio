# Malware Analysis

![Malware Analysis](https://img.shields.io/badge/Focus-Malware%20Analysis-darkred)
![MITRE ATT\&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Static Analysis](https://img.shields.io/badge/Method-Static%20Analysis-blue)
![Dynamic Analysis](https://img.shields.io/badge/Method-Dynamic%20Analysis-orange)
![TLP](https://img.shields.io/badge/TLP-CLEAR-white)
![Threat Intelligence](https://img.shields.io/badge/Focus-Threat%20Intelligence-darkgreen)

**Analyst:** Millie Altman
**Status:** Active
**Classification:** UNCLASSIFIED // PORTFOLIO USE

---

## Overview

This repository contains malware analysis reports produced as original cybersecurity research and portfolio development. Each report follows a structured analytical methodology, combining static analysis, dynamic behavioral analysis, MITRE ATT&CK TTP mapping, threat actor attribution, and defensive implications.

The purpose of this repository is to bridge low-level malware behavior with higher-level adversary tradecraft, demonstrating practical malware analysis, cyber threat intelligence, and incident response skills.

---

## Report Index

| Malware          | Type                        | Attributed Actor                                    | ATT&CK ID | Report                                      |
| ---------------- | --------------------------- | --------------------------------------------------- | --------- | ------------------------------------------- |
| WannaCry         | Ransomware Cryptoworm       | Lazarus Group (DPRK)                                | S0366     | [View](./wanna-cry-analysis-report.md)      |
| LockBit          | Ransomware-as-a-Service     | LockBit RaaS Ecosystem                              | S1202     | [View](./lockbit-analysis-report.md)        |
| BlackCat / ALPHV | Ransomware-as-a-Service     | ALPHV RaaS Ecosystem / Scattered Spider Association | S1068     | [View](./blackcat-alphv-analysis-report.md) |
| Cl0p             | Ransomware / Data Extortion | TA505 / Cl0p Operators                              | S0575     | [View](./cl0p-analysis-report.md)           |

---

## Analytical Methodology

Each report follows a consistent intelligence-driven workflow:

```txt
1. Executive Summary
2. Sample Metadata (hashes, file properties)
3. Static Analysis (strings, imports, PE headers, indicators)
4. Dynamic Analysis (sandbox behavior, network activity, registry changes)
5. MITRE ATT&CK TTP Mapping
6. Threat Actor Attribution
7. Indicators of Compromise (IOCs)
8. Defensive Implications
9. Sandbox Evidence
10. References
```

---

## Malware Families Covered

### Ransomware Worms

* WannaCry

### Enterprise Ransomware

* LockBit
* BlackCat / ALPHV

### Data Extortion & Supply Chain

* Cl0p

This collection focuses on ransomware evolution — from self-propagating worms to affiliate-driven RaaS ecosystems and modern supply chain extortion.

---

## Tools & Platforms

| Tool               | Purpose                                          |
| ------------------ | ------------------------------------------------ |
| Any.run            | Interactive sandbox for dynamic malware analysis |
| Hybrid Analysis    | Automated behavioral analysis                    |
| VirusTotal         | Multi-engine detection and sample intelligence   |
| PE Studio / PEview | Static binary inspection                         |
| FLOSS / strings    | String extraction and deobfuscation              |
| Ghidra             | Reverse engineering and code analysis            |
| MITRE ATT&CK       | Adversary TTP mapping                            |
| OSINT Reporting    | Threat attribution and campaign correlation      |

---

## Skills Demonstrated

* Malware triage
* Static malware analysis
* Dynamic sandbox analysis
* Threat actor attribution
* MITRE ATT&CK mapping
* IOC extraction
* Behavioral analysis
* Detection engineering
* Defensive recommendations
* Cyber threat intelligence reporting

---

## Related Repositories

| Repository                                                                            | Relationship                                                                     |
| ------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| [Threat Actor Profiles](https://github.com/millie-altman/threat-actor-profiles)       | Adversary profiles tied to malware attribution (Lazarus, Scattered Spider, etc.) |
| [Cybersecurity Portfolio](https://github.com/millie-altman/cybersecurity-portfolio)   | Case studies and threat intelligence reports                                     |
| [Home SOC Lab](https://github.com/millie-altman/home-soc-lab)                         | Lab environment used for validation and testing                                  |
| [Python Security Projects](https://github.com/millie-altman/python-security-projects) | Automation tools supporting analysis workflows                                   |

---

## Future Additions

Planned malware reports:

* Ryuk
* Conti
* QakBot
* TrickBot
* Emotet
* DarkSide
* Akira
* Medusa

---

*This repository is maintained as part of an active cybersecurity portfolio focused on malware analysis, cyber threat intelligence, and defensive security research.*
