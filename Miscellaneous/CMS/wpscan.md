Use when you want to scan WordPress websites for vulnerabilities, check plugins/themes, and enumerate users.

## 🎯 Best Scenario

- Target runs WordPress — check for outdated plugins with known CVEs
- Enumerate users for brute-force

## ⚡ Quick Example

- `wpscan --url https://target.com --api-token YOUR_TOKEN -e vp,vt,u`
- Plugins only: `wpscan --url https://target.com -e vp`

## 🔗 Related

- [[CMSmap]] → supports multiple CMS platforms
- [[nuclei]] → WordPress-specific templates
