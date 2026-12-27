\# SOC Detection Pipeline



Detection-as-code project: Sigma rules tested with simulated attacks on a Windows 10 victim (Sysmon) and monitored by Wazuh.



\## Lab

\- Windows 10 victim with Sysmon and the Wazuh agent

\- Wazuh single-node SIEM in Docker

\- Kali Linux attacker VM



\## Rules

| Rule | Technique | Status |

|------|-----------|--------|

| 100001 Suspicious encoded PowerShell | T1059.001 | Validated |

| 100002 Account discovery with net.exe | T1087.001 | Validated (noisy, needs tuning) |

| 100003 Registry Run key persistence | T1547.001 | Validated |

| 100004 Scheduled task creation | T1053.005 | Deployed, not validated |

| 100005 Network connection discovery | T1049 | Deployed, not validated |



Full test results and open issues are in \[tests/results.md](tests/results.md).



\## Continuous Integration

A GitHub Actions workflow runs on every push and pull request. It:

\- Validates all Sigma rules with `sigma-cli`

\- Checks that the Wazuh XML is well-formed



See the \[Actions tab](https://github.com/ahmedib395/soc-detection-pipeline/actions) for run history.



\## Project Stages

\- \[x] Stage 0: Lab setup (Windows victim, Wazuh, Sysmon)

\- \[x] Stage 1: Sigma detections and testing

\- \[x] Stage 2: CI validation

\- \[ ] Stage 3: Neo4j attack graph

\- \[ ] Stage 4: Read-only LLM agent

\- \[ ] Stage 5: Response actions with guardrails (optional)

