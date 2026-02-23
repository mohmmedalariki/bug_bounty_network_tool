Use when you need detailed port/service/version/OS detection — the gold standard for network scanning.

## 🎯 Best Scenario

- Deep service enumeration on specific ports found by [[naabu]] or [[masscan]]
- Need version detection, OS fingerprinting, or NSE scripts

## ⚡ Quick Example

1. Stealthy scan: `nmap -A -F -T1 <targetIP> -v`
2. Fast top ports: `nmap -sV -sC --top-ports 100 target.com`
3. Full scan: `nmap -p- -sV -sC -A target.com -oN full_scan.txt`

> 💡 It's faster to specify ports (top ports) than scanning all 65k

## 🔗 Related

- [[naabu]] → fast port discovery first
- [[masscan]] → faster raw port sweep
- [[asnmap]] → speed up by targeting ASN ranges
