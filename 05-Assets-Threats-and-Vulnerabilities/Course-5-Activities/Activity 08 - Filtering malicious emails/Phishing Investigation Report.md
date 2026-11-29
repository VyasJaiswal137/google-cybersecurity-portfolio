# Spear Phishing Investigation Report

---

## Scenario Overview

An executive at Imaginary Bank received a suspicious email claiming to be from the company's board of directors. The message urged the executive to install new collaboration software called "ExecuTalk," even though it had never been discussed in previous board meetings. Suspecting a phishing attempt, the executive forwarded the email to the security team for analysis. 

---

## Step 1: Analyze Suspicious Email

An initial review of the message reveals several red flags indicating a phishing attack. The sender's email address uses a public domain (`@gmail.org`) rather than the bank's official corporate domain. Additionally, the subject line and body are riddled with spelling and grammatical errors, such as "Conglaturations," "Downlode," "You are been added," and "ecsecutiv's." The message also employs high-pressure tactics, demanding immediate action by stating the invitation will expire in 48 hours.

---

## Step 2: Examine Sender's Information

A closer look at the email header provides further evidence of malicious intent. 

| Header Field | Value | Analysis |
| --- | --- | --- |
| **From** | `imaginarybank@gmail.org` | The sender is using a free, personal email service, not the organization's domain. |
| **Sent** | `Saturday, December 21, 2019 15:05:05` | Sent on a weekend, which is unusual for official corporate communications. |
| **To** | `cfo@imaginarybank.com` | A highly targeted attack (spear phishing) directed at a senior executive. |
| **Subject** | `RE: You are been added to an ecsecutiv's groups` | The "RE:" prefix attempts to fake an ongoing thread, but the poor grammar betrays the disguise. |

---

## Step 3: Review the Body Message for Clues

The threat actor employed three primary techniques to make the message appear legitimate:

1. **Brand Impersonation:** The email mimics official communication by including the ExecuTalk name, using a copyright symbol (©), and listing standard operating systems (Mac®, Windows®, Android™) to look like a professional software invitation.
2. **Sense of Urgency:** The attacker attempts to rush the executive into making a poor decision by stating the invitation expires in 48 hours.
3. **Psychological Manipulation:** The message uses flattery and a sense of belonging—"Conglaturations! You have been added to a collaboration group 'Execs'"—to trick the target into acting without verifying the source. 

---

## Step 4: Investigate Download Options

The download links in the email redirect to a suspicious login form.

<p align="center">
  <img src="./Website.png" alt="PhishingWebsite!" width="700">
</p>

When inspecting the URL of the login form, it reads `my.site.net/pwnexecs/`. This domain has no relation to legitimate software companies. The directory name "pwnexecs" strongly suggests malicious intent, using a common abbreviation for "pwned executives." Furthermore, the presence of a "Continue with Google" button on this generic form is a common tactic used to harvest third-party authentication credentials. The message should immediately be quarantined, and the executive should be advised not to click any further links.
