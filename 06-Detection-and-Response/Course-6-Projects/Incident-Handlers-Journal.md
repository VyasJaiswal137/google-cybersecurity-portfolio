# Incident Handler's Journal

A running log documenting simulated security incidents, detection exercises, and tool-based investigations completed during Course 6 (*Sound the Alarm: Detection and Response*) of the Google Cybersecurity Professional Certificate.

## Table of Contents

- [Entry 1: Healthcare Clinic Ransomware Attack](#entry-1-healthcare-clinic-ransomware-attack)

---

## Entry 1: Healthcare Clinic Ransomware Attack

| Field | Details |
| :--- | :--- |
| **Date** | December 28, 2026 |
| **Entry** | 1 |
| **Description** | Initial incident documentation for a phishing-initiated ransomware attack that encrypted files and halted operations at a small U.S. primary-care healthcare clinic. |
| **Tool(s) Used** | None (initial incident triage and documentation exercise) |

### The 5 W's

| Question | Findings |
| :--- | :--- |
| **Who caused the incident?** | An organized group of unethical hackers known for targeting organizations in the healthcare and transportation sectors carried out the attack. |
| **What happened?** | The attackers deployed ransomware across the network, encrypting employee workstations and critical files such as patient medical records. A ransom note appeared on affected computers demanding a large payment for the decryption key, forcing the clinic to shut down its systems and contact outside organizations for technical assistance. |
| **When did the incident occur?** | The incident occurred on a Tuesday morning at approximately 9:00 a.m., when multiple employees reported being locked out of their files and software. |
| **Where did the incident happen?** | The attack affected the internal network and employee computers of a small U.S. healthcare clinic specializing in primary-care services. |
| **Why did the incident happen?** | Attackers gained initial access by sending targeted phishing emails with a malicious attachment to several employees. Once an employee downloaded the attachment, malware was installed on the machine, giving the attackers a foothold to deploy ransomware across the clinic's systems. |

### Additional Notes

- **Recovery & Backups:** Does the clinic maintain clean, offline backups that would allow them to restore patient records and resume operations without considering the ransom demand?
- **Data Exfiltration & Compliance:** Beyond encrypting files, did the attackers exfiltrate sensitive patient data beforehand? Because this is a U.S. healthcare clinic, any unauthorized exposure of Protected Health Information (PHI) would trigger formal HIPAA breach reporting requirements.
- **Preventive Controls to Review:** Going forward, the clinic should look at tightening email filtering and attachment sandboxing, restricting local admin privileges, segmenting the network to slow lateral movement, and running regular phishing awareness training for staff.

---

- [Entry 2: Financial Services Malware Investigation (FlagPro Trojan)](#entry-2-financial-services-malware-investigation-flagpro-trojan)

---

## Entry 2: Financial Services Malware Investigation (FlagPro Trojan)

| Field | Details |
| :--- | :--- |
| **Date** | December 30, 2026 |
| **Entry** | 2 |
| **Description** | Investigated a suspicious file alert at a financial services company by analyzing the recovered SHA-256 file hash in VirusTotal and mapping its associated Indicators of Compromise (IoCs) to the Pyramid of Pain. |
| **Tool(s) Used** | VirusTotal, SHA-256 Hashing, Intrusion Detection System (IDS) Alert Logs |

### The 5 W's

| Question | Findings |
| :--- | :--- |
| **Who caused the incident?** | A threat actor deploying the **FlagPro** backdoor/credential-stealing trojan (`trojan.flagpro/fragtor`), a malware family linked by security vendors (such as Antiy-AVL) to the **BlackTech** APT group. |
| **What happened?** | An employee opened a password-protected spreadsheet received via email, which executed a malicious payload (`bfsvc.exe`, 430 KB) and created multiple unauthorized executable files on the workstation before the IDS alerted the SOC. |
| **When did the incident occur?** | The phishing email arrived at **1:11 p.m.**, the employee opened the attachment at **1:13 p.m.**, unauthorized executables appeared at **1:15 p.m.**, and the IDS alerted the SOC at **1:20 p.m.** |
| **Where did the incident happen?** | On an employee's workstation inside a financial services company's corporate network. |
| **Why did the incident happen?** | The attacker bypassed basic email attachment scanning by sending a password-protected spreadsheet and supplying the password directly in the email body; once the employee unlocked and opened it, the payload executed. |

### Maliciousness Assessment

**Verdict: Confirmed Malicious.**  
Searching the recovered SHA-256 hash (`54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`) on VirusTotal shows strong consensus across every signal:
- **Vendors' Ratio:** **53 out of 70** security vendors flagged the file as malicious, including CrowdStrike Falcon (`Win/malicious_confidence_100%`), BitDefender (`Gen:Variant.Fragtor.370965`), AliCloud (`Backdoor:Win/FlagPro.B`), and Antiy-AVL (`Trojan[APT]/Win32.Blacktech`).
- **Community Score:** **-295**, reflecting widespread negative community consensus.
- **Behavioral / Code Insights:** The binary operates as a credential-stealing backdoor that scrapes C2 instructions over HTTP, dumps stored Windows web credentials, executes shell commands, downloads secondary payloads, and suppresses security prompts.

<p align="center">
  <img src="./VirusTotalHashResults.png" alt="VirusTotal detection report for SHA-256 hash 54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b showing 53 of 70 vendor detections and a -295 community score for bfsvc.exe (FlagPro trojan)" width="750">
</p>

### Pyramid of Pain — Associated IoCs

| Pyramid Tier | Pain Level | Identified IoC(s) from Investigation |
| :--- | :--- | :--- |
| **Hash Values** | Trivial | SHA-256: `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b` |
| **Domain Names** | Simple | `org.misecure[.]com` (C2 URL: `http://org.misecure[.]com/index.html` — defanged for safety) |
| **Network / Host Artifacts** | Annoying | Executable filename `bfsvc.exe` (430.00 KB); HTTP exfiltration query parameters `?flag=` and `&flagpro=`; targeting of `Microsoft_WinInet_` stored credentials |
| **Tools / Malware** | Challenging | **FlagPro** (`trojan.flagpro/fragtor`) backdoor and credential-stealing trojan |
| **TTPs** | Tough | **Initial Access:** Password-protected phishing attachment; **Execution:** Shell command execution via `CreatePipe`/`CreateProcessW` and secondary payload launch via `ShellExecuteA`; **Defense Evasion:** Debugger/sandbox checks (`detect-debug-environment`, `long-sleeps`) and prompt suppression (`FindWindowW`, `PostMessageW`); **Credential Access:** `CredEnumerateA` and `CryptUnprotectData`; **C2/Exfiltration:** Internet Explorer COM automation and HTTP query-string exfiltration |

### Additional Notes

- **Immediate Containment:** Because FlagPro actively harvests stored credentials and drops secondary executables, the affected workstation should be isolated from the network immediately, and the employee's corporate and browser-stored passwords should be reset.
- **Email & Detection Follow-Up:** Check mail gateway logs to see if any other employees received the same password-protected attachment, block `org.misecure[.]com` at the firewall/proxy, and remember never to upload sensitive internal files directly to public VirusTotal (searching by hash keeps company data private).

---

- [Entry 3: Phishing Alert Triage & Playbook Escalation (Ticket A-2703)](#entry-3-phishing-alert-triage--playbook-escalation-ticket-a-2703)

---

## Entry 3: Phishing Alert Triage & Playbook Escalation (Ticket A-2703)

| Field | Details |
| :--- | :--- |
| **Date** | December 31, 2026 |
| **Entry** | 3 |
| **Description** | Followed the organization's Phishing Playbook (Version 1.0) to evaluate alert ticket `A-2703`, confirm indicators of phishing tied to the malicious `bfsvc.exe` hash from Entry 2, and escalate the ticket to a Level-2 SOC analyst. |
| **Tool(s) Used** | Phishing Incident Response Playbook (v1.0), Alert Ticketing System, VirusTotal (prior hash verification) |

### The 5 W's

| Question | Findings |
| :--- | :--- |
| **Who caused the incident?** | An external threat actor posing as job applicant "Clyde West" using the display name `Def Communications`, a randomized address (`76tguyhh6tgftrt7tg[.]su`), and source IP `114[.]114[.]114[.]114`. |
| **What happened?** | A phishing email carrying a password-protected executable (`bfsvc.exe`) masquerading as a resume and cover letter was sent to HR. The recipient downloaded and opened the attachment, triggering alert `A-2703` (`SERVER-MAIL Phishing attempt possible download of malware`). |
| **When did the incident occur?** | The phishing email was sent on **Wednesday, July 20, 2022, at 09:30:14 AM**. |
| **Where did the incident happen?** | Targeted the HR inbox (`hr@inergy.com`, IP `176.157.125.93`) on an employee workstation at the financial services company. |
| **Why did the incident happen?** | The attacker used social engineering (a fake job application for an Infrastructure Engineer role) combined with password protection (`paradise10789`) to slip a confirmed malicious executable past automated email filters and persuade the recipient to run it. |

### Phishing Flowchart (Version 1.0)

```mermaid
flowchart TD
    Start(["Start"]) --> S1["Step 1: Receive phishing alert"]
    S1 --> S2["Step 2: Evaluate the alert"]
    S2 --> S30{"Step 3.0: Does the email contain any links or attachments?"}
    S30 -->|NO| S4["Step 4: Close the alert ticket"]
    S30 -->|YES| S31{"Step 3.1: Are the links or attachments malicious?"}
    S31 -->|NO| S4
    S31 -->|YES| S32["Step 3.2: Update the alert ticket and escalate"]
    S4 --> End(["End"])
    S32 --> End
```

### Playbook Walkthrough (Phishing Playbook v1.0)

1. **Step 1 & Status Update (`Open` → `Investigating`):** Accessed alert ticket `A-2703` (`Medium` severity) and moved the ticket status to **Investigating**.
2. **Step 2 — Evaluate the Alert:** Reviewed the email headers, body, and attachment details, identifying multiple clear phishing indicators:
   - **Sender Identity Mismatch:** Three completely inconsistent identities—display name `Def Communications`, randomized `.su` sender string `76tguyhh6tgftrt7tg[.]su`, and email signature `Clyde West`.
   - **Spelling & Grammar Errors:** Typos in both the subject line (`Infrastructure Egnieer role`) and greeting (`Dear HR at Ingergy,`), along with awkward phrasing (`I am writing for to express my interest...`, `There is attached my resume...`).
   - **Suspicious Attachment & Evasion Tactic:** Claimed to attach a resume and cover letter, yet attached a Windows executable (`bfsvc.exe`) protected with a password (`paradise10789`) provided right in the email body.
3. **Step 3.0 — Links or Attachments Present?** **Yes** — contains the attachment `bfsvc.exe`.
4. **Step 3.1 — Malicious?** **Yes** — SHA-256 hash `54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b` was previously confirmed malicious in VirusTotal (53/70 vendor detections, FlagPro trojan).
5. **Step 3.2 — Update & Escalate:** Changed ticket status to **Escalated** and documented findings for a Level-2 SOC analyst.

### Updated Alert Ticket (`A-2703`)

| Ticket ID | Alert Message | Severity | Details | Ticket Status |
| :--- | :--- | :--- | :--- | :--- |
| `A-2703` | `SERVER-MAIL Phishing attempt possible download of malware` | Medium | The user may have opened a malicious email and opened attachments or clicked links. | **Escalated** |

**Ticket Comments:**
> Alert `A-2703` was triggered after an employee in HR (`hr@inergy.com`) received a phishing email and downloaded/opened its attachment (`bfsvc.exe`). Evaluation of the email revealed multiple phishing indicators: a clear mismatch between the display name (`Def Communications`), the randomized sender address (`76tguyhh6tgftrt7tg[.]su`), and the signature (`Clyde West`); spelling and grammar errors in the subject (`Egnieer`), company name (`Ingergy`), and body; and a password-protected executable (`bfsvc.exe`, password `paradise10789`) disguised as a resume. Because the attachment's SHA-256 hash (`54e6ea47eb04634d3e87fd7787e2136ccfbcc80ade34f246a12cf93bab527f6b`) is confirmed malicious and the alert carries a Medium severity rating, I am escalating this ticket to a Level-2 SOC analyst in accordance with Phishing Playbook v1.0 (Step 3.2) for containment and deeper investigation.

### Additional Notes

- **Handoff Priorities for Tier 2:** Confirm whether `bfsvc.exe` executed on the HR workstation (`176.157.125.93`), isolate the host if compromised, check for unauthorized child executables or outbound C2 traffic to `org.misecure[.]com`, and block sender IP `114[.]114[.]114[.]114` and the `.su` sender at the mail gateway.
- **Playbook Takeaway:** Even when an alert starts at `Medium` severity, combining header analysis, social-engineering red flags, and verified hash intelligence makes the escalation decision clear and well-documented.