Use when you need to scan massive IP ranges for open ports at extreme speed.

## 🎯 Best Scenario

- Scanning entire CIDR ranges or large scope programs
- Initial port sweep before [[nmap]] deep scan

## ⚡ Quick Example

- `masscan -p1-65535 192.168.1.0/24 --rate=1000 -oL results.txt`
- Top ports: `masscan -p80,443,8080,8443 10.0.0.0/8 --rate=10000`

## 🔗 Related

- [[naabu]] → easier for bug bounty workflows
- [[nmap]] → detailed service enumeration
- [[ScanCannon]] → masscan + nmap combined
