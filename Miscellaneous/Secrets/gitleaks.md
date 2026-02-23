Use when you want to scan git repos for leaked [[Secrets]] — API keys, passwords, tokens using regex and entropy.

## 🎯 Best Scenario

- Scan a target's public repos for accidentally committed credentials
- CI/CD integration to prevent secret leaks

## ⚡ Quick Example

- `gitleaks detect --source=/path/to/repo -v`
- GitHub org: `gitleaks detect --source=https://github.com/org/repo`

## 🔗 Related

- [[truffleHog]] → deeper commit history scanning
- [[noseyparker]] → Rust-based, very fast
- [[keyhacks]] → validate found keys
