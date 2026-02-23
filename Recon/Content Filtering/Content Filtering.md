# Content Filtering

Filter mixed lists of targets (URLs/IPs) to keep only in-scope items.

## Tools

- **[[Hacker-Scoper]]** → filter targets by bug bounty program scope (supports IPs, URLs, wildcards, CIDR, regex)

## Workflow

1. Gather all URLs from [[Content Discovery]] and [[Links]]
2. Run [[Hacker-Scoper]] to remove out-of-scope targets
3. Feed filtered list into [[Exploitation]] tools
