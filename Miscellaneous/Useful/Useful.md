# Useful

CLI helper utilities that make bug bounty workflows faster and cleaner.

## Tools

- **[[anew]]** → add new lines to files, skipping duplicates (pipe-friendly dedup)
- **[[gf]]** → grep wrapper for pattern matching (XSS, SQLi, SSRF patterns)
- **[[uro]]** → declutter URL lists for crawling/pentesting (removes duplicate pages)
- **[[unfurl]]** → pull out bits of URLs (domains, paths, params)
- **[[qsreplace]]** → replace all query string values with a custom value
- **[[interactsh]]** → detect out-of-band interactions (DNS/HTTP callbacks)
- **[[CyberChef]]** → web app for encryption, encoding, compression, data analysis
- **[[notify]]** → stream tool output to Slack, Discord, Telegram

## Examples

- Dedup: `cat new_subs.txt | anew all_subs.txt`
- Pattern grep: `cat urls.txt | gf xss`
- Clean URLs: `cat urls.txt | uro`
- Replace params: `cat urls.txt | qsreplace "FUZZ"`
- OOB testing: `interactsh-client`
