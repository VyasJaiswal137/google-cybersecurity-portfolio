# Parking Lot USB Exercise

---

## Scenario

The investigation begins when a security team member at Rhetorical Hospital discovers a branded USB drive in the parking lot. The drive is safely inspected using a virtualized environment disconnected from the hospital's network to prevent potential infections. The contents reveal a mix of personal and professional files belonging to Jorge Bailey, the hospital's human resources manager.

---

## Worksheet Analysis

| Section | Analysis |
| --- | --- |
| **Contents** | The USB drive contains a concerning blend of personal and work-related data. It holds personal files like family photos, wedding planning documents, and a resume, alongside highly sensitive hospital data including employee shift schedules, a new hire letter, and annual budget trackers. Storing personal and proprietary work files together significantly increases the risk of accidental or malicious exposure. |
| **Attacker mindset** | A threat actor gaining access to this drive could exploit the personal data, such as wedding details, to target Jorge or his relatives with social engineering attacks. More critically, the hospital's shift schedules and budget files provide direct insight into organizational operations, potentially enabling unauthorized access to the business or facilitating insider threats. |
| **Risk analysis** | Even without malicious code, this device represents a significant risk through USB baiting, where attackers leave infected drives for employees to plug in. If infected, hidden malware like keyloggers or ransomware could establish a backdoor into the hospital network. To mitigate these attacks, organizations should implement managerial controls like mandatory cybersecurity awareness training. Additionally, technical controls such as endpoint protection and restricting USB port access, alongside operational policies enforcing the strict separation of personal and corporate devices, are essential. |