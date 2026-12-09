# 🛡️ SOC L1 Home Lab - Splunk SIEM

Built a Home SOC to detect and investigate real attacks like a L1 SOC Analyst.

## Architecture
Wireshark (Packets) + Sysmon (Endpoint) + IDS Alerts -> Splunk SIEM -> Triage & Response

## Data Sources
- packets.csv - 30,311 events - Network traffic
- sysmon.csv - 5,000 events - Endpoint activity
- ids.csv - 500 events - IDS Alerts

Host Monitored: DESKTOP-OQLP5H3

## Malicious Activities Detected
1. Port Scan Detected - HIGH - Attacker 45.155.204.10 scanned ports 21,22,23,80,443,3389
2. SSH Brute Force Attempt - HIGH - Automated password guessing on Port 22
3. Multiple Failed Logins - HIGH - Repeated login failures on host
4. DNS Tunnelling Suspected - MEDIUM - Abnormal DNS queries to 8.8.8.8
5. Malware C2 Connection - CRITICAL - Host connected to known bad IP 185.220.101.5

## L1 Workflow
See it -> Check if it's real -> Block it -> Isolate it -> Tell L2

Full Playbook: See L1-PLAYBOOK.md
Full Incident Report: See INCIDENT-REPORT.md
