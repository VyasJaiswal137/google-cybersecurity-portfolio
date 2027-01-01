# Course 6 Summary: Sound the Alarm — Detection and Response

<p align="center">
  <img src="./course_6_cert.png" alt="Google Cybersecurity Course 6 Certificate" width="700">
</p>

This summary consolidates the core incident response workflows, network monitoring techniques, and log/SIEM analysis skills covered in Course 6 of the Google Cybersecurity Professional Certificate. Building on the asset, threat, and vulnerability foundations from Course 5, this course focuses on active defense: detecting suspicious activity on the wire, triaging alerts with playbooks and threat intelligence, writing and testing IDS rules, and investigating structured telemetry in SIEM platforms.

---

## 1. Incident Response Lifecycle & Detection Operations

Effective response depends on structured coordination before, during, and after a security event.

- **NIST Incident Response Lifecycle:** Applied the four iterative phases—**Preparation**, **Detection and Analysis**, **Containment, Eradication, and Recovery**, and **Post-Incident Activity**—to real-world attack scenarios.
- **SOC & CSIRT Structure:** Mapped Tier 1–3 SOC analyst escalation workflows alongside cross-functional CSIRT responsibilities, distinguishing security monitoring (SOC) from operational uptime monitoring (NOC).
- **Core Detection Stack:** Differentiated passive **IDS** alerting from inline **IPS** blocking, host-level **EDR** telemetry, and centralized **SIEM** collection, normalization, and correlation.

---

## 2. Network Monitoring & Packet Analysis

Understanding what normal traffic looks like is essential for spotting anomalies such as Command-and-Control (C2) beaconing or data exfiltration.

- **Packet Anatomy & Headers:** Analyzed Ethernet, **IPv4**, and **IPv6** headers alongside TCP/UDP fields to trace source/destination hosts, ports, flags, and payload content.
- **Packet Capture & Filtering:** Captured and filtered live and offline `.pcap` traffic using both CLI (**`tcpdump`** with `libpcap`) and GUI (**Wireshark** display filters) analyzers.
- **Combined Workflow:** Paired `tcpdump` for lightweight remote capture on Linux servers with Wireshark for deep visual protocol dissection.

---

## 3. Threat Intelligence, Indicators & Triage

Alert validation relies on repeatable playbooks, verifiable evidence, and disciplined documentation.

| Concept / Tool | Role in Incident Triage |
| :--- | :--- |
| **IoCs vs. IoAs** | Separates reactive forensic artifacts (hashes, IPs, domains) from proactive behavioral intent (TTPs) |
| **Pyramid of Pain** | Ranks indicator types from trivial to change (hashes) up to tough for adversaries to rebuild (TTPs) |
| **VirusTotal & OSINT** | Validates suspicious file hashes, domains, and IPs against crowdsourced security vendor intelligence |
| **Playbooks & Documentation** | Standardizes triage steps (5 W's, defanged IoCs, escalation criteria) and drives post-incident lessons learned |

---

## 4. Log Management, Suricata IDS & SIEM Queries

Logs are the backbone of detection engineering and forensic reconstruction.

- **Log Formats & Protection:** Compared **JSON**, **Syslog**, **XML**, **CSV**, and **CEF**, along with retention policies, forwarders, and PII handling.
- **Suricata Signature Analysis:** Dissected Suricata rule anatomy (action, header, rule options) and evaluation order (`pass` → `drop` → `reject` → `alert`), replayed `.pcap` files against custom rules, and correlated `fast.log` and `eve.json` telemetry using `jq` and `flow_id`.
- **SIEM Searching:** Practiced querying normalized security telemetry with **Splunk SPL** and **Google Chronicle** (UDM Search and Raw Log Search).

---

## 5. Course 6 Completed Portfolio Milestones

1. **[Incident Handler's Journal](./Course-6-Projects/Incident-Handlers-Journal.md) (Featured Project):** Maintained a structured SOC investigation log across three scenarios—a healthcare clinic phishing/ransomware attack (5 W's), a VirusTotal and Pyramid of Pain malware analysis (`bfsvc.exe` / FlagPro trojan), and a full phishing playbook triage and escalation for Ticket `A-2703` with a Mermaid workflow diagram.
2. **Packet Capture & Protocol Analysis:** Completed hands-on filtering and inspection in Wireshark ([Activity 01](./Course-6-Activities/Activity%2001%20-%20Wireshark%20Packet%20Analysis/Wireshark%20Packet%20Analysis.md)), live/offline Linux packet capture with `tcpdump` ([Activity 02](./Course-6-Activities/Activity%2002%20-%20Capturing%20Traffic%20with%20tcpdump/Capturing%20Traffic%20with%20tcpdump.md)), and a tool comparison matrix ([Activity 03](./Course-6-Activities/Activity%2003%20-%20Wireshark%20vs%20tcpdump/Wireshark%20vs%20tcpdump.md)).
3. **IDS Rule & Log Analysis:** Tested a custom Suricata HTTP rule against `sample.pcap` and extracted structured alert and flow telemetry from `fast.log` and `eve.json` with `jq` ([Activity 04](./Course-6-Activities/Activity%2004%20-%20Suricata%20Rules%20and%20Logs/Suricata%20Rules%20and%20Logs.md)).
4. **Module Study Notes:** Documented full technical notes for [Module 1](./Course-6-notes/Module%201.md), [Module 2](./Course-6-notes/Module%202.md), [Module 3](./Course-6-notes/Module%203.md), and [Module 4](./Course-6-notes/Module%204.md).

---

## 6. Looking Ahead

With incident detection, packet inspection, and log triage established, the next step is **Course 7: Automate Cybersecurity Tasks with Python**, shifting into scripting log parsers, file handling, regular expressions, and automated security workflows.