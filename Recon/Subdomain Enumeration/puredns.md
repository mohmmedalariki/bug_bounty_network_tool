Use when you need accurate DNS resolution and brute-forcing with proper wildcard filtering for [[Subdomain Enumeration]].

## 🎯 Best Scenario

- Final validation step — resolve a merged subdomain list with high accuracy
- Brute-force + resolve in one command

## ⚡ Quick Example

- Resolve: `puredns resolve subs.txt -r resolvers.txt -w valid.txt`
- Brute: `puredns bruteforce wordlist.txt target.com -r resolvers.txt -w found.txt`

## 🔗 Related

- [[massdns]] → raw engine, less filtering
- [[dnsx]] → multi-purpose DNS queries
- [[shuffledns]] → similar tool, massdns wrapper
