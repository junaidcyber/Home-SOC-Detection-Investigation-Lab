# Test Results — SSH Brute Force

## Hydra output
1 target completed, 3 login attempts, 0 valid passwords found (expected —
wordlist was deliberately wrong passwords to test detection)

## Wazuh detection
- Rule 5760 — SSH brute force pattern detected (level 5)
- Rule 2502 — MITRE ATT&CK T1110, Credential Access / Brute Force (level 10)
- Rule 5503 — PAM: User login failed (level 5)

## Result
Detected. Default Wazuh rules correctly identified the brute-force pattern
without any custom configuration needed.