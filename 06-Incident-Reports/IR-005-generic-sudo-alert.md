# IR-005: Privilege Escalation via Sudo Misconfiguration

**Date:** Dec 12, 2026
**Agent:** ubuntu24-victim (192.168.56.11)

## Scenario
Simulated a common real-world misconfiguration: granting a low-privilege
user NOPASSWD sudo rights to a single binary (`find`), which is a known
GTFOBins privilege escalation vector.

## Attack
1. Added to sudoers: `unauthorized-test ALL=(ALL) NOPASSWD: /usr/bin/find`
2. Exploited: `sudo -u unauthorized-test sudo find . -exec /bin/sh \; -quit`
3. Confirmed root shell obtained (`whoami` → root)

## Finding — Detection Gap
Wazuh's default sudo rule (5402) treats all successful root escalations
identically, regardless of command risk. A user exploiting `sudo find` to
spawn a root shell generates the same low-severity alert (level 3) as a
routine administrative `sudo apt update`. This is a detection gap — command
context matters, and default rules don't inspect it.

## Remediation — Custom Rule
Wrote custom Wazuh rule (ID 100100, level 12) on the Wazuh server
(`/var/ossec/etc/rules/local_rules.xml`):

```xml
<rule id="100100" level="12">
  <if_sid>5402</if_sid>
  <match>find</match>
  <description>Privilege escalation attempt via sudo (GTFOBins pattern)</description>
</rule>
```

This rule triggers on top of rule 5402 specifically when the sudo command
contains a known risky binary, escalating severity from level 3 to level 12.

## Evidence
- Rule 5402 fired initially (level 3, generic)
- After custom rule deployed: Rule 100100 fired (level 12) on re-test,
  alongside 5402 — confirmed live on dashboard

## Verdict
**True Positive — Detection Gap Identified and Closed.** Demonstrates ability
to recognize insufficient default detection logic and engineer a targeted
fix, rather than relying solely on out-of-the-box rules.

## Lesson
A SIEM's default ruleset is a starting point, not a complete solution.
Detection engineering — identifying what's NOT being caught and writing
rules to close that gap — is a core SOC/security engineering skill.