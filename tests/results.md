\# Test results



| Rule | Technique | Test command | Fired in Wazuh | Notes |

|------|-----------|--------------|----------------|-------|

| 100001 | T1059.001 | powershell.exe -nop -enc dwBoAG8AYQBtAGkA | Yes (level 10) | No false positives seen in test window |

| 100002 | T1087.001 | net user | Yes (level 5) | Fires several times per command; noisy, consider tuning |

| 100003 | T1547.001 | reg add ... \\CurrentVersion\\Run | Yes (level 10) | Chained to built-in 92302 |

| 100004 | T1053.005 | schtasks /create | No | Sysmon records the event; Wazuh does not store it. Unresolved. |

| 100005 | T1049 | netstat -an | No | Sysmon records the event; Wazuh does not store it. Unresolved. |



\## Open issue

Sysmon logs netstat.exe and schtasks.exe on the victim (confirmed with Get-WinEvent), and the Wazuh agent is connected and reading the Sysmon channel with no errors. Yet no alert appears in alerts.json for either command. Likely cause still open; next step would be checking agent-side event filtering.

