# Module 3 - Vulnerability Management, Threat Actors, and Attack Vectors

---

## 1. Application Vulnerabilities & OSINT

### The OWASP Top 10
The Open Worldwide Application Security Project (OWASP) is a nonprofit foundation dedicated to improving software security. Its most notable resource is the OWASP Top 10, a list published since 2003 that spreads awareness of the most targeted web vulnerabilities, primarily applying to new or custom-made software. Organizations reference this list during development to prevent common security mistakes. 

The most regularly listed vulnerabilities include:
- **Broken Access Control:** Failures in mechanisms that limit what users can do, leading to unauthorized disclosure, modification, or destruction.
- **Cryptographic Failures:** Vulnerabilities arising when sensitive data (like PII) is not properly encrypted or uses weak hashing algorithms.
- **Injection:** Occurs when malicious code is inserted into a vulnerable application, often through login forms, giving attackers a backdoor.
- **Insecure Design:** A wide range of missing or poorly implemented security controls that should have been programmed during development.
- **Security Misconfiguration:** Occurs when security settings are improperly set or maintained, such as deploying equipment with default settings.
- **Vulnerable and Outdated Components:** Risks introduced by using open-source libraries or software components that have not been maintained.
- **Identification and Authentication Failures:** Flaws that allow applications to fail at recognizing who should have access.
- **Software and Data Integrity Failures:** Inadequately reviewed updates or patches that can lead to supply chain attacks.
- **Security Logging and Monitoring Failures:** Insufficient record-keeping of events, making it difficult to trace and fix problems.
- **Server-Side Request Forgery (SSRF):** When attackers manipulate normal server operations to read or update unauthorized resources.

### Open Source Intelligence (OSINT)
OSINT is the collection and analysis of information from publicly available sources to generate usable intelligence. While *information* refers to raw facts, *intelligence* is the analysis of that data to produce insights for decision-making. Security teams use OSINT to monitor for emerging vulnerabilities, detect data exposures, and evaluate existing defenses.

| OSINT Tool | Purpose |
| --- | --- |
| **VirusTotal** | Analyzes suspicious files, domains, URLs, and IPs for malicious content. |
| **MITRE ATT&CK** | A knowledge base of adversary tactics and techniques based on real-world observations. |
| **OSINT Framework** | A web-based interface to find OSINT tools for various sources and platforms. |
| **Have I Been Pwned** | Searches for breached email accounts. |

---

## 2. Vulnerability Scanning, Updates, and Penetration Testing

### Approaches to Vulnerability Scanning
Vulnerability scanners are automated software tools that compare known vulnerabilities and exposures against the technologies on a network. They scan the five attack surfaces: perimeter, network, endpoint, application, and data layers. These scans are meant to be non-intrusive and are categorized in several ways:
- **External vs. Internal:** External scans test outward-facing systems, while internal scans examine systems from within the organization.
- **Authenticated vs. Unauthenticated:** Authenticated scans use real user accounts to test internal controls, whereas unauthenticated scans simulate external threat actors.
- **Limited vs. Comprehensive:** Limited scans target specific devices, while comprehensive scans analyze all devices connected to a network.

### The Importance of Updates
Patches are software and operating system updates that address security vulnerabilities. When updates become available, organizations can choose between manual or automatic deployment.

| Strategy | Advantage | Disadvantage |
| --- | --- | --- |
| **Manual Updates** | Provides control, which is useful if patches cause instability. | Critical updates can be forgotten or disregarded entirely. |
| **Automatic Updates** | Simplifies the deployment process and keeps systems current. | Instability issues can occur if patches were not thoroughly tested by the vendor. |

**End-of-Life (EOL) Software:** When software reaches the end of its lifecycle, developers stop supporting it, meaning no more patches are released. CISA recommends discontinuing the use of EOL software because it poses an unfixable, growing risk, especially with the rise of connected IoT devices.

### Penetration Testing
A penetration test (pen test) is a simulated, authorized cyber attack used to identify vulnerabilities in systems, networks, and applications. Unlike vulnerability assessments that just find weaknesses, pen tests exploit them to determine potential consequences. 

