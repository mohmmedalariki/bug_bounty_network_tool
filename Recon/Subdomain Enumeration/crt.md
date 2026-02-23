Use [crt.sh](https://crt.sh/) website to look up target's SSL certificates and discover more [[Subdomain Enumeration|subdomains]] from certificate transparency logs.

## 🎯 Best Scenario

- Quick manual check for subdomains without installing tools
- Discover wildcard certs and hidden subdomains

## ⚡ Quick Example

- Browser: `https://crt.sh/?q=%.target.com`
- CLI: `curl -s "https://crt.sh/?q=%25.target.com&output=json" | jq -r '.[].name_value' | sort -u`

## 🔗 Related

- [[censys-subdomain-finder]] → similar cert-based approach
- [[cero]] → scrape certs from live hosts
- [[subfinder]] → aggregates crt.sh + other sources
