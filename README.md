<div align="center">
  <img src="https://raw.githubusercontent.com/trilochan-prabakar/trilochan-prabakar/main/assets/hero.svg" width="100%" alt="Trilochan Prabakar — software engineering, security engineering, digital forensics and incident response" />

  <h2>Building practical tools. Understanding how systems fail.</h2>
  <p>B.Tech Cybersecurity student at <strong>Amrita Vishwa Vidyapeetham</strong><br/>Focused on Python development, backend systems, security engineering and digital forensics.</p>
  <a href="https://trilochan-prabakar.github.io/trilochan-prabakar/"><img src="https://img.shields.io/badge/PORTFOLIO-Explore-55D9E8?style=for-the-badge&logo=googlechrome&logoColor=07131C" alt="Portfolio website" /></a>
  <a href="https://www.linkedin.com/in/trilochan-prabakar-baa17a408/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
</div>

---

## About

I'm a cybersecurity student who enjoys understanding what happens beneath the surface of software and systems: how services make authorization decisions, how files and events can reveal suspicious activity, and how digital evidence can be preserved and interpreted.

I learn by building, testing and documenting practical tools. I care about the engineering behind a result—clear requirements, reproducible experiments, meaningful automated tests and honest validation boundaries.

**Areas I’m focused on**
- Python development and backend systems
- Security engineering and defensive tooling
- Linux and operating-system security
- Digital forensics and memory forensics
- Network security and incident response

## Featured projects

### REMNANT — V4.0.0
**PRISM-Cache: Automated Phase-Aware Testing of Principal Isolation in HTTP Request Coalescing**

<a href="https://github.com/trilochan-prabakar/REMNANT"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-REMNANT-0E7490?style=flat-square&logo=github&logoColor=white" alt="View REMNANT repository" /></a>
<a href="https://github.com/trilochan-prabakar/REMNANT/releases/tag/v4.0.0"><img src="https://img.shields.io/badge/RELEASE-V4.0.0-15803D?style=flat-square&logo=github&logoColor=white" alt="REMNANT V4.0.0 release" /></a>
<a href="https://github.com/trilochan-prabakar/REMNANT/actions/runs/47879720728"><img src="https://img.shields.io/badge/V4_CI-9%2F9_PASSING-0E7490?style=flat-square&logo=githubactions&logoColor=white" alt="REMNANT V4 CI" /></a>

REMNANT is a research and testing framework for evaluating authorization boundaries in HTTP caching and request coalescing. **V4 introduces PRISM-Cache**, a black-box methodology for testing principal isolation across asynchronous request-coalescing and shared-cache reuse paths.

**Small, defensible contribution:** integrating automated discovery of response-affecting identity dimensions with controlled coalescing-phase execution, authentication-state modelling and per-recipient principal-isolation verification. The claim is limited to this integrated methodology and its implementation—not novelty of each individual technique, universal vulnerability discovery, or universal proxy safety.

**What I built**
- Automated response-identity discovery and differential pairwise isolation probes.
- Deterministic phase-aware leader/follower cohort scheduling.
- Controlled authentication-state modelling and per-recipient outcome evaluation.
- Explicit `SAFE`, `UNSAFE` and `INCONCLUSIVE` classifications, preserving uncertainty when evidence is insufficient.
- Body-free transactional SQLite evidence with separate tamper-evident event and decision hash chains.
- Proxy adapters and evaluation workflows for Squid 7.8, Skipper 0.28.36/0.28.37 and Trickster 2.2.0.
- V4 CLI, synthetic evaluation, public demonstration, research manuscript, documentation and clean-checkout reproduction.

**Validation:** final V4 CI passed all 9 jobs; Nginx and Varnish workflows passed. The cumulative synthetic A–E evaluation validated 150/150 records. The real-proxy matrix recorded five trials per target: Squid 7.8 (5/5 SAFE), Skipper 0.28.36 (5/5 INCONCLUSIVE), Skipper 0.28.37 (5/5 SAFE), and Trickster 2.2.0 (5/5 SAFE). Diagnostic and loopback results, including inconclusive outcomes, are documented in the repository.

