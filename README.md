# ⚔️ Security Assessment Comparison Report: Penetration Testing vs. Red Team Engagement

**Prepared For:** Bazaarjo Executive Management Team  
**Prepared By:** Rawan Semrin  
**Program:** NCSC — Masar Cybersecurity Training (Offensive Security & Assessment Strategy)  
**Benchmarks Analyzed:** `Le Bonbon Croissant (LBC) Penetration Test` vs. `ACME Corporation Red Team Engagement`  
**Classification:** `TLP:WHITE` — Executive Security Strategy & Offensive Portfolio  

---

## 1. Executive Management Briefing

A **Penetration Test** is a structured, time-bound technical assessment in which security engineers evaluate a defined list of systems against industry frameworks (`PTES`, `OWASP Top 10`) to produce a comprehensive catalog of technical vulnerabilities, `CVSS` severity scores, and actionable remediation steps—functioning like a thorough diagnostic checkup that identifies every flaw in Bazaarjo's cloud and network infrastructure. Conversely, a **Red Team Engagement** is an unannounced, full-scope adversarial simulation where skilled operators pursue specific business-level objectives (such as financial data theft, Active Directory takeover, or ransomware deployment) using any realistic vector—including phishing, physical intrusion, social engineering, and chained exploits—to test whether Bazaarjo's people, processes, and SOC defenses can detect and stop a real-world adversary. For executive risk management, a penetration test answers *"What technical vulnerabilities exist in our environment?"*, whereas a red team engagement answers *"Can our organization withstand and respond to a determined attacker?"*.

---

## 2. Key Differences at a Glance

| Dimension | Penetration Test | Red Team Engagement |
| :--- | :--- | :--- |
| **Primary Goal** | Find and catalog as many vulnerabilities as possible within a defined scope. | Achieve predefined business-impact objectives by any available means. |
| **Scope** | Agreed, fixed list of systems/applications (e.g., subnet `10.0.17.0/24`). | Entire organization: IT, cloud, employees, and physical locations—no fixed boundary. |
| **Methodology** | Systematic, checklist-driven (`PTES` phases, `OWASP Top 10`). | Flexible, adversary-simulating (`OSINT`, phishing, physical implants, lateral movement). |
| **Duration** | Days to weeks (`LBC` engagement: `2 days`). | Weeks to months (`ACME` engagement: `Jan–May 2024`, `~4.5 months`). |
| **Blue Team Awareness** | Security team is typically informed; no need-to-know restriction. | Blue Team kept completely unaware to measure true detection and response capability. |
| **Deliverable Focus** | Comprehensive vulnerability list with `CVSS v3.1` scores & remediation steps. | Attack narrative (campaigns), root-cause analysis, detection gaps, and business impact. |
| **Depth vs. Breadth** | Broad, exhaustive coverage of all in-scope technical assets. | Deep, targeted attack chains—may bypass minor bugs to validate real-world business risk. |
| **Social Engineering** | Not typically included. | Core technique: spear-phishing (`Operation SharePoint`), credential harvesting, pretexting. |
| **Physical Security** | Out of scope. | In scope: physical site reconnaissance and covert hardware network implants. |
| **Vulnerability Count** | High volume (`7 findings`: `3 Critical`, `2 High`, `2 Medium` across `8 hosts`). | Low formal count (`3 formal findings`: `2 High`, `1 Low`)—focused on end-to-end attack path. |
| **Metrics Used** | Quantitative `CVSS v3.1` scores (`0.0–10.0` scale). | Qualitative business risk (`Likelihood × Impact` matrix: `Low / Medium / High / Critical`). |
| **Incident Response Test** | Not applicable / out of mandate. | Explicitly triggered `IR`; Blue Team detection and escalation measured and documented. |
| **Outcome for Client** | Prioritized patch list and compliance evidence (`PCI DSS`, `ISO 27001`). | Validation of real-world resilience and training scenarios for Purple Team workshops. |
---

## 3. Detailed Case Study Observations

