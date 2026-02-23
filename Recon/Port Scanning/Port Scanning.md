# Port Scanning

Discover open ports and services on target hosts after [[Subdomain Enumeration]].

## Tools

- **[[naabu]]** → fast Go port scanner (best for bug bounty)
- **[[masscan]]** → fastest TCP scanner (entire internet in 5 min)
- **[[nmap]]** → most detailed service/version detection
- **[[RustScan]]** → modern fast scanner, feeds into nmap
- **[[sandmap]]** → nmap on steroids, 31 modules
- **[[ScanCannon]]** → masscan speed + nmap detail
- **[[nrich]]** → quick IP analysis for open ports/vulns
- **[[NimScan]]** → fast Nim-based scanner

## Workflow

1. Fast sweep with [[naabu]] or [[masscan]] → find open ports
2. Detailed scan with [[nmap]] on discovered ports → identify services
3. Feed results into [[httpx]] for web services or [[nuclei]] for vulns
