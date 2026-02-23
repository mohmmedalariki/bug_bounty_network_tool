Use when you want a next-generation crawling and spidering framework to discover [[Links|URLs]], endpoints, and assets.

## 🎯 Best Scenario

- Deep crawl a web app to find all pages, forms, and endpoints
- Discover JavaScript-rendered content

## ⚡ Quick Example

- `katana -u https://target.com -d 5 -jc -o urls.txt`
- From list: `katana -list urls.txt -d 3 -jc`

## 🔗 Related

- [[gospider]] → fast web spider alternative
- [[hakrawler]] → simpler endpoint crawler
- [[waybackurls]] → historical URL discovery
