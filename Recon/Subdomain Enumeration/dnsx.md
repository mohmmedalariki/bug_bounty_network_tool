Use when you need a fast multi-purpose DNS toolkit to run custom DNS queries against a list of [[Subdomain Enumeration|subdomains]].

## 🎯 Best Scenario

- Verify which subdomains actually resolve (A, AAAA, CNAME, MX, etc.)
- Filter results by response code or record type

## ⚡ Quick Example

- `cat subs.txt | dnsx -silent -a -resp -o resolved.txt`
- CNAME only: `cat subs.txt | dnsx -cname -resp`

## 🔗 Related

- [[puredns]] → resolver + brute-forcer
- [[massdns]] → raw bulk DNS resolution
- [[httpx]] → next step: probe for live HTTP services
