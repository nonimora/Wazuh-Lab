# Wazuh Audit Attack Detection Lab

Attacker (linuxVM) VS Victim (Ubuntu) monitored by Wazuh + Auditd

## Architecture
[linuxVM - Attacker] --SSH--> [Ubuntu - Victim] --> [Wazuh Manager]

## Attacks Detected
1. whoami - Rule 100101 - Level 10 - MITRE T1087
2. cat /etc/shadow - Rule 100102 - Level 12 - MITRE T1003
3. id - Rule 100103 - Level 7 - MITRE T1087

## Files
- audit.rules - Auditd rule to log execve
- local_rules.xml - Custom Wazuh rules
