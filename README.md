# Purple Team Learning Lab — SOC & Detection Practice

![Status](https://img.shields.io/badge/status-learning%20in%20progress-yellow.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![Focus](https://img.shields.io/badge/focus-SOC%20%7C%20Blue%20Team%20%7C%20Purple%20Team-purple.svg)
![Environment](https://img.shields.io/badge/environment-isolated%20lab%20only-blue.svg)

> **This is a learning project, not a record of professional experience.**
> It is a fork of [**Lab4PurpleSec**](https://github.com/0xMR007/Lab4PurpleSec) by **0xMR007**, used here as the foundation for my own structured, hands-on practice toward SOC Analyst (L1) and Information Security Analyst roles. Every lab below starts as **Not Started** and is only marked complete after I have actually performed it.



---

## Table of Contents

- [About This Project](#about-this-project)
- [Who I Am](#who-i-am)
- [Learning Roadmap](#learning-roadmap)
- [Lab Environment](#lab-environment)
- [Getting Started](#getting-started)
- [Labs and Progress Tracker](#labs-and-progress-tracker)
- [Lab Documentation Template](#lab-documentation-template)
- [Repository Structure](#repository-structure)
- [Tools and Technologies](#tools-and-technologies)
- [Screenshots](#screenshots)
- [References and Resources](#references-and-resources)
- [Disclaimer](#disclaimer)
- [Contact](#contact)

---

## About This Project

Lab4PurpleSec is an open-source homelab that simulates a small enterprise network: a segmented WAN / DMZ / LAN layout, a pfSense firewall with Suricata IDS/IPS, a Wazuh SIEM, intentionally vulnerable targets, and a vulnerable Active Directory environment.

My goal is to use it the way a SOC analyst would: generate controlled activity in an isolated lab, then **find, read, triage and document** the resulting logs and alerts. The attack side exists to produce realistic evidence for the defence side to analyse.

**What I want to get out of it**

- Read and triage alerts from Wazuh and Suricata, and write clear investigation notes.
- Understand how common attack techniques appear in logs and network traffic.
- Map observations to MITRE ATT&CK.
- Practise escalation-style documentation and shift-handover-style summaries.
- Automate small repetitive analysis tasks with Python.

---

## Attribution and Licensing

The original project belongs to its author. I do not claim it as my own work.

| Content | Owner | Notes |
|---|---|---|
| Lab architecture, `automation/`, `docs/SETUP/`, `docs/TESTS/`, `CONFIGS/`, diagrams, original README | **0xMR007** | Used under the MIT License. Original `LICENSE` and copyright notice are preserved unchanged. Upstream: <https://github.com/0xMR007/Lab4PurpleSec> |
| GOAD (Active Directory lab) | **Orange Cyberdefense** | Not copied here. Installed from its official repository: <https://orange-cyberdefense.github.io/GOAD/> |
| Metasploitable, pfSense, Wazuh, Suricata, Kali Linux, OWASP apps | Their respective projects | Not redistributed. Installed from official sources under their own licenses. |
| Logos and trademarks | Their respective holders | Not reused in my additions. |
| Learning roadmap, lab write-ups, progress tracker, notes, screenshots, my Python scripts | **Suyash Ghugul** | My additions, also released under MIT. |

Files I add or change are listed in [`CHANGES.md`](CHANGES.md) *(planned)* so it is always clear what is original and what is mine.

---
## README header:
# Wazuh Detection Tool Pack

Custom detection rules for the Wazuh SIEM, designed for SOC alert triage and threat detection. Each rule is mapped to MITRE ATT&CK techniques, tested against realistic log samples, and documented with false-positive tuning guidance.

**Highlights**
- 15+ rules covering SSH brute-force, sudo abuse, Windows logon anomalies, PowerShell obfuscation, network scanning
- MITRE ATT&CK mapping (T1078, T1110, T1059.001, T1021, T1040, T1590, etc.)
- Custom JSON decoder for application logs
- Automated `wazuh-logtest` validation in GitHub Actions CI
- Tuning notes per rule: baseline thresholds, suppression logic, enrichment suggestions

**Stack:** Wazuh, XML rule syntax, MITRE ATT&CK, GitHub Actions

**Relevance:** Demonstrates detection engineering, log source knowledge, and the analyst mindset of "tune before you alert" — core to SOC L1/L2 work.


---
# PCAP Triage Toolkit

A lightweight Python toolkit that automates the first 15 minutes of network traffic triage. Feed it a PCAP; get a structured markdown report with IOCs, protocol anomalies, and ATT&CK technique mappings.

**Features**
- Extracts: IPs, domains, URLs, TLS certificates (JA3), HTTP hosts, DNS queries, SMB pipes
- MITRE ATT&CK mapping via configurable technique signatures
- Optional enrichment: VirusTotal, AbuseIPDB, URLhaus (API keys via env)
- Output formats: Markdown (analyst), JSON (SOAR), CSV (ticketing)
- Pure Python (`scapy`/`pyshark`), no heavy dependencies

**Example workflow**
```bash
pcap-triage suspicious.pcap --enrich --output report.md
```

**Stack:** Python 3.11, scapy, pyshark, rich (CLI), pytest

**Relevance:** Shows you can automate repetitive triage tasks, understand network protocols, and speak the language of detection (ATT&CK) — exactly what a SOC analyst does daily.
---


# Phishalyzer — Phishing Email Triage Assistant

Phishing is the highest-volume alert in most SOCs. Phishalyzer automates the manual checks analysts repeat dozens of times a day: parse the email, verify authentication, extract IOCs, check reputation, produce a risk score.

**Capabilities**
- `.eml` / `.msg` parsing → headers, body (text/HTML), attachments
- SPF / DKIM / DMARC verification with alignment checks
- IOC extraction: URLs (with redirect resolution), domains, IPs, file hashes (SHA256)
- Reputation checks: domain age, VirusTotal, URLhaus, Google Safe Browsing (configurable)
- Risk scoring: weighted model (auth fail + young domain + VT malicious + attachment)
- Output: JSON (SOAR), Markdown (analyst), EML with annotated headers

**Example**
```bash
phishalyze suspicious.eml --enrich --format markdown > triage.md
```

**Stack:** Python, email.parser, dnspython, requests, yara-python (optional), pytest

**Relevance:** Directly applicable to phishing triage workflows. Shows you understand email authentication, IOC extraction, and how to reduce analyst toil — a force multiplier any SOC manager wants.




---
# Vulnerability Scan Triage

Turn raw vulnerability scanner output into actionable remediation priorities. Parses OpenVAS and Nessus XML, deduplicates across hosts, enriches with exploit availability (CISA KEV, Exploit-DB, EPSS scores), and outputs a ranked remediation list with JIRA-importable CSV.

**Pipeline**
1. **Parse** → Normalise findings across scanners
2. **Dedupe** → Merge same CVE on same asset/service
3. **Enrich** → CISA KEV, EPSS, CVSS v3.1, asset criticality tags
4. **Score** → Composite risk = f(CVSS, EPSS, KEV, asset tier, internet-facing)
5. **Export** → `remediation.xlsx`, `jira_import.csv`, `exec_summary.md`

**Stack:** Python, pandas, openpyxl, requests (for KEV/EPSS APIs), pytest

**Relevance:** Vulnerability management is a core SOC/IR function. This tool demonstrates you understand the full lifecycle: scan → prioritise → track → report — and that you can code the boring parts.


---


## Who I Am

I am an MCA graduate (Savitribai Phule Pune University, 2023–2025) with internship experience in data validation, SQL support and Power BI reporting. I am building SOC analyst skills in alert triage, incident investigation and documentation, supported by networking and OS fundamentals.

**Honest skill snapshot**

| Area | Level |
|---|---|
| TCP/IP, DNS, HTTP/HTTPS, Linux and Windows fundamentals | Working knowledge |
| Wireshark, Nmap, Python, Git | Working knowledge |
| Wazuh SIEM (personal VirtualBox lab) | Hands-on, beginner |
| Prometheus and Grafana (Linux monitoring project) | Hands-on, beginner |
| Metasploit | Foundational familiarity only |
| Microsoft Sentinel / KQL, Splunk, QRadar, EDR tools | Learning (conceptual) |
| Penetration testing | Concepts only, **not** an experienced pentester |

I am preparing for CEH (in progress). I do not list it as earned.

---

## Learning Roadmap

The roadmap moves from fundamentals to detection work. Only topics that fit this lab are included.

### Level 1 — Beginner
- Networking refresher: TCP/IP, DNS, HTTP, ports and protocols
- Linux fundamentals and log locations (`/var/log`, `journalctl`, `auth.log`)
- Security terminology (IOC, TTP, CVE, IDS vs IPS, SIEM)
- Nmap scanning against **lab targets only**
- Wireshark traffic analysis of lab scans

### Level 2 — Intermediate
- Wazuh: agents, alert flow, rule levels, dashboards
- Suricata alerts on pfSense
- Vulnerability assessment of lab targets
- OWASP Top 10 against intentionally vulnerable web apps
- Log analysis and alert triage with written investigation notes

### Level 3 — Advanced Learning
- Mapping lab activity to MITRE ATT&CK
- Writing and testing a custom Wazuh or Suricata detection rule
- Controlled attack simulation (pivoting, web exploit, Kerberoasting) and matching detection
- Python scripts to summarise or enrich alerts
- Purple team write-ups: what the attack did, what was detected, what was missed

---

## Lab Environment

> **Safety first:** the lab contains intentionally vulnerable machines. Keep it on isolated host-only or internal networks. Never connect it to a production network or the internet-facing side of your home network.

**Architecture (from the upstream project):** WAN → pfSense (firewall + Suricata) → DMZ (Docker web apps) and LAN (Wazuh manager, test machines, GOAD-MINILAB). See upstream `ARCHITECTURE.md` and `INVENTORY.md`.

**Upstream hardware guidance** (see `docs/SETUP/prereqs.md`)

| Profile | RAM | CPU | Disk |
|---|---|---|---|
| Minimum (2–3 VMs at a time) | 16 GB | 4 cores | 150 GB |
| Recommended | 32 GB | 6+ cores | 200+ GB SSD |
| Optimal (everything running) | 64 GB | 8+ cores | 500+ GB NVMe |

The Wazuh manager needs about 8 GB RAM on its own.

**My setup:** `<fill in: host RAM / CPU / disk / hypervisor>`
**Scope I am running:** `<fill in: e.g. Wazuh manager + 1 Linux agent + 1 vulnerable target>`

---

## Getting Started

1. Check the prerequisites in `docs/SETUP/prereqs.md`.
2. Install a hypervisor (VirtualBox or VMware) and Vagrant 2.2+.
3. Clone this repository:
   ```bash
   git clone https://github.com/Suyash1035/<your-fork-name>.git
   cd <your-fork-name>
   ```
4. Follow the upstream setup guides in order:
   - `docs/SETUP/VMs_installation.md`
   - `docs/SETUP/pfsense_setup.md`
   - `docs/SETUP/Wazuh_setup.md`
   - `docs/SETUP/Web_server_setup.md`
   - `docs/SETUP/GOAD_setup.md` (optional, resource-heavy)
5. Run the checks in `docs/TESTS/` to confirm each component works.
6. Change all default passwords after installation.

For the semi-automated route (Vagrant + Ansible), see `automation/README.md`.

> Commands and versions in the upstream guides have not yet been re-validated by me. I will note any outdated steps in my lab write-ups as I find them.

---
# 1. Create repo locally
mkdir wazuh-detection-rules && cd wazuh-detection-rules
git init

# 2. Standard files
cat > README.md << 'EOF'
# Wazuh Detection Rules Pack
Custom Wazuh rules for SOC detection engineering, mapped to MITRE ATT&CK.
EOF

cat > .gitignore << 'EOF'
__pycache__/
*.pyc
.env
*.log
*.pcap
sample-data/*.xml
EOF

# 3. GitHub Actions (CI) - runs on every push
mkdir -p .github/workflows
cat > .github/workflows/ci.yml << 'EOF'
name: CI
on: [push, pull_request]
jobs:
  lint-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: '3.11' }
      - run: pip install -r requirements.txt 2>/dev/null || true
      - run: python -m pytest tests/ -v 2>/dev/null || true
      - run: ./test-rules.sh 2>/dev/null || true
EOF

# 4. First commit
git add . && git commit -m "chore: initial scaffold"
---

## Labs and Progress Tracker

**Status key:** 🔲 Not Started · 🟡 In Progress · ✅ Completed · 🔁 Needs Revision

| # | Level | Lab | Status | Date Completed |
|---|---|---|---|---|
| 01 | 1 | Lab setup and verification (upstream guides) | 🔲 | — |
| 02 | 1 | Nmap scanning of lab targets | 🔲 | — |
| 03 | 1 | Wireshark analysis of a lab scan | 🔲 | — |
| 04 | 1 | Linux log reading on a Wazuh agent | 🔲 | — |
| 05 | 2 | Wazuh alert triage and investigation notes | 🔲 | — |
| 06 | 2 | Suricata alerts on pfSense | 🔲 | — |
| 07 | 2 | OWASP Top 10 web attack and log evidence | 🔲 | — |
| 08 | 3 | ATT&CK mapping of lab scenarios | 🔲 | — |
| 09 | 3 | Custom Wazuh / Suricata detection rule | 🔲 | — |
| 10 | 3 | Scenario: Pivoting WAN → DMZ → LAN, detection review | 🔲 | — |
| 11 | 3 | Scenario: Kerberoasting, detection review | 🔲 | — |
| 12 | 3 | Python alert-summary script | 🔲 | — |

This list will change as I learn what is useful. Labs are added only when I am ready to document them properly.

---

## Lab Documentation Template

Each lab gets its own file in the matching level folder, using this structure.

```markdown
# Lab XX — <Title>

**Status:** 🔲 Not Started   **Date completed:** —

## Objectives
## Tools Required
## Prerequisites
## Environment Setup
## Steps (with command explanations)
## Expected Results
## Security Observations
## Defensive Recommendations
## Interview Questions

---
## My Lab Notes
- **Date completed:**
- **Commands practised:**
- **Findings:**
- **Screenshots:**
- **Challenges faced:**
- **Lessons learned:**
```

Lab write-ups appear in their folders only after I have written them. Until then, the tracker above is the source of truth.

---

## Repository Structure

**Upstream content (preserved)**

```
├── README.md            ← this file replaces the upstream overview; original kept as README_UPSTREAM.md (planned)
├── LICENSE              ← original MIT license, unchanged
├── ARCHITECTURE.md
├── INVENTORY.md
├── CONTRIBUTING.md
├── automation/          ← Vagrant + Ansible
├── docs/SETUP/  docs/TESTS/
├── CONFIGS/
└── assets/
```

**Planned additions (mine)**

```
├── LEARNING-ROADMAP.md
├── DISCLAIMER.md
├── CHANGES.md
├── 01-Beginner/
├── 02-Intermediate/
├── 03-Advanced/
├── Python-Automation/
└── Screenshots/
```

Planned files do not exist until I create them.

---

## Tools and Technologies

| Category | Tools |
|---|---|
| Virtualisation / automation | VirtualBox or VMware, Vagrant, Ansible, Docker |
| Network security | pfSense, Suricata |
| SIEM | Wazuh |
| Reconnaissance / analysis | Nmap, Wireshark |
| Targets (intentionally vulnerable) | Metasploitable 2/3, OWASP web apps, GOAD-MINILAB |
| Scripting / version control | Python, Git, GitHub |

---

## Screenshots

Screenshots go in `Screenshots/`, grouped by lab. Remove or blur any real IP addresses, hostnames and credentials before committing.

*No screenshots added yet.*

---

## References and Resources

- Upstream project: <https://github.com/0xMR007/Lab4PurpleSec>
- GOAD documentation: <https://orange-cyberdefense.github.io/GOAD/>
- Wazuh documentation: <https://documentation.wazuh.com>
- Suricata documentation: <https://docs.suricata.io>
- MITRE ATT&CK: <https://attack.mitre.org>
- OWASP Top 10: <https://owasp.org/www-project-top-ten/>
- Nmap reference guide: <https://nmap.org/book/man.html>
- Wireshark user guide: <https://www.wireshark.org/docs/>

---

## Disclaimer

This repository is for **educational use in isolated, self-owned lab environments only**. Do not use any technique shown here against systems you do not own or do not have explicit written permission to test. The author accepts no responsibility for misuse. The lab contains intentionally vulnerable software and must never be exposed to production or public networks.

Logos and trademarks mentioned belong to their respective owners.

---

## Contact

**Suyash Ghugul**
GitHub: [Suyash1035](https://github.com/Suyash1035) · LinkedIn: [suyash-ghugul](https://www.linkedin.com/in/suyash-ghugul)

---

*Licensed under the MIT License. See `LICENSE` for the original copyright notice and terms.*
