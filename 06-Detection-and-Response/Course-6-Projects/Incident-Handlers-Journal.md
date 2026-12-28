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