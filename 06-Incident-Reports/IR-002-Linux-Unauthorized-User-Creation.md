# IR-002 — Linux Unauthorized User Creation Detection

## 1. Investigation Overview

- **Project:** SOC Home Lab — Attack Simulation, SIEM Detection and Incident Investigation
- **Investigation ID:** IR-002
- **Activity:** Controlled Linux local account creation simulation
- **Date:** 5 December 2026
- **Target:** Ubuntu 24.04
- **Status:** Completed
- **Environment:** Isolated VirtualBox Host-only network

## 2. Lab Architecture

| Machine | Role | IP Address |
|---|---|---|
| Kali Linux | Lab attacker machine | 192.168.56.12 |
| Ubuntu 24.04 | Target / Wazuh Agent | 192.168.56.11 |
| Wazuh Server | SIEM | 192.168.56.10 |

## 3. Objective

Simulate the creation of a new local Linux account and verify whether Ubuntu records the activity and Wazuh detects the account and group creation events.

## 4. Tools Used

- Ubuntu 24.04
- Wazuh 4.14.7
- Wazuh Dashboard
- Linux authentication logs
- Linux account-management commands

## 5. Test Execution

A new local account named `unauthorized-test` was created on Ubuntu using the `adduser` command with administrative privileges.

The activity generated the following system changes:

- A new group was created.
- A new local user was created.
- A password was assigned.
- User information was updated.
- Group membership was configured.

## 6. Wazuh Detection Results

Wazuh generated the following relevant alerts:

| Rule ID | Description | Level |
|---|---|---:|
| 5902 | New user added to the system | 8 |
| 5901 | New group added to the system | 8 |
| 5904 | Information from the user was changed | 8 |
| 5555 | PAM: User changed password | 3 |
| 5402 | Successful sudo to ROOT executed | 3 |

The most relevant detection events were Rules 5902 and 5901.

These alerts identified the creation of a new user account and its associated group.

## 7. Endpoint Verification

The account was verified directly on Ubuntu.

Command:

`id unauthorized-test`

Result:
- UID: 1002
- Primary GID: 1002
- Additional group: users

Command:

`getent passwd unauthorized-test`

Result confirmed:
- Username: unauthorized-test
- Home directory: /home/unauthorized-test
- Login shell: /bin/bash

Command:

`getent group unauthorized-test`

Result confirmed:
- Group name: unauthorized-test
- Group ID: 1002

## 8. Investigation Findings

- A new local Linux account was successfully created.
- Ubuntu authentication logs recorded the account creation activity.
- A new group was also created.
- Wazuh detected the new user through Rule 5902.
- Wazuh detected the new group through Rule 5901.
- Additional alerts recorded password and user-information changes.
- Endpoint verification confirmed that the account existed.

## 9. Evidence References

The following screenshots support this investigation:

- Wazuh account-creation event dashboard overview.
- `05-Linux-New-User-Alert-Details.png` — Rule 5902 details.
- `06-Linux-New-Group-Alert-Details.png` — Rule 5901 details.
- `02-Linux-Unauthorized-User-Verification.png` — Ubuntu account and group verification.

## 10. Conclusion

The controlled Linux account-creation simulation was successful as a detection test.

Ubuntu recorded the account and group creation events, and Wazuh generated relevant alerts.

This exercise demonstrates local account monitoring, endpoint log collection, SIEM detection and basic security alert investigation.

**Important:** This was an authorized, controlled lab simulation. The account was created using administrative privileges. No actual attacker compromise or unauthorized privilege escalation was demonstrated.

## 11. Limitations

- Only one local account-creation scenario was tested.
- Detection of other account-management techniques was not tested.
- No actual privilege escalation was performed.
- The exercise does not prove detection coverage for every persistence technique.

## 12. Lessons Learned

- New local accounts can be relevant indicators during security investigations.
- Linux authentication logs provide evidence of account-management activity.
- Wazuh can detect new user and group creation.
- Endpoint verification helps confirm whether an alert represents an actual system change.
- An alert alone does not prove malicious intent; context and investigation are necessary.