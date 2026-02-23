Use when you want to quickly map organization network ranges using ASN information — great for scope mapping.

## 🎯 Best Scenario

- Find all IP ranges owned by a target organization
- Speed up [[Port Scanning|port scanning]] by targeting only org-owned IPs

## ⚡ Quick Example

- `echo AS13335 | asnmap -silent | naabu -silent -nmap-cli 'nmap -sV'`
- By org: `asnmap -org "Target Corp" -silent`

## 🔗 Related

- [[naabu]] → scan discovered IP ranges
- [[nmap]] → detailed service detection on IPs
- [[mapcidr]] → CIDR range operations
