# SSH Brute-Force Detection — Test Results

## Test Information

- Test ID: TEST-001
- Date: 3 December 2026
- Target: Ubuntu 24.04
- Target IP: 192.168.56.11
- Source: Kali Linux
- Source IP: 192.168.56.12
- Target account: soc-test
- Service: SSH (TCP/22)

## Test Objective

Verify whether Wazuh detects repeated failed SSH authentication attempts generated against the Ubuntu endpoint.

## Test Procedure

1. Confirmed SSH service was running on Ubuntu.
2. Confirmed successful SSH authentication from Kali.
3. Created a small password list containing three incorrect passwords.
4. Executed a controlled Hydra test against the dedicated test account.
5. Inspected Ubuntu authentication logs.
6. Reviewed the resulting Wazuh alerts.

## Expected Results

- Ubuntu records failed SSH authentication attempts.
- Wazuh receives the authentication events.
- Wazuh generates relevant detection alerts.

## Actual Results

| Test | Expected | Actual | Status |
|---|---|---|---|
| SSH connectivity | Successful | Successful | PASS |
| Failed login generation | 3 failures | 3 failures | PASS |
| Ubuntu log recording | Failure entries | Confirmed | PASS |
| Wazuh event collection | Events received | Confirmed | PASS |
| SSH failure detection | Rule 5760 | Detected | PASS |
| PAM login failure | Rule 5503 | Detected | PASS |
| Repeated password alert | Rule 2502 | Detected | PASS |

## Final Result

**Overall: PASS**

All expected detection outcomes were observed during the controlled test.

## Limitations

- Only three failed login attempts were tested.
- No successful compromise was demonstrated.
- Detection behavior under larger attack volumes was not tested.
- This test does not establish detection coverage for every brute-force scenario.