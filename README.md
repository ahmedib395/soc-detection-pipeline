\# SOC Detection Pipeline



Detection-as-code project: Sigma rules tested with simulated attacks on a Windows 10 victim (Sysmon) and monitored by Wazuh.



\## Lab

\- Windows 10 victim with Sysmon and the Wazuh agent

\- Wazuh single-node SIEM in Docker

\- Kali Linux attacker VM



\## Rules

| Rule | Technique | Status |

|------|-----------|--------|

| Suspicious encoded PowerShell | T1059.001 | Testing |

| Account discovery with net.exe | T1087.001 | Testing |

| Registry Run key persistence | T1547.001 | Testing |

