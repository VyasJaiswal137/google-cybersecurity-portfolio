# Module 1: Incident Response Teams, Detection Tools, and SIEM Fundamentals

## 1. Roles in Incident Response

Incident response is built around the **NIST Incident Response Lifecycle**, which splits handling a security event into four stages:

1. **Preparation** — Setting up policies, monitoring tools, and response plans before anything goes wrong.
2. **Detection and Analysis** — Spotting unusual activity, triaging alerts, and figuring out what actually happened.
3. **Containment, Eradication, and Recovery** — Stopping the spread, removing the threat, and getting systems back to normal.
4. **Post-Incident Activity** — Reviewing the response afterward so the team handles future incidents even better.

No analyst handles an incident alone. For a response to stay organized under pressure, teams rely on **Command, Control, and Communication**:
- **Command** gives the team clear leadership and direction.
- **Control** keeps the technical side moving—assigning tasks and coordinating resources.
- **Communication** keeps both technical teams and business stakeholders updated without confusion.

### Computer Security Incident Response Team (CSIRT)

A **CSIRT** is a specialized group trained to manage and respond to security incidents. Depending on the company, it might operate as a full-time dedicated unit or come together as a task force whenever a serious incident hits. Because incidents affect more than just servers, CSIRTs regularly pull in non-security departments like IT, Legal, HR, Public Relations, and Management.

On the security side, a CSIRT usually centers around three core roles:

| Role | What They Actually Do |
| :--- | :--- |
| **Security Analyst** | Continuously monitors the environment, triages alerts, investigates root causes, and either resolves issues or escalates critical threats. |
| **Technical Lead** | Owns the technical response—confirming the root cause, pushing patches or updates, and leading containment, eradication, and recovery while keeping business impact low. |
| **Incident Coordinator** | Bridges the gap between security and external departments so everyone stays aligned on incident status (often titled *Incident Commander* or *Incident Manager*). |

Larger organizations may also assign dedicated **Communications**, **Legal**, or **Planning** leads inside the CSIRT.

---

### Security Operations Center (SOC)

A **Security Operations Center (SOC)** is a unit dedicated to watching an organization's networks, systems, and devices for threats around the clock. It can operate independently or sit inside a CSIRT, and its day-to-day defensive work—monitoring, investigation, and response—is classic **blue team** work.

<p align="center">
  <img src="./SOC%20pyramid.png" alt="SOC organizational pyramid showing Tier 1 SOC Analyst (L1), Tier 2 SOC Analyst (L2), Tier 3 SOC Lead (L3), and SOC Manager" width="650">
</p>

Most SOCs follow a tiered escalation structure:

| Tier / Role | Responsibilities |
| :--- | :--- |
| **Tier 1 — SOC Analyst (L1)** | First line of defense; monitors incoming alerts, prioritizes by severity, manages alert tickets, and escalates complex cases to L2 or L3. |
| **Tier 2 — SOC Analyst (L2)** | Takes escalated tickets from L1, runs deeper investigations, tunes and configures security tools, and reports to the SOC Lead. |
| **Tier 3 — SOC Lead (L3)** | Runs day-to-day team operations, handles advanced detection work like malware analysis and digital forensics, and reports to the SOC Manager. |
| **SOC Manager** | Sits at the top of the SOC; handles hiring, training, performance metrics, compliance/audit reporting, and executive communication. |

Beyond the standard tiers, mature SOCs often have specialized roles:
- **Forensic Investigators (usually L2/L3):** Collect, preserve, and examine digital evidence to reconstruct how an attack unfolded.
- **Threat Hunters (usually L3):** Use threat intelligence to proactively hunt down stealthy or emerging threats before they trigger standard alerts.

---

## 2. Overview of Detection Tools

Detection tools work a lot like a home security system—they watch the environment continuously and sound the alarm the moment something looks off. As an analyst, the three core categories you'll run into are **IDS**, **IPS**, and **EDR**.

### IDS vs. IPS vs. EDR at a Glance

