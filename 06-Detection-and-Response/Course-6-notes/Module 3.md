# Module 3: Detection Methods, IoCs, Triage, Continuity, and Post-Incident Review

## 1. Cybersecurity Incident Detection Methods

During the **Detection and Analysis** phase of the NIST Incident Response Lifecycle, security teams focus on **detection** (promptly discovering security events) and **analysis** (investigating and validating alerts). Automated tools like IDS and SIEM platforms do heavy lifting, but they can only catch what they're configured to look for. To close blind spots against evolving attackers, organizations pair automated tooling with three additional detection methods:

- **Threat Hunting:** A proactive, human-driven search across networks and endpoints for stealthy threats that bypassed automated alerts. Threat hunters combine threat intelligence, IoCs, IoAs, and machine learning to catch evasive threats like **fileless malware** (which lives in memory rather than writing files to disk, dodging traditional signature-based scanners) before damage occurs.
- **Threat Intelligence:** Evidence-based context about current and emerging threats gathered from:
  - *Industry reports* and *government advisories* detailing attacker **Tactics, Techniques, and Procedures (TTPs)**.
  - *Threat data feeds* supplying live lists of malicious IPs, domains, and file hashes to help defend against long-term **Advanced Persistent Threats (APTs)**.
  - Teams often centralize and prioritize these feeds using a **Threat Intelligence Platform (TIP)**. Feeds should enrich and add context to detections rather than drive alerts blindly on their own.
- **Cyber Deception:** Intentionally planting decoys to lure attackers and trigger high-confidence alerts. A common example is a **honeypot**—a decoy system or tempting fake file (such as `Client Credit Card Information - 2022`) where any unauthorized access immediately signals an intruder.

---

## 2. Indicators of Compromise (IoCs) & The Pyramid of Pain

### IoC vs. IoA

| Concept | What It Represents | Focus | Example |
| :--- | :--- | :--- | :--- |
| **Indicator of Compromise (IoC)** | Observable forensic evidence suggesting a potential incident has already occurred | The *who* and *what* after the fact | A malicious filename or the external IP address it contacted |
| **Indicator of Attack (IoA)** | A live sequence of behaviors pointing to an active or unfolding attack | The *how* and *why* in real time | A suspicious process spawning and initiating an outbound network connection |

> **Important Note:** An IoC on its own isn't automatic proof of a breach—it can occasionally stem from human error or a system malfunction, which is why validation always matters.

### The Pyramid of Pain

Created by security researcher **David J. Bianco**, the **Pyramid of Pain** illustrates how much disruption ("pain") an attacker feels when defenders detect and block different types of IoCs. Blocking indicators at the bottom is quick for attackers to work around; disrupting behaviors at the top forces them to rebuild their entire playbook.

<p align="center">
  <img src="./Pyramind_of_pain.png" alt="Pyramid of Pain showing IoC tiers from Hash Values (Trivial) at the base up to TTPs (Tough) at the peak" width="680">
</p>

| Tier (Bottom → Top) | Pain to Attacker | Description & Examples |
| :--- | :--- | :--- |
| **1. Hash Values** | Trivial | Unique cryptographic hashes of known malicious files (easily changed by altering a single byte). |
| **2. IP Addresses** | Easy | Specific malicious IPv4/IPv6 addresses (e.g., `192.168.1.1`) that attackers can swap quickly. |
| **3. Domain Names** | Simple | Malicious domains (e.g., `example.com`) used for phishing or C2; takes slightly more effort to re-register. |
| **4. Network Artifacts** | Annoying | Observable traces left in network protocols, such as distinct HTTP `User-Agent` strings or URI patterns. |
| **5. Host Artifacts** | Annoying | Traces left on a compromised device, such as registry keys, scheduled tasks, or filenames dropped by malware. |
| **6. Tools** | Challenging | Software attackers rely on to execute attacks (e.g., password crackers like *John the Ripper*). |
| **7. TTPs** | Tough | **Tactics** (high-level goals), **Techniques** (how a goal is achieved), and **Procedures** (exact step-by-step execution)—the hardest to detect, but the most impactful to disrupt. |

---

## 3. Analyzing IoCs with Investigative Tools

Blocking a single IP address in isolation rarely stops a campaign. Analysts enrich IoCs with **threat intelligence** and **crowdsourced** community data—shared through sector-focused **Information Sharing and Analysis Centers (ISACs)** and **Open-Source Intelligence (OSINT)**—so a threat caught by one organization helps protect everyone else.

### VirusTotal Report Breakdown

**VirusTotal** lets analysts inspect suspicious files, hashes, URLs, domains, and IP addresses across dozens of security engines:

<p align="center">
  <img src="./VirusTotalReportImage.png" alt="A sample report image from VirusTotal" width="680">
</p>

| Report Section | What It Provides |
| :--- | :--- |
| **Detection** | Verdicts (`malicious`, `suspicious`, `unsafe`, etc.) from third-party security vendors. |
| **Details** | Static analysis metadata—file hashes, file type/size, headers, creation time, and first/last submission dates. |
| **Relations** | Connected IoCs such as contacted domains/IPs, URLs, and dropped executable files. |
| **Behavior** | Dynamic sandbox execution results—observed tactics/techniques, network calls, registry edits, and spawned processes. |
| **Community** | Notes, context, and investigative insights contributed by security researchers. |
| **Vendors' Ratio & Community Score** | Quick top-level gauges showing how many engines flagged the artifact and how the community rates it. |

