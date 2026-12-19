# Home SOC Detection & Investigation Lab

A home-built SOC simulation using Wazuh SIEM to detect, investigate, and document simulated attacks across a three-machine virtual lab.

## Lab Architecture

| Component | Details |
|---|---|
| SIEM | Wazuh Server — 192.168.56.10 |
| Victim | Ubuntu 24.04 LTS — ubuntu24-victim — 192.168.56.11 |
| Attacker | Kali Linux 2026.2 — 192.168.56.12 |
| Network | VirtualBox Host-Only adapter network |

## Tools Used

- VirtualBox
- Wazuh Manager, Indexer, Dashboard, and Agent
- Kali Linux and Ubuntu Linux
- Hydra
- Linux tools: useradd, groupadd, visudo, sudo, curl, echo, and chmod

## Detection & Investigation Exercises

| Report | Scenario | Detection |
|---|---|---|
| IR-001 | SSH brute-force simulation using Hydra | Wazuh Rules 5760, 2502, and 5503; authentication logs and dashboard evidence |
| IR-002 | Unauthorized Linux user creation | Wazuh Rules 5901 and 5902; account verification and dashboard evidence |
| IR-003 | Unauthorized sudo-access attempts | Wazuh Rules 5405 and 5503; terminal output and Threat Hunting evidence |
| IR-004 | Suspicious file creation in /tmp | Detection gap identified; File Integrity Monitoring added for /tmp, then Rules 553 and 554 detected file activity |
| IR-005 | Privilege escalation through sudo misconfiguration | Generic Rule 5402 detected sudo-to-root activity; a custom Rule 100100 was developed to identify use of find |

## Investigation Workflow

1. Simulate attacker activity in a controlled lab.
2. Collect endpoint events through the Wazuh agent.
3. Review Wazuh alerts and rule IDs.
4. Validate events with Ubuntu logs, terminal output, and screenshots.
5. Document the event, evidence, detection gap, and recommended improvement.

## Repository Structure

```
01-Project-Overview/            Goals and lab requirements
02-Lab-Architecture/            Architecture and network topology
03-Wazuh-Configuration/         Wazuh deployment and agent setup
04-Attack-Simulations/          Attack procedures and test results
05-Detection-and-Investigation/ Alert analysis
06-Incident-Reports/            Five incident reports
07-Evidence/                    Kali, Ubuntu, and Wazuh evidence
08-Testing-and-Validation/      Test cases and validation results
09-Lessons-Learned/             Technical challenges and lessons learned
```

## Key Findings

- Wazuh detected SSH authentication failures and brute-force behavior.
- Account-creation and failed sudo activity generated useful investigation evidence.
- Default File Integrity Monitoring did not watch /tmp; adding /tmp to the configuration closed that detection gap.
- Generic sudo detections lacked context for risky commands. A custom detection rule was developed for the find sudo pattern.

## Known Limitation

Rule 100100 fired successfully during an earlier test. However, later edits to local_rules.xml caused an XML validation issue and Wazuh Manager failed to restart. Final deployment validation after correcting that configuration issue is not yet documented.

## Documentation Status

All sections (attack procedures, test results, alert analysis, test cases, and lessons learned) have been completed and verified against actual project evidence as of December 19, 2026.

## Disclaimer

All activity was performed in a controlled home-lab environment for educational purposes only.
