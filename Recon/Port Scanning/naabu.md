Use when you need a fast, reliable port scanner built for bug bounty workflows.

## 🎯 Best Scenario

- Quick port discovery on a list of subdomains before deeper [[nmap]] scan
- Integrates with other ProjectDiscovery tools

## ⚡ Quick Example

- `naabu -host target.com -top-ports 1000 -o ports.txt`
- Pipeline: `cat subs.txt | naabu -silent | httpx -silent`

## 🔗 Related

- [[masscan]] → faster but less accurate
- [[nmap]] → slower but detailed service detection
- [[asnmap]] → map org IP ranges first
