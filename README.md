## Threat Intelligence–Driven Incident Response & Malware Campaign Analysis

## Overview
This repository documents a hands-on Cyber Threat Intelligence (CTI) laboratory
focused on malware campaign analysis, incident response, and intelligence-driven
decision making using OSINT sources and multiple threat intelligence platforms.

The activity was developed as part of the Digital Forensics and Cyber Threat
Intelligence microcredential (Week 7).

The original report was written in Portuguese, as the course was taught in Portuguese.
This repository aims to demonstrate structured threat analysis, correlation of
multiple intelligence sources, and professional incident response reasoning.

---

## Objectives
- Perform threat intelligence analysis using OSINT platforms
- Correlate malware samples across multiple intelligence sources
- Identify malware family and associated infrastructure
- Extract and validate Indicators of Compromise (IoCs)
- Apply the Diamond Model to characterize the adversary
- Map attacker behavior to the MITRE ATT&CK framework
- Design a simplified incident response playbook
- Demonstrate CTI integration with digital forensics and IR workflows

---

## Scenario Description
A malicious document named `invoice_2025.docm` was identified in a phishing campaign
targeting multiple users.

SHA-256 hash analyzed:
0fcdcaa33c4b5080270c25111312ed1e47304a895790e34c49d6702dcc636fad

The objective was to analyze the sample using open threat intelligence platforms,
correlate findings, and produce a concise threat profile.

---

## Intelligence Sources Used
- VirusTotal
- Hybrid Analysis
- AlienVault OTX
- MalwareBazaar
- AbuseIPDB
- MITRE ATT&CK Framework

Cross-referencing between platforms was used to increase confidence and reduce
false attribution.

---

## Malware Identification
Based on correlation across VirusTotal, OTX, and MalwareBazaar, the analyzed sample
was identified as belonging to the **Agent Tesla** malware family.

Key supporting evidence:
- Exploitation of CVE-2017-11882 in Microsoft Office documents
- SMTP-based data exfiltration
- Known Agent Tesla infrastructure patterns
- Consistent detection labels across multiple platforms

---

## Command and Control (C2) Infrastructure
Identified domains and services associated with the campaign:
- `covid19help[.]top` – payload delivery
- `smtp.viexaisa-gr[.]com:587` – data exfiltration via SMTP
- `ip-api[.]com` – environment discovery (legitimate service abused by malware)

Associated IP addresses were validated across multiple sources and assessed
with confidence scoring.

---

## Indicators of Compromise (IoCs)
### File Hashes
- Primary document hash (SHA-256)
- Dropped executables and scripts

### Network Indicators
- Malicious domains
- SMTP infrastructure used for exfiltration
- Associated IP addresses

### Host-Based Artifacts
- Scheduled task for persistence
- Dropped executables
- Registry modifications
- Defender configuration tampering

---

## Diamond Model Analysis
### Adversary
- Financial cybercriminal operator
- Malware-as-a-Service (Agent Tesla)

### Infrastructure
- Recently registered domain
- External SMTP servers
- Cloud-hosted resources

### Capabilities
- Office exploit delivery
- Credential harvesting
- Scheduled task persistence
- SMTP-based exfiltration
- Defense evasion techniques

### Victim
- End users with vulnerable Microsoft Office installations
- Phishing delivered via e-mail attachments

---

## MITRE ATT&CK Mapping
### Initial Access
- T1566.001 – Phishing: Attachment

### Execution
- T1203 – Exploitation for Client Execution
- T1047 – Windows Management Instrumentation (WMI)

### Persistence
- T1053 – Scheduled Task

### Defense Evasion
- T1562 – Impair Defenses

### Credential Access
- T1056 – Input Capture
- T1214 – Credentials in Registry

### Discovery
- T1016 – Network Discovery
- T1082 – System Information Discovery

### Command and Control
- T1071 – Application Layer Protocol
- T1105 – Ingress Tool Transfer
- T1573 – Encrypted Channel

### Exfiltration
- T1071.003 – Exfiltration Over SMTP

---

## Incident Response Playbook (Simplified)
### Detection & Triage
- Block malicious hashes and domains
- Create SIEM rules for SMTP exfiltration
- Monitor Office exploit indicators

### Containment
- Identify infected endpoints
- Isolate affected systems
- Preserve forensic artifacts

### Eradication
- Remove scheduled tasks and dropped files
- Restore Defender configurations
- Patch vulnerable Office components

### Recovery
- Validate system integrity
- Monitor for residual C2 traffic
- Restore from verified clean backups

### Lessons Learned
- Share IoCs in CTI platforms (TLP:AMBER)
- Update phishing response playbooks
- Improve Office macro and exploit protections

---

## Key Takeaways
- CTI significantly enhances incident response effectiveness
- Cross-source validation increases confidence in attribution
- MITRE ATT&CK enables structured threat understanding
- Playbooks bridge intelligence and operational response
- Intelligence and forensics reinforce each other continuously

---

## Ethical Considerations
- Analysis was performed using public intelligence sources
- No live systems or real users were targeted
- Activities were conducted strictly for educational purposes
- The work aims to improve defensive and investigative capabilities

---

