# Alert Triage Findings

## Investigation Summary

The investigation began after a SIEM generated a High Severity alert for multiple failed SSH authentication attempts against a Linux server.

Initial analysis identified repeated failed login attempts targeting privileged accounts from external IP address **203.0.113.45**.

Further investigation confirmed:

- Successful authentication from the same IP address
- Active SSH session
- Execution of post-compromise reconnaissance commands
- Access to sensitive files
- Successful exfiltration of **passwords.txt** over HTTPS

---

## Indicators of Compromise (IOCs)

### Malicious IP Address

| Indicator | Value |
|-----------|-------|
| Source IP | 203.0.113.45 |

---

### Targeted Accounts

- admin
- root
- analyst (compromised)

---

### Suspicious Commands

- whoami
- pwd
- ls
- cat /etc/passwd
- curl

---

### Sensitive File Accessed

- passwords.txt

---

## Severity

**High**

### Reason

The incident was classified as High Severity due to confirmed unauthorized access and successful data exfiltration.

---

## MITRE ATT&CK Mapping

| Technique | ID |
|-----------|----|
| Brute Force | T1110 |
| Valid Accounts | T1078 |
| Account Discovery | T1087 |
| Data from Local System | T1005 |
| Exfiltration Over Web Service | T1567 |