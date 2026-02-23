Use when you want a classic Python web application [[Fuzzing|fuzzer]] with flexible payload positioning.

## 🎯 Best Scenario

- Need FUZZ keyword in complex positions (headers, cookies, POST body)
- `wfuzz -c -z file,wordlist.txt --hc 404 https://target.com/FUZZ`

## 🔗 Related

- [[ffuf]] → faster Go-based alternative
- [[fuzzdb]] → attack pattern wordlists
