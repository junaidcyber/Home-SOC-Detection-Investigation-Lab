# Network Topology

## 1. Network Overview

The Home SOC Detection and Investigation Lab uses a VirtualBox-based virtual network.

All three virtual machines communicate through the lab network.

**Network:** `192.168.10.0/24`

## 2. Systems and IP Addresses

| System | IP Address | Role |
|---|---|---|
| Kali Linux | 192.168.10.7 | Attacker machine |
| Ubuntu 24.04 | 192.168.10.6 | Victim machine and Wazuh agent |
| Wazuh Server | 192.168.10.4 | SIEM server |

## 3. Communication Flow

1. Kali Linux sends SSH connection attempts to Ubuntu over TCP port 22.
2. Ubuntu records SSH authentication activity in its authentication logs.
3. The Wazuh agent on Ubuntu collects relevant logs.
4. The agent forwards collected events to the Wazuh server.
5. The analyst accesses the Wazuh dashboard through a web browser to review alerts.

## 4. Verified Connectivity

The following connectivity tests have been completed:

- Kali to Ubuntu: ICMP ping successful.
- Kali to Ubuntu: TCP port 22 accessible.
- Ubuntu SSH service: listening on port 22.
- Ubuntu Wazuh agent: active in the Wazuh dashboard.

## 5. Pending Verification

- Successful SSH brute-force simulation.
- Wazuh detection of repeated failed SSH authentication attempts.
- Alert investigation and documentation.

## 6. Project Scope

All attack simulations are restricted to the isolated home lab and authorized test systems. No external systems are targeted.