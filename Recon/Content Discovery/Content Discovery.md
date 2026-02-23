# Content Discovery

Brute-force hidden directories, files, and endpoints on web servers.

## Tools

- **[[ffuf]]** → fastest web fuzzer (Go) — top choice
- **[[gobuster]]** → directory/file, DNS, and vhost busting
- **[[feroxbuster]]** → recursive content discovery (Rust)
- **[[dirsearch]]** → simple Python web path scanner
- **[[katana]]** → next-gen crawling and spidering framework
- **[[gospider]]** → fast web spider (Go)
- **[[hakrawler]]** → simple, fast endpoint/asset crawler
- **[[crawley]]** → fast unix-way web scraper
- **[[kiterunner]]** → API endpoint bruteforcer
- **[[uncover]]** → discover exposed hosts via search engine APIs
- **[[Hacker-Scoper]]** → filter mixed targets by scope

## Workflow

1. Spider with [[katana]] or [[gospider]] → find known paths
2. Brute-force with [[ffuf]] or [[feroxbuster]] → find hidden dirs
3. Use [[kiterunner]] for API-specific endpoint discovery
4. Filter with [[Hacker-Scoper]] to stay in scope
