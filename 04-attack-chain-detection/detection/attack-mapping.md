# MITRE ATT&CK mapping — Project 04

This table maps activities **actually represented in the controlled exercise**, without implying a production intrusion campaign.

| Technique | ID | Supported behavior | Evidence |
| --- | --- | --- | --- |
| Network Service Discovery | [T1046](https://attack.mitre.org/techniques/T1046/) | Nmap identified TCP/22 and TCP/80 | P4-08 |
| Unsecured Credentials: Credentials In Files | [T1552.001](https://attack.mitre.org/techniques/T1552/001/) | Synthetic SSH password obtained from HTTP-served file | P4-09, P4-10 |
| Valid Accounts: Local Accounts | [T1078.003](https://attack.mitre.org/techniques/T1078/003/) | SSH authentication as local `p4user` | P4-11, P4-16 |
| Scheduled Task/Job: Cron | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) | Group-writable script invoked as root by cron | P4-05, P4-13, P4-18 |
| Command and Scripting Interpreter: Unix Shell | [T1059.004](https://attack.mitre.org/techniques/T1059/004/) | Bash script executed injected harmless diagnostic command | P4-13, P4-14 |

No lateral movement, external command-and-control, persistence deployment, privileged interactive shell, data exfiltration, or operational SOC alert was demonstrated.
