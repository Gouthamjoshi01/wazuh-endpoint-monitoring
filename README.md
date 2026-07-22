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
