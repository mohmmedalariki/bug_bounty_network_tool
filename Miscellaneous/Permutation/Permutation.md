# Permutation

Generate subdomain wordlists through permutations and mutations for [[Subdomain Enumeration]].

## Tools

- **[[alterx]]** → fast customizable subdomain wordlist generator using DSL
- **[[gotator]]** → generate DNS wordlists through permutations
- **[[ripgen]]** → Rust-based high-performance domain permutation generator
- **[[dnsgen]]** → DNS name permutation tool
- **[[altdns]]** → generate + resolve subdomain permutations
- **[[goaltdns]]** → Go-based permutation tool

## Workflow

1. Start with known subdomains from [[subfinder]] / [[amass]]
2. Generate permutations with [[alterx]] → `cat subs.txt | alterx -o perms.txt`
3. Resolve with [[puredns]] → `puredns resolve perms.txt`
