Use when you need the fastest web fuzzer for brute-forcing directories, [[Subdomain Enumeration|subdomains]], parameters, and APIs.

## 🎯 Best Scenario

1. Brute-force hidden directories and files
2. Brute-force more [[Subdomain Enumeration|subdomains]] that [[amass]] didn't find
3. Brute-force API endpoints

## ⚡ Quick Example

- Dirs: `ffuf -u https://target.com/FUZZ -w /path/to/wordlist.txt -mc 200,301,302`
- APIs: `ffuf -u https://api.target.com/FUZZ -w wordlist.txt`
- Subdomains: `ffuf -u https://FUZZ.target.com -w subs.txt -mc 200`

## 🔗 Related

- [[gobuster]] → similar Go-based fuzzer
- [[feroxbuster]] → recursive discovery (Rust)
- [[wfuzz]] → Python-based alternative
