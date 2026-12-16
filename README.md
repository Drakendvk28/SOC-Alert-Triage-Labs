# SOC Alert Triage & Incident Investigation Labs

Hands-on Security Operations Center (SOC) alert investigations completed on LetsDefend, covering endpoint privilege escalation, phishing analysis, and critical web application exploitation.

---

## Alert 1: SOC335 - CVE-2024-49138 Exploitation Detected (Endpoint / Malware)
* **What Happened:** On the computer named `Victor` (`172.16.17.207`), PowerShell downloaded a zip file (`service-installer.zip`), unpacked it, and ran a fake system file named `svohost.exe` to gain extra computer permissions.
* **What I Checked:** Inspected the file hash, process execution history, and the download URL using Threat Intel and Log Management.
* **Result:** **True Positive** (Real Attack — `svohost.exe` was flagged as malicious by 30 security vendors, and the device allowed it to run).
* **Action Taken:** Recorded the malicious download link as an artifact and documented the full attack timeline for escalation.
* **Proof:** ![Alert 1 Screenshot](alert1.jpeg)

---

## Alert 2: SOC338 - Lumma Stealer - DLL Side-Loading via Click Fix Phishing (Phishing)
* **What Happened:** A user (`dylan@letsdefend.io`) received a fake email from `update@windows-update.site` with the subject *"Upgrade your system to Windows 11 Pro for FREE"* containing a malicious link (`https://windows-update[.]site/`).
* **What I Checked:** Examined the sender email, SMTP IP (`132.232.40.201`), email delivery logs, and scanned the URL using VirusTotal, AbuseIPDB, and Threat Intel.
* **Result:** **True Positive** (Real Attack — 11 security engines confirmed the website spreads Lumma Stealer malware using a fake "Click Fix" prompt, and the email had already reached the user's inbox).
* **Action Taken:** Deleted the phishing email from the user's inbox, blocked the malicious sender and domain, and escalated the alert for endpoint checks.
* **Proof:** ![Alert 2 Screenshot](alert2.jpeg)

---

## Alert 3: SOC342 - CVE-2025-53770 SharePoint ToolShell Auth Bypass & RCE (Web Attack)
* **What Happened:** Attackers targeted an on-premises server (`SharePoint01`) using a critical zero-day exploit (`CVE-2025-53770` / ToolShell) with a spoofed referer (`/_layouts/SignOut.aspx`) to bypass login checks and run unauthorized commands.
* **What I Checked:** Analyzed web server access logs, suspicious POST requests, MITRE ATT&CK indicators (`T1190`, `T1078`, `T1059.003`), and post-exploitation endpoint activity.
* **Result:** **True Positive** (Real Attack — Confirmed active exploitation attempt against the SharePoint server).
* **Action Taken:** Isolated the affected server (`SharePoint01`) for emergency patching, rotated machine keys, and documented the incident for Tier-2 escalation.
* **Proof:** ![Alert 3 Screenshot](alert3.jpeg)
