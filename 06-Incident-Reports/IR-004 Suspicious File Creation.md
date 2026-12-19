# IR-004: Suspicious File Creation in /tmp (Simulated Malware Drop)

## Finding
Default Wazuh configuration does NOT monitor /tmp by default — file creation/execution went undetected on first attempt.

## Remediation
Added real-time FIM monitoring for /tmp:
<directories realtime="yes">/tmp</directories>

## Evidence (after fix)
- Rule 553 — File deleted (old fake_malware.sh)
- Rule 554 — File added to the system (new fake_malware.sh)

## Verdict
True Positive (after configuration fix). Demonstrates importance of tuning SIEM visibility — default configs don't catch everything.

## Lesson
A SIEM only sees what it's configured to monitor. Gaps in visibility must be actively identified and closed.