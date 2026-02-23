# Secrets

Find leaked API keys, tokens, passwords, and credentials in code repositories and files.

## Tools

### Git-Based Scanning

- **[[gitleaks]]** → scan git repos for secrets using regex + entropy (top choice)
- **[[truffleHog]]** → dig through git commit history for high entropy strings
- **[[noseyparker]]** → find secrets in text and git history (Rust, fast)
- **[[git-secrets]]** → prevent committing secrets (pre-commit hook)
- **[[shhgit]]** → find GitHub secrets in real time
- **[[talisman]]** → pre-push hook to validate for suspicious content
- **[[GitHound]]** → search all of GitHub for exposed API keys

### Monitoring

- **[[gitGraber]]** → monitor GitHub for sensitive data in real time
- **[[commit-stream]]** → extract commit logs from GitHub event API
- **[[secret-bridge]]** → monitor GitHub for leaked secrets

### JavaScript & Web

- **[[SecretFinder]]** → find API keys, tokens in JS files
- **[[jsleak]]** → find secrets, paths, links in JS
- **[[js-snitch]]** → scan JS with Trufflehog + Semgrep
- **[[cariddi]]** → crawl + scan for secrets, API keys, tokens
- **[[keyhacks]]** → methods to validate found API keys

## Workflow

1. Scan repos with [[gitleaks]] or [[truffleHog]] → find committed secrets
2. Monitor live with [[gitGraber]] for new leaks
3. Analyze JS files with [[SecretFinder]] or [[jsleak]]
4. Validate found keys using [[keyhacks]]