- **Team Types:** 
  - *Red teams* simulate attacks to identify vulnerabilities.
  - *Blue teams* focus on defense and incident response.
  - *Purple teams* combine both elements to improve the overall security posture.
- **Testing Strategies:**
  - *Open-box (white-box):* Tester has privileged access and internal knowledge.
  - *Closed-box (black-box):* Tester has little to no internal access, simulating a real-world hacker.
  - *Partial knowledge (gray-box):* Tester has limited access, similar to a customer service representative.

Organizations often run **bug bounty programs**, offering financial rewards to freelance pen testers who find and report vulnerabilities.

---

## 3. Threat Actors and Attack Vectors

### Applying an Attacker Mindset
Security teams often conduct simulations to anticipate what can go wrong. 
- **Proactive simulations (Red Team)** assume the role of an attacker to exploit vulnerabilities.
- **Reactive simulations (Blue Team)** assume the role of a defender responding to an attack, often relying on vulnerability scanners to evaluate risks.

### Types of Threat Actors
A threat actor is any person or group presenting a security risk, categorized by motivation:
- **Competitors:** Rival companies benefiting from leaked information.
- **State Actors:** Government intelligence agencies.
- **Criminal Syndicates:** Organized groups profiting from criminal activity.
- **Insider Threats:** Individuals with authorized access who accidentally or purposefully compromise assets.
- **Shadow IT:** Individuals using technologies lacking IT governance (e.g., personal email for work).

**Hacker Classifications:**
- **Unauthorized (Malicious):** Uses programming skills to commit crimes.
- **Authorized (Ethical):** Uses skills to improve security (internal teams or bug bounty hunters).
- **Semi-authorized:** May violate ethical standards without being malicious (e.g., hacktivists).

**Advanced Persistent Threats (APTs)** refer to threat actors, often state-sponsored, who maintain unauthorized access to a system for an extended period, usually to surveil and gather intelligence. 

**Common Access Points:** Threat actors gain access via direct access, removable media (USBs), social media, email, wireless networks, cloud services, and supply chains.

### Brute Force Attacks
Brute force is a trial-and-error process of discovering private information.
- **Simple Brute Force:** Guessing login credentials by trying random combinations.
- **Dictionary Attacks:** Using a list of commonly used credentials.
- **Reverse Brute Force:** Starting with a single credential and trying it across various systems.
- **Credential Stuffing:** Using stolen credentials from previous data breaches. A specialized form is *pass the hash*, reusing stolen hashed credentials to trick authentication systems.

Common tools used for these attacks include Aircrack-ng, Hashcat, John the Ripper, Ophcrack, and THC Hydra.

**Prevention Measures:**
- **Hashing and Salting:** Adding random characters to data before hashing to increase complexity.
- **Multi-Factor Authentication (MFA):** Requiring a second or third form of identification.
- **CAPTCHA:** Challenge-response tests to prove a user is human.
- **Password Policies:** Standardizing good practices, such as length/complexity requirements and lockout policies.

---

## 4. Social Engineering

Social engineering is a manipulation technique that exploits human error to gain private information, access, or valuables. It preys on natural feelings like curiosity, generosity, and excitement. 

### Common Signs of an Attack
- **Baiting:** Tempting people into compromising security (e.g., leaving an infected USB drive to be found).
- **Phishing:** Using digital communications (usually email) to trick people into revealing sensitive data.
- **Quid Pro Quo:** Tricking someone into believing they will be rewarded for sharing access or information.
- **Tailgating:** Unauthorized people following an authorized person into a restricted area.
- **Watering Hole:** Compromising a website frequently visited by a specific group of users to infect them with malware.

### Encouraging Caution
Defending against social engineering requires a multi-layered approach, combining technological controls (firewalls, MFA, block lists) with user awareness. Security training should focus on:
- Staying alert to suspicious communications and unknown people.
- Being cautious about sharing information, especially on social media.
- Controlling curiosity when something seems too good to be true.
