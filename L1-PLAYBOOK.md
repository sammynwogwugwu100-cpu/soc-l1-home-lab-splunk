# SOC L1 Analyst Playbook - Home SOC Lab

## 1. Triage Order
1. Critical: Malware C2 Connection
2. High: SSH Brute Force, Port Scan, Multiple Failed Logins
3. Medium: DNS Tunnelling Suspected

## 2. Validation Queries

Port Scan - Attacker 45.155.204.10
source="packets.csv" src_ip="45.155.204.10" OR dest_ip="45.155.204.10"

SSH Brute Force / Failed Logins
source="sysmon.csv" "45.155.204.10"

Malware C2 - 185.220.101.5
source="sysmon.csv" dest_ip="185.220.101.5"

DNS Tunnelling
source="packets.csv" protocol="DNS" dest_ip="8.8.8.8"

## 3. Containment Actions (L1 Authorized)
1. Block attacker IPs in firewall: 45.155.204.10, 185.220.101.5
2. Isolate affected host: DESKTOP-OQLP5H3 - disconnect from network
3. Disable compromised user account
4. Do NOT delete logs or reboot host before L2 collects evidence

## 4. Escalation to L2
Ticket must include:
- Alert Name + Severity + Timestamp
- Source IP / Dest IP
- Evidence: Splunk query + screenshot
- Action Taken: IP blocked, host isolated
- Needed: Malware analysis, check data exfiltration

Example: Critical C2 detected, host DESKTOP-OQLP5H3 talked to 185.220.101.5. Host isolated, IP blocked. Needs malware analysis.

## 5. Documentation
Log every action with timestamp in Splunk / Ticket. No action without a ticket.

L1 Rule: See it, Check if it's real, Block it, Isolate it, Tell L2.
