# 🛡️ Endpoint Security Monitoring via Wazuh Agent and Manager Integration

`License: MIT` `Status: Active` `Wazuh: 4.14.6`

## 📑 Table of Contents
- [Project Overview](#project-overview)
- [Environment Architecture](#environment-architecture)
- [Prerequisites](#prerequisites)
- [Technologies & Tools](#technologies--tools)
- [Step-by-Step Implementation Guide](#step-by-step-implementation-guide)
- [Key Findings & Results](#key-findings--results)
- [Pentester Perspective](#pentester-perspective)
- [Security Monitoring Capabilities](#security-monitoring-capabilities)
- [Lessons Learned & Challenges](#lessons-learned--challenges)
- [References & Resources](#references--resources)
- [Author & Contact](#author--contact)

---

## 🚀 Project Overview

This project demonstrates deployment and configuration of **Wazuh**, an open-source SIEM platform, for real-time endpoint security monitoring. The implementation covers manager-agent integration, live threat detection, and log analysis — validated end-to-end using a real simulated attack.

**Key Objectives:**
- ✅ Deploy a Wazuh Manager and connect a remote endpoint via Wazuh Agent
- ✅ Enable real-time log collection and centralized monitoring
- ✅ Simulate a real-world SSH brute-force attack to validate detection
- ✅ Analyze alerts and map them to MITRE ATT&CK techniques
- ✅ Evaluate the attack from an offensive (pentester) perspective

---

## 🏗️ Environment Architecture

| Component | Details |
|---|---|
| SIEM Server | Wazuh v4.14.6 (Amazon Linux 2003 OVA) on Oracle VirtualBox |
| Monitored Endpoint | Kali GNU/Linux 2026.2 with Wazuh Agent v4.14.6 |
| Attack/Testing Machine | Kali Linux (same host used for both agent + attack simulation) |
| Virtualization Platform | Oracle VirtualBox 6.1+ |

**Network Layout:**
- Wazuh Manager: `192.168.1.3`
- Kali Agent (monitored endpoint): `192.168.1.10`

---

## 📦 Prerequisites

**System Requirements**
- Oracle VirtualBox: Version 6.1 or higher
- Host Machine RAM: Minimum 8GB (16GB+ recommended)
- Disk Space: 50GB free minimum
- Network: Internet connectivity for downloads and agent communication
- Permissions: Administrator/root access on host machine

**Required Downloads**
1. Wazuh OVA Image — [Official Wazuh Documentation](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)
2. Oracle VirtualBox
3. Kali Linux ISO/VM

---

## 🛠️ Technologies & Tools

| Technology | Version | Purpose |
|---|---|---|
| Wazuh | 4.14.6 | Open-source SIEM & threat detection |
| Wazuh Agent | 4.14.6 | Endpoint monitoring and log collection |
| Kali Linux | 2026.2 | Monitored endpoint + attack simulation |
| Oracle VirtualBox | 6.1+ | Virtualization and VM management |
| Amazon Linux | 2003 | Wazuh server base OS |
| Hydra | 9.7 | SSH brute-force attack simulation |

---

## 📝 Step-by-Step Implementation Guide

### Phase 1: Wazuh Manager Deployment

**Step 1.1 — Download Wazuh OVA**
Downloaded the official Wazuh v4.14.6 OVA image from the Wazuh documentation.

![Wazuh OVA download page](01.png)

**Step 1.2 — Import into VirtualBox**
Imported the OVA into Oracle VirtualBox.

![Importing OVA in VirtualBox](02.png)

**Step 1.3 — Boot and verify network**
Booted the Wazuh Manager VM and confirmed its network interface and IP assignment (192.168.1.3) via `ip add`.

![Wazuh Manager running](03.png)

---

### Phase 2: Agent Deployment

**Step 2.1 — Access Wazuh dashboard**
Logged into the Wazuh web dashboard as admin.

![Wazuh login](04.png)

**Step 2.2 — Generate agent deployment commands**
Used the "Deploy new agent" wizard to select the Linux DEB package and generate the install command pointed at the manager's IP.

![Deploy new agent wizard](05.png)
![Generated install commands](06.png)

**Step 2.3 — Install and start the agent**
Ran the generated commands on the Kali endpoint to download, install, and start the Wazuh agent.

![Agent install on Kali](08.png)

**Step 2.4 — Confirm agent registration**
Verified the Kali agent appeared as Active in the Endpoints dashboard.

![Agent active confirmation](07.png)

---

### Phase 3: Attack Simulation & Detection

**Step 3.1 — Simulate SSH brute-force attack**
From the Kali VM, launched a Hydra brute-force attack against the monitored endpoint over SSH using the Metasploit unix_passwords wordlist.

```bash
hydra -l wazuh-user -P /usr/share/wordlists/metasploit/unix_passwords.txt ssh://192.168.1.3
```

![Hydra brute-force attack](09.png)

**Step 3.2 — Review detections in Threat Hunting dashboard**
Wazuh captured the attack in real time: **2,877 total alerts**, 2,199 authentication failures, 13 authentication successes. The Top 10 MITRE ATT&CK panel showed Password Guessing, SSH, Brute Force, and Valid Accounts as the leading techniques detected.

![Threat Hunting dashboard](10.png)

**Step 3.3 — Drill into individual alerts**
Inspected raw event logs, showing specific Wazuh rule triggers as the attack escalated:
- Rule 5710 (level 5) — *sshd: Attempt to login using a non-existent user*
- Rule 5758 (level 8) — *Maximum authentication attempts exceeded*
- Rule 2502 (level 10) — *syslog: User missed the password more than one time*
- Rule 533 (level 7) — *Listened ports status changed*

![Event-level rule detections](11.png)

---

## 🎯 Key Findings & Results

Simulated a real SSH brute-force attack using Hydra against a Wazuh-monitored Kali endpoint to validate detection capability end-to-end.

- **Attack:** Hydra dictionary attack against SSH (port 22) using the Metasploit Unix password wordlist
- **Detection:** Wazuh flagged the activity in real time, generating 2,877 total alerts within the monitoring window
- **Alert breakdown:** 2,199 authentication failures vs. 13 successes — a ratio consistent with brute-force behavior, clearly distinguishable from legitimate login patterns
- **MITRE ATT&CK mapping:** Alerts correlated to techniques including Brute Force, Password Guessing, SSH, and Valid Accounts, visible directly in the "Top 10 MITRE ATT&CKs" dashboard panel
- **Rule-level detail:** Specific Wazuh rules fired as the attack escalated — from individual failed login attempts (rule 5710, level 5) to "Maximum authentication attempts exceeded" (rule 5758, level 8)

This demonstrates not just deployment of a SIEM, but validation that it correctly detects and classifies a real attack technique — the core function of a SOC monitoring pipeline.

---

## 🎭 Pentester Perspective

Beyond validating detection, it's worth analyzing this exercise from the attacker's side — understanding *why* the attack behaved the way it did helps sharpen both offensive and defensive skills.

### Attack Methodology
- **Reconnaissance:** Target identified as running SSH (port 22) on 192.168.1.3
- **Tool choice:** Hydra was selected for its speed and wordlist flexibility over slower manual attempts
- **Wordlist:** Used Metasploit's `unix_passwords.txt` — a realistic choice since it reflects commonly reused/weak credentials rather than a purely brute-force keyspace
- **Rate:** ~205 tries/minute across 16 parallel tasks — a moderate, "noisy" attack profile rather than a slow/stealthy one

### What Gave the Attack Away
This simulation intentionally prioritized speed over stealth, which is exactly why detection was so fast and total. In a real engagement, this attack would likely be caught early by any monitoring solution because:
- **Volume:** 2,199 failed logins in a short window is a massive statistical outlier compared to normal user behavior
- **Pattern:** Repeated attempts against a single username (`wazuh-user`) from one source IP is a classic brute-force signature, not organic traffic
- **No jitter/delay:** Real-world evasive brute-forcing would throttle attempts, randomize timing, or rotate source IPs/usernames to blend into normal auth-failure noise

### How a Real Attacker Would Adapt (Evasion Considerations)
- Reduce request rate significantly (e.g., 1 attempt per few minutes) to stay under alerting thresholds
- Rotate source IPs via a botnet or proxy chain to avoid single-source correlation
- Target multiple usernames at low volume each (password spraying) rather than one user at high volume
- Avoid default/common wordlists that defenders' rule sets are specifically tuned to catch

### Defensive Takeaway
This exercise reinforces a core SOC principle: **fast, loud attacks are the easiest to catch — the real test of a detection stack is whether it also catches the slow, quiet ones.** A natural next step for this project is simulating a low-and-slow password-spraying attack to check whether the current Wazuh ruleset still catches it, or whether custom rules/tuning are needed.

---

## 🔍 Security Monitoring Capabilities

- Real-time alerting on SSH authentication failures and brute-force patterns
- MITRE ATT&CK mapping for detected techniques (Brute Force, Password Guessing, Valid Accounts)
- Centralized dashboard views: total alert volume, authentication success/failure ratios, alert-level evolution over time
- Per-agent breakdown of alert activity (Top 5 agents, alert evolution by agent)

---

## ⚠️ Lessons Learned & Challenges

| Challenge | Solution |
|---|---|
| High False Positive Rate | Tune rules based on environment; whitelist known-good IPs |
| Agent Registration Failures | Verify firewall rules; check network connectivity |
| Slow Dashboard Performance | Optimize Elasticsearch indices; archive old logs |
| Missing Logs | Ensure agent service is running; check log file paths |
| SSL Certificate Warnings | Use valid certificate or add exception in browser |

---

## 📚 References & Resources

- [Wazuh Official Documentation](https://documentation.wazuh.com)
- [Hydra — THC-Hydra GitHub](https://github.com/vanhauser-thc/thc-hydra)
- [MITRE ATT&CK Framework](https://attack.mitre.org)

---

## 👤 Author & Contact

**Goutham Joshi**
- LinkedIn: [goutham-joshii](https://www.linkedin.com/in/goutham-joshii)
