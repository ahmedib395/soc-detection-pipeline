# SOC Detection Pipeline

![GitHub Actions](https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-00A9E0?logo=wazuh&logoColor=white)
![Rules](https://img.shields.io/badge/Rules-Sigma-4B32C3)
![Platform](https://img.shields.io/badge/Lab-Windows%2010%20%7C%20Kali%20Linux-0078D6?logo=windows&logoColor=white)

A **detection-as-code** project featuring Sigma rules validated against simulated attacks in a home SOC lab. Telemetry is collected from a Windows 10 victim via **Sysmon**, forwarded to **Wazuh** for alerting, and continuously verified through GitHub Actions.

---

## Lab Architecture

| Component | Role |
| :--- | :--- |
| **Windows 10 VM** | Victim endpoint configured with **Sysmon** and the **Wazuh Agent** |
| **Wazuh (Docker)** | Single-node SIEM ingesting logs and triggering detection rules |
| **Kali Linux VM** | Attacker machine used to simulate adversary techniques |

---

## Detection Rules

| Rule ID | Detection Name | MITRE ATT&CK | Status |
| :---: | :--- | :---: | :--- |
| `100001` | Suspicious encoded PowerShell | `T1059.001` | Validated |
| `100002` | Account discovery with `net.exe` | `T1087.001` | Validated *(noisy, needs tuning)* |
| `100003` | Registry Run key persistence | `T1547.001` | Validated |
| `100004` | Scheduled task creation | `T1053.005` | Deployed *(not validated)* |
| `100005` | Network connection discovery | `T1049` | Deployed *(not validated)* |

> Detailed test results, alert evidence, and open tuning issues are tracked in [`tests/results.md`](tests/results.md).

---

## Continuous Integration

A **GitHub Actions** workflow runs automatically on every push and pull request to maintain rule quality:

- Validates all **Sigma rules** using `sigma-cli`
- Verifies that **Wazuh XML** rule files are well-formed

View run history in the [Actions tab](https://github.com/ahmedib395/soc-detection-pipeline/actions).

---

## Roadmap

- [x] **Stage 0:** Lab setup (Windows 10 victim, Wazuh, Sysmon)
- [x] **Stage 1:** Sigma detections and attack simulation testing
- [x] **Stage 2:** CI validation pipeline
- [ ] **Stage 3:** Neo4j attack graph integration
- [ ] **Stage 4:** Read-only LLM triage agent
- [ ] **Stage 5:** Automated response actions with guardrails *(optional)*
