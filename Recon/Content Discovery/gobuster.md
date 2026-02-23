Use when you want directory/file, DNS, and vhost busting with a reliable Go-based tool.

## 🎯 Best Scenario

- Standard dir/file brute-forcing with clean output
- DNS subdomain brute-force mode

## ⚡ Quick Example

- Dirs: `gobuster dir -u https://target.com -w wordlist.txt -o results.txt`
- DNS: `gobuster dns -d target.com -w subdomains.txt`
- Vhost: `gobuster vhost -u https://target.com -w vhosts.txt`

## 🔗 Related

- [[ffuf]] → faster, more flexible fuzzer
- [[feroxbuster]] → recursive discovery
- [[dirsearch]] → Python alternative
