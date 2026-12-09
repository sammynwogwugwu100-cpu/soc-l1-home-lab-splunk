# Incident Report - Malware C2 Connection

Severity: Critical
Attacker IP: 185.220.101.5
Victim Host: DESKTOP-OQLP5H3
Attacker Scan IP: 45.155.204.10

Timeline:
1. Port Scan - Attacker scanned multiple ports
2. SSH Brute Force - Tried to guess passwords
3. Multiple Failed Logins - Login attempts failed
4. C2 Connection - Host connected to 185.220.101.5
5. DNS Tunnelling - Suspected data exfiltration via DNS

L1 Actions Taken:
- Blocked IPs 45.155.204.10 and 185.220.101.5
- Isolated host DESKTOP-OQLP5H3
- Escalated to L2 for malware analysis

Recommendation:
- Reset compromised credentials
- Full malware scan on host
- Monitor for further C2 traffic
