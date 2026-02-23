Use when you need a fast, multi-purpose HTTP toolkit to probe live hosts, detect tech, grab titles, and filter responses.

## 🎯 Best Scenario

- After [[Subdomain Enumeration]] — quickly check which hosts are alive and what they run
- Filter by status code, tech, title, content length

## ⚡ Quick Example

- `cat subs.txt | httpx -silent -status-code -title -tech-detect -o live.txt`
- With filters: `cat subs.txt | httpx -mc 200 -td -title`

## 🔗 Related

- [[httprobe]] → simpler live host check (older)
- [[wappalyzer]] → more detailed tech detection
- [[nuclei]] → scan live hosts for vulnerabilities
