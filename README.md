# Open-Source Security Operations Centre (Wazuh · Suricata · Sysmon · OpenCanary)

*Year 4, H4015 Network Security Analytics, TU Dublin · Simon Timi*

I designed, built and evaluated a working SOC entirely from open-source tools. I then attacked it and investigated each attack from alert through to evidence.

![SOC architecture](docs/soc_architecture.png)

## Lab
Four VMs on an isolated VirtualBox host-only network:

| VM | Role | Telemetry |
|---|---|---|
| SOC server | Wazuh manager, indexer and dashboard, plus the **Suricata** network IDS | network (eve.json) |
| Windows endpoint | Wazuh agent + **Sysmon** | process, network and file events |
| Linux host | Wazuh agent, **auditd**, **OpenCanary** honeypot | host and deception events |
| Kali Linux | attacker | none |

All alerts are brought together in one Wazuh dashboard and mapped to **MITRE ATT&CK**.

## Attacks and detections

| # | Attack | ATT&CK | Detected by | Latency |
|---|---|---|---|---|
| 1 | Nmap service scan | Discovery, T1046 | Suricata, corroborated by OpenCanary | ≤ 21 s |
| 2 | Hydra SSH brute force followed by a successful login | Credential Access, T1110.001 | Wazuh 40112 → **custom rule 100100** (level 14) + active response | not timed |
| 3 | PowerShell execution | Execution, T1059.001 | Sysmon + **custom rule 100200** | ≈ 8 s |

![Attack summary](docs/attack_summary.png)

## Detection engineering
- **Rule 100100** builds on Wazuh's existing brute-force-then-success correlation (40112) instead of duplicating it. It escalates to critical, adds the ATT&CK mapping and triggers automated containment (account disable and IP block). Containment fires only on a *confirmed* compromise, not on failed guesses alone, to keep false positives down.
- **Rule 100200** raises PowerShell process creation (Sysmon EID 1) to a visible alert. By default Wazuh logs it but doesn't alert. The report discusses how to tune the rule for production.
- Both rules were validated with `wazuh-logtest` and by re-running the attacks live.
- The evaluation also covers a configuration-caused false negative in Suricata and the lab's limitations: a single sensor, AV disabled on the endpoint, and no case management.

## Repo contents
- [`docs/report.pdf`](docs/report.pdf): full paper covering design, implementation, investigations and evaluation (~4,000 words)
- [`rules/local_rules.xml`](rules/local_rules.xml): the custom Wazuh rules
- [`config/`](config/): log-collection configuration
- [`attacks/attack-commands.md`](attacks/attack-commands.md): the attack simulation commands

**Skills:** SIEM deployment, IDS tuning, endpoint telemetry (Sysmon/auditd), deception technology, detection engineering, MITRE ATT&CK mapping, incident investigation.
