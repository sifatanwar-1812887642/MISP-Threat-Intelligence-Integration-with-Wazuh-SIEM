# MISP Threat Intelligence Integration with Wazuh SIEM

> Hands-on cybersecurity lab | Cyber Threat Intelligence (CTI) | SIEM | Detection Engineering

![MISP](https://img.shields.io/badge/MISP-2.5-blue)
![Wazuh](https://img.shields.io/badge/Wazuh-SIEM-blue)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420)
![Lab](https://img.shields.io/badge/Validation-EICAR-success)

## Project overview
This project integrates MISP 2.5 with Wazuh SIEM to automatically correlate endpoint file hashes against threat intelligence indicators of compromise (IOCs). The end-to-end workflow was validated in an isolated lab using the harmless EICAR antivirus test file.

## Architecture
| Host | Role |
| --- | --- |
| 10.0.2.6 | Wazuh Manager, Indexer and Dashboard |
| 10.0.2.7 | Ubuntu 24.04 LTS, Wazuh Agent and MISP 2.5 |

```mermaid
flowchart TD
    A["Ubuntu endpoint: file created"] --> B["Wazuh agent: real-time FIM"]
    B --> C["Wazuh Manager: Rule 554"]
    C --> D["Python integration script"]
    D --> E["MISP API: hash lookup"]
    E --> F{"IOC match?"}
    F -->|Yes| G["Rule 100802: Level 12"]
    F -->|No| H["Rule 100801: Level 0"]
    G --> I["Wazuh Dashboard"]
    F -->|Yes| J["MISP sighting"]
```

## Implementation
1. Deployed MISP 2.5 on Ubuntu 24.04 LTS using the upstream installer; verified Apache, MariaDB, Redis and Supervisor.
2. Configured real-time File Integrity Monitoring (FIM) on the Ubuntu Wazuh agent.
3. Registered the EICAR MD5 indicator in MISP and enabled the IDS flag (`to_ids=1`).
4. Generated a MISP AuthKey and deployed the upstream Python integration and XML rules.
5. Configured the Wazuh integration to trigger on Rule 554 and query MISP.
6. Validated rule syntax and restarted Wazuh Manager.
7. Tested with EICAR and verified the enriched alert and successful MISP sighting.

## Detection rules

**Configuration:** [misp_file_hashes.xml](rules/misp_file_hashes.xml) — the six XML rules reproduced from the lab report, based on the upstream MISP integration.

Deploy on the Wazuh Manager (replace the existing copy rather than installing duplicate rule IDs):

```bash
sudo cp rules/misp_file_hashes.xml /var/ossec/etc/rules/misp_file_hashes.xml
sudo chown root:wazuh /var/ossec/etc/rules/misp_file_hashes.xml
sudo chmod 640 /var/ossec/etc/rules/misp_file_hashes.xml
sudo /var/ossec/bin/wazuh-analysisd -t
# Restart only after successful validation
sudo systemctl restart wazuh-manager
```

The central detection rule is `100802`, which generates a Level 12 alert when MISP returns `found=1`.

```xml
  <rule id="100802" level="12">
    <if_sid>100800</if_sid>
    <field name="misp_file_hashes.found">1</field>
    <description>MISP: file hash matched</description>
  </rule>
```

| Rule | Level | Description |
| --- | ---: | --- |
| 554 | — | File added to the system |
| 100800 | 0 | Base MISP file hash check |
| 100801 | 0 | Hash not found |
| 100802 | 12 | MISP: file hash matched |
| 100803 | 10 | Authentication error (403) |
| 100804 | 10 | MISP server error (500) |
| 100805 | 10 | Rate limit exceeded (429) |

## Validation and evidence
| Check | Documented result |
| --- | --- |
| FIM | Rule 554 triggered |
| EICAR MD5 | `44d88612fea8a8f36de82e1278abb02f` |
| IOC correlation | `found = 1` |
| Sighting reporting | Successfully pushed |
| Alert | Rule 100802, Level 12 |
| Enrichment | MISP event UUID, permalink, MD5 and SHA1 |

### Wazuh dashboard
The original lab screenshot (integration guide, page 7) shows one matching alert using the filter `rule.id:100802`, from agent `ubuntu-target-10.0.2.7`, with description **MISP: file hash matched** and severity **12**.

![Wazuh dashboard showing Rule 100802 and Level 12 severity](screenshots/wazuh-rule-100802.png)

*Figure 1 — Actual Wazuh dashboard detection from the EICAR validation lab.*

### Enriched alert details
The second original screenshot (integration guide, page 8) shows `agent.id=003`, `data.integration=misp_file_hashes`, `data.misp_file_hashes.found=1`, and the associated MISP event and file hash fields.

![MISP enriched alert document details](screenshots/misp-alert-details.png)

*Figure 2 — Actual alert details showing the MISP IOC match and associated file hashes.*

## Documentation
- [MISP installation guide](docs/misp-installation.md)
- [Wazuh–MISP integration guide](docs/wazuh-misp-integration.md)

## Troubleshooting
Resolved near-full root filesystem through verified LVM expansion, interrupted package configuration, SSH disconnects with tmux, missing AuthKey, and self-signed TLS certificate errors.

## Security and limitations
The lab temporarily disabled certificate verification to troubleshoot self-signed TLS. This is not appropriate for production: use a trusted CA/certificate and restrict API credentials to minimum permissions. Never publish real API keys or passwords. EICAR is a safe test indicator; this project demonstrates hash-based IOC correlation, not comprehensive malware detection.

## Skills demonstrated
Cyber Threat Intelligence · Wazuh SIEM · MISP · IOC Correlation · SOC Monitoring · Detection Engineering · File Integrity Monitoring · Linux Administration · Python Integration · REST API · XML Rules · Security Troubleshooting

## References and attribution
- [MISP](https://github.com/MISP/MISP)
- [Upstream MISP–Wazuh integration](https://github.com/MISP/wazuh-integration)
- [Wazuh documentation](https://documentation.wazuh.com/)
- [EICAR test file](https://www.eicar.org/download-anti-malware-testfile/)

This project documents deployment, configuration and validation of the upstream integration; it does not claim original authorship of the upstream scripts or rules.
