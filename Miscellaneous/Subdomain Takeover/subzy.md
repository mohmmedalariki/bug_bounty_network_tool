Use when you want to automatically detect potential [[Subdomain Takeover]] vulnerabilities by checking for dangling CNAMEs.

## 🎯 Best Scenario

- After [[Subdomain Enumeration]] — batch check all subdomains for takeover
- Uses fingerprints from [[can-i-take-over-xyz]]

## ⚡ Quick Example

- `subzy run --targets subs.txt --concurrency 50`

## 🔗 Related

- [[can-i-take-over-xyz]] → reference list of takeover methods
- [[dnsReaper]] → alternative with more signatures
- [[dnsx]] → check CNAME records first
