Use when you want deep [[Subdomain Enumeration|subdomain enumeration]] (passive + active) to discover hidden assets, linked domains, and attack surface expansion for a target.

## 🎯 Best Scenario

- You need the **most thorough** subdomain list possible
- Target has a large, complex infrastructure (many acquisitions, CDNs)

## ⚡ Quick Example

- Passive only: `amass enum -passive -d target.com -o subs.txt`
- Active brute: `amass enum -active -brute -d target.com -o subs.txt`

## 🔗 Related

- [[subfinder]] → faster but less thorough passive option
- [[puredns]] → resolve + validate the results
- [[httpx]] → probe live hosts from the output