<sub>V4.0.0 published December 7, 2026. Python · HTTPX · SQLite · pytest · proxy-specific adapters. MIT License.</sub>

> Scope: the real-proxy evaluation is exploratory, not exhaustive. Independent second-operator reproduction and external security/scholarly reviews remain future work. Results do not establish universal proxy safety or vulnerability. See the [V4 release](https://github.com/trilochan-prabakar/REMNANT/releases/tag/v4.0.0), [research manuscript](https://github.com/trilochan-prabakar/REMNANT/blob/main/docs/v4-research-paper.md), and [final closeout decision](https://github.com/trilochan-prabakar/REMNANT/blob/main/docs/v4-final-closeout-decision.md).

---

### FORACE — V3.0.0
**Explainable file-integrity monitoring and evidence history for a controlled Linux-like lab**

<a href="https://github.com/trilochan-prabakar/FORACE"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-FORACE-0E7490?style=flat-square&logo=github&logoColor=white" alt="View FORACE repository" /></a>
<a href="https://github.com/trilochan-prabakar/FORACE/blob/main/docs/v3-investigations.md"><img src="https://img.shields.io/badge/VERSION-V3.0.0-164E63?style=flat-square&logo=github&logoColor=white" alt="FORACE V3.0.0 implementation" /></a>
<a href="https://github.com/trilochan-prabakar/FORACE/actions"><img src="https://img.shields.io/badge/CI-PASSING-0E7490?style=flat-square&logo=githubactions&logoColor=white" alt="FORACE GitHub Actions" /></a>

FORACE monitors a synthetic Linux-like lab, explains supported security-relevant file and metadata changes through explicit R01–R12 rules, and records findings in a tamper-evident audit history. V3 adds an evidence-centric investigation layer over the V2 observation ledger: cases group scans, findings and analyst notes; cross-scan comparisons and timelines preserve observation gaps; and verified JSON, HTML and CSV exports include a manifest and detached SHA-256 digest.

<div align="center"><img src="https://raw.githubusercontent.com/trilochan-prabakar/trilochan-prabakar/main/assets/forace-architecture.svg" width="100%" alt="FORACE architecture showing the synthetic lab, scanner, detection engine, SQLite findings, authenticated baseline and audit chain" /></div>

**What I built**
- SHA-256 file observations and HMAC-SHA256 authenticated baselines.
- Rule-based semantic checks R01–R12 with severity levels and MITRE ATT&CK references.
- Watchdog filesystem events backed by periodic full reconciliation.
- SQLite findings linked to originating scans through `scan_id`, with atomic scan/finding/audit persistence.
- Per-file observation history, explicit completed / completed-with-errors / failed scan states, and audit-linked manifest verification.
- Investigation cases, append-only analyst notes, scan/finding associations, cross-scan comparisons and evidence timelines.
- CLI workflows for case management, timeline reconstruction, verification and JSON / HTML / CSV evidence exports.
- A Streamlit Investigations workspace with explicit case-management writes; other data-inspection views remain read-only.
- Isolated synthetic attack and benign evaluations, with reproducible reports.

**Evaluation on the 30-scenario synthetic corpus:** smart mode detected 20/20 simulated attack scenarios with alerts on 0/10 benign scenarios. Hash-only comparison detected 18/20 attack scenarios and alerted on 9/10 benign scenarios. These are controlled corpus results, not real-world detection rates.

<sub>FORACE V3.0.0 published December 2, 2026. The tagged release includes the V3 investigation workflow, dashboard corrections, documentation clarifications and final README corrections. Latest main CI: [workflow run #108](https://github.com/trilochan-prabakar/FORACE/actions/runs/46908539434) passed all four Ubuntu 22.04/24.04 × Python 3.11/3.12 jobs, including dependency checks, compilation, the full pytest suite, and the localhost dashboard health smoke test. Python · Watchdog · PyYAML · SQLite · Streamlit · pandas · pytest. MIT License.</sub>

> Scope: a local, single-user teaching and evaluation tool for a synthetic lab—not enterprise endpoint protection. File observations are point-in-time and cannot reconstruct transient changes between scans; the detached export digest is not a digital signature or external trust anchor; the local audit chain is tamper-evident, not immutable against an attacker able to rewrite the database.

---

### VERITY — V3.0.0
**Forensically conservative timestamp normalization and evidence-backed temporal consistency auditing**

<a href="https://github.com/trilochan-prabakar/VERITY"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-VERITY-0E7490?style=flat-square&logo=github&logoColor=white" alt="View VERITY repository" /></a>
<a href="https://github.com/trilochan-prabakar/VERITY/releases/tag/v3.0.0"><img src="https://img.shields.io/badge/RELEASE-V3.0.0-164E63?style=flat-square&logo=github&logoColor=white" alt="VERITY V3.0.0 release" /></a>
<a href="https://github.com/trilochan-prabakar/VERITY/actions"><img src="https://img.shields.io/badge/CI-PASSING-0E7490?style=flat-square&logo=githubactions&logoColor=white" alt="VERITY GitHub Actions" /></a>

VERITY is a Python library and CLI for conservative forensic timestamp normalization. It decodes explicitly declared timestamp formats, maps source timestamps to closed intervals on a signed 64-bit POSIX UTC nanosecond timeline, and compares intervals without forcing uncertain events into a total order. V3 adds a separate audit workflow for checking evidence-referenced and source-sequence-derived ordering constraints against those timestamp intervals.

**What I built**
- Timestamp decoders for APFS, NTFS FILETIME, exFAT, Discord Snowflake, explicitly unit-labelled Unix epochs, and offset-aware RFC 3339 / ISO 8601 timestamps.
- Closed-interval normalization with explicit resolution handling, target-domain validation, and no endpoint clamping.
- CSV, JSON and JSONL batch processing, source-column mapping, comparison filters, independently selected output formats, and staged output writes.
- A V3 JSON case-audit workflow that preserves original event records and raw timestamp values.
- Ordering constraints supplied by an analyst with evidence references, plus adjacent constraints derived only from explicitly declared, unique per-source sequence values.
- Five conservative timestamp assessments: supported, contradicted, overlapping, unresolved, and unaligned clock domains.
- Directed constraint-graph cycle detection, a cycle witness, and deterministic topological layers when the graph is acyclic.
- A CLI audit command and machine-readable JSON reports with explanations and summary counts.

<sub>V3.0.0 published December 1, 2026. GitHub Actions passed on Python 3.10–3.13, including tests with coverage, wheel and source-distribution builds, and CLI audit smoke tests. Python · dfDateTime · pytest. MIT License.</sub>

> Scope: VERITY audits structured event records and supplied ordering constraints; it does not acquire or parse disk images, raw event logs, or application databases. A timestamp contradiction or graph cycle is an inconsistency indicator—not proof of tampering. VERITY does not prove evidence authenticity, completeness, or admissibility, and makes no academic novelty claim for partial-order timelines or temporal consistency analysis.
---

### Dynamic QoS-Aware SDN
**Controller-driven path selection and failover in a Mininet diamond topology**

<a href="https://github.com/trilochan-prabakar/dynamic-qos-aware-sdn"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-Dynamic_QoS_Aware_SDN-0E7490?style=flat-square&logo=github&logoColor=white" alt="View Dynamic QoS-Aware SDN repository" /></a>

A Computer Networks group assignment that I helped refine through controller hardening, regression tests and Mininet runtime validation. The Ryu controller uses OpenFlow 1.3, port-statistics-based utilization estimates and a strict reroute threshold to respond to congestion and link failure. Original group-project attribution is retained in the repository.

<sub>Validation: 31 automated tests passed; congestion rerouting, link failover/recovery and end-to-end connectivity were exercised in the documented virtual lab. Configured delay/loss/jitter profiles are not live measurements.</sub>

### EWB Cybersecurity Mini Project — Security Assessment
**Controlled security assessment of Metasploitable 2 in an isolated VirtualBox lab**

<a href="https://github.com/trilochan-prabakar/EWB-Cybersecurity-Mini-Project"><img src="https://img.shields.io/badge/VIEW_REPOSITORY-EWB_Cybersecurity_Assessment-0E7490?style=flat-square&logo=github&logoColor=white" alt="View EWB Cybersecurity Mini Project repository" /></a>

A hands-on security assessment of my own deliberately vulnerable Metasploitable 2 virtual machine, conducted from Kali Linux inside an isolated host-only network. The project covers reconnaissance, host and port discovery, service enumeration, selected vulnerability checks, web assessment, risk evaluation and remediation recommendations.

**What I did**
- Performed host discovery, TCP port scanning and service/version identification with Nmap.
- Assessed exposed FTP, SMB, Telnet and legacy web services.
- Verified the reported vsftpd 2.3.4 backdoor condition (CVE-2011-2523) in the controlled lab.
- Used web assessment tools including WhatWeb and Nikto.
- Documented findings with severity, supporting evidence, limitations and remediation guidance.
- Packaged the final report, S1–S6 evidence screenshots and 22 text-based scan outputs into a reproducible submission archive.

**Key observations:** the assessment documented the vsftpd backdoor condition, anonymous FTP access, SMB guest access with message signing disabled, plaintext Telnet exposure and legacy web-server concerns. Unverified observations are explicitly treated as provisional rather than confirmed vulnerabilities.

<sub>Kali Linux · Metasploitable 2 · VirtualBox · Nmap · Nikto · WhatWeb. All active testing was confined to my own VM in an isolated host-only lab.</sub>

---

## Technical toolkit

<div align="center"><img src="https://skillicons.dev/icons?i=python,c,bash,linux,windows,git,github,vscode&theme=dark" alt="Python, C, Bash, Linux, Windows, Git, GitHub and VS Code" /></div>

| Area | Technologies and concepts |
|:--|:--|
| **Programming** | Python · C · Bash |
| **Backend & testing** | FastAPI · HTTPX · pytest · REST APIs |
| **Data & infrastructure** | Redis · SQLite · Docker |
| **Systems** | Linux · Windows · WSL2 |
| **Networking** | TCP/IP · Wireshark · Cisco Packet Tracer · Mininet · OpenFlow |
| **Security** | Authorization testing · Integrity monitoring · Digital forensics · Incident response |
| **Developer tools** | Git · GitHub · VS Code |

## What I’m learning now
- Strengthening Python, software engineering and backend development fundamentals.
- Deepening Linux, operating-system and networking knowledge.
- Exploring memory forensics and incident-response workflows.
- Building focused projects and documenting the engineering behind them.

## GitHub activity

A snapshot of my public GitHub activity and most-used languages. These cards are generated dynamically and may take a moment to load.

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=trilochan-prabakar&show_icons=true&hide_border=true&theme=transparent" alt="GitHub statistics for trilochan-prabakar" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=trilochan-prabakar&layout=compact&hide_border=true&theme=transparent" alt="Most-used programming languages on GitHub" />
</div>

## Find me

<div align="center">
  <a href="https://github.com/trilochan-prabakar?tab=repositories"><img src="https://img.shields.io/badge/EXPLORE-My%20Repositories-0E7490?style=for-the-badge&logo=github&logoColor=white" alt="Explore my repositories" /></a>
  <a href="https://trilochan-prabakar.github.io/trilochan-prabakar/"><img src="https://img.shields.io/badge/VISIT-Portfolio-164E63?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Visit portfolio website" /></a>
  <a href="https://www.linkedin.com/in/trilochan-prabakar-baa17a408/"><img src="https://img.shields.io/badge/CONNECT-LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="Connect on LinkedIn" /></a>
</div>

---

<div align="center"><strong>Interested in practical cybersecurity, thoughtful engineering and learning by building.</strong></div>
