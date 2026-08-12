# Defensive Architecture Analysis

This folder contains **threat-informed defensive architecture analysis** translating cyber threat intelligence, adversary behavior, and security requirements into actionable defensive design recommendations.

The analyses examine both **proactive architecture design** and **real-world architecture failure conditions**, using MITRE ATT&CK, Zero Trust, defense-in-depth, and security engineering principles to evaluate how organizations can prevent, detect, contain, and recover from adversary activity.

---

## Contents

| Document                                                                                      | Description                                                                                                                                                                                                                                                                                                                                       |
| :-------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Defensive Architecture Analysis — Blue Stripe Tech](./defensive-architecture-analysis.md)    | Threat-informed security architecture analysis for a fictional DoD contractor preparing to support the U.S. Air Force Cyber Security Center. Covers Zero Trust design, domain-level security controls, ATT&CK TTP mapping, RMF lifecycle integration, and prioritized defensive recommendations.                                                  |
| [Cisco FIRESTARTER Threat & Defensive Architecture Analysis](./cisco-firestarter-analysis.md) | Analysis of CISA/NCSC reporting on the FIRESTARTER backdoor targeting Cisco ASA/FTD edge infrastructure. Examines initial access, persistence, edge-device compromise, trust-boundary failure, detection opportunities, and architectural controls designed to maintain security when the perimeter enforcement point itself becomes compromised. |

---

## Supporting Diagrams

### Blue Stripe Tech Architecture

| Diagram                                                   | Description                                                                                                                 |
| :-------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| [Network Architecture](./images/network-architecture.png) | Layered network security architecture showing perimeter controls, DMZ, corporate network segmentation, and SOC integration. |
| [RMF Lifecycle](./images/rmf-lifecycle.png)               | DoD Risk Management Framework six-step lifecycle with NIST SP 800-series publication mapping.                               |
| [Trust Boundaries](./images/trust-boundaries.png)         | Explicit trust-boundary enforcement points across User, LAN-to-WAN, and Remote-to-Internal transitions.                     |

### Cisco FIRESTARTER Analysis

| Diagram                                                                               | Description                                                                                                                                                                                                                            |
| :------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [FIRESTARTER Attack Chain](./images/firestarter-attack-chain.png)                     | Attack progression from exposed Cisco ASA/FTD infrastructure through vulnerability exploitation, LINE VIPER deployment, FIRESTARTER persistence, and adversary re-access without re-exploitation.                                      |
| [Compromised Trust Boundary](./images/firestarter-trust-boundary.png)                 | Comparison of a normally functioning perimeter trust boundary with a FIRESTARTER-compromised Cisco ASA/FTD device, illustrating how compromise of the enforcement point can reduce visibility and create a trusted adversary foothold. |
| [Recommended Defensive Architecture](./images/recommended-defensive-architecture.png) | Defense-in-depth and Zero Trust architecture incorporating independent monitoring, device integrity validation, segmentation, identity verification, off-device logging, threat intelligence, and incident-response readiness.         |

---

## Analytical Approach

Architecture analysis in this folder is grounded in four principles:

**Threat-Informed Design** — Security controls are selected according to observed or assessed adversary behavior rather than compliance requirements alone. Threat intelligence is translated into defensive requirements, detection opportunities, and architectural decisions.

**Defense-in-Depth** — Security controls are layered across users, endpoints, networks, identities, applications, and infrastructure so that failure or compromise of a single defensive layer does not automatically expose the broader environment.

**Zero Trust** — Trust is explicitly established and continuously evaluated rather than inherited from network location or device function. This principle extends beyond users and endpoints to high-trust infrastructure such as firewalls, VPN gateways, and security appliances.

**Assume Breach** — Defensive architecture accounts for the possibility that preventive controls will fail. Monitoring, segmentation, independent telemetry, integrity validation, and incident-response capabilities are designed to limit adversary opportunity after initial compromise.

---

## Threat Intelligence → Defensive Architecture

The analyses demonstrate how intelligence can move beyond reporting and directly influence security engineering decisions.

```text
Threat Intelligence
        ↓
Adversary TTP Analysis
        ↓
Identify Security Failure Conditions
        ↓
Map Detection & Control Opportunities
        ↓
Design Defensive Architecture
        ↓
Validate Against Adversary Behavior
```

The **Blue Stripe Tech analysis** approaches this process proactively by designing controls around anticipated threats to a defense contractor environment.

The **FIRESTARTER analysis** approaches the problem from the opposite direction: starting with a documented real-world compromise and determining what architectural assumptions failed, what detection opportunities exist, and what controls could reduce the impact of similar edge-device compromise.

Together, the analyses demonstrate both **threat-informed architecture design** and **architecture analysis following observed adversary activity**.

---

## Framework & Security Alignment

Analysis in this folder draws from frameworks and security principles including:

* MITRE ATT&CK — adversary TTP analysis and defensive control mapping
* NIST SP 800-53 Rev. 5 — Security and Privacy Controls
* NIST SP 800-37 — Risk Management Framework
* NIST Zero Trust Architecture principles
* Defense-in-depth security architecture
* DoD Instruction 8510.01 — RMF for DoD IT
* FISMA
* DFARS 252.204-7012
* CMMC 2.0
* Executive Order 13556 — Controlled Unclassified Information (CUI)
* CISA cybersecurity directives and technical analysis

Not every framework applies equally to every analysis. Regulatory and DoD requirements primarily inform the Blue Stripe Tech architecture, while the FIRESTARTER analysis is primarily driven by CISA/NCSC threat intelligence and defensive architecture principles.

---

## Skills Demonstrated

* Threat-informed defensive architecture
* Cyber Threat Intelligence (CTI) analysis
* MITRE ATT&CK TTP mapping
* Zero Trust architecture
* Defense-in-depth design
* Network and perimeter security analysis
* Trust-boundary analysis
* Security control failure analysis
* Vulnerability vs. compromise assessment
* Detection engineering concepts
* Network segmentation strategy
* Security monitoring and telemetry design
* Incident-response planning
* NIST and DoD control alignment
* Analytical confidence methodology

---

## Connection to Portfolio

These analyses connect strategic threat intelligence with hands-on defensive security work across the broader portfolio.

The **Blue Stripe Tech Defensive Architecture Analysis** uses Priority Intelligence Requirements to identify relevant adversary behaviors and translate those behaviors into security controls. Its recommendations address techniques associated with nation-state operations documented in the [Volt Typhoon Threat Actor Profile](https://github.com/millie-altman/threat-actor-profiles/blob/main/nation-state/volt-typhoon.md) and explored through the [CTI Research Lab](https://github.com/millie-altman/cti-research-lab).

The **Cisco FIRESTARTER Analysis** extends that approach using real-world CISA/NCSC reporting. Rather than assuming the perimeter security appliance remains trustworthy, the analysis examines what happens when the device enforcing the trust boundary becomes the compromised asset and translates those findings into monitoring, segmentation, integrity-validation, and Zero Trust architecture recommendations.

Together, these projects demonstrate the ability to move from:

> **Threat Intelligence → Adversary Behavior → Security Risk → Defensive Architecture → Detection & Mitigation**

This reflects the broader objective of the portfolio: using threat intelligence not only to understand adversaries, but to make defensive security decisions.
