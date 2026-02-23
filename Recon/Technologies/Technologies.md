# Technologies

Identify the tech stack (frameworks, CMS, WAF, CDN) of target web applications.

## Tools

- **[[wappalyzer]]** → browser extension + CLI, identifies tech on websites
- **[[httpx]]** → fast HTTP prober with tech detection built-in
- **[[whatweb]]** → next-gen web scanner with 1800+ plugins
- **[[webanalyze]]** → CLI port of Wappalyzer for mass scanning
- **[[wafw00f]]** → WAF fingerprinting
- **[[fingerprintx]]** → service fingerprinting on open ports
- **[[graphw00f]]** → GraphQL engine fingerprinting
- **[[cdncheck]]** → identify CDN/WAF from DNS/IP
- **[[tlsx]]** → TLS data collection and analysis
- **[[MurMurHash]]** → favicon hash for finding similar sites
- **[[retire.js]]** → detect outdated JS libraries with known CVEs
- **[[w3techs]]** → web-based tech lookup

## Workflow

1. Run [[httpx]] with tech detection on live hosts
2. Use [[wappalyzer]] for quick browser-based checks
3. Check for [[wafw00f]] WAF before testing
4. Use [[retire.js]] to find vulnerable JS libs
