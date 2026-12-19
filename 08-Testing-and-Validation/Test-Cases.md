# Test Cases

| ID | Test | Expected result | Actual result |
|---|---|---|---|
| TC-01 | SSH brute force from Kali | Alert fires for repeated failed logins | Pass — rules 5760/2502/5503 fired |
| TC-02 | Create unauthorized Linux user | Alert fires for new user/group | Pass — rules 5901/5902 fired |
| TC-03 | Non-sudo user attempts sudo | Alert fires, action denied | Pass — rule 5405 fired, access denied |
| TC-04 | Drop executable file in /tmp | Alert fires | Fail initially (no FIM on /tmp) — Pass after config fix (rules 553/554) |
| TC-05 | Exploit sudo misconfiguration (find) | Alert reflects severity of risky command | Fail initially (generic rule 5402 only) — Pass after custom rule 100100 |