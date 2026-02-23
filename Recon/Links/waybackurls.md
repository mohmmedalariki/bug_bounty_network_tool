Use when you want to fetch all the URLs that the Wayback Machine knows about for a domain — discover old/forgotten endpoints.

## 🎯 Best Scenario

- Find forgotten pages, old APIs, admin panels that were once live
- Discover parameters for [[SQL Injection]], [[XSS]], [[SSRF]] testing

## ⚡ Quick Example

- `echo "target.com" | waybackurls > urls.txt`
- Pipeline: `cat subs.txt | waybackurls | sort -u > all_urls.txt`

==You can save [[Subdomain Enumeration|subdomains]] to a file then run `cat target.txt | waybackurls` — this returns hundreds of thousands of URLs, then use [[httpx]] to filter active ones.==

## 🔗 Related

- [[gau]] → combines Wayback + AlienVault + Common Crawl
- [[waymore]] → even more Wayback results
- [[httpx]] → check which URLs are still live
