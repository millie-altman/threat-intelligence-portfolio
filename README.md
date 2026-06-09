# Malware Analysis

![Malware Analysis](https://img.shields.io/badge/Focus-Malware%20Analysis-darkred)
![MITRE ATT&CK](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red)
![Static Analysis](https://img.shields.io/badge/Method-Static%20Analysis-blue)
![Dynamic Analysis](https://img.shields.io/badge/Method-Dynamic%20Analysis-orange)
![TLP:CLEAR](https://img.shields.io/badge/TLP-CLEAR-white)
![CompTIA Security+](https://img.shields.io/badge/Cert-CompTIA%20Security%2B-red)

**Analyst:** Millie Altman 
**Status:** Active  

---

## Overview

This repository contains malware analysis reports produced as original research. Each report follows a structured analytical methodology — static analysis of file properties and indicators, dynamic behavioral analysis via sandbox execution, MITRE ATT&CK TTP mapping, and threat actor attribution context.

Reports are intended to serve both as technical references and as finished intelligence products — connecting low-level malware behavior to adversary tradecraft and defensive implications.

---

## Report Index

| Malware | Type | Attributed Actor | ATT&CK ID | Report |
|---|---|---|---|---|
| WannaCry | Ransomware Cryptoworm | Lazarus Group (DPRK) | S0366 | [View](./reports/wannacry/wannacry-analysis-report.md) |

---

## Analytical Methodology

Each report follows a consistent structure:

```
1. Executive Summary
2. Sample Metadata (hashes, file properties)
3. Static Analysis (strings, PE headers, imports, indicators)
4. Dynamic Analysis (sandbox behavior, network activity, registry changes)
5. ATT&CK TTP Mapping (full technique matrix)
6. Threat Actor Attribution
7. Defensive Implications
8. IOCs
9. References
```

---

## Tools & Platforms

| Tool | Purpose |
|---|---|
| Any.run | Interactive sandbox — dynamic behavioral analysis |
| Hybrid Analysis | Automated sandbox — network and process behavior |
| VirusTotal | Multi-engine detection and file reputation |
| PE Studio / PEview | Static PE header and import analysis |
| strings | String extraction from binary samples |
| MITRE ATT&CK | TTP framework mapping |

---

## Related Repositories

| Repository | Relationship |
|---|---|
| [threat-actor-profiles](https://github.com/millie-altman/threat-actor-profiles) | Lazarus Group profile planned — WannaCry attribution context |
| [threat-intelligence-portfolio](https://github.com/millie-altman/threat-intelligence-portfolio) | Finished intelligence products informed by malware analysis findings |
| [cti-research-lab](https://github.com/millie-altman/cti-research-lab) | Lab environment for behavioral validation of analyzed techniques |
