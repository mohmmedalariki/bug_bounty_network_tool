# CMS

Scan Content Management Systems (WordPress, Joomla, AEM) for vulnerabilities.

## Tools

- **[[wpscan]]** → WordPress security scanner (top choice)
- **[[WPSpider]]** → WordPress scanning dashboard powered by wpscan
- **[[CMSmap]]** → CMS scanner for WordPress, Joomla, Drupal
- **[[joomscan]]** → OWASP Joomla vulnerability scanner
- **[[aemhacker]]** → Adobe Experience Manager exploitation tools
- **[[pyfiscan]]** → web app vuln + version scanner

## Workflow

1. Detect CMS with [[wappalyzer]] or [[httpx]] (in [[Technologies]])
2. WordPress → [[wpscan]] with API key for vuln DB
3. Joomla → [[joomscan]]
4. AEM → [[aemhacker]]
