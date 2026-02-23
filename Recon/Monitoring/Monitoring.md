# Monitoring

Monitor bug bounty scopes and JS changes over time to catch new attack surface.

## Tools

- **[[bbscope]]** → aggregate scope from HackerOne, Bugcrowd, Intigriti, YesWeHack, Immunefi
- **[[jsmon]]** → monitor JavaScript file changes for new endpoints/secrets

## Workflow

1. Use [[bbscope]] to track scope changes across platforms
2. Monitor JS with [[jsmon]] → detect new [[Links|endpoints]] and [[Secrets|secrets]]
3. Re-run [[Subdomain Enumeration]] periodically for new assets
