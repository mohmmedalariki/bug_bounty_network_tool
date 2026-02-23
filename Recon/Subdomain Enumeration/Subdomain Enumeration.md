# Subdomain Enumeration

Find all subdomains of a target to expand the attack surface. Start passive, then go active.

## 🟢 Passive (No Target Contact)

- **[[amass]]** → deep OSINT + cert logs (most thorough)
- **[[subfinder]]** → fast passive discovery (quick wins)
- **[[chaos-client]]** → pull from ProjectDiscovery dataset
- **[[theHarvester]]** → emails + subdomains from public sources
- **[[crt]]** → certificate transparency search
- **[[Findomain]]** → cross-platform, very fast
- **[[Sudomy]]** → automated recon + analysis
- **[[github-subdomains]]** → find subdomains leaked on GitHub
- **[[gitlab-subdomains]]** → find subdomains leaked on GitLab
- **[[Substr3am]]** → monitor new SSL certs in real-time
- **[[shosubgo]]** → grab subdomains via Shodan API
- **[[haktrails]]** → query SecurityTrails API
- **[[censys-subdomain-finder]]** → use Censys cert data
- **[[cero]]** → scrape domains from SSL certs
- **[[csprecon]]** → discover domains via CSP headers
- **[[related-domains]]** → find domains by same registrant
- **[[subdominator]]** → 50+ passive sources
- **[[bbot]]** → recursive internet scanner

## 🔴 Active (Touches Target)

- **[[massdns]]** → high-performance DNS brute-force
- **[[shuffledns]]** → massdns wrapper with wildcard handling
- **[[puredns]]** → accurate DNS resolver + brute-force
- **[[dnsx]]** → multi-purpose DNS toolkit
- **[[altdns]]** → generate subdomain permutations + resolve
- **[[knock]]** → wordlist-based subdomain scanner

## 🔁 Reverse / Supporting

- **[[hakrevdns]]** → reverse DNS lookups at scale
- **[[hakip2host]]** → IP → domain mapping
- **[[assetfinder]]** → find related domains/subdomains
- **[[VHostScan]]** → virtual host scanning
- **[[scilla]]** → DNS + port + directory enum
- **[[sub3suite]]** → research-grade enumeration suite

## Workflow

1. Run [[subfinder]] + [[amass]] passive → merge results
2. Feed into [[puredns]] / [[massdns]] for resolution
3. Use [[dnsx]] to verify + get details
4. Pipe live domains to [[httpx]] for [[Live Host Validation]]
