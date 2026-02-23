Use when you need to detect out-of-band (OOB) interactions — DNS/HTTP callbacks for confirming blind vulnerabilities.

## 🎯 Best Scenario

- Confirm blind [[SSRF]], [[XXE]], [[XSS]], [[SQL Injection]], [[Command Injection]]
- Generate unique callback URLs to prove server-side interaction

## ⚡ Quick Example

- `interactsh-client` → generates a unique URL, listens for callbacks
- Use the URL in payloads: `curl https://PAYLOAD_URL.interact.sh`

## 🔗 Related

- [[ground-control]] → simple debugging server for blind vulns
- [[notify]] → send results to Slack/Discord/Telegram
