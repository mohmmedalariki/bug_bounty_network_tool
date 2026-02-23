Use when you want to discover exposed hosts on the internet using APIs of well-known search engines (Shodan, Censys, etc.).

## 🎯 Best Scenario

- Find targets without active scanning — query Shodan/Censys/Fofa APIs
- `uncover -q 'ssl.cert.subject.cn:target.com' -e shodan`

## 🔗 Related

- [[shodan]] → direct Shodan queries
- [[subfinder]] → passive subdomain discovery
