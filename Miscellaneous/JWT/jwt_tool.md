Use when you want to test, tweak, and crack JSON Web Tokens — the go-to [[JWT]] testing toolkit.

## 🎯 Best Scenario

- Target uses JWT for auth — test for common JWT vulnerabilities
- Algorithm confusion, key brute-force, claim tampering

## ⚡ Quick Example

- `python3 jwt_tool.py <JWT_TOKEN> -M at`  (all tests)
- Tamper: `python3 jwt_tool.py <JWT> -T -S hs256 -p "secret"`

## 🔗 Related

- [[c-jwt-cracker]] → fast secret brute-force
- [[jwt-heartbreaker]] → check known public keys in Burp
