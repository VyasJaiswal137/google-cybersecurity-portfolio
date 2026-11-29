# Module 4 - Social Engineering, Malware, and Threat Modeling

---

## 1. Social Engineering Tactics

Social engineering is a manipulation technique that exploits human error to gain private information, access, or valuables. It preys on natural human feelings like curiosity, generosity, and the willingness to help. Defending against these threats requires a multi-layered approach that combines technological controls with user awareness.

### Common Signs of an Attack

- **Baiting:** Tempting people into compromising security. A common example is USB baiting, where an infected drive is left for someone to find and plug in.
- **Phishing:** The use of digital communications to trick people into revealing sensitive data or deploying malicious software, typically via email.
- **Quid Pro Quo:** Tricking someone into believing they will be rewarded in return for sharing access, information, or money.
- **Tailgating (Piggybacking):** Unauthorized individuals following an authorized person into a restricted area.
- **Watering Hole:** Compromising a website frequently visited by a specific group of users to infect them with malicious software.

### Types of Phishing

Phishing evolved from early mass email campaigns in the 1990s to highly targeted attacks today. Key variations include:

- **Email Phishing:** Messages pretending to be from a trusted entity.
- **Smishing:** Phishing via Short Message Service (SMS) or text messaging.
- **Vishing:** Voice calls or voice messages used to trick targets.
- **Spear Phishing:** Highly customized attacks targeting specific individuals.
- **Whaling:** A subset of spear phishing aimed at high-ranking executives.
- **Angler Phishing:** Attackers impersonate customer service representatives on social media to intercept complaints.

---

## 2. Types of Malware

Malware is software designed to harm devices or networks. Understanding the various strains is essential for defense.

| Malware Type | Description |
| --- | --- |
| **Virus** | Malicious code that must be installed by the user to interfere with operations and damage data. |
| **Worm** | Malware that can duplicate and spread itself across systems on its own, often targeting shared network devices. |
| **Trojan** | Malware disguised as a legitimate file or program to trick users into installing it. |
| **Adware** | Legitimate software that displays digital ads, but malicious adware (a PUA) can bundle in unwanted software or display intrusive ads. |
| **Spyware** | Malware used to gather and sell information without consent, often hidden in bundleware. |
| **Scareware** | Employs fake warnings to frighten users into infecting their own devices. |
| **Fileless Malware** | Uses legitimate, already-installed programs to infect a computer and resides in memory, avoiding the hard drive. |
| **Rootkit** | Provides remote, administrative access to a computer, often opening a backdoor for other malware. |
| **Botnet** | A collection of infected computers (bots) controlled by a single threat actor (bot-herder). |
| **Ransomware** | Encrypts an organization's data and demands payment to restore access. |

---

## 3. SQL Injection and Prevention

Structured Query Language (SQL) is a programming language used to interact with databases. SQL injection is a common attack vector where malicious queries are executed to modify, delete, or steal information. 

### Categories of SQL Injection

- **In-band:** The most common type; uses the same communication channel to launch the attack and gather results.
- **Out-of-band:** Uses a different communication channel to launch the attack and gather results (rare).
- **Inferential:** Occurs when an attacker cannot directly see the results, but interprets the system's behavior or error messages to deduce the database structure.

### Prevention Techniques

To prevent SQL injections, developers must escape user inputs by implementing:
- **Prepared Statements:** Executes SQL statements before passing them to the database.
- **Input Sanitization:** Removes user input that could be interpreted as code.
- **Input Validation:** Ensures user input meets the system's expectations.

---

## 4. Threat Modeling Frameworks

Threat modeling is the strategic process of identifying assets, their vulnerabilities, and how they are exposed to threats. Ideally, it is performed before, during, and after application development. Several frameworks exist to streamline this process:
![Threat_Model](./Threat_Model_Cycle.png)
- **STRIDE:** Developed by Microsoft, focusing on six attack vectors: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, and Elevation of privilege.
- **PASTA (Process of Attack Simulation and Threat Analysis):** A risk-centric, evidence-based framework developed by OWASP leaders to discover viable threats.
- **Trike:** A security-focused framework.
- **VAST:** Another threat modeling methodology.
