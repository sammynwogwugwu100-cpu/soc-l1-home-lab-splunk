# SPL Queries

Find Attacker in Packets
source="packets.csv" src_ip="45.155.204.10" OR dest_ip="45.155.204.10"

Find Attacker in Sysmon
source="sysmon.csv" "45.155.204.10"

Find C2 Connection
source="sysmon.csv" dest_ip="185.220.101.5"

Port Scan Proof
source="packets.csv" src_ip="45.155.204.10" | stats count by dest_port

Top Talkers
source="packets.csv" | stats count by src_ip | sort - count
