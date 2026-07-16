# SOC Alert Triage Investigation Report

## Executive Summary

A Security Information and Event Management (SIEM) alert detected multiple failed SSH authentication attempts targeting a Linux server. The investigation identified repeated login failures originating from a single external IP address, followed by a successful authentication from the same source.

Further investigation confirmed an active SSH session, execution of reconnaissance commands, access to sensitive files, and successful data exfiltration. Based on the available evidence, the incident was classified as **High Severity** due to confirmed unauthorized access and data exfiltration.

Immediate containment actions were recommended to prevent additional damage and preserve forensic evidence.

---

# Investigation Objectives

- Determine whether the SIEM alert represented a true security incident.
- Identify the source of the attack.
- Confirm whether unauthorized access occurred.
- Assess attacker activity after authentication.
- Determine the severity of the incident.
- Recommend containment actions.

---

# Initial Alert

| Field | Value |
|------|-------|
| Alert Name | Multiple Failed SSH Login Attempts |
| Severity | High |
| Source IP | 203.0.113.45 |
| Destination Host | 192.168.64.10 |
| Destination Port | 22 |
| Detection | SIEM Alert |

---

# Investigation Timeline

| Time | Event |
|------|-------|
| 08:11 | Multiple failed SSH login attempts detected |
| 08:12 | Failed authentication attempts continued against administrative accounts |
| 08:22 | Successful SSH login from the same external IP address |
| 08:22 | Active SSH session confirmed |
| 08:23 | Attacker executed reconnaissance commands |
| 08:24 | Sensitive file exfiltrated using HTTPS |
| 08:25 | Incident escalated for containment and response |

---

# Evidence Reviewed

The investigation included analysis of:

- SIEM Alert
- Authentication Logs
- Firewall Logs
- User Session History
- Active SSH Sessions
- Process Activity
- Authentication History
- File Access
- Outbound Network Activity

---

# Investigation Findings

### Authentication Activity

Multiple failed SSH authentication attempts targeted the **admin** and **root** accounts from external IP address **203.0.113.45**.

A successful login was later observed from the same IP address using the **analyst** account, indicating a likely account compromise.

---

### Active Session

Authentication history confirmed that the external IP address remained actively connected to the compromised system.

---

### Attacker Activity

Following authentication, the attacker executed several reconnaissance commands including:

- whoami
- pwd
- ls
- cat /etc/passwd

These commands are consistent with post-compromise enumeration.

---

### Data Access

The investigation identified several files accessible within the analyst's home directory, including:

- report.docx
- inventory.xlsx
- passwords.txt

The file **passwords.txt** was identified as particularly sensitive because it could contain user credentials or other confidential information.

---

### Data Exfiltration

Outbound HTTPS traffic confirmed successful transmission of **passwords.txt** using the `curl` utility to an external destination.

This represents confirmed data exfiltration.

---

# Severity Assessment

**High**

### Justification

The incident was classified as **High Severity** because the investigation confirmed:

- Successful unauthorized authentication
- Active attacker session
- Post-compromise reconnaissance
- Access to sensitive files
- Confirmed data exfiltration

---

# Containment Recommendations

Immediate actions recommended:

- Disable the compromised analyst account.
- Terminate unauthorized SSH sessions.
- Block the malicious source IP address.
- Isolate the affected host if additional malicious activity is observed.
- Preserve logs and forensic evidence.
- Reset credentials associated with the compromised account.
- Investigate additional systems for related activity.

---

# Lessons Learned

- Implement stronger SSH authentication controls.
- Require multi-factor authentication where possible.
- Monitor repeated authentication failures.
- Alert on successful logins following multiple failed attempts.
- Review privileged account activity regularly.
- Store sensitive credential files securely.

---

# Conclusion

The investigation confirmed that the original SIEM alert represented a genuine security incident.

Correlation of authentication logs, firewall logs, active sessions, process activity, file access, and outbound network activity demonstrated that an attacker successfully compromised a user account and exfiltrated sensitive information.

Prompt detection, escalation, and containment are essential to minimizing the impact of incidents of this nature.