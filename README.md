# cti-sigma-detection# CTI & Sigma Detection Rules

Open-source **Sigma detection rules** and **malware triage reports** derived from live sandbox detonation and open-source Cyber Threat Intelligence (CTI) workflows.

## Focus Areas
- **Malware Triage & Behavioral Analysis:** Windows & Linux malware families (AsyncRAT, Remcos RAT, RedLine, MetaStealer, AgentTesla, Mirai) analyzed via ANY.RUN.
- **Detection Engineering:** Translating process creation trees, persistence mechanisms, and C2 patterns into SIEM-agnostic Sigma rules mapped to **MITRE ATT&CK**.
- **Open-Source CTI:** Active contributor on **abuse.ch** ([ThreatFox & URLhaus](https://community.abuse.ch/user/Ali0)).

## Repository Structure
- `rules/windows/` — Sigma detection rules (`.yml`) for Windows process creation, registry persistence, and suspicious PowerShell/LOLBins execution.
- `rules/linux/` — Sigma detection rules (`.yml`) targeting IoT/Linux botnets and persistence behaviors.
- `reports/` — Concise incident and malware triage summaries (IoCs, behavioral breakdown, and remediation notes).

## Author
**Ali Ahmed** — Cybersecurity Undergraduate (Cairo University) | SOC & CTI Analyst  
[LinkedIn](https://www.linkedin.com/in/ali-ahmed-1672782b3) • [abuse.ch Profile](https://community.abuse.ch/user/Ali0)