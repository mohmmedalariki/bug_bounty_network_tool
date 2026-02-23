# Links

Extract URLs, endpoints, and paths from JavaScript files, HTML, and archives.

## Tools

- **[[waybackurls]]** → fetch all URLs from Wayback Machine
- **[[gau]]** → get URLs from AlienVault, Wayback, Common Crawl
- **[[waymore]]** → even more URLs from Wayback
- **[[LinkFinder]]** → find endpoints in JS files
- **[[jsluice]]** → extract URLs, secrets, and paths from JS
- **[[jsleak]]** → find secrets, paths, links in JS
- **[[xnLinkFinder]]** → discover endpoints + generate custom wordlist
- **[[URLFinder]]** → high-speed passive URL gathering
- **[[GoLinkFinder]]** → fast minimal JS endpoint extractor
- **[[getJS]]** → quickly get all JS sources/files
- **[[github-endpoints]]** → find API endpoints on GitHub
- **[[jsfinder]]** → find JS URLs from HTML source

## Workflow

1. Run [[gau]] + [[waybackurls]] → historical URLs
2. Extract JS files with [[getJS]] → analyze with [[jsluice]] or [[LinkFinder]]
3. Pipe discovered endpoints to [[ffuf]] or [[nuclei]]
