# Lab Requirements

## Virtual Machines
- Wazuh Server (SIEM): 192.168.56.10 — Wazuh OVA appliance
- Ubuntu Victim (agent): 192.168.56.11 — Ubuntu 24.04 LTS, Wazuh agent 4.14.7
- Kali Linux (attacker): 192.168.56.12 — Kali 2026.2

## Software
- VirtualBox (host-only/bridged networking between VMs)
- Wazuh 4.14.x (manager, indexer, dashboard)
- Wazuh Agent 4.14.7
- Kali tools: Hydra, Nmap

## Network
- All VMs on the same private network segment, reachable from each other
- Wazuh dashboard accessible from host browser