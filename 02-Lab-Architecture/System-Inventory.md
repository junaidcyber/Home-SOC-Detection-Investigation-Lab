# System Inventory

## Project Environment

This project uses three virtual machines running in a VirtualBox home lab.

| System | Operating System | Role | IP Address |
|---|---|---|---|
| Kali Linux | Kali Linux | Attacker | 192.168.10.7 |
| Ubuntu Victim | Ubuntu 24.04 LTS | Victim / Wazuh Agent | 192.168.10.6 |
| Wazuh Server | Wazuh OVA 4.14.7 | SIEM Server | 192.168.10.4 |

## Network Configuration

- Network: 192.168.10.0/24
- Kali communicates with Ubuntu over SSH.
- Ubuntu forwards security logs to the Wazuh server.
- The analyst accesses the Wazuh dashboard through a web browser.

## Verified Components

- Ubuntu SSH service is listening on TCP port 22.
- Kali successfully pinged Ubuntu with 0% packet loss.
- Kali successfully connected to Ubuntu TCP port 22.
- Wazuh agent is active in the dashboard.

## Pending Verification

- Exact Kali and Ubuntu operating system versions.
- Exact Wazuh server and agent version compatibility.
- VirtualBox network adapter configuration.
- Successful SSH brute-force detection.