### 3.1 Penetration Test Case Study — *Le Bonbon Croissant (`LBC`)*
* **Defined Technical Scope:** Restricted to subnet `10.0.17.0/24` across seven named hosts, mapping every finding directly to a specific IP address for streamlined engineering remediation.
* **Systematic Coverage (`PTES` & `OWASP Top 10`):** Uncovered `7` distinct vulnerabilities across database servers, web APIs, and network daemons.
* **Quantitative Severity Scoring (`CVSS v3.1`):** Assigned clear risk scores aligned with compliance thresholds (`MySQL` default credentials: `9.8 Critical`; API `IDOR`: `8.1 High`; Directory Traversal: `6.5 Medium`).
* **Proof-of-Concept & Actionable Remediation:** Included terminal PoC evidence (root `MariaDB` access, `PostgreSQL` reverse shell, `MPD` SSRF) paired with exact engineering fixes (`OAuth` enforcement, disabling `load_file()`, `NIST SP 800-63B` password policy, and `IDS/IPS` deployment).
* **Audit Transparency & Limitations:** Documented all tools used (`Nmap`, `Nikto`, `Burp Suite`, `Gobuster`, `LinPEAS`), though Blue Team detection visibility was outside engagement scope.

### 3.2 Red Team Engagement Case Study — *ACME Corporation (`Volkis`)*
* **Objective-Driven Attack Narrative:** Achieved `7` of `8` business-impact objectives (full Active Directory compromise, simulated ransomware deployment, financial data access), failing only to delete isolated backups.
* **Multi-Vector Chained Campaigns:** Combined `OSINT`, physical reconnaissance across three offices, external scanning, spear-phishing, covert WiFi implants, and `ADCS` privilege escalation (`ESC4` ➔ `ESC1`).
* **Human & Process Failures Exposed:** A SOC analyst investigated a SharePoint phishing alert but prematurely closed the ticket after a Cloudflare geo-filter redirected the AWS sandbox to a benign decoy page—leaving compromised credentials unrevoked.
* **Physical & Segmentation Gaps:** Operators hid a covert network implant inside a bathroom mirror cabinet in the Melbourne office and pivoted across unsegmented internal subnets from WiFi to Domain Controllers.
* **Chained Domain Takeover:** Default `Admin:Admin` credentials on a network printer exposed an LDAP service account holding `ESC4` rights on an `ADCS` certificate template, which operators modified to `ESC1` to impersonate a Domain Admin.

---

## 4. Security Domain Coverage Matrix

| Security Domain | Penetration Test Coverage | Red Team Engagement Coverage |
| :--- | :---: | :---: |
| **Web Application Vulnerabilities** | ✅ **Full** | 🟨 **Partial** |
| **Database Security** | ✅ **Full** | 🟨 **Partial** |
| **Network Services & Open Ports** | ✅ **Full** | 🟨 **Partial** |
| **API Security (`Auth`, `IDOR`, `SSRF`)** | ✅ **Full** | 🟨 **Partial** |
| **Active Directory / Identity Security** | 🟨 **Partial** | ✅ **Full** |
| **Phishing / Social Engineering** | ❌ **None** | ✅ **Full** |
| **Physical Security** | ❌ **None** | ✅ **Full** |
| **Incident Detection & Response (`SOC`)** | ❌ **None** | ✅ **Full** |
| **Ransomware / Business Continuity Risk** | ❌ **None** | ✅ **Full** |
| **Network Segmentation Effectiveness** | 🟨 **Partial** | ✅ **Full** |
| **Compliance Evidence (`PCI DSS`, etc.)** | ✅ **Full** | 🟨 **Partial** |
| **Purple Team / Staff Training Material** | ❌ **None** | ✅ **Full** |

---

## 5. Phased Security Assessment Roadmap for Bazaarjo

1. **Phase 1 — Penetration Test (`Immediate Priority`):** Execute a comprehensive penetration test across Bazaarjo's cloud and network estate (focusing on web APIs, databases, and authentication), scoring findings with `CVSS v3.1` to satisfy `PCI DSS` and `PDPL` baselines.
2. **Phase 2 — Remediation & Hardening (`Months 1–3`):** Remediate all `Critical` and `High` findings—enforcing `NIST SP 800-63B` credential policies, `OAuth` authorization on APIs, strict VLAN segmentation, and `IDS/IPS` monitoring.
3. **Phase 3 — Red Team Engagement (`6–12 Months Post-Remediation`):** Commission an objective-driven Red Team exercise targeting customer financial data and ransomware resilience, feeding detection gaps directly into a **Purple Team** workshop.
4. **Phase 4 — Continuous Assurance Program:** Establish annual penetration tests, biennial Red Team exercises, quarterly vulnerability scans, and continuous employee phishing simulations.
