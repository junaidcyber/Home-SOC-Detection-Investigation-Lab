# Attack Procedure — SSH Brute Force

## Target
Ubuntu victim: 192.168.56.11, SSH service (port 22)

## Attacker machine
Kali Linux: 192.168.56.12

## Tool
Hydra v9.7

## Wordlist
Custom file `failed-password.txt` containing 3 known-wrong passwords:
```
WrongPass01!
WrongPass02!
WrongPass03!
```

## Command used