# IR-003: Unauthorized Sudo Access Attempt

**Date:** Dec 5, 2026
**Agent:** ubuntu24-victim (192.168.56.11)

## Alert
Wazuh Rule 5405 — "Unauthorized user attempted to use sudo" (Level 5)
Wazuh Rule 5503 — "PAM: User login failed" (Level 5)

## Evidence
- User `unauthorized-test` created, confirmed NOT a member of the sudo group
- Command executed: `sudo -u unauthorized-test sudo whoami`
- 3 failed password attempts logged
- Wazuh Threat Hunting search for "unauthorized-test" returned matching alerts at 18:37

## Timeline
| Time | Event |
|---|---|
| 18:37:03 | PAM: User login failed (Rule 5503) |
| 18:37:46 | Unauthorized user attempted to use sudo (Rule 5405) |

## Verdict
**True Positive.** Non-privileged user attempted privilege escalation via sudo. Wazuh correctly detected and alerted.

## Response
No action needed in lab context. In production: investigate if account compromise, review sudoers config, consider alert escalation if repeated.