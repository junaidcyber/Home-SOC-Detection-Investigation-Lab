# Technical Challenges

- VM networking: switched from NAT Network to Bridged Adapter to fix slow
  package downloads and agent connectivity issues
- Wazuh OVA install required troubleshooting APT locks and disk cache space
  during manual re-installs
- Default Wazuh rules do not monitor /tmp or inspect sudo command content —
  had to identify these gaps manually and fix via FIM config and a custom
  rule
- Clipboard/Guest Additions issues on both Ubuntu and the Wazuh VM slowed
  down manual command entry significantly