> **Privacy Warning:** Anything uploaded to public VirusTotal is shared with the entire VirusTotal community—never upload confidential, proprietary, or personal files.

### Other Useful IoC Analysis Tools

| Tool | Primary Use |
| :--- | :--- |
| **Jotti's Malware Scan** | Free multi-antivirus scanner for checking suspicious files (with submission limits). |
| **urlscan.io** | Free URL scanner generating detailed reports on website behavior, redirects, and infrastructure. |
| **CAPE Sandbox** | Open-source automated sandbox that detonates suspicious files in isolation and reports malware behavior. |
| **MalwareBazaar** | Free public repository of malware samples for threat intelligence and research. |

---

## 4. Best Practices for Effective Documentation

Strong security documentation (playbooks, incident journals, and final reports) delivers three core benefits:

1. **Transparency:** Supports regulatory compliance, insurance audits, and legal proceedings—for instance, maintaining a **chain of custody** that records who possessed and controlled digital evidence at every step.
2. **Standardization:** Turns repeatable procedures (like an **Incident Response Plan**) into consistent standards that speed up onboarding and continuous improvement.
3. **Clarity:** Makes it obvious *why* an analyst escalated or closed an alert so teammates can act without guesswork.

### Documentation Guidelines
- **Know your audience:** Tailor technical depth to the reader—a SOC manager expects technical indicators, while a CEO needs business impact and clear takeaways.
- **Be concise:** State the purpose and key facts upfront (e.g., an executive summary at the top of a report) so busy stakeholders can skim it quickly.
- **Update regularly:** Review and revise plans and playbooks after incidents and as new vulnerabilities emerge.

---

## 5. The Triage Process

**Triage** is the structured process of evaluating and prioritizing security alerts by urgency and impact so teams tackle the most critical threats first.

### The Three Steps of Triage

1. **Receive and Assess**
   Review incoming alerts (from an IDS, SIEM, or EDR) and verify validity by asking:
   - *Is it a false positive or a genuine threat?*
   - *Has this alert fired before, and how was it resolved?*
   - *Does it tie back to a known vulnerability?*
   - *How severe is the alert?*

2. **Assign Priority**
   Rank confirmed incidents using three key criteria:
   - **Functional Impact:** How severely does this disrupt business systems or user services (e.g., ransomware locking critical applications)?
   - **Information Impact:** Is confidentiality, integrity, or availability of sensitive or third-party data compromised (e.g., data exfiltration)?
   - **Recoverability:** Can the organization realistically recover, and what time/resources will recovery take (e.g., leaked proprietary data cannot be "un-leaked")?

3. **Collect and Analyze**
   Gather deeper evidence across logs and external intelligence sources, document findings, and escalate to Tier 2 analysts or management when advanced expertise is required.

**Why Triage Matters:** It keeps scarce analyst time focused on high-impact threats (**resource management**) and pairs with playbooks to ensure only validated alerts move up the chain (**standardized approach**).

---

## 6. Business Continuity Considerations

A **Business Continuity Plan (BCP)** outlines how an organization keeps essential business functions running during and after a major disruption—such as a ransomware attack locking up hospital patient records or critical infrastructure—limiting legal, financial, and reputational fallout.

> **BCP vs. DRP:** A **Business Continuity Plan (BCP)** keeps core operations running through a disruption, while a **Disaster Recovery Plan (DRP)** focuses specifically on restoring IT systems after a major disaster (hardware failure, flood, or facility destruction).

### Site Resilience Strategies

To maintain uptime during an outage, organizations use backup recovery sites matched to their budget and recovery speed needs:

| Site Type | Readiness Level | Description |
| :--- | :--- | :--- |
| **Hot Site** | Immediate activation | Fully operational duplicate of the primary environment ready to take over immediately. |
| **Warm Site** | Rapid activation | Pre-configured and updated backup facility that requires minimal setup time to go live. |
| **Cold Site** | Slowest activation | Basic backup space with partial infrastructure that requires hardware/software installation before use. |

---

## 7. Post-Incident Review

The final stage of the NIST Incident Response Lifecycle—**Post-Incident Activity**—turns a closed incident into lasting defensive improvements.

<p align="center">
  <img src="./Post_incident_Activity.png" alt="NIST Incident Response Lifecycle diagram showing Preparation, Detection and Analysis, Containment Eradication and Recovery, and Post-Incident Activity feeding back into Preparation" width="700">
</p>

### Lessons Learned (Post-Mortem) Meetings
After major incidents (like ransomware), all involved teams meet—ideally **within two weeks** of remediation—to review the full response objectively. The goal is **learning and improvement, never blame**. Common review questions include:
- What happened, and when?
- Who discovered it?
- How was it contained, and what steps drove recovery?
- What could have been handled differently?

*(Best practice: distribute an agenda beforehand and assign a **moderator** to guide discussion and a **scribe** to capture notes.)*

The meeting should produce **prioritized, actionable recommendations**—such as updating playbooks, closing process gaps, or deploying new security controls—so the same incident doesn't happen twice.

### The Final Report
Built from the **5 W's** captured throughout the investigation, the **Final Report** provides a complete review tailored to its audience (often non-technical executives as well as technical leads). Common sections include:
- **Executive Summary:** High-level facts and key findings.
- **Timeline:** Chronological sequence of timestamped events.
- **Investigation:** Summary of detection and analysis steps (such as packet capture or log findings).
- **Recommendations:** Concrete next steps to prevent recurrence.