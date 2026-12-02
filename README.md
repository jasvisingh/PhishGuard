# 🛡️ PhishGuard – Complete Phishing Security & Awareness Hub

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Cybersecurity-Phishing%20Defense-blue?style=for-the-badge](https://img.shields.io/badge/Cybersecurity-Phishing%20Defense-blue?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/SOC-Analysis-red?style=for-the-badge](https://img.shields.io/badge/SOC-Analysis-red?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Security-Awareness-green?style=for-the-badge](https://img.shields.io/badge/Security-Awareness-green?style=for-the-badge)" />
&#x20; \<img src="[https://img.shields.io/badge/Status-Learning%20%26%20Development-orange?style=for-the-badge](https://img.shields.io/badge/Status-Learning%20%26%20Development-orange?style=for-the-badge)" />
\</p>

## 📌 About This Repository

Welcome to **PhishGuard**, a comprehensive cybersecurity learning and practical resource repository focused on phishing attacks, phishing detection, email security, social engineering, threat intelligence, SOC investigation, and employee security awareness.

Phishing is one of the most common techniques used by cybercriminals to steal sensitive information, compromise accounts, distribute malware, and gain unauthorized access to organizational systems.

This repository aims to understand phishing from both perspectives:

- **Attacker perspective:** Understanding how phishing and social engineering attacks work, their techniques, and the psychological principles they exploit.
- **Defender perspective:** Learning how to detect, investigate, prevent, report, and respond to phishing incidents.

The objective is to develop practical cybersecurity knowledge relevant to SOC Analysts, Security Analysts, Incident Responders, Penetration Testers, and cybersecurity professionals.

---

## 🎯 Objectives

- Understand phishing attacks and their methodologies.
- Identify different types of phishing attacks.
- Analyze suspicious emails and email headers.
- Investigate malicious URLs and domains.
- Understand email spoofing and domain impersonation.
- Learn SPF, DKIM, and DMARC.
- Perform phishing threat intelligence investigations.
- Develop phishing detection techniques.
- Understand SIEM-based phishing detection.
- Conduct authorized phishing awareness simulations.
- Train employees to recognize suspicious emails.
- Develop incident response procedures.
- Understand phishing-related MITRE ATT&CK techniques.

---

# 📚 1. Understanding Phishing

Phishing is a social engineering technique in which attackers impersonate trusted individuals, organizations, or services to manipulate victims into revealing sensitive information or performing unsafe actions.

### Common objectives of phishing

- Credential theft
- Financial fraud
- Identity theft
- Malware distribution
- Business Email Compromise (BEC)
- Unauthorized account access
- Data exfiltration
- Ransomware delivery

### How phishing works

1. Attacker selects a target.
2. Attacker creates an impersonation or deceptive message.
3. Victim receives an email, SMS, call, or social media message.
4. Victim interacts with the message.
5. Sensitive information may be exposed or malware may execute.
6. Attacker attempts to exploit the compromised account or system.

---

# 🎣 2. Types of Phishing Attacks

| Attack                    | Description                                                       |
| ------------------------- | ----------------------------------------------------------------- |
| Email Phishing            | Fraudulent emails impersonating trusted organizations             |
| Spear Phishing            | Targeted phishing against a specific individual                   |
| Whaling                   | Phishing targeting senior executives                              |
| Clone Phishing            | Copying a legitimate message and replacing its link or attachment |
| Business Email Compromise | Impersonating executives, suppliers, or business partners         |
| Smishing                  | Phishing through SMS messages                                     |
| Vishing                   | Phishing through voice calls                                      |
| Angler Phishing           | Impersonation through social media                                |
| QR Phishing (Quishing)    | Malicious QR codes leading to fraudulent destinations             |
| Search Engine Phishing    | Fraudulent websites promoted through search results               |
| OAuth Consent Phishing    | Tricking users into granting malicious application permissions    |
| Calendar Phishing         | Using fraudulent calendar invitations and event links             |

### Social Engineering Techniques

- Urgency and time pressure
- Fear and intimidation
- Authority impersonation
- Curiosity and rewards
- Trust exploitation
- Financial incentives
- Familiarity and impersonation
- Confidentiality pressure

---

# 📧 3. Phishing Email Analysis

Email analysis is an important skill for SOC Analysts.

A security analyst should understand the sender, message, headers, URLs, attachments, authentication results, and other indicators.

### Important email fields

| Field       | Purpose                                            |
| ----------- | -------------------------------------------------- |
| From        | Displays the sender                                |
| Reply-To    | Specifies where replies are directed               |
| Return-Path | Indicates the envelope sender                      |
| Received    | Records mail server routing information            |
| Subject     | Email subject                                      |
| Message-ID  | Identifies an email message                        |
| SPF         | Helps validate authorized sending servers          |
| DKIM        | Verifies a cryptographic email signature           |
| DMARC       | Applies domain authentication and alignment policy |

### Email Header Analysis

Important things to investigate:

- Sender address mismatch
- Suspicious Reply-To address
- Unexpected sending infrastructure
- Authentication failures
- Unusual Received headers
- Message-ID inconsistencies
- Domain impersonation
- Suspicious attachment names

### Tools for Email Analysis

- MXToolbox
- Google Admin Toolbox Messageheader
- Microsoft Message Header Analyzer
- Thunderbird
- Python email library
- CyberChef

---

# 🔐 4. Email Authentication: SPF, DKIM & DMARC

### SPF – Sender Policy Framework

SPF specifies which mail servers are authorized to send emails for a domain.

### DKIM – DomainKeys Identified Mail

DKIM uses cryptographic signatures to help verify email integrity and domain association.

### DMARC – Domain-based Message Authentication, Reporting and Conformance

DMARC builds on SPF and DKIM and provides domain owners with policies and reporting mechanisms.

| Technology | Main purpose                                    |
| ---------- | ----------------------------------------------- |
| SPF        | Authorized sending servers                      |
| DKIM       | Cryptographic message signature                 |
| DMARC      | Authentication alignment and policy enforcement |

Understanding these technologies is essential for investigating email spoofing.

---

# 🌐 5. Phishing URL Analysis

Malicious URLs may be designed to impersonate legitimate websites, redirect victims, or distribute malware.

### Common URL indicators

- Typosquatting
- Lookalike domains
- Suspicious subdomains
- URL shorteners
- Unusual top-level domains
- Excessive redirects
- Encoded URL parameters
- IP-address-based URLs
- Homograph and IDN attacks

### URL Analysis Tools

| Tool                 | Purpose                         |
| -------------------- | ------------------------------- |
| VirusTotal           | URL and file reputation         |
| URLScan.io           | Website and URL analysis        |
| Google Safe Browsing | Unsafe URL checks               |
| WHOIS                | Domain registration information |
| DNSdumpster          | DNS reconnaissance              |
| CyberChef            | Data decoding and analysis      |
| URLhaus              | Malicious URL intelligence      |

**Important:** Never open suspicious URLs directly on your personal computer. Use approved analysis environments and reputation services.

---

# 📎 6. Attachment Analysis

Phishing emails may contain malicious or suspicious attachments.

### Common attachment formats

- PDF
- DOC / DOCX
- XLS / XLSX
- ZIP
- RAR
- ISO
- IMG
- EXE
- JS
- HTA
- LNK

### Things to investigate

- File extension and actual file type
- File hash
- Embedded URLs
- Macro presence
- Embedded scripts
- File metadata
- Suspicious archive contents
- Malware indicators

### Useful Tools

- VirusTotal
- Hybrid Analysis
- ANY.RUN
- REMnux
- CAPE Sandbox
- Microsoft Defender

Do not execute unknown attachments outside an authorized malware-analysis sandbox.

---

# 🧠 7. Understanding Phishing Attack Methodology

Learn how phishing campaigns are planned and executed so that defenders can recognize and prevent them.

Topics:

- Target reconnaissance
- Domain impersonation
- Email spoofing
- Social engineering
- URL manipulation
- Redirect abuse
- Credential-harvesting concepts
- Malware delivery
- Account compromise
- Persistence after compromise
- Data exfiltration

This section focuses on understanding attack patterns and their defensive indicators.

---

# 🏢 8. Business Email Compromise (BEC)

Business Email Compromise is a targeted fraud technique in which attackers impersonate or compromise business email accounts.

### Common BEC scenarios

1. CEO fraud
2. Fake invoice requests
3. Supplier payment redirection
4. Payroll diversion
5. Executive impersonation
6. Vendor impersonation

### BEC Detection Checklist

- Unexpected payment requests
- Changes to bank account details
- Unusual sender addresses
- Requests to bypass approval processes
- Unusual communication patterns
- Unexpected confidentiality requests

### Recommended Controls

- MFA
- Payment verification procedures
- Email authentication
- Least privilege
- Mailbox auditing
- User awareness training
- Out-of-band verification

---

# 🔎 9. Phishing Detection Techniques

Phishing detection combines technical indicators, threat intelligence, email authentication, user reports, and behavioral analysis.

### Email-based detection

- Sender reputation
- Domain reputation
- SPF/DKIM/DMARC results
- Suspicious attachments
- URL reputation
- Message content analysis
- Sender-recipient relationship

### Network-based detection

- DNS queries
- HTTP/HTTPS connections
- Suspicious redirects
- Connections to known malicious domains
- Unusual outbound traffic
- Newly observed domains

### Endpoint-based detection

- Suspicious browser activity
- Unexpected processes
- Unusual PowerShell activity
- Credential access alerts
- Suspicious downloads
- Malware execution indicators

---

# 🛠️ 10. Phishing Investigation Tools

## Email Analysis

- Thunderbird
- MXToolbox
- CyberChef
- Microsoft Message Header Analyzer

## Network Analysis

- Wireshark
- TCPDump
- Zeek
- NetworkMiner

## Threat Intelligence

- VirusTotal
- URLScan.io
- AbuseIPDB
- AlienVault OTX
- URLhaus
- OpenCTI

## SOC and SIEM

- Splunk
- Wazuh
- Microsoft Sentinel
- Elastic Security

## Malware Analysis

- REMnux
- FLARE-VM
- ANY.RUN
- CAPE Sandbox

## Network Security

- Nmap
- Suricata
- Snort

---

# 📊 11. SOC Analyst: Phishing Incident Investigation

A SOC Analyst should follow a structured investigation process.

### Incident Investigation Workflow

**Step 1 – Alert Identification**

- Receive phishing alert.
- Review employee-reported email.
- Check email security gateway alerts.

**Step 2 – Email Investigation**

- Analyze sender and Reply-To.
- Inspect email headers.
- Review SPF, DKIM and DMARC.
- Identify suspicious URLs and attachments.

**Step 3 – Threat Intelligence**

- Check domain reputation.
- Investigate IP addresses.
- Analyze file hashes.
- Search known threat intelligence sources.

**Step 4 – Scope Assessment**

- Identify affected recipients.
- Check whether the email was opened.
- Determine whether a link was clicked.
- Check whether credentials or sensitive information were exposed.

**Step 5 – Containment**

- Quarantine or remove malicious emails.
- Block confirmed malicious indicators.
- Disable or secure compromised accounts where appropriate.
- Revoke active sessions when necessary.

**Step 6 – Recovery**

- Reset compromised credentials.
- Restore affected systems.
- Remove malicious persistence.
- Verify system security.

**Step 7 – Reporting**

- Document findings.
- Record indicators of compromise.
- Prepare incident reports.
- Recommend preventive controls.

---

# 👨‍🏫 12. Employee Phishing Awareness Training

One major objective of this project is to educate employees about phishing.

### Employee Training Modules

| Module | Training topic                     |
| ------ | ---------------------------------- |
| 1      | Introduction to phishing           |
| 2      | Identifying suspicious emails      |
| 3      | Recognizing sender impersonation   |
| 4      | Identifying malicious links        |
| 5      | Suspicious attachments             |
| 6      | Password and MFA security          |
| 7      | Business Email Compromise          |
| 8      | QR code phishing                   |
| 9      | Reporting suspicious emails        |
| 10     | Incident response responsibilities |

### The 10-Second Email Inspection Checklist

Before interacting with an email, employees should ask:

1. Do I recognize the sender?
2. Does the sender's actual email address match the claimed organization?
3. Was I expecting this email?
4. Is it creating unnecessary urgency?
5. Is the link destination trustworthy?
6. Is the attachment expected?
7. Is it asking for credentials or financial information?
8. Does the request follow normal company procedures?
9. Can I verify the request independently?
10. Should I report this email?

### Employee Reporting Procedure

Employees should:

- Avoid clicking suspicious links.
- Avoid opening unexpected attachments.
- Avoid replying to suspicious messages.
- Use the organization's phishing-reporting mechanism.
- Contact the IT or SOC team.
- Follow incident response instructions.

---

# 🧪 13. Authorized Phishing Simulation

Phishing simulations help organizations measure employee awareness and identify areas requiring additional training.

**Simulation objectives:**

- Measure phishing awareness.
- Understand employee response patterns.
- Evaluate reporting behavior.
- Identify training requirements.
- Improve organizational security awareness.

### Simulation Scenarios

- Fake HR policy notification
- Simulated document-sharing notification
- Fake delivery notification
- Simulated payroll notification
- Fake account-security notification
- Simulated invoice notification

### Simulation Metrics

| Metric                  | Meaning                                       |
| ----------------------- | --------------------------------------------- |
| Delivery Rate           | Percentage of emails delivered                |
| Open Rate               | Percentage of emails opened, where measurable |
| Click Rate              | Percentage of recipients who clicked          |
| Reporting Rate          | Percentage who reported the email             |
| Submission Attempt Rate | Percentage who attempted the simulated form   |
| Training Completion     | Percentage who completed the awareness lesson |

### Ethical Simulation Rules

- Obtain written authorization.
- Use an approved employee test group.
- Clearly define the simulation period.
- Do not collect real passwords.
- Do not store sensitive personal information.
- Use a safe training landing page.
- Do not deploy malware.
- Avoid punitive employee scoring.
- Provide immediate educational feedback.
- Protect employee privacy.

---

# 🧬 14. MITRE ATT&CK – Phishing Techniques

MITRE ATT&CK provides a framework for understanding adversary behavior.

Important phishing-related techniques include:

| Technique                         | ID        | Description                           |
| --------------------------------- | --------- | ------------------------------------- |
| Phishing                          | T1566     | Adversaries use phishing techniques   |
| Spearphishing Attachment          | T1566.001 | Phishing using malicious attachments  |
| Spearphishing Link                | T1566.002 | Phishing using malicious links        |
| Spearphishing via Service         | T1566.003 | Phishing through third-party services |
| Spearphishing Voice               | T1566.004 | Phishing through voice communications |
| User Execution                    | T1204     | User interaction leading to execution |
| Exploitation for Client Execution | T1203     | Exploitation of client applications   |

Reference: [https://attack.mitre.org/techniques/T1566/](https://attack.mitre.org/techniques/T1566/)

---

# 📁 15. Practical Projects and Labs

The following projects can be developed as practical cybersecurity exercises.

| No. | Project                              | Skills                      |
| --- | ------------------------------------ | --------------------------- |
| 1   | Phishing Email Header Analyzer       | Python, email security      |
| 2   | Phishing URL Detection System        | Python, ML                  |
| 3   | Email IOC Extractor                  | Python, threat intelligence |
| 4   | Phishing Awareness Training Platform | Flask, HTML, CSS            |
| 5   | Authorized Phishing Simulation Lab   | GoPhish, reporting          |
| 6   | Suspicious Email Investigation       | Wireshark, email analysis   |
| 7   | Phishing Detection with Splunk       | SIEM, SPL                   |
| 8   | BEC Investigation Case Study         | SOC investigation           |
| 9   | Phishing Incident Response Playbook  | Incident response           |
| 10  | Employee Awareness Dashboard         | Python, analytics           |

All practical simulations should use authorized test environments and synthetic data.

---

# 📊 16. Splunk – Phishing Detection

SIEM platforms help SOC teams investigate phishing-related events by correlating email, identity, endpoint, and network telemetry.

### Example investigation use cases

- Multiple failed authentication attempts.
- Suspicious email sender domains.
- Unusual login locations.
- Repeated access attempts after a phishing event.
- Suspicious DNS lookups.
- Unusual file downloads.

### Example SPL: Failed Login Investigation

```spl
index=* ("failed login" OR "authentication failure")
| stats count by user, src_ip
| sort - count
```

### Example SPL: Suspicious Domain Investigation

```spl
index=* 
| search domain="example-suspicious.test"
| stats count by src_ip, dest_ip, user
```

These are starting templates. Adapt the field names and indexes to your actual log sources.

---

# 🛡️ 17. Phishing Prevention Best Practices

## For Individuals

- Enable MFA.
- Use a password manager.
- Verify unexpected requests.
- Avoid unknown attachments.
- Check URLs before visiting websites.
- Keep software updated.
- Report suspicious messages.

## For Organizations

- Deploy secure email gateways.
- Configure SPF, DKIM, and DMARC.
- Implement MFA.
- Deploy endpoint detection and response.
- Monitor email and authentication logs.
- Conduct employee awareness training.
- Apply least privilege.
- Maintain tested backups.
- Establish incident response procedures.

---

# 📋 18. Phishing Incident Report Template

Every SOC Analyst should know how to document a phishing incident.

### Incident Information

- Incident ID:
- Date and Time:
- Reported By:
- Affected Employee:
- Email Subject:
- Sender Address:
- Sender Domain:
- Source IP:
- Suspicious URLs:
- Attachment Name:
- File Hash:

### Investigation Findings

- Email authentication results:
- URL reputation:
- Attachment analysis:
- Affected users:
- Click activity:
- Credential exposure:
- Endpoint activity:
- Indicators of Compromise:

### Response Actions

- Email quarantined:
- Account secured:
- Sessions revoked:
- Indicators blocked:
- Endpoint investigated:
- Employees notified:

### Final Assessment

- Severity:
- Impact:
- Root Cause:
- Recommended Improvements:
- Analyst Notes:

---

# 📚 19. Learning Resources

### Frameworks and Official Documentation

- MITRE ATT&CK: [https://attack.mitre.org/](https://attack.mitre.org/)
- CISA: [https://www.cisa.gov/](https://www.cisa.gov/)
- NIST: [https://www.nist.gov/cybersecurity](https://www.nist.gov/cybersecurity)
- OWASP: [https://owasp.org/](https://owasp.org/)
- Microsoft Security Documentation: [https://learn.microsoft.com/security/](https://learn.microsoft.com/security/)

### Threat Intelligence Platforms

- VirusTotal: [https://www.virustotal.com/](https://www.virustotal.com/)
- URLScan: [https://urlscan.io/](https://urlscan.io/)
- AbuseIPDB: [https://www.abuseipdb.com/](https://www.abuseipdb.com/)
- AlienVault OTX: [https://otx.alienvault.com/](https://otx.alienvault.com/)
- URLhaus: [https://urlhaus.abuse.ch/](https://urlhaus.abuse.ch/)

### Practical Learning

- GoPhish: [https://github.com/gophish/gophish](https://github.com/gophish/gophish)
- CyberChef: [https://github.com/gchq/CyberChef](https://github.com/gchq/CyberChef)
- Wireshark: [https://www.wireshark.org/](https://www.wireshark.org/)
- Splunk: [https://www.splunk.com/](https://www.splunk.com/)

---

# 🚀 20. Future Improvements

Planned features and development goals:

- [ ] Automated email header analysis.
- [ ] Phishing URL risk scoring.
- [ ] Email IOC extraction.
- [ ] Threat intelligence API integration.
- [ ] Automated phishing investigation reports.
- [ ] Splunk integration.
- [ ] Employee training dashboard.
- [ ] Authorized phishing simulation module.
- [ ] MITRE ATT&CK mapping.
- [ ] Incident response workflow automation.
- [ ] Email attachment metadata analysis.
- [ ] Machine learning-based phishing classification.

---

# ⚖️ Disclaimer

This repository is intended strictly for cybersecurity education, defensive research, security awareness, and authorized security testing.

All simulations must be conducted in controlled environments with appropriate authorization.

This project does not authorize credential theft, unauthorized access, malware deployment, impersonation of real organizations, or collection of actual employee passwords.

Use synthetic data, safe test domains, and isolated lab environments for practical exercises.

---

# 👨‍💻 Author

**Jasvi Singh Sambyal**

Aspiring Cybersecurity Professional | SOC Analyst | Ethical Hacking | Network Security

Areas of Interest:

- Security Operations Center (SOC)
- Threat Intelligence
- Network Security
- Phishing Analysis
- Incident Response
- Vulnerability Assessment

Tools I am learning and exploring:

- Nmap
- Wireshark
- Burp Suite
- Metasploit
- Splunk
- Python
- Kali Linux

---

⭐ If this repository helps you understand phishing attacks and improve your defensive security skills, consider starring it and contributing to its educational content.

**Learn. Analyze. Detect. Defend.**
