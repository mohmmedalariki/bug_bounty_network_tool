# Buckets

Find open/misconfigured cloud storage buckets (AWS S3, Azure Blobs, GCP, DigitalOcean).

## Tools

- **[[S3Scanner]]** → scan for open S3 buckets + dump contents
- **[[CloudScraper]]** → enumerate S3, Azure Blobs, DigitalOcean Spaces
- **[[CloudBrute]]** → brute-force cloud storage names
- **[[kicks3]]** → find S3 from HTML/JS + test misconfigs
- **[[s3cario]]** → check if domain is an S3 bucket
- **[[S3Cruze]]** → all-in-one AWS S3 pentesting tool
- **[[s3dns]]** → passive DNS-based S3 discovery
- **[[Burp-AnonymousCloud]]** → passive Burp scan for cloud buckets

## Workflow

1. Find bucket names from DNS, JS, HTML with [[kicks3]]
2. Scan with [[S3Scanner]] → check for public read/write
3. Brute-force names with [[CloudBrute]]
