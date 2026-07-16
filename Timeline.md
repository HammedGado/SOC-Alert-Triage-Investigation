# Incident Timeline

| Time | Event |
|------|-------|
| 08:11 | SIEM detects multiple failed SSH login attempts |
| 08:12 | Repeated failed authentication attempts against admin and root |
| 08:22 | Successful SSH login from 203.0.113.45 |
| 08:22 | Active SSH session confirmed |
| 08:23 | Attacker executes reconnaissance commands (whoami, pwd, ls, cat /etc/passwd) |
| 08:24 | passwords.txt exfiltrated using curl over HTTPS |
| 08:25 | Incident escalated to Incident Response |
| 08:26 | Containment actions recommended |