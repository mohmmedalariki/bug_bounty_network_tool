# Origin IP

Find the real IP address behind CDNs (Cloudflare, Akamai, etc.) to bypass WAF protections.

## Tools

- **[[hakoriginfinder]]** → discover origin host behind reverse proxy
- **[[CloudRip]]** → find real IPs behind Cloudflare via subdomains

## Workflow

1. Check if target is behind CDN with [[cdncheck]] (in [[Technologies]])
2. Search for origin IP with [[hakoriginfinder]] or [[CloudRip]]
3. Access target directly via IP to bypass WAF/CDN
