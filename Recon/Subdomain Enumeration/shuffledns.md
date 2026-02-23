Use when you need a massdns wrapper with easy wildcard handling and Go-based input/output for [[Subdomain Enumeration]].

## 🎯 Best Scenario

- Active brute-forcing subdomains with wildcard filtering built-in
- Piping results into other ProjectDiscovery tools

## ⚡ Quick Example

- `shuffledns -d target.com -w wordlist.txt -r resolvers.txt -o resolved.txt`

## 🔗 Related

- [[massdns]] → raw engine underneath
- [[puredns]] → another resolver with better accuracy
