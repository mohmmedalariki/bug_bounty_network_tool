# Passwords

Brute-force logins and check for default credentials.

## Tools

- **[[hydra]]** → parallelized login cracker (HTTP, SSH, FTP, SMB, and more)
- **[[DefaultCreds-cheat-sheet]]** → default credentials for all devices/services
- **[[changeme]]** → default credential scanner
- **[[BruteX]]** → automatically brute-force all services on a target
- **[[patator]]** → multi-purpose brute-forcer with modular design

## Workflow

1. Check [[DefaultCreds-cheat-sheet]] for known defaults first
2. Scan with [[changeme]] for default creds on services
3. Brute-force with [[hydra]] if needed
