# SOC Alert Triage Investigation

## Overview

This project simulates a real-world Security Operations Center (SOC) investigation involving a high-severity SSH brute-force attack. The investigation follows the complete incident lifecycle, from receiving the initial SIEM alert through evidence collection, analysis, escalation, containment recommendations, and final reporting.

Unlike previous projects focused on individual tools, this investigation demonstrates how multiple evidence sources are correlated to determine whether an alert represents a true security incident.

---

## Scenario

A SIEM generated a high-severity alert after detecting multiple failed SSH authentication attempts against a Linux server.

During the investigation, additional evidence revealed:

- Successful authentication from the same external IP address
- Active SSH session
- Command execution by the attacker
- Access to sensitive files
- Successful data exfiltration

The objective was to determine whether the alert represented a true compromise and recommend appropriate containment actions.

---

## Objectives

- Analyze a SIEM security alert
- Investigate authentication activity
- Correlate firewall and system logs
- Review active user sessions
- Analyze process activity
- Build an investigation timeline
- Determine incident severity
- Recommend containment actions
- Produce professional SOC documentation

---

## Evidence Sources

- SIEM Alert
- Authentication Logs
- Firewall Logs
- User Session History
- Active SSH Sessions
- Process Activity
- File Access
- Network Activity

---

## Skills Demonstrated

- SOC Alert Triage
- Incident Investigation
- Log Analysis
- Timeline Reconstruction
- IOC Identification
- Evidence Correlation
- Incident Severity Assessment
- Security Documentation

---

## Repository Structure

```text
SOC-Alert-Triage-Investigation/
│
├── Evidence/
├── Screenshots/
├── README.md
├── Incident-Report.md
├── Alert-Triage-Findings.md
├── Analyst-Decision-Log.md
├── Timeline.md
├── LICENSE
└── .gitignore
```

---

## MITRE ATT&CK Mapping

| Technique | ID |
|-----------|----|
| Brute Force | T1110 |
| Valid Accounts | T1078 |
| Account Discovery | T1087 |
| Data from Local System | T1005 |
| Exfiltration Over Web Service | T1567 |

---

## Author

**Hammed Gado**

Aspiring SOC Analyst | Blue Team | Incident Response | Threat Detection