| Capability | IDS | IPS | EDR |
| :--- | :---: | :---: | :---: |
| **Detects malicious activity** | ✓ | ✓ | ✓ |
| **Prevents intrusions** | — | ✓ | ✓ |
| **Logs activity** | ✓ | ✓ | ✓ |
| **Generates alerts** | ✓ | ✓ | ✓ |
| **Performs behavioral analysis** | — | — | ✓ |

### Intrusion Detection System (IDS)
An **IDS** watches network or system activity and fires an alert when something looks suspicious—like a login from an unfamiliar IP address at an odd hour. Importantly, an IDS is strictly passive: it alerts analysts so they can investigate, but it does **not** block the activity itself.
- **Common tools:** Zeek, Suricata, Snort, Sagan.

When working through IDS alerts, every outcome falls into one of four categories:

| Detection Category | Actual Threat? | Alert Fired? | Why It Matters |
| :--- | :---: | :---: | :--- |
| **True Positive** | Yes | Yes | Working as intended—a real attack was caught. |
| **True Negative** | No | No | Normal baseline—safe traffic produced no alert. |
| **False Positive** | No | Yes | Wastes analyst time investigating benign activity. |
| **False Negative** | Yes | No | The most dangerous outcome—a real attack slipped through undetected. |

### Intrusion Prevention System (IPS)
An **IPS** does everything an IDS does, plus it steps in to stop the threat automatically—for instance, modifying a router's access control list (ACL) to block malicious traffic heading toward a server. Tools like **Suricata**, **Snort**, and **Sagan** can be configured to run as either an IDS or an IPS.

### Endpoint Detection and Response (EDR)
**EDR** tools sit directly on endpoints (laptops, desktops, phones, tablets, servers) to monitor, record, and analyze host-level activity. What sets EDR apart from IDS/IPS is **behavioral analysis**—using machine learning and AI to recognize abnormal behavior patterns, such as an unusual process spinning up on a workstation—and automated response to kill or block the threat without waiting for manual action.
- **Common tools:** Open EDR, Bitdefender Endpoint Detection and Response, FortiEDR.

---

## 3. Overview of SIEM Technology

A **Security Information and Event Management (SIEM)** platform collects and analyzes log data across an organization so analysts can run **log analysis** and spot threats quickly without jumping between dozens of separate devices.

### Why Teams Rely on a SIEM
- **Centralized Event Data:** Pulls real-time activity from hundreds of connected systems into one place.
- **Continuous Monitoring & Alerting:** Evaluates incoming logs against detection rules and alerts the SOC when a rule matches.
- **Log Storage & Retention:** Keeps historical logs available for investigations, audits, and compliance requirements.

### The Three-Step SIEM Process

1. **Collect and Aggregate Data**
   The SIEM pulls logs (event records containing timestamps, IP addresses, usernames, etc.) from firewalls, routers, servers, and endpoints, then consolidates them in one central location (**aggregation**). During this step, **parsing** breaks raw log text into clean field-value pairs so it's actually readable.

   *Raw log line:*
   ```text
   April 3 11:01:21 server sshd[1088]: Failed password for user nuhara from 218.124.14.105 port 5023
   ```

   *After parsing:*
   ```text
   host        = server
   process     = sshd
   source_user = nuhara
   source_ip   = 218.124.14.105
   source_port = 5023
   ```

2. **Normalize Data**
   Every device logs events differently—a firewall log doesn't look like a Linux server log. **Normalization** converts all incoming logs into a single, standardized format so analysts and rules can search across sources seamlessly.

3. **Analyze Data**
   Once normalized, the SIEM applies detection rules and conditions to flag suspicious activity. A big part of this stage is **correlation**—comparing multiple log events across different systems to spot patterns that reveal a broader attack.

### Common Industry SIEM Tools
- AlienVault OSSIM
- Chronicle
- Elastic
- Exabeam
- IBM QRadar Security Intelligence Platform
- LogRhythm
- Splunk