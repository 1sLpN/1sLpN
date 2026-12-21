<h1 align="center">1sLpN</h1>

<p align="center">
  <b>Sysadmin turned security specialist.</b><br>
  I break things in the lab, catch them in the logs, and automate the boring parts in between.
</p>

<p align="center">
  <img alt="Detection engineering" src="https://img.shields.io/badge/detection-engineering-57b8ff?style=flat-square&labelColor=0a0e16">
  <img alt="Active Directory" src="https://img.shields.io/badge/Active%20Directory-attack%20%26%20defense-56e0bf?style=flat-square&labelColor=0a0e16">
  <img alt="Pentesting" src="https://img.shields.io/badge/pentesting-authorized-ff8a96?style=flat-square&labelColor=0a0e16">
  <img alt="Tooling" src="https://img.shields.io/badge/tooling-Python%20%C2%B7%20Bash-ffd24a?style=flat-square&labelColor=0a0e16">
</p>

---

### 🛡️ Blue: detection & SIEM

- **SIEM engineering** – log pipelines for EDR, mail gateway, firewall, identity and domain controllers, with alerting, dashboards and noise tagging
- **AD detections** – DCSync, NTDS dumping via shadow copies, WinRM abuse, certificate services (ADCS) abuse
- **Deception** – canary objects and honeytokens in AD, honeypots feeding the SIEM
- **Purple teaming** – run the technique, check the events, close the gap, write the rule, validate it

### ⚔️ Red: authorized testing & labs

- internal web application and network pentests
- Active Directory attack paths – Kerberos, NTLM relay, ADCS ESC1–ESC16
- Hack The Box regular

### 🧰 Tools I build

| Project | What it does |
|---|---|
| 🌙 **[n8watch-web](https://github.com/1sLpN/n8watch-web)** | Read-only internal network audit with a web console: scheduled scans, 51 findings across relay/MitM, cleartext, attack surface and AD, trend and exposure score, SIEM-ready JSON. No exploits, no brute force, no coercion. AGPL-3.0. |
| 🕸️ **scavve (not released yet)** | Read-only AD enumeration and attack-path mapping: Bash collector + Python analyzer, report and dashboard with console, graph (BloodHound) and report views. |

### 🏗️ Also

- **Identity & cloud** – Entra ID, Conditional Access, SAML/OIDC single sign-on for SaaS, M365 tenants hardened from day one
- **Risk & governance** – security reviews for new software, risk registers, security concepts and policies that management actually reads
- **Advisory** – helping a small startup build its IT securely from scratch

### 🛠️ Stack

```
offense   nmap · NetExec · Certipy · Impacket · BloodHound · nuclei · Burp
defense   SIEM / OpenSearch · Sysmon · Windows audit policy · EDR telemetry
identity  Active Directory · Entra ID · ADCS · Conditional Access
code      Python · Bash · FastAPI · SQLite · HTML/CSS
lab       Kali · Debian · WSL · Docker · Hack The Box
```

---

<p align="center"><sub>Found a security issue in one of my projects? Please report it privately via the repository's <b>Security</b> tab – not as a public issue.</sub></p>
