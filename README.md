# SOC-Portfolio
# Security Operations Center (SOC) Incident Report Portfolio

Prepared by Laurence Todisco  
[LinkedIn: laurence-todisco-82546b36b](https://www.linkedin.com/in/laurence-todisco-82546b36b)

This document showcases a variety of real-world security incident cases resolved by me as a SOC Analyst. Each scenario demonstrates detection, analysis, remediation, and lessons learned. The aim is to display technical proficiency and incident response capabilities to prospective employers and professional connections.

---

## [Incident 1 – Suspicious RDP Login]

**Detection:**  
Alert: Multiple failed RDP login attempts from 192.168.1.56

**Initial Analysis:**  
Targeted server: FileServer01; repeated attempts within 2 minutes; account: admin

**Actions Taken:**  
1. Queried logs for 192.168.1.56 in SIEM  
2. Isolated account from network  
3. Checked threat intel for IP reputation  
4. Reset password and reviewed login history

**Outcome:**  
Blocked IP; account secured; no lateral movement detected

**Lessons Learned / Notes:**  
Monitor for brute-force patterns; consider MFA for admin accounts

---

## [Incident 2 – Phishing Email Detected]

**Detection:**  
Alert: User clicked link in suspicious email flagged by email gateway

**Initial Analysis:**  
Email sender: unknown external; subject: "Invoice Attached"; attachment: .zip

**Actions Taken:**  
1. Quarantined user mailbox  
2. Extracted and analyzed attachment in sandbox  
3. Notified IT for password reset  
4. Blocked sender domain

**Outcome:**  
Attachment contained malware; user account secured; no further compromise

**Lessons Learned / Notes:**  
Reinforce phishing awareness training; monitor similar emails

---

## [Incident 3 – Malware Detected on Endpoint]

**Detection:**  
Alert: Antivirus triggered on workstation WS-22; malware: Trojan.Generic

**Initial Analysis:**  
File path: C:\Users\Public\Downloads\invoice.exe; last executed 3 mins ago

**Actions Taken:**  
1. Isolated WS-22 from network  
2. Collected memory and disk image for analysis  
3. Removed malware using endpoint AV  
4. Checked network logs for lateral movement

**Outcome:**  
Malware contained; no spread detected; system restored

**Lessons Learned / Notes:**  
Review download policies; verify AV signatures are updated

---

## [Incident 4 – Suspicious PowerShell Activity]

**Detection:**  
Alert: Unusual PowerShell script execution on Server01

**Initial Analysis:**  
Script attempted to connect to external IP 45.77.12.19; obfuscated commands detected

**Actions Taken:**  
1. Stopped PowerShell process  
2. Captured script for analysis  
3. Checked for persistence mechanisms  
4. Blocked outbound IP

**Outcome:**  
Threat contained; no persistence found; patching scheduled

**Lessons Learned / Notes:**  
Monitor PowerShell logs; implement constrained language mode

---

## [Incident 5 – Privilege Escalation Attempt]

**Detection:**  
Alert: User attempted to add admin privileges without approval

**Initial Analysis:**  
Account: johndoe; Target: AdminGroup01; time: 02:34 AM

**Actions Taken:**  
1. Reviewed AD logs for account activity  
2. Disabled suspicious account temporarily  
3. Notified IT security team  
4. Initiated password reset

**Outcome:**  
Attempt blocked; account secured; no impact on production

**Lessons Learned / Notes:**  
Review privilege escalation controls; alert thresholds effective

---

## [Incident 6 – Unauthorized USB Device]

**Detection:**  
Alert: Endpoint blocked unknown USB device insertion

**Initial Analysis:**  
Device ID: USB\VID_1234; User: jane.doe; Endpoint: WS-18

**Actions Taken:**  
1. Investigated device origin  
2. Blocked USB access via policy  
3. Verified no malware installed  
4. Educated user on policy

**Outcome:**  
Device blocked successfully; no malware detected

**Lessons Learned / Notes:**  
Enforce removable device policy; maintain awareness campaigns

---

## [Incident 7 – Suspicious Outbound Traffic]

**Detection:**  
Alert: High-volume outbound traffic to foreign IP 203.0.113.45

**Initial Analysis:**  
Source: ServerDB02; Protocol: HTTPS; Volume: 1GB in 10 minutes

**Actions Taken:**  
1. Isolated server network access  
2. Captured network traffic for analysis  
3. Cross-checked firewall logs  
4. Blocked external IP

**Outcome:**  
Server attempted data exfiltration; contained; no data lost

**Lessons Learned / Notes:**  
Monitor for abnormal outbound traffic; review firewall rules

---

## [Incident 8 – Unauthorized Software Installation]

**Detection:**  
Alert: Endpoint installed unauthorized software: CryptoMiner.exe

**Initial Analysis:**  
Endpoint: WS-33; User: mark.smith; Installation path: C:\Program Files\

**Actions Taken:**  
1. Removed software  
2. Scanned endpoint for related malware  
3. Reviewed installation logs  
4. Applied policy to prevent future installs

**Outcome:**  
Installation blocked; no persistence detected; endpoint secure

**Lessons Learned / Notes:**  
Enforce software whitelisting; alert on policy violations

---

## [Incident 9 – Suspicious Login From New Location]

**Detection:**  
Alert: User logged in from country different than usual patterns

**Initial Analysis:**  
User: alice.jones; Location: Russia; Time: 03:22 AM; MFA not triggered

**Actions Taken:**  
1. Temporarily blocked account  
2. Verified user identity via email/call  
3. Reviewed recent login attempts  
4. Reset password and enabled MFA

**Outcome:**  
No compromise detected; account secured

**Lessons Learned / Notes:**  
Strengthen geolocation-based alerts; enforce MFA on all accounts

---

## [Incident 10 – Denial of Service Attempt]

**Detection:**  
Alert: High rate of requests to web server WS-Web01

**Initial Analysis:**  
IP range: 198.51.100.0/24; Traffic spike: 5000 requests/min

**Actions Taken:**  
1. Implemented rate-limiting rules  
2. Added offending IPs to blocklist  
3. Monitored traffic patterns  
4. Coordinated with network team

**Outcome:**  
Attack mitigated; website remained operational

**Lessons Learned / Notes:**  
Review DoS mitigation strategy; ensure alert thresholds are tuned
