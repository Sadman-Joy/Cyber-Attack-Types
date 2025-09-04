# Cyber Attack Types – Comprehensive List

![License](https://img.shields.io/badge/license-MIT-green.svg)
![Contributions](https://img.shields.io/badge/contributions-welcome-brightgreen.svg)
![Security](https://img.shields.io/badge/focus-cybersecurity-blue.svg)

A reference of **76 types of cyber attacks** with brief descriptions, grouped by category for quick access.

---

## Table of Contents
- [A. Malware Family](#a-malware-family)
- [B. Social Engineering](#b-social-engineering)
- [C. Credential and Authentication Attacks](#c-credential-and-authentication-attacks)
- [D. Network and Interception Attacks](#d-network-and-interception-attacks)
- [E. Availability and Disruption Attacks](#e-availability-and-disruption-attacks)
- [F. Web Application Attacks](#f-web-application-attacks)
- [G. Exploitation and Privilege Escalation](#g-exploitation-and-privilege-escalation)
- [H. Supply Chain and Third-Party Risks](#h-supply-chain-and-third-party-risks)
- [I. Cloud, API & Infrastructure Attacks](#i-cloud-api--infrastructure-attacks)
- [J. Cryptographic and Data Attacks](#j-cryptographic-and-data-attacks)
- [K. Emerging and Advanced Threats](#k-emerging-and-advanced-threats)
- [L. Financial and Fraud Schemes](#l-financial-and-fraud-schemes)
- [M. Actor-Driven Attacks](#m-actor-driven-attacks)
- [Sources & References](#sources--references)
- [Usage](#usage)
- [License](#license)

---

## A. Malware Family
1. Virus – Self-replicating code that infects programs/files.  
2. Worm – Propagates across networks without user action.  
3. Trojan – Disguised as legitimate software to trick users.  
4. Ransomware – Encrypts data and demands ransom.  
5. Spyware – Secretly collects user data.  
6. Adware – Displays intrusive ads, sometimes malicious.  
7. Cryptojacker – Uses victim's resources to mine cryptocurrency.  
8. Rootkit – Hides presence of malicious processes.  
9. Bootkit – Infects boot process or firmware.  
10. Fileless Malware – Resides in memory, avoids detection.  
11. Backdoor – Grants remote access to attackers.  
12. Botnet Agent – Turns devices into bots for DDoS or spam.

---

## B. Social Engineering
13. Phishing – Fake emails trick users into revealing data.  
14. Spear-Phishing – Highly targeted phishing.  
15. Whaling – Phishing executives or high-value targets.  
16. Business Email Compromise – Fraud via compromised email.  
17. Pretexting – Fabricated scenarios to gain information.  
18. Quid Pro Quo – Exchange of service for information.  
19. Baiting – Promising rewards to lure victims.  
20. Tailgating/Piggybacking – Following into restricted areas.  
21. Watering-Hole – Compromising trusted websites.

---

## C. Credential and Authentication Attacks
22. Brute-Force Attack – Trying multiple password combinations.  
23. Password Spraying – Using common passwords across many accounts.  
24. Credential Stuffing – Using stolen credentials from other breaches.  
25. Session Hijacking – Stealing session tokens to impersonate users.  
26. Pass-the-Hash/Ticket – Using captured authentication tokens.  
27. SIM Swapping – Hijacking phone numbers for MFA bypass.  
28. MFA Bypass/Token Theft – Social engineering or phishing of MFA codes.

---

## D. Network and Interception Attacks
29. Man-in-the-Middle (MITM) – Intercepting communication streams.  
30. ARP Spoofing – Sending fake ARP responses to redirect traffic.  
31. DNS Spoofing – Altering DNS to redirect to malicious sites.  
32. Eavesdropping – Capturing network traffic.  
33. Replay Attack – Reusing captured data to repeat actions.  
34. Evil-Twin Wi-Fi – Rogue hotspot mimicking a real one.  
35. Man-in-the-Browser – Malware modifies browser data in transit.

---

## E. Availability and Disruption Attacks
36. Denial-of-Service (DoS) – Overloading system resources.  
37. Distributed DoS (DDoS) – Large-scale DoS via botnets.  
38. Ransom DDoS – Threat of DDoS unless ransom paid.  
39. Logic Bomb – Malicious code triggered by specific conditions.

---

## F. Web Application Attacks
40. SQL Injection – Injecting SQL to manipulate databases.  
41. Cross-Site Scripting (XSS) – Injecting malicious scripts.  
42. Cross-Site Request Forgery (CSRF) – Trick browsers into unintended actions.  
43. Directory Traversal – Accessing files outside allowed directories.  
44. Remote Code Execution (RCE) – Running attacker code remotely.  
45. XML External Entity (XXE) – Abusing XML parsers for attacks.  
46. Insecure Deserialization – Executing code through crafted objects.  
47. Server-Side Request Forgery (SSRF) – Making server-side calls to internal systems.  
48. Clickjacking – Deceptive UI tricking users to click hidden elements.  
49. Mass Assignment/Parameter Tampering – Modifying parameters to gain privileges.

---

## G. Exploitation and Privilege Escalation
50. Zero-Day Exploit – Using unpatched vulnerabilities.  
51. Buffer Overflow – Writing beyond memory limits to hijack flow.  
52. Return-Oriented Programming (ROP) – Reusing code fragments to execute payloads.  
53. DLL Hijacking – Loading malicious libraries instead of safe ones.  
54. Privilege Escalation – Gaining elevated permissions.

---

## H. Supply Chain and Third-Party Risks
55. Software Supply-Chain Compromise – Tampering with vendor updates or source code.  
56. Dependency Poisoning/Typosquatting – Publishing malicious packages.  
57. Third-Party Vendor Compromise – Breaching suppliers to attack clients.

---

## I. Cloud, API & Infrastructure Attacks
58. Cloud Misconfiguration – Public storage buckets or lax IAM.  
59. API Abuse – Exploiting weak API controls.  
60. Container Escape – Breaking from container to host.  
61. Metadata Service Exploitation – Harvesting cloud credentials via SSRF.

---

## J. Cryptographic and Data Attacks
62. Cryptographic Attacks – Exploiting weaknesses in encryption.  
63. Data Exfiltration – Unauthorized extraction of sensitive data.  
64. Keylogging – Capturing keystrokes for credentials.  
65. Cold-Boot/Memory Scraping – Extracting data from RAM.

---

## K. Emerging and Advanced Threats
66. Fileless & Living-off-the-Land – Using legitimate tools for malicious activity.  
67. Firmware/BIOS Attacks – Infecting system firmware for persistence.  
68. IoT Attacks – Exploiting weak IoT device security.  
69. Side-Channel Attacks – Deriving secrets via power/timing leaks.  
70. Deepfake/Synthetic Identity – Using AI to impersonate victims.  
71. Prompt Injection & AI Model Attacks – Exploiting AI models to perform harmful tasks.

---

## L. Financial and Fraud Schemes
72. Card Skimming/POS Malware – Stealing card data at terminals.  
73. Crypto Scams/Rug Pulls – Fraudulent cryptocurrency projects.  
74. Investment/Romance Scams – Social scams for financial gain.

---

## M. Actor-Driven Attacks
75. Advanced Persistent Threats (APTs) – State-sponsored, long-term campaigns.  
76. Insider Threat – Malicious or negligent insider actions.

---

## Sources & References
- [MITRE ATT&CK Framework](https://attack.mitre.org)
- [OWASP Top Ten](https://owasp.org/Top10/)
- [CISA Cybersecurity Alerts](https://www.cisa.gov)
- [NIST Glossary](https://csrc.nist.gov/glossary)

---

## Usage
- Training material for security teams and students.  
- Knowledge base for building detection and mitigation strategies.  
- Resource for workshops and awareness programs.

---

## License
This repository is licensed under the [MIT License](LICENSE).
