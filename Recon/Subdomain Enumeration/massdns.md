Use when you need high-performance DNS brute-forcing to discover subdomains that passive tools miss.

## 🎯 Best Scenario

- You have a large wordlist and need to resolve millions of DNS names fast
- Pair with [[puredns]] for wildcard filtering

## ⚡ Quick Example

- `massdns -r resolvers.txt -t A -o S wordlist.txt > results.txt`

## 🔗 Related

- [[shuffledns]] → Go wrapper with wildcard handling
- [[puredns]] → built on massdns, adds accuracy filters
- [[subfinder]] → passive alternative (no brute-force)
