# IR-001 — SSH Brute-Force Detection

## 1. Investigation Overview

**Project:** SOC Home Lab — Attack Simulation, SIEM Detection and Incident Investigation

**Investigation ID:** IR-001

**Activity:** Controlled SSH brute-force simulation

**Date:** 3 December 2026

**Status:** Completed

**Environment:** Isolated VirtualBox Host-only network

## 2. Lab Architecture

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Attacker | 192.168.56.12 |
| Ubuntu 24.04 | Victim / Wazuh Agent | 192.168.56.11 |
| Wazuh Server | SIEM | 192.168.56.10 |

## 3. Objective

Simulate repeated failed SSH authentication attempts against a dedicated Ubuntu test account and verify whether Wazuh detects the activity.

## 4. Tools Used

- Kali Linux
- Hydra
- Ubuntu 24.04
- OpenSSH
- Wazuh 4.14.7

## 5. Test Execution

Three incorrect password attempts were generated from Kali Linux against the Ubuntu account `soc-test`.

**Target:** 192.168.56.11

**Source:** 192.168.56.12

**Service:** SSH (TCP/22)

**Test result:** Three failed attempts; no valid password found.

## 6. Evidence and Detection Results

Ubuntu authentication logs recorded failed SSH authentication attempts for `soc-test` originating from `192.168.56.12`.

Wazuh generated the following events:

| Rule ID | Description | Level |
|---|---|---|
| 5760 | SSH authentication failed | 5 |
| 5503 | PAM user login failed | 5 |
| 2502 | User missed the password more than one time | 10 |

Rule 2502 was associated with the MITRE ATT&CK Brute Force technique.
## 6.1 Evidence References

The following screenshots support the investigation findings:

1. `01-SSH-Success-Detection.png` — Successful SSH authentication detected by Wazuh.
2. `01-SSH-Brute-Force-Test.png` — Hydra test output from Kali Linux.
3. `01-SSH-Failed-Authentication.png` — Failed SSH authentication recorded by Ubuntu.
4. `02-SSH-Failure-Detection.png` — SSH authentication failure alerts in Wazuh.
5. `03-Multiple-Password-Failures.png` — Repeated password failure alert in Wazuh.
## 7. Investigation Findings

- The activity originated from the Kali test machine.
- The targeted account was `soc-test`.
- Three failed SSH authentication attempts were recorded.
- Ubuntu successfully generated authentication log entries.
- Wazuh successfully collected and detected the events.
- No successful authentication occurred during the three-attempt simulation.

## 8. Conclusion

The controlled SSH brute-force simulation was successful as a detection test.

Wazuh successfully identified individual SSH authentication failures and generated a higher-severity alert for repeated password failures.

The test demonstrates successful endpoint log collection, SIEM detection and basic alert investigation in an isolated home lab.

**Important:** This was a controlled lab simulation, not a real-world security incident. No successful compromise was demonstrated.

## 9. Lessons Learned

- SSH authentication logs provide useful evidence for investigating suspicious login activity.
- Source IP addresses help identify where authentication attempts originate.
- SIEM rules can identify individual failures and repeated password failures.
- Alert severity helps prioritize investigation but does not independently prove compromise.