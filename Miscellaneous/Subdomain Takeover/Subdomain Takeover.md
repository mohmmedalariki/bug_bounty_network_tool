# Subdomain Takeover

Claim dangling subdomains pointing to unclaimed third-party services (S3, Heroku, GitHub Pages, etc.).

## Tools

- **[[subzy]]** → takeover detection based on `can-i-take-over-xyz` fingerprints (top choice)
- **[[subjack]]** → subdomain takeover tool (Go)
- **[[SubOver]]** → powerful takeover tool
- **[[dnsReaper]]** → fast takeover scanner with many signatures
- **[[can-i-take-over-xyz]]** → reference list of services and takeover methods
- **[[tko-subs]]** → detect dead DNS records

## Workflow

1. Run [[Subdomain Enumeration]] → get full subdomain list
2. Check CNAME records with [[dnsx]] → `cat subs.txt | dnsx -cname`
3. Scan with [[subzy]] → `subzy run --targets subs.txt`
4. Verify takeover feasibility using [[can-i-take-over-xyz]]
