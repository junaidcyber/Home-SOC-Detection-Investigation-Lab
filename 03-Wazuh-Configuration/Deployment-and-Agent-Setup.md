# Wazuh Deployment and Agent Setup

## 1. Wazuh Server

- Platform: VirtualBox virtual machine
- Wazuh version: 4.14.7
- IP address: 192.168.10.4
- Role: Centralized security monitoring and event analysis

## 2. Ubuntu Agent

- Operating system: Ubuntu 24.04.4 LTS
- Hostname: ubuntu24-victim
- IP address: 192.168.10.6
- Agent ID: 001
- Wazuh version: 4.14.7
- Agent group: default

## 3. Agent Connection

The Wazuh agent is installed on the Ubuntu victim machine.

It forwards collected security events to the Wazuh server for monitoring and analysis.

**Agent communication port:** TCP 1514

## 4. Verification

The following was verified in the Wazuh dashboard:

- Agent ID: 001
- Agent status: Active
- Operating system: Ubuntu 24.04.4 LTS
- Agent version: 4.14.7
- Agent IP: 192.168.10.6

## 5. Purpose in This Project

The Wazuh agent collects security-related events from Ubuntu.

The Wazuh server processes these events and generates alerts when configured detection rules match suspicious activity.

## 6. Remaining Work

- Generate controlled SSH authentication failures.
- Verify that Ubuntu records the failed attempts.
- Confirm whether Wazuh generates a brute-force-related alert.
- Investigate the alert and document the findings.