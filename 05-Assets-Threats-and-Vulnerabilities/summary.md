# Course 5 Summary: Assets, Threats, and Vulnerabilities

<p align="center">
  <img src="./course-5-cert.png" alt="Google Cybersecurity Course 5 Certificate" width="700">
</p>

This summary brings together the core concepts, defensive controls, and threat-analysis techniques covered in Course 5 of the Google Cybersecurity Professional Certificate. Where Course 4 focused on day-to-day analyst tooling in Linux and SQL, Course 5 shifts to the bigger defensive picture: knowing what assets an organization actually has, how to protect sensitive data across its lifecycle, how attackers find and exploit weaknesses, and how to model threats systematically before they turn into breaches.

---

## 1. Assets, Risk & Cloud Security

Effective security starts with an accurate inventory—you can't protect what you haven't cataloged or classified.

- **Risk, Threat, and Vulnerability:** Risk is the intersection of a threat exploiting a vulnerability against a valuable asset. Tracking these in a living risk register keeps remediation focused on business impact rather than guesswork.
- **Asset Classification:** Grouping data by sensitivity (Public, Internal, Confidential, Restricted) dictates how it must be stored, transmitted, and accessed.
- **Cloud Security & Shared Responsibility:** Moving to IaaS, PaaS, or SaaS shifts infrastructure maintenance to the cloud provider, but the organization always retains responsibility for its data, identity/access controls, and configurations.

---

## 2. Data Protection, Cryptography & Access Control

Protecting data requires layered controls across the entire data lifecycle (creation, storage, use, sharing, archiving, and destruction) aligned with regulations like GDPR, HIPAA, and PCI DSS.

| Control Area | Core Mechanisms | Security Purpose |
| :--- | :--- | :--- |
| **Access Management** | Least Privilege, RBAC, IAM, SSO, MFA | Limit who can reach sensitive systems and verify identity strongly |
| **Encryption** | Symmetric (AES) & Asymmetric (RSA, ECC) | Protect data confidentiality at rest and in transit |
| **Hashing** | SHA-256, salted password hashes | Verify file integrity and store credentials safely without plaintext |

---

## 3. Vulnerability Management & Threat Actors

Defenders need to think like attackers to close gaps before they are exploited.

- **Application Weaknesses & OSINT:** Studied the **OWASP Top 10** (including broken access control, cryptographic failures, and injection) alongside Open Source Intelligence (OSINT) techniques used to map an organization's exposed attack surface.
- **Scanning, Patching & Pentesting:** Differentiated automated vulnerability scanning (broad, continuous discovery) from penetration testing (targeted, human-led exploitation) and reinforced timely patch management.
- **Threat Actors & Attack Vectors:** Examined how nation-states, cybercriminals, hacktivists, and insider threats use vectors like brute-force attacks, credential stuffing, and misconfigured services to gain footholds.

---

## 4. Social Engineering, Malware & Threat Modeling

Technical defenses alone fail when attackers target human behavior or poorly modeled application flows.

- **Social Engineering & Phishing:** Analyzed phishing, spear phishing, vishing, smishing, and physical vectors (such as baiting with dropped USB drives) by inspecting email headers, URLs, and behavioral red flags.
- **Malware & SQL Injection:** Covered common malware families (ransomware, trojans, spyware, worms) and how SQL injection (in-band, blind, out-of-band) is prevented using parameterized queries and input validation.
- **Threat Modeling (PASTA):** Applied the seven-stage **PASTA** (Process for Attack Simulation and Threat Analysis) framework using data flow diagrams and attack trees to map threats directly to business objectives.

---

## 5. Course 5 Completed Portfolio Milestones

1. **[Vulnerability Assessment Report](./Course-5-Projects/Project%201%20-%20Vulnerability%20Assessment%20Report/Vulnerability%20Assessment%20Report.md):** Conducted a NIST SP 800-30 Rev. 1 qualitative risk assessment for a public-facing MySQL database server, scoring threat likelihood/severity and recommending MFA, RBAC, and IP allow-listing.
2. **Asset & Risk Classification:** Completed an [Asset Classification](./Course-5-Activities/Activity%2001%20-%20Asset%20classification/Asset%20classification.md), built a prioritized [Risk Register](./Course-5-Activities/Activity%2002%20-%20Risk%20Classification/Risk%20Register.md), and documented a [Data Leak Report](./Course-5-Activities/Activity%2003%20-%20Data%20Leak%20Report/Data%20leak%20report.md).
3. **Hands-On Cryptography & Hashing in Linux:** Decrypted Caesar-cipher and OpenSSL AES-256-CBC files ([Activity 04](./Course-5-Activities/Activity%2004%20-%20Decrypt%20an%20encrypted%20message/Decrypting%20Files%20in%20Linux.md)) and verified file integrity using SHA-256 hashes ([Activity 05](./Course-5-Activities/Activity%2005%20-%20Create%20hash%20values/Comparing%20Files%20with%20Hashes.md)).
4. **Incident, Phishing & Threat Modeling Labs:** Investigated an [unknown transaction](./Course-5-Activities/Activity%2006%20-%20Investigating%20Unknown%20Transaction/Incident%20Analysis.md), analyzed a [parking lot USB baiting scenario](./Course-5-Activities/Activity%2007%20-%20Investigating%20a%20parking%20lot%20USB/Parking%20Lot%20USB%20Exercise.md), triaged [malicious phishing emails](./Course-5-Activities/Activity%2008%20-%20Filtering%20malicious%20emails/Phishing%20Investigation%20Report.md), and built a [PASTA Threat Model](./Course-5-Activities/Activity%2009%20-%20PASTA%20Threat%20Model/PASTA%20Threat%20Model.md) with data flow and attack tree diagrams.

---

## 6. Looking Ahead

With assets, threats, and vulnerabilities mapped out, the next step is **Course 6: Sound the Alarm — Detection and Response**, shifting into SIEM monitoring, packet/log triage, IDS alerts, and end-to-end incident response.