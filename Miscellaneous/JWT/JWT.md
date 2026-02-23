# JWT

JSON Web Token attacks — crack, forge, and tamper with JWTs for authentication bypass.

## Tools

- **[[jwt_tool]]** → toolkit for testing, tweaking, and cracking JWTs (top choice)
- **[[jwt-hack]]** → JWT hacking/security testing tool
- **[[c-jwt-cracker]]** → brute-force JWT secret (C, very fast)
- **[[jwt-cracker]]** → simple HS256 brute-force
- **[[jwt-heartbreaker]]** → Burp extension to check for known public keys
- **[[jwtear]]** → modular CLI for parsing, creating, manipulating JWTs
- **[[jwt-key-id-injector]]** → check hypothetical JWT vulnerabilities

## Workflow

1. Decode the JWT at [jwt.io](https://jwt.io) or with [[jwt_tool]]
2. Test algorithm confusion (none, HS256→RS256)
3. Brute-force weak secrets with [[c-jwt-cracker]]
4. Check for known keys with [[jwt-heartbreaker]]
