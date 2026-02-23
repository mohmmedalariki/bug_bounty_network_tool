Use when you need fast passive [[Subdomain Enumeration|subdomain discovery]] and don't want to touch the target at all.

## 🎯 Best Scenario

- Quick initial recon — get subdomains in seconds
- Combine with [[amass]] results for maximum coverage

## ⚡ Quick Example

- `subfinder -d target.com -all -o subs.txt`
- With API keys: `subfinder -d target.com -all -config ~/.config/subfinder/config.yaml`

## 🔗 Related

- [[amass]] → deeper but slower alternative
- [[chaos-client]] → pull from ProjectDiscovery dataset
- [[dnsx]] → resolve discovered subdomains
