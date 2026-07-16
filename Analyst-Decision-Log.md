# Analyst Decision Log

## Initial Alert

A SIEM generated a High Severity alert after detecting multiple failed SSH authentication attempts against a Linux server.

---

## Initial Assessment

The repeated failed login attempts appeared consistent with an SSH brute-force attack targeting privileged accounts.

At this stage, there was no evidence of successful authentication or unauthorized access.

### Decision

**Do Not Escalate**

Continue monitoring while gathering additional evidence.

---

## Investigation Update

Additional evidence identified:

- Successful SSH authentication from the same external IP
- Active SSH session
- Authentication history showing the attacker remained logged in
- Execution of reconnaissance commands
- Access to sensitive files
- Successful data exfiltration

---

## Updated Assessment

The investigation confirmed successful account compromise and post-compromise activity.

### Decision

**Escalate Immediately**

Notify Incident Response and begin containment procedures.

---

## Recommended Actions

- Disable compromised analyst account
- Terminate unauthorized SSH session
- Block malicious IP address
- Preserve forensic evidence
- Reset affected credentials
- Continue investigation for additional compromise