# postMessage

Track and fuzz HTML5 postMessage communications for cross-origin vulnerabilities.

## Tools

- **[[postMessage-tracker]]** → Chrome extension to track postMessage usage (URL, domain, stack)
- **[[PostMessage_Fuzz_Tool]]** → fuzz postMessage handlers for vulnerabilities

## Workflow

1. Install [[postMessage-tracker]] → browse target to see all postMessage calls
2. Identify handlers accepting user-controlled data
3. Fuzz with [[PostMessage_Fuzz_Tool]] → check for [[XSS]] or data leaks
