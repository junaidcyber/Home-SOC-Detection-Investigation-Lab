# Alert Analysis

## IR-001 — SSH Brute Force
Rules 5760, 2502, 5503 fired as expected for repeated failed SSH logins
from a single source IP (192.168.56.12).

## IR-002 — Unauthorized User Creation
Rules 5901 (new group) and 5902 (new user) fired when `unauthorized-test`
was created via useradd/groupadd.

## IR-003 — Unauthorized Sudo Attempt
Rule 5405 (unauthorized user attempted sudo) and Rule 5503 (login failed)
fired when a non-sudo user attempted privilege escalation.

## IR-004 — Malware Drop in /tmp
Initial test: no alert (default config does not monitor /tmp). After adding
real-time FIM monitoring for /tmp, Rules 553 (file deleted) and 554 (file
added) fired correctly on re-test.

## IR-005 — Privilege Escalation
Default Rule 5402 fired but only as a generic, low-severity alert — it did
not distinguish a risky command (`find`) from a routine one. Custom Rule
100100 (level 12) was written to close this gap and confirmed firing
alongside 5402 on re-test.