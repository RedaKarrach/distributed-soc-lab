<p align="center"><img src="docs/assets/logo-wordmark.png" width="860" alt="Distributed SOC Lab: from detection to a closed TheHive case"></p>

# Distributed SOC Lab: automated incident response playbooks

*Playbooks de réponse automatisée aux attaques les plus répandues*

A two-host Security Operations Center built entirely on open-source tools. Wazuh detects, Shuffle orchestrates, Cortex enriches observables with threat intelligence, and TheHive turns each confirmed threat into a classified case for an analyst. The chain is validated by replaying real attacker techniques with Atomic Red Team, so every claim below is backed by an execution, not a diagram.

Academic project (4th year, EMSI Casablanca, 2025/2026) by **Mohamed Reda Karrach** and **Mohamed Reda Radouani**, supervised by **Ms. Khadija Bousmar**.

> All attack simulations run on a disposable, snapshotted victim VM on an isolated lab network.

![End-to-end chain: Atomic Red Team, Wazuh, Shuffle, Cortex, TheHive](docs/screenshots/00-architecture.png)

---

## Why this project

Most student SOC labs stop at detection: an alert appears in a dashboard and nothing happens next. Real SOCs chain four kinds of tools (SIEM, SOAR, case management, threat intelligence) so that the first minutes of incident handling are automatic. This lab builds that full chain and, more importantly, **designs the playbook logic** and **measures** whether it works against simulated attacks mapped to MITRE ATT&CK.

---

## Architecture

```mermaid
flowchart LR
    subgraph EP["Monitored endpoints (Wazuh agents)"]
        U["Ubuntu Server"]
        W["Windows 11"]
        L["Linux workstation"]
    end
    subgraph A["PC A: SIEM and automation, 16 GB RAM"]
        WZ["Wazuh<br/>manager, indexer, dashboard"]
        SH["Shuffle<br/>backend, Orborus, frontend"]
    end
    subgraph B["PC B: incident response, 8 GB RAM"]
        TH["TheHive<br/>Cassandra, Elasticsearch"]
        CX["Cortex<br/>analyzers"]
    end
    TI["Threat intel APIs"]
    ART["Atomic Red Team"]
    ART -- "ATT&CK techniques" --> EP
    EP -- "events" --> WZ
    WZ -- "alert webhook" --> SH
    SH -- "observable" --> CX
    CX -- "lookups" --> TI
    SH -- "case via API" --> TH
    TH --- CX
```

Both hosts run Docker Compose stacks (7 containers on PC A, 4 on PC B) and sit on a dedicated LAN, `192.168.10.0/24`, behind a managed switch with static addressing.

| Host | Components | Role |
|---|---|---|
| PC A (Ubuntu Server, 16 GB) | Wazuh manager, indexer, dashboard; Shuffle backend, Orborus, frontend, OpenSearch | SIEM and automation engine |
| PC B (8 GB) | TheHive, Cassandra, Elasticsearch, Cortex | Case management and enrichment |

**Why two hosts:** the full stack needs roughly 13 to 21 GB of RAM before the OS, which is more than one student machine can give it. Separating detection from investigation tooling also mirrors how production SOCs are zoned, and it gave each team member full ownership of one half of the chain.

### Data flows across the LAN

| Flow | Mechanism | Purpose |
|---|---|---|
| Wazuh to Shuffle | Webhook (`integration` block in `ossec.conf`) | Raw alert triggers the playbook |
| Shuffle to Cortex | Cortex API | Enrich the extracted observable |
| Shuffle to TheHive | TheHive API | Create the case when the verdict is malicious |
| Cortex to TheHive | Analyzer reports | Enrichment results attached to the case |

---

## Detection (Wazuh)

Beyond the default ruleset, custom rules were written, each with a severity level and an ATT&CK technique ID so every alert traces back to the behaviour it targets:

| Rule family | Severity |
|---|---|
| Suspicious command execution through a script interpreter | High |
| Access to a file or process holding credentials | Critical |
| Port scanning / service discovery | Medium |
| Outbound traffic to an unknown-reputation domain or IP | High |

| Alerts overview | Endpoint registered |
|---|---|
| ![Wazuh alerts overview](docs/screenshots/01-wazuh-overview.png) | ![Wazuh agents page](docs/screenshots/03-wazuh-agents.png) |

---

## Reference playbook (Shuffle)

The core contribution: the decision logic inside the playbook, not the fact that the tools are connected.

```mermaid
flowchart TD
    A["Wazuh alert received<br/>(webhook trigger)"] --> B["Extract observable"]
    B --> C{"Observable type"}
    C -- "IP address" --> D["Cortex: AbuseIPDB"]
    C -- "File hash" --> E["Cortex: MalwareBazaar"]
    C -- "URL / domain" --> F["Cortex: URLhaus"]
    D --> G{"Verdict malicious?"}
    E --> G
    F --> G
    G -- "yes" --> H["Create TheHive case<br/>ATT&CK tags, TLP/PAP AMBER"]
    H --> I["Notify SOC analyst"]
    G -- "no" --> J["Log event only"]
```

Each playbook has a unique ID, so one automation can be stopped from the Shuffle UI without affecting the others.

| Playbook in the Shuffle editor | Execution log |
|---|---|
| ![Shuffle editor](docs/screenshots/06-shuffle-editor.png) | ![Shuffle executions](docs/screenshots/07-shuffle-executions.png) |

Real execution triggered by a Wazuh alert for **T1543.002** (systemd service persistence), showing the payload received by the workflow:

![Shuffle execution detail, T1543.002](docs/screenshots/08-shuffle-execution-t1543.png)

---

## Case management and enrichment (TheHive and Cortex)

Each playbook family has a **case template** with mandatory fields (initial observable, ATT&CK technique, source Wazuh alert) and a **tagging convention** for observables (type, source, confidence) so analysts can search and correlate later. Cases are classified with TLP and PAP.

| Alerts received from Wazuh | Case created for T1053.003 |
|---|---|
| ![TheHive alerts](docs/screenshots/09-thehive-alerts.png) | ![TheHive case T1053.003](docs/screenshots/11-thehive-case-t1053.png) |

Cortex analyzers in use: **AbuseIPDB** (IP), **MalwareBazaar** (file hash), **URLhaus** (URL / domain). API keys are kept out of the shared configuration.

| Configured analyzers | Analyzer report (URLhaus) |
|---|---|
| ![Cortex analyzers](docs/screenshots/12-cortex-analyzers.png) | ![Cortex URLhaus report](docs/screenshots/14-cortex-urlhaus-report.png) |

---

## Validation with Atomic Red Team

Every test runs on a disposable victim VM: snapshot before each test, restore between scenarios.

**End-to-end result, T1053.003 (cron persistence):** the Atomic Red Team test overwrites the user's crontab, Wazuh raises a *Cron persistence attempt* alert, the Shuffle playbook fires, and TheHive receives case #3, tagged with the technique and classified TLP:AMBER / PAP:AMBER.

![Atomic Red Team T1053.003 executed](docs/screenshots/15-atomic-t1053.png)

| Technique | Evidence |
|---|---|
| T1053.003 Scheduled Task/Job: Cron | Full chain validated: ART test, Wazuh alert, playbook, TheHive case #3 |
| T1543.002 Create or Modify System Process: Systemd Service | Wazuh alert received and processed by the Shuffle playbook |
| T1003 OS Credential Dumping | *Mimikatz Usage Detected* alert received in TheHive |

### Limitations

- Lab design on one physical LAN: production would need VLAN segmentation, high availability and a secrets manager for API keys.
- Detection relies on predefined rules; evasive or novel techniques would need behavioural detection.
- ATT&CK coverage is deliberately narrow, validated in depth rather than claimed broadly.

---

## Repository layout

```
wazuh/            ossec.conf integration snippet, custom rules (rules/)
shuffle/          exported workflows (JSON, secrets removed)
thehive-cortex/   case templates and analyzer notes
atomic-tests/     Atomic Red Team commands per technique, with expected alerts
docs/             architecture, workflow diagrams, screenshots
```

Wazuh-to-Shuffle integration, in `/var/ossec/etc/ossec.conf` on the manager ([`wazuh/integration-shuffle.xml`](wazuh/integration-shuffle.xml)):

```xml
<integration>
  <name>shuffle</name>
  <hook_url>SHUFFLE_WEBHOOK_URL</hook_url>
  <level>5</level>
  <alert_format>json</alert_format>
</integration>
```

## Roadmap

- Extend the ATT&CK coverage matrix (T1046, T1059, T1071, T1021) with one validated test per technique
- Cortex responders for automatic containment (IP blocking)
- VLAN segmentation between detection, investigation and victim zones

## References

[Wazuh](https://documentation.wazuh.com/current/index.html) · [Shuffle](https://shuffler.io/docs) · [TheHive / Cortex](https://docs.strangebee.com/) · [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) · [MITRE ATT&CK](https://attack.mitre.org/) · [NIST SP 800-61r2](https://csrc.nist.gov/pubs/sp/800/61/r2/final) · [FIRST TLP](https://www.first.org/tlp/)
