# PASTA Threat Model Worksheet: Sneaker Company Mobile App

---

## Overview
This threat model evaluates the new mobile application designed for a sneaker company, focusing on connecting buyers and sellers. The assessment follows the seven stages of the PASTA (Process for Attack Simulation and Threat Analysis) framework to identify business objectives, evaluate technical components, analyze potential threats, and propose robust security controls.

---

## PASTA Worksheet

| Stages | Sneaker Company Assessment |
| --- | --- |
| **I. Define business and security objectives** | **Business Objectives:**<br>1. **Seamless User Experience:** Provide an intuitive platform for users to easily sign up, log in, manage accounts, and communicate directly.<br>2. **Data Privacy & Trust:** Prioritize the responsible handling of personal information to build and maintain user confidence.<br>3. **Secure Transactions:** Support multiple payment options for quick sales while ensuring proper, legally compliant payment handling to avoid regulatory issues. |
| **II. Define the technical scope** | **Technologies:** API, PKI (AES/RSA), SHA-256, SQL.<br><br>**Prioritized Technology:** SQL should be evaluated first. The application relies heavily on SQL to store, interact with, and request critical user and inventory data during searches and purchases. Any weakness in the database's query handling poses an immediate risk of injection attacks, which could compromise the entire application's data integrity. |
| **III. Decompose application** | *[Referencing the provided Data Flow Diagram]*<br><br>The application process begins with the **User** initiating a search for sneakers. This request is sent to the **Product search process**, which interacts with the **Database** to retrieve the current inventory. The database then returns the listings to the search process, which displays the results back to the user. |
| **IV. Threat analysis** | **Internal Threats:** A malicious insider or compromised employee account might attempt to alter sneaker listings or access restricted user data.<br><br>**External Threats:** External threat actors conducting SQL injection attacks against the search process, or utilizing social engineering (phishing) to steal user login credentials. |
| **V. Vulnerability analysis** | 1. **Codebase/Database Weaknesses:** The application may lack prepared statements in its SQL queries, making the product search process vulnerable to SQL injection.<br>2. **Authentication Flaws:** The application might rely on weak login credentials or lack multi-factor authentication, leaving user sessions vulnerable to hijacking. |
| **VI. Attack modeling** | *[Referencing the provided Attack Tree Diagram]*<br><br>The primary asset is **User data**. Threat actors could target this via two main branches:<br>1. **SQL Injection:** Exploiting the lack of prepared statements in the database.<br>2. **Session Hijacking:** Exploiting weak login credentials to gain unauthorized account access. |
| **VII. Risk analysis and impact** | **Security Controls:**<br>1. **Prepared Statements & Input Validation:** Implement parameterized queries to neutralize SQL injection attempts.<br>2. **Multi-Factor Authentication (MFA):** Require a second form of verification to prevent session hijacking and unauthorized access.<br>3. **Hashing and Salting:** Utilize strong algorithms like SHA-256 with unique salts to securely store passwords.<br>4. **Role-Based Access Control (RBAC):** Enforce the principle of least privilege so users only have access to the data and functions necessary for their role. |