# Fuzzing

Fuzz web application inputs to discover vulnerabilities — directories, parameters, headers.

## Tools

- **[[ffuf]]** → fastest Go web fuzzer (top choice, also in [[Content Discovery]])
- **[[wfuzz]]** → Python web application fuzzer (classic)
- **[[fuzzdb]]** → dictionary of attack patterns and primitives
- **[[IntruderPayloads]]** → Burp Intruder payloads collection
- **[[fuzz.txt]]** → list of potentially dangerous files
- **[[fuzzilli]]** → JavaScript engine fuzzer (Google Project Zero)
- **[[fuzzapi]]** → REST API pentesting fuzzer
- **[[qsfuzz]]** → query string fuzzer for quick vuln identification

## Workflow

1. Use [[fuzzdb]] or [[IntruderPayloads]] as wordlists
2. Fuzz with [[ffuf]] or [[wfuzz]] against discovered [[Parameters]]
3. Analyze responses for anomalies → confirm with manual testing
