# Configuration notes

- `ossec-localfile-excerpts.xml`: the `<localfile>` blocks that feed Suricata, Sysmon and OpenCanary logs into Wazuh.
- Suricata (`suricata.yaml`): `af-packet` interface set to `enp0s3`, `eve-log` enabled (`eve.json`).
- VirtualBox: the SOC VM's host-only adapter has promiscuous mode set to **Allow All**, so Suricata sees lab traffic